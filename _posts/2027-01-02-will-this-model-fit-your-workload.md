---
title: "Will this model fit your workload? How to benchmark an LLM service before production"
date: 2027-01-02 09:26:00 +0700
last_modified_at: 2027-01-02 10:30:00 +0700
description: Replay a busy hour of your own traffic, keep the pauses people took between messages, and count only the answers that arrive on time.
tldr:
  - A public benchmark tells you how a model runs on someone else's requests. Replay your own traffic to see if it fits yours.
  - Set your latency targets first, then count only the answers that meet them. That's goodput.
  - In a chat, send the next message after the answer and the recorded pause. If you copy the old timestamps, the result is wrong.
tags: [basics, latency, load-testing]
cover: /assets/posts/will-this-model-fit-your-workload/traffic-targets-answer.svg
cover_alt: Your own traffic is replayed and checked against targets you set before the test. The result is either fits or doesn't fit.
image:
  path: /assets/posts/will-this-model-fit-your-workload/share.png
  width: 1200
  height: 630
  alt: Your own traffic is checked against your targets, and the result is either fits or doesn't fit.
---

You've picked a model and a GPU server, and on the benchmark chart they look fast. Your users send long documents and chat for ten turns. Will it still be fast for them?

The chart can't say, because it was made with someone else's requests. You can find out before launch by sending your own recorded traffic to a test server, which is called a replay.

## Step 1: describe your traffic in four numbers

- Prompt length
- Answer length
- Requests per minute at the busiest time
- Turns per chat, where a turn is one question and its answer

For each one, write down the typical value and the long end. If most prompts are short and a few are whole reports, the average hides the reports, and those are often the ones that hurt.

## Step 2: set the targets before you test

For example: the first word within 2 seconds and a steady pace after it, for 95 of every 100 requests. These are only examples, and yours depend on the product. A voice assistant needs something stricter than a tool that writes reports overnight.

The wait for the first word is called TTFT, and the gap between the pieces after it is ITL. I explained both in [Why is your LLM slow? Check TTFT before you add GPUs]({{ '/blog/slow-doesnt-always-mean-overloaded/' | relative_url }}).

Write the targets down first. Once you've seen the results, it's tempting to pick targets that the model already meets.

## Step 3: replay a busy hour

Start each chat at its recorded time. Inside the chat, wait for the answer, then wait as long as the person did before they typed again, and only then send the next message.

Sending everything at its old timestamp is easier, but it changes the chat. Let's use invented numbers.

Someone asks a question at 0 seconds. The old server answers at 10, they read for 5, and they ask again at 15. Now you replay it on a new server that answers at 4 seconds.

{% include figure.html src="/assets/posts/will-this-model-fit-your-workload/same-chat-three-ways.svg" alt="Three timelines of the same chat on one scale. As recorded: the answer takes 10 seconds, the person reads for 5, and asks again at 15 seconds. By old timestamps: the answer takes 4 seconds, then nothing happens for 11 seconds until the second question at 15. With the pause kept: the answer takes 4 seconds, the person reads for 5, and asks again at 9 seconds." caption="The same chat on a faster server. Old timestamps add a gap that no reader asked for. The numbers are invented." %}

By timestamp, the second question still comes at 15, so nothing happens in that chat for 11 seconds. With the 5-second pause kept, it comes at 9. The old timestamps give the new server more rest than real users would.

On a slow server it goes wrong the other way. If the first answer takes 20 seconds, the timestamp sends the second question at 15, before there's an answer to reply to. With the pause kept, it goes out at 25. Some tools [hold the question back](https://github.com/ai-dynamo/aiperf/blob/main/src/aiperf/timing/strategies/fixed_schedule.py) until the answer is in, but then they send it right away and the pause is lost.

NVIDIA's AIPerf is one tool that can do both. It can [send requests at their exact timestamps](https://docs.nvidia.com/aiperf/benchmark-modes/trace-replay-with-mooncake-traces). It also has [a multi-turn mode](https://docs.nvidia.com/aiperf/v0.14.0/tutorials/datasets-inputs/multi-turn-conversations) that waits for each answer, then adds a delay. You set that delay as an average, and it's zero by default, so check it before you trust the result.

[A recent paper on AI agents](https://arxiv.org/abs/2609.32283) follows the same order. Its replay sends each request only after the ones it depends on have finished, so a faster server gets the later ones earlier. Agents wait for tools where people stop to read, but the timing problem is the same.

## Step 4: add chats until the targets break

One busy hour shows how the server does today. To find its limit, run the hour again with the chats starting closer together, so more of them are open at once. Leave the pauses inside each chat alone.

[ServeGen](https://arxiv.org/abs/2505.09999), a study of production traffic, tried both ways on the chats from one reasoning model (section 5.2). Squeezing every gap made the load very bursty, which means many requests landed close together. Squeezing only the time between chats kept it even steadier than the original.

ServeGen counts from one question to the next, so its gap includes the time the old server took to answer. I think it's better to keep only the pause after the answer, because the new server brings its own answer time.

Whether new chats should wait for old ones to finish is a separate choice, covered in [Your LLM load test is too polite: open loop vs closed loop]({{ '/blog/your-load-test-is-too-polite/' | relative_url }}).

## Step 5: compare by goodput

Throughput is how many answers finish per second. [Goodput](https://www.cncf.io/blog/2026/07/20/why-goodput-matters-more-than-throughput-for-llm-serving/) counts only the ones that also meet your latency targets. Here are two invented setups under the same traffic:

| Setup | Finished per second | Met the targets |
| --- | --- | --- |
| A | 12 | 7 |
| B | 9 | 8 |

A wins on throughput, 12 against 9. However, B gives 8 answers per second on time and A only 7, so B serves more happy users.

Still, neither is ready at this load. A meets the targets for about 58 of every 100 answers and B for about 89, and the example in step 2 asked for 95.

## Step 6: change one thing at a time

Change the model, the server or one setting, then replay the same file. If you change two things and the result improves, you won't know which one did it.

## Read the result

| At your busiest hour | What to do next |
| --- | --- |
| Meets the targets with room to spare | Keep the model, then check its answers |
| Meets them only just | Add capacity or change one setting, then replay before launch |
| Misses them | Try a smaller model or a bigger server, or ask again whether the targets are right |

## What this can't tell you

This tests speed. A fast model can still give bad answers, so check quality separately.

A replay also can't show people who give up because it's slow. It sends every recorded turn, however slow the new server is.

And recorded requests can hold private text. Protect the file the way you protect the original data.

## Conclusion

A model fits when it meets your targets on your own busiest hour, with the pauses people really took and some room left over.

Write down the four numbers for your own traffic today. Then put them next to the ones in the last benchmark you trusted. If its prompts were much shorter than yours, or it had no chats at all, its chart was about somebody else's users.
