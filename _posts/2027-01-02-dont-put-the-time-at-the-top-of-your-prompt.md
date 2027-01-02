---
title: "Prompt caching not working? Move the time to the end"
date: 2027-01-02 10:12:00 +0700
last_modified_at: 2027-01-02 18:43:33 +0700
description: If prompt caching isn't working, look for something that changes near the start of your prompt. Nothing after that point can be reused.
tldr:
  - A prompt cache reuses the start of your prompt only up to the first thing that changed. Everything after that is read again.
  - One line with the current time at the top can make a 10,000-token prompt cost 20% more than with no caching at all.
  - Put what never changes first and the time last. Then send the same request twice and check the cached token count.
tags: [kv-cache, latency]
cover: /assets/posts/dont-put-the-time-at-the-top-of-your-prompt/time-first-or-last.svg
cover_alt: The same prompt twice. With the time at the top, all of it is read again. With the time at the end, the rules and help pages are reused and only the chat and the time are read again.
image:
  path: /assets/posts/dont-put-the-time-at-the-top-of-your-prompt/share.png
  alt: The same prompt twice. With the time at the top, all of it is read again. With the time at the end, the rules and help pages are reused and only the chat and the time are read again.
---

Picture a support assistant that carries the same 8,000 tokens of rules and help pages in every prompt, plus about 2,000 tokens of chat. A token is a word or a piece of a word. The team turns on prompt caching, waits for a smaller bill, and the bill doesn't go down.

The assistant is invented, but the cause is a common one. The first line of its prompt says what time it is.

## What a prompt cache keeps

Before a model writes anything, it reads the whole prompt. I explained that part in [Time to first token: your LLM isn't thinking, it's reading]({{ '/blog/why-the-first-word-is-slow/' | relative_url }}).

If the next prompt starts the same way, the server can keep the work from the first reading and skip that part. This is **prompt caching**, also called prefix caching. Big APIs such as OpenAI and Anthropic offer it, and some open source servers, like [SGLang](https://www.lmsys.org/blog/2024-01-17-sglang), find and reuse shared starts by themselves.

## Why the first change matters so much

The match starts at the first token and stops at the first difference.

It's like a bookmark. You can continue from page 200 only if the pages before it are still the same. If someone rewrites page 1, you have to start over, even though the other 199 didn't change.

{% include figure.html src="/assets/posts/dont-put-the-time-at-the-top-of-your-prompt/time-first-or-last.svg" alt="Two bars for the same prompt. In the first, the time is at the left end and the whole bar is marked as read again. In the second, the time is at the right end: the rules and help pages are marked as reused, and only the chat and the time are read again." caption="The same words in a different order." %}

Manus, who build an AI agent, call a timestamp at the start of the system prompt [a common mistake](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus), especially one that shows seconds. The system prompt is the part with your standing instructions.

## What one line costs

Let's count in normal input tokens, with [Anthropic's general rates](https://platform.claude.com/docs/en/build-with-claude/prompt-caching#pricing) on 2 January 2027. Writing to the cache costs 1.25 times the normal price, and reading from it costs 0.1 times. Only the 8,000 tokens of rules and help pages are marked for caching.

- No caching: 8,000 + 2,000 = 10,000
- Caching works: 8,000 × 0.1 + 2,000 = 2,800
- The time, with seconds, is on the first line: 8,000 × 1.25 + 2,000 = 12,000

{% include figure.html src="/assets/posts/dont-put-the-time-at-the-top-of-your-prompt/three-costs.svg" alt="Three bars for the cost of one request. Without caching it costs 10,000 normal input tokens. When caching works it costs 2,800. With caching on and the time at the top it costs 12,000, the longest bar." caption="The chat costs the same each time. Only the price of the rules and help pages changes. The workload is invented." %}

When it works, you pay 72% less than without caching. With the time on top, you pay 20% more, because every request writes a cache that no later request can read.

The first request always pays for the write, so it costs 12,000 in both cases. If the second one can read the cache, the two together cost 14,800 instead of 20,000.

## Put the time last

Order the prompt by how often each part changes:

1. Tool definitions
2. Rules
3. Shared documents
4. The chat, with the time in the newest message

The model still knows what time it is.

Then check the mark, the point where the cache ends. Put it right after the shared documents, before anything that changes. If it comes after the time, every request writes a new cache and reads nothing.

## Don't go back and fix the old time

In a long chat, it's tempting to keep one line with the time and update it on every turn. However, that line now sits in an old message, and everything after it is read again.

Leave each message as it was, and add the new time to the new message. Removing the time from old messages is also an edit, so leave it there.

## Other things that change the start

- The user's name in the first line. Two users then share almost nothing.
- Tools that are added, removed or listed in a different order. They come before your instructions, so a change there affects everything after them.
- JSON, a common text format for data, when its keys come out in a different order. The data is the same, but the text isn't.

## Check it with two requests

Use your real app, so that it builds the prompt the way it always does. Send a long request, wait for the answer, then send the same one again about a minute later. If your prompt shows the time without seconds, make sure the minute has changed, or the test will pass by luck.

Now read the usage numbers in the second response. OpenAI calls the field `cached_tokens`, and Anthropic calls it `cache_read_input_tokens`. In our example it should be close to 8,000.

If it's zero, save both raw prompts and find the first character that differs. [OpenAI](https://developers.openai.com/api/docs/guides/prompt-caching/diagnostics.md) and [Anthropic](https://platform.claude.com/docs/en/build-with-claude/cache-diagnostics) also have a tool that compares two requests for you. If the prompts are the same, check where the cache ends, then the limits below.

## What caching can't do

Short prompts aren't cached, and the cache expires. These are the prices and limits I found on 2 January 2027, so check them again before you plan around them. Prices are compared with a normal input token.

| | [OpenAI](https://developers.openai.com/api/docs/guides/prompt-caching.md), newer models | [Anthropic](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) |
| --- | --- | --- |
| Write to the cache | 1.25 times | 1.25 times |
| Read from it | 0.1 times, 0.05 on some | 0.1 times, 0.05 or 0.025 on some newer models |
| Shortest prompt | 1,024 tokens | 512 to 4,096 tokens, depending on the model |
| How long it lasts by default | At least 30 minutes | 5 minutes, and each use starts them again |

OpenAI's older models charge nothing extra for writing.

If you run the server yourself, it can also throw the cache out when it runs out of room. Then a turn is slow again although nothing in the prompt changed. I wrote about that in [KV cache eviction: why an unchanged prompt is slow again]({{ '/blog/kv-cache-eviction/' | relative_url }}). With several servers, each one also has its own cache, so [KV cache aware routing: when to leave the warm server]({{ '/blog/kv-cache-aware-routing/' | relative_url }}) may help too.

The time you save depends on the length. In [OpenAI's own test](https://developers.openai.com/cookbook/examples/prompt_caching_201), the first token came 7% sooner with caching than without it at 1,024 tokens, and 67% sooner at 150,000 or more. After that first token, the answer is written at the same speed as before.

## Conclusion

A prompt cache can only reuse what comes before the first change, so the order of your prompt decides how much you save.

Open your system prompt and look at the first five lines. If anything in them changes between two users or two minutes, move it down. Then compare the cached token count before and after.
