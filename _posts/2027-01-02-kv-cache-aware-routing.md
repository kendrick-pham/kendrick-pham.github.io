---
title: "KV cache aware routing: when to leave the warm server"
date: 2027-01-02 19:14:31 +0700
description: KV cache aware routing sends a request to the server that has already read its text. See when it helps, and when to leave a busy server.
tldr:
  - Each LLM server remembers only what it has read itself. If the next turn of a chat lands on another server, that server reads the whole chat again.
  - Send a request to the server that already knows its text, but leave when the line there takes longer than reading the text again.
  - It helps with long, repeated prompts. With short prompts and long answers, public tests found almost no difference.
tags: [kv-cache, latency]
cover: /assets/posts/kv-cache-aware-routing/four-servers.svg
cover_alt: Four servers, and only server 1 has the chat. The next turn goes to server 3, which is empty and needs 2.55 seconds to read everything again. Server 1 would have needed 0.05 seconds.
image:
  path: /assets/posts/kv-cache-aware-routing/share.png
  alt: The question "Where does the next turn go?" above four servers, one warm and three cold. The warm one needs 0.05 seconds to read, and a cold one needs 2.55 seconds to read it all again.
---

A team runs a chat app on one LLM server. The first turn of a chat takes a moment, and after that every turn starts quickly. Then traffic grows, so they add three more servers behind a normal load balancer.

Now the later turns are slow. No server is full, and nobody changed the prompt. The team is invented, and so are its numbers, but the cause is real: the new servers don't know the old chats.

## What each server remembers

A model reads the whole prompt before it writes anything, and the server keeps its notes on what it read, the **KV cache**. If the next prompt starts the same way, it reads only the new part, which I explained in [Prompt caching not working? Find out what broke it]({{ '/blog/dont-put-the-time-at-the-top-of-your-prompt/' | relative_url }}).

Those notes normally stay in the memory of one server. Server 3 can't see what server 1 has read. A load balancer that uses round robin, which means giving each request to the next server in turn, doesn't look at the text at all. Choosing the server by what it has already read is called **KV cache aware routing**, or prefix cache aware routing.

## Why more servers made the chat slower

Say a chat has a history of 10,000 tokens, the new question adds 200, and a server reads 4,000 tokens per second.

- Same server as last time: 200 / 4,000 = 0.05 seconds of reading.
- Another server: 10,200 / 4,000 = 2.55 seconds.

All of that happens before the first word appears. [Time to first token: your LLM isn't thinking, it's reading]({{ '/blog/why-the-first-word-is-slow/' | relative_url }}) explains why.

With four servers picked at random, the next turn has a 1 in 4 chance of landing on the right one. The average is 0.25 × 0.05 + 0.75 × 2.55, about 1.9 seconds. With eight servers the chance is 1 in 8, and the average goes up to about 2.2 seconds. So each server they add makes this part a bit slower.

Here we assume that only the last server has the chat. In a real one, a server that handled an earlier turn may still hold the earlier part, so it would be a little better than this.

## Why you can't just stay on one server

The obvious fix is to pin each chat to one server. That works until several heavy chats share the same one. Then it has a line while its neighbour has nothing to do.

[A 2026 study](https://arxiv.org/abs/2608.13573) of one year of real traffic, 6.12 billion requests, describes the same conflict. Sending related requests to the same server means more reuse, but it also spreads the work less evenly.

## When to leave the warm server

Let's call the server that has the chat the warm one. This time it also has 30,000 tokens of other people's text to read first.

- Stay: 30,000 / 4,000 = 7.5 seconds of waiting, plus 0.05 of reading.
- Leave for an empty server: 2.55 seconds of reading.

Leaving is about 5 seconds faster, even though the new server has to read everything again.

{% include figure.html src="/assets/posts/kv-cache-aware-routing/stay-or-leave.svg" alt="Two bars. Staying on the warm server takes 7.5 seconds of waiting plus a thin slice of 0.05 seconds of reading. Leaving for an empty server takes 2.55 seconds of reading. A dashed mark on the first bar shows a line of 2.5 seconds: if the line is shorter, stay, and if it's longer, leave." caption="The same turn on two servers. The numbers are invented." %}

The tipping point is the time it takes to read the history again: 10,000 / 4,000 = 2.5 seconds. If the line is shorter than that, stay. If it's longer, go.

This sum leaves something out. Reading the chat again also takes time and memory from the other chats on the new server. So a real router may wait longer before it leaves.

[llm-d](https://llm-d.ai/blog/sticky-until-saturated-token-aware-routing), an open source project for running LLMs on Kubernetes, calls this rule "sticky until saturated". Its router estimates the time to the first word on both servers, and leaves when the warm one is slower by more than a limit. In version 1.1 that limit is 18 seconds by default, and in December [the project lowered it to 5](https://github.com/llm-d/llm-d-router/pull/5704) for a later version. Such a big change tells me not to copy either number. It's a setting, so start from how long your users can wait for the first word.

Before this rule, llm-d mixed four signals into one score. The team says that was hard to predict and harder to tune.

## How the router knows who is warm

llm-d has [two ways](https://github.com/llm-d/llm-d/blob/main/docs/architecture/kv-management/prefix-cache-aware-routing.md):

- The router remembers where it sent each text. This is easy to set up, but it's a guess, because the server may have thrown the text out since then.
- The servers [report what they store and what they remove](https://github.com/llm-d/llm-d.github.io/blob/main/versioned_docs/version-1.0/well-lit-paths/foundations/precise-prefix-cache-routing/index.mdx). This is more exact, but there's more to run.

Knowing who is warm isn't enough, though. In [a test from September 2025](https://llm-d.ai/blog/intelligent-inference-scheduling-with-llm-d) with many shared prompts, a router that looked only at the cache finished about 55% of the requests. One that looked at cache and load finished all of them. The gap between tokens also fell from about 160 ms to about 30 ms.

## When it helps, and when it doesn't

In August 2026 the project [compared its router with round robin](https://llm-d.ai/blog/sticky-until-saturated-token-aware-routing). These numbers are roughly what each setup could carry just before it began to slow down:

| Traffic | Round robin | Cache + load |
| --- | --- | --- |
| Code: long prompts, short answers | 16,000 read/s | 46,000 read/s |
| Reasoning: short prompts, long answers | 6,800 written/s | 7,000 written/s |

The first row counts prompt tokens per second, and the second counts answer tokens. The code traffic got almost 3 times more. The reasoning traffic got about 3% more, because there was little text to reuse and most of the time went into writing.

These are the project's own tests, and each setup ran once, so I wouldn't read anything into that 3%.

## The day some servers go away

A warm system can do more work than a cold one, and it's easy to start counting on that.

[A test from December 2026](https://llm-d.ai/blog/keeping-prefix-cache-routing-resilient-under-pod-disruptions) stopped 4 of 8 servers for a few minutes. Warm, the system could do about 5 times the work it could do cold. When the four went away, the rest fell behind, and it stayed behind after they came back. Only about 34% of the requests in the whole run finished.

When the router held requests back instead of passing them all on, about 90% finished. Still, some of them waited more than a minute for the first word.

So when you plan the number of servers, also do the sum with a cold cache. [How many GPUs does your LLM service need?]({{ '/blog/how-many-gpus-does-your-llm-service-need/' | relative_url }}) has the steps.

## Check if routing is your problem

Before you change anything, find out how much you're losing. This check is my own reasoning, so treat it as a starting point.

1. In vLLM, take [two counters](https://docs.vllm.ai/en/latest/usage/metrics), `vllm:prefix_cache_hits_total` and `vllm:prefix_cache_queries_total`. For each server, see how much each one grew over the same hour, and divide hits by queries. That's the share of prompt tokens it didn't have to read again.
2. Replay a few whole chats, turn by turn, against one test server, and work out the same share.
3. Compare the two.

If the single server gets a much higher share than your live ones, routing is a likely reason. It isn't the only one. Live servers are busier, so they may also throw chats out to make room, and the part on [KV cache eviction]({{ '/blog/dont-put-the-time-at-the-top-of-your-prompt/' | relative_url }}#kv-cache-eviction-the-server-threw-your-notes-out) shows how to recognise that.

If both shares are low, a new router won't help much, because there's little to reuse.

## Conclusion

Go back to the server that knows the chat, unless its line takes longer than reading the chat again.

I'd try things in this order:

1. Pin each chat to one server by its chat ID. Many load balancers can already do this.
2. Add a rule for leaving when that server is too busy.
3. Move to a cache aware router if many chats share a long system prompt or the same documents. A chat ID can't see that two different chats start with the same text.

Start with the check above on one busy hour from yesterday. If the shares are close, you can leave your load balancer alone.
