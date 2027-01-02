---
title: "Prompt caching not working? Find out what broke it"
date: 2027-01-02 10:12:00 +0700
last_modified_at: 2027-01-02 19:54:17 +0700
description: Either your prompt changed or the server threw the cache out (KV cache eviction). One check tells you which, and each cause has its own fix.
tldr:
  - "Few cached tokens and a slow first word have two usual causes: the prompt changed, or the server threw out what it had read, which is called KV cache eviction."
  - Compare the raw prompt of the slow turn with the one before it. If they differ before the end of the old one, the prompt changed.
  - If the prompt changed, put what never changes first and the time last. If it didn't, run fewer chats at once, add room, or keep waiting chats longer.
tags: [kv-cache, latency, capacity-planning]
cover: /assets/posts/dont-put-the-time-at-the-top-of-your-prompt/time-first-or-last.svg
cover_alt: The same prompt twice. With the time at the top, all of it is read again. With the time at the end, the rules and help pages are reused and only the chat and the time are read again.
image:
  path: /assets/posts/dont-put-the-time-at-the-top-of-your-prompt/share.png
  alt: The same prompt twice. With the time at the top, all of it is read again. With the time at the end, the rules and help pages are reused and only the chat and the time are read again.
---

The next turn of a chat should start quickly, because the server has already read most of it. This one is slow, and the log says that hardly any tokens came from the cache.

There are two usual causes. Either the prompt changed, or the server threw its notes out. The second one is mostly for people who run their own server. With an API, you see it as a cache that expired.

## What a prompt cache keeps

Before a model writes anything, it reads the whole prompt. I explained that part in [Time to first token: your LLM isn't thinking, it's reading]({{ '/blog/why-the-first-word-is-slow/' | relative_url }}). Its notes on what it read are the **KV cache**.

If the next prompt starts the same way, the server can use its old notes and read only the new part. This is **prompt caching**, also called prefix caching. Big APIs such as OpenAI and Anthropic offer it, and open source servers like vLLM and [SGLang](https://www.lmsys.org/blog/2024-01-17-sglang) can do it too.

The match starts at the first token, which is a word or a piece of a word, and stops at the first difference. It's like a bookmark. You can continue from page 200 only if the pages before it are still the same. If someone rewrites page 1, you have to start over, even though the other 199 didn't change.

## Did the prompt change, or was the cache thrown out?

From the outside, both look the same: few cached tokens and a slow first word. vLLM can't tell you which one happened to a single request yet, and [the request for it](https://github.com/vllm-project/vllm/issues/60044) was still open on 2 January 2027.

So we have to work it out from the prompts. This order of checks is my own reasoning, so treat it as a starting point.

1. Read the cached token count of the slow turn, in the usage numbers. OpenAI and vLLM call it `cached_tokens`, and Anthropic calls it `cache_read_input_tokens`. vLLM shows it only if you start the server with [`--enable-prompt-tokens-details`](https://docs.vllm.ai/en/latest/features/automatic_prefix_caching.html), and if you stream the answers, you also have to ask for usage with `include_usage`.
2. If the count is much lower than the length of the previous prompt, save the raw prompt of this turn and of the one before it.
3. Find the first place where the two differ. [OpenAI](https://developers.openai.com/api/docs/guides/prompt-caching/diagnostics.md) and [Anthropic](https://platform.claude.com/docs/en/build-with-claude/cache-diagnostics) also have a tool that compares two requests for you.

If they differ before the end of the old prompt, the prompt changed. That's cause one below.

If the whole old prompt is still there at the start of the new one, leave the prompt alone. With an API, check where the cache ends, then the limits near the end of this post. On your own server, eviction is the first suspect, because the server had those notes and no longer does. However, the turn may also have gone to another server, or the server may have restarted in between. Check those two before you blame the memory. If you have more than one server, [KV cache aware routing: when to leave the warm server]({{ '/blog/kv-cache-aware-routing/' | relative_url }}) explains how a turn ends up on the wrong one.

## Cause one: the prompt changed

Picture a support assistant that carries the same 8,000 tokens of rules and help pages in every prompt, plus about 2,000 tokens of chat. The team turns on prompt caching, and the bill doesn't go down. The assistant is invented, but the cause is a common one: the first line of its prompt says what time it is.

{% include figure.html src="/assets/posts/dont-put-the-time-at-the-top-of-your-prompt/time-first-or-last.svg" alt="Two bars for the same prompt. In the first, the time is at the left end and the whole bar is marked as read again. In the second, the time is at the right end: the rules and help pages are marked as reused, and only the chat and the time are read again." caption="The same words in a different order." %}

Manus, who build an AI agent, call a timestamp at the start of the system prompt [a common mistake](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus), especially one that shows seconds. The system prompt is the part with your standing instructions.

### What that line costs

Let's count in normal input tokens, with [Anthropic's general rates](https://platform.claude.com/docs/en/build-with-claude/prompt-caching#pricing) on 2 January 2027. Writing to the cache costs 1.25 times the normal price, and reading from it costs 0.1 times. Only the 8,000 tokens of rules and help pages are marked for caching.

- No caching: 8,000 + 2,000 = 10,000
- Caching works: 8,000 × 0.1 + 2,000 = 2,800
- The time, with seconds, is on the first line: 8,000 × 1.25 + 2,000 = 12,000

{% include figure.html src="/assets/posts/dont-put-the-time-at-the-top-of-your-prompt/three-costs.svg" alt="Three bars for the cost of one request. Without caching it costs 10,000 normal input tokens. When caching works it costs 2,800. With caching on and the time at the top it costs 12,000, the longest bar." caption="The chat costs the same each time. Only the price of the rules and help pages changes. The workload is invented." %}

With the time on top, you pay 20% more than without caching, because every request writes a cache that no later request can read. The first request always pays for the write, so you save from the second one on.

### Put the time last

Order the prompt by how often each part changes:

1. Tool definitions
2. Rules
3. Shared documents
4. The chat, with the time in the newest message

The model still knows what time it is. If you mark where the cache ends, put the mark right after the shared documents, before anything that changes.

In a long chat, don't go back and update the time in an old message, and don't remove it either. Both are edits, so everything after that message is read again. Add the new time to the new message.

### Other things that change the start

- The user's name in the first line. Two users then share almost nothing.
- Tools that are added, removed or listed in a different order. They come before your instructions, so a change there affects everything after them.
- JSON, a common text format for data, when its keys come out in a different order. The data is the same, but the text isn't.

To check the fix, send the same long request twice from your real app, about a minute apart. If your prompt shows the time without seconds, make sure the minute has changed, or the test will pass by luck. In our example, the second response should show close to 8,000 cached tokens.

## KV cache eviction: the server threw your notes out

Now a different example, also invented. A team runs its own server for 8 coding agents, and every turn starts quickly. Then they add 2 more agents, and some turns wait about 6 seconds for the first word. Nobody has touched the prompt.

The notes take up GPU memory. When the server needs room, it [throws out the notes that were used the longest ago](https://docs.vllm.ai/en/latest/design/prefix_caching.html). That's **eviction**, and the rule is called LRU, least recently used.

### Why 2 more agents can slow down all 10

Say the server has room for 500,000 tokens of notes. Each agent has a history of 60,000 tokens, and the agents share nothing.

- 8 agents: 8 × 60,000 = 480,000. Everything fits.
- 10 agents: 10 × 60,000 = 600,000. That's 100,000 too many.

{% include figure.html src="/assets/posts/kv-cache-eviction/room-for-eight.svg" alt="Two shelves with room for 8 boxes. On the first, the boxes of 8 agents all fit. On the second, the boxes of agents 3 to 10 fill the shelf, and the boxes of agents 1 and 2 lie on the floor. Agent 1 is back and has to read everything again." caption="One box is one agent's history. The numbers are invented." %}

You might expect 2 slow agents and 8 fast ones. But if the agents take turns in order, the notes used the longest ago belong to the agent that is about to come back. To read them again, the server throws out the next agent's notes, and that agent is the next one to return. In the worst case, all 10 read everything again on every turn. Real agents don't take turns that neatly, so some will still be lucky.

Say this server reads 10,000 tokens per second, and each new turn adds 1,000 tokens. With the history still in the cache, that's 1,000 / 10,000 = 0.1 seconds of reading. Without it, it's 61,000 / 10,000 = 6.1 seconds.

A chat can also lose only a part, because vLLM throws out the end of a finished request before its start. So the cached count can be low without being zero.

### Why the usage chart can look half empty

The obvious chart to open is `vllm:kv_cache_usage_perc`, but it counts only the room used by requests that are running now. Notes from finished turns [count as free](https://tensormesh.ai/learn/kv-cache-eviction), because the server may throw them out at any time. You can see it in [the code](https://github.com/vllm-project/vllm/blob/main/vllm/v1/core/block_pool.py). As a result, the chart can say 50% while waiting chats are being thrown out.

The average hit rate can mislead you too. It can look healthy while a few long chats wait 6 seconds each, so look at the turns after a long pause separately.

### Three ways to fix it

| Fix | What you get | What it costs |
| --- | --- | --- |
| Run fewer chats at once | The open chats fit, and there's nothing to install | New chats wait in line |
| Add room, for example [in the server's ordinary memory](https://docs.vllm.ai/en/latest/features/kv_offloading_usage.html) | More chats fit | Copying the notes back takes time |
| Keep waiting chats longer | People and tools can take longer to come back | Waiting chats hold room that others need |

I'd start with the first one, because it's quick to try and easy to undo. Short chats don't need any of this. At the speed above, reading 2,000 tokens again takes 0.2 seconds.

How long should a chat be kept? In a [public trace of about 4,300 coding agent sessions](https://arxiv.org/html/2606.30560v2), the misses began to show up after pauses of more than 5 minutes, and after an hour almost every turn missed. Those ran on two big hosted services, so don't copy the 5 minutes: with plain LRU there's no clock, and a chat stays until someone else needs the room.

## Prices and limits of the two APIs

Short prompts aren't cached, and the cache expires. I found these on 2 January 2027, so check them again before you plan around them. Prices are compared with a normal input token.

| | [OpenAI](https://developers.openai.com/api/docs/guides/prompt-caching.md), newer models | [Anthropic](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) |
| --- | --- | --- |
| Write to the cache | 1.25 times | 1.25 times |
| Read from it | 0.1 times, 0.05 on some | 0.1 times, 0.05 or 0.025 on some newer models |
| Shortest prompt | 1,024 tokens | 512 to 4,096 tokens, depending on the model |
| How long it lasts by default | At least 30 minutes | 5 minutes, and each use starts them again |

OpenAI's older models charge nothing extra for writing.

The time you save depends on the length. In [OpenAI's own test](https://developers.openai.com/cookbook/examples/prompt_caching_201), the first token came 7% sooner with caching than without it at 1,024 tokens, and 67% sooner at 150,000 or more. After that first token, the answer is written at the same speed as before.

## Conclusion

A cache can only reuse what comes before the first change, and only while the server still has it.

Take your slowest turn from yesterday and the turn before it, and compare the two prompts. If the start changed, move that line down. If it didn't and you run the server yourself, count how many chats were open at that moment, multiply by their length, and compare that with the number of tokens your server has room for. If it doesn't fit, [How many GPUs does your LLM service need?]({{ '/blog/how-many-gpus-does-your-llm-service-need/' | relative_url }}) can help with what comes next.
