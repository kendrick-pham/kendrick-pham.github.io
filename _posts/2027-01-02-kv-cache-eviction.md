---
title: "KV cache eviction: why an unchanged prompt is slow again"
date: 2027-01-02 12:57:08 +0700
description: If the next turn is slow and your prompt didn't change, KV cache eviction may be why. Compare two prompts to tell it apart from a changed prompt.
tldr:
  - A server keeps what it has read only while there's room. If your chat was thrown out, the next turn reads all of it again.
  - "It looks just like a changed prompt: few cached tokens and a slow first word. Compare the last two prompts to tell them apart."
  - If the start didn't change, don't rewrite the prompt. Run fewer chats at once, add room, or keep waiting chats longer.
tags: [kv-cache, latency, capacity-planning]
cover: /assets/posts/kv-cache-eviction/room-for-eight.svg
cover_alt: A shelf with room for 8 boxes. With 8 agents every box fits. With 10 agents, boxes 1 and 2 have fallen on the floor, and agent 1 has come back for its box.
image:
  path: /assets/posts/kv-cache-eviction/share.png
  alt: A shelf with room for 8 chats holds the boxes of agents 3 to 10. The boxes of agents 1 and 2 are on the floor, thrown out, so they're read again.
---

A team runs its own language model server for 8 coding agents, and every turn starts quickly. Then they add 2 more agents. Now some turns wait about 6 seconds for the first word, and nobody has touched the prompt.

The team is invented, and so are its numbers. But if you run a server for agents or long chats, you may have seen a turn like that.

## What the server keeps between two turns

A model reads the whole prompt before it writes anything. Its notes on what it read are the **KV cache**. I explained the reading part in [Time to first token: your LLM isn't thinking, it's reading]({{ '/blog/why-the-first-word-is-slow/' | relative_url }}).

An agent sends its whole history again on every turn. If the new prompt starts the same way as the last one, a server like vLLM can use its old notes and read only the new part.

Those notes take up GPU memory, and there's only so much of it. When the server needs room, it [throws out the notes that were used the longest ago](https://docs.vllm.ai/en/latest/design/prefix_caching.html). That's **eviction**, and the rule is called LRU, least recently used.

## Did the prompt change, or was the cache thrown out?

From the outside, both look the same: few cached tokens and a slow first word. vLLM can't tell you which one happened to a single request yet. There's [an open request for it](https://github.com/vllm-project/vllm/issues/60044), and on 2 January 2027 the two pull requests for it weren't merged.

So we have to work it out from the prompts. This order of checks is my own reasoning, so treat it as a starting point.

1. Read the cached token count of the slow turn. In vLLM it's `cached_tokens` in the usage numbers, and you have to start the server with [`--enable-prompt-tokens-details`](https://docs.vllm.ai/en/latest/features/automatic_prefix_caching.html) to see it. If you stream the answers, also ask for usage with `include_usage`.
2. If the count is much lower than the length of the previous prompt, save the raw prompt of this turn and of the one before it.
3. Find the first place where the two differ.

If they differ before the end of the old prompt, the prompt changed. The fix is in your app, and [Prompt caching not working? Move the time to the end]({{ '/blog/dont-put-the-time-at-the-top-of-your-prompt/' | relative_url }}) is about that case.

If the whole old prompt is still there at the start of the new one, leave the prompt alone. Eviction is the first suspect, because the server had those notes and no longer does. However, the turn may also have gone to another server, or the server may have restarted in between. Check those two before you blame the memory.

## Why KV cache usage can look half empty

The obvious chart to open next is `vllm:kv_cache_usage_perc`, but it can mislead you here.

It counts the room used by requests that are running now. Notes from finished turns [count as free](https://tensormesh.ai/learn/kv-cache-eviction), because the server may throw them out at any time. You can see it in [the code](https://github.com/vllm-project/vllm/blob/main/vllm/v1/core/block_pool.py): usage is 1 minus the share of free blocks, and kept blocks wait in the free queue.

As a result, the chart can say 50% while waiting chats are being thrown out.

## Why 2 more agents can slow down all 10

Back to the invented team. Say their server has room for 500,000 tokens of notes. Each agent has a history of 60,000 tokens, and the agents share nothing.

- 8 agents: 8 × 60,000 = 480,000. Everything fits.
- 10 agents: 10 × 60,000 = 600,000. That's 100,000 too many.

{% include figure.html src="/assets/posts/kv-cache-eviction/room-for-eight.svg" alt="Two shelves with room for 8 boxes. On the first, the boxes of 8 agents all fit. On the second, the boxes of agents 3 to 10 fill the shelf, and the boxes of agents 1 and 2 lie on the floor. Agent 1 is back and has to read everything again." caption="One box is one agent's history. The numbers are invented." %}

You might expect 2 slow agents and 8 fast ones. But if the agents take turns in order, the notes used the longest ago belong to the agent that is about to come back. Agent 1 returns and finds its notes gone. To read them again, the server throws out the next agent's notes, and that agent is the next one to return. In the worst case, all 10 read everything again on every turn.

Real agents don't take turns that neatly, so some will still be lucky.

## What one thrown-out chat costs

Say this server reads 10,000 tokens per second, and each new turn adds 1,000 tokens.

- Still in the cache: 1,000 / 10,000 = 0.1 seconds of reading.
- Thrown out: 61,000 / 10,000 = 6.1 seconds of reading.

{% include figure.html src="/assets/posts/kv-cache-eviction/next-turn.svg" alt="Two bars for the reading time of the next turn. Still in the cache: 1,000 tokens and 0.1 seconds, a thin sliver. Thrown out: 61,000 tokens and 6.1 seconds, a bar across the picture." caption="The same new turn, with and without its history in the cache. The numbers are invented." %}

A chat can also lose only a part. vLLM throws out the end of a finished request before its start, because other requests are more likely to share the start. So the cached count can be low without being zero.

## It happens most after a pause

A [public trace of about 4,300 coding agent sessions](https://arxiv.org/html/2606.30560v2) shows when the cache is missing. Overall, 95.7% of the input tokens came from the cache. Right after a tool finished it was 97.5%, but when a person came back with a new message it was 84.4%.

The misses began to show up after pauses of more than 5 minutes, and after an hour almost every turn missed. Most tool calls finish much sooner than that, so the usual victim is the chat whose person went for coffee.

Those sessions ran on two big hosted services, so don't copy the 5 minutes to your own server. With plain LRU there's no clock. A chat stays until someone else needs the room, which can be an hour on a quiet night and a few seconds at a busy time.

## Three ways to fix it

| Fix | What you get | What it costs |
| --- | --- | --- |
| Run fewer chats at once | The open chats fit, and there's nothing to install | New chats wait in line |
| Add room, for example [in the server's ordinary memory](https://docs.vllm.ai/en/latest/features/kv_offloading_usage.html) | More chats fit | Copying the notes back takes time |
| Keep waiting chats longer | People and tools can take longer to come back | Waiting chats hold room that others need |

I'd start with the first one, because it's quick to try and easy to undo. Researchers have also built [a version that adjusts the number of agents](https://arxiv.org/html/2601.22705) by watching the cache.

For the third, the trace paper has a simple model of the price. Keeping chats for 1 hour instead of 1 minute raises the best possible hit rate, the share of input tokens that come from the cache, from 85.4% to 98.6%, but the notes of waiting chats take about 7 times more room. At 5 minutes it's already about 94%, so the first few minutes give you most of the gain.

There's also work on changing what gets thrown out. [One recent paper](https://arxiv.org/abs/2609.32278) takes a piece from the end of each waiting agent's history, so that no single agent loses everything.

## When it doesn't matter

Short chats are cheap to read again. At the speed above, a 2,000-token chat costs 0.2 seconds, and nobody will notice.

Be careful with the average prefix cache hit rate too. It can look healthy while a few long chats wait 6 seconds each, so look at the turns that come after a long pause separately.

## Conclusion

A server keeps your chat only while it has room, so a turn can be slow even when its prompt is fine.

Take your slowest turn from yesterday and the turn before it, and compare the two prompts. If the start is the same, count how many chats were open at that moment and multiply by their length. Then compare that with the number of tokens your server has room for. If it doesn't fit, [How many GPUs does your LLM service need?]({{ '/blog/how-many-gpus-does-your-llm-service-need/' | relative_url }}) can help with what comes next.
