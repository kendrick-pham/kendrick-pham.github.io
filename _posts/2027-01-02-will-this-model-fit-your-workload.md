---
title: "How to benchmark an LLM for your own workload"
date: 2027-01-02 09:26:00 +0700
last_modified_at: 2027-01-02 19:27:25 +0700
description: To benchmark an LLM before launch, replay a busy hour of your own traffic, keep the pauses between messages, and compare setups by goodput.
tldr:
  - A public benchmark tells you how a model runs on someone else's requests. Replay your own traffic to see if it fits yours.
  - Set your latency targets first, then count only the answers that meet them. That's goodput.
  - In a chat, send the next message after the answer and the recorded pause. If you copy the old timestamps, the result is wrong.
tags: [latency, load-testing]
cover: /assets/posts/will-this-model-fit-your-workload/traffic-targets-answer.svg
cover_alt: Your own traffic is replayed and checked against targets you set before the test. The result is either fits or doesn't fit.
image:
  path: /assets/posts/will-this-model-fit-your-workload/share.png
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

NVIDIA's AIPerf can [send requests at their exact timestamps](https://docs.nvidia.com/aiperf/benchmark-modes/trace-replay-with-mooncake-traces) or [wait for each answer and then add a delay](https://docs.nvidia.com/aiperf/v0.14.0/tutorials/datasets-inputs/multi-turn-conversations). That delay is zero by default, so set it before you trust the result.

[A recent paper on AI agents](https://arxiv.org/abs/2609.32283) follows the same order. Its replay sends each request only after the ones it depends on have finished, so a faster server gets the later ones earlier. Agents wait for tools where people stop to read, but the timing problem is the same.

If you have one test server and traffic from many, you can only replay a part. Then pick whole chats instead of single requests. Taking 1 request in 10 at random breaks most chats apart, so the server can reuse less of what it has already read than it would in real life. Together AI's shadow test, which copies live requests to a second model, has [an option for this](https://docs.together.ai/docs/dedicated-endpoints/shadow-experiments). It keeps or skips all requests with the same key, such as the same user.

## Step 4: add chats until the targets break

One busy hour shows how the server does today. To find its limit, run the hour again with the chats starting closer together, so more of them are open at once. Leave the pauses inside each chat alone.

[ServeGen](https://arxiv.org/abs/2505.09999), a study of production traffic, tried both ways (section 5.2). Squeezing every gap made many requests land close together, while squeezing only the time between chats kept the load even steadier than the original.

### Open loop vs closed loop: should the test wait?

An LLM load test can also start new chats or requests in two ways. A **closed-loop** test keeps a fixed number running, and sends a new one only when one finishes. An **open-loop** test sends them on a schedule, for example 10 every second, whether or not the earlier ones are done.

Twenty friends who take turns at a coffee shop are a closed loop, so there are never more than twenty people waiting, however slow the barista gets. Real customers keep walking in, and that's an open loop.

Let's use invented numbers again. A server normally finishes 10 answers per second, then something goes wrong and it drops to 5.

- With 20 always running, each one used to take 20 / 10 = 2 seconds. Now it takes 20 / 5 = 4 seconds, and it stays there.
- With 10 arriving every second, 5 are left waiting each time. After a minute that's 300 more in line, and the last one waits about a minute.

{% include figure.html src="/assets/posts/your-load-test-is-too-polite/fixed-or-scheduled.svg" alt="A chart of requests in the system during the minute after the server slows down. With a fixed number of requests, the line stays flat at 20. With requests on a schedule, it starts at 20 and climbs steadily to 320." caption="The same slow server, seen by two tests. The numbers are invented." %}

So the first test says "a bit slower", and the second says the server can't keep up. Which one you need depends on your question:

| Your question | Use |
| --- | --- |
| How many requests can it hold at once? | Closed loop, a fixed number |
| At what rate does it fall behind? | Open loop, a schedule |

To copy your real users, count how many requests each one sends per visit. [A 2006 study](https://www.usenix.org/legacy/event/nsdi06/tech/full_papers/schroeder/schroeder_html/index.html) has a rule of thumb: about 5 or fewer behaves like open loop, about 10 or more like closed loop, and in between it's a mix. It tested web servers and not AI models, but the line of waiting requests is the same.

Guides don't agree on this. [NVIDIA's](https://developer.nvidia.com/blog/llm-benchmarking-fundamental-concepts) recommends the fixed number, because otherwise the line can grow without limit, while [a draft at the IETF](https://datatracker.ietf.org/doc/html/draft-gaikwad-llm-benchmarking-methodology-01), the group that writes internet standards, requires open loop for its test of throughput against latency. That draft is one person's work in progress, so don't read it as a standard.

The replay from step 3 is a bit of both. Inside a chat it waits for the answer, but new chats start on their own schedule, so you can still see a line grow.

## Step 5: compare by goodput

Throughput is how many answers finish per second. [Goodput](https://www.cncf.io/blog/2026/07/20/why-goodput-matters-more-than-throughput-for-llm-serving/) counts only the ones that also meet your latency targets. Here are two invented setups under the same traffic:

| Setup | Finished per second | Met the targets |
| --- | --- | --- |
| A | 12 | 7 |
| B | 9 | 8 |

A wins on throughput, 12 against 9. However, B gives 8 answers per second on time and A only 7, so B serves more happy users.

Still, neither is ready at this load. A meets the targets for about 58 of every 100 answers and B for about 89, and the example in step 2 asked for 95.

## Step 6: tune one setting at a time

Change the model, the server or one setting, then replay the same file. If you change two things and the result improves, you won't know which one did it.

In vLLM, two settings are a good start. `max_num_seqs` is how many requests run at once, and `max_num_batched_tokens` is how many tokens the server works on in one step.

[vLLM's docs](https://docs.vllm.ai/en/latest/configuration/optimization/) say that a smaller `max_num_batched_tokens`, such as 2,048, gives a better ITL, and a higher one gives a better TTFT. So the best value depends on your targets from step 2. Lowering either setting also helps when the server runs out of room and has to restart requests, which vLLM calls preemption.

Tune on your own replay. [A study of production services](https://arxiv.org/pdf/2408.04323) found that the best settings for one could do badly on another, or even cause errors.

One tip of our own: keep a second busy hour that you didn't tune on, and replay it at the end. Otherwise you may have tuned for one file only.

Once the service is live, you can tune both settings together on your own logs. I wrote about it in [vLLM parameter tuning with your own production logs]({{ '/blog/vllm-parameter-tuning/' | relative_url }}).

## Read the result

| At your busiest hour | What to do next |
| --- | --- |
| Meets the targets with room to spare | Keep the model, then check its answers |
| Meets them only just | Add capacity or change one setting, then replay before launch |
| Misses them | Try a smaller model or a bigger server, or ask again whether the targets are right |

## What this can't tell you

This tests speed. A fast model can still give bad answers, so check quality separately.

It doesn't tell you the bill either, and the price per token won't. In [a 2026 study](https://arxiv.org/abs/2603.23971) of 8 reasoning models on 12 tasks, one model had an 80% lower list price than another and still cost 38% more in total. The study puts gaps like this mostly down to how many thinking tokens a model writes and how many turns it takes. So compare the whole bill divided by the number of tasks solved.

A replay also can't show people who give up because it's slow. It sends every recorded turn, however slow the new server is.

And recorded requests can hold private text. Protect the file the way you protect the original data.

## Conclusion

A model fits when it meets your targets on your own busiest hour, with the pauses people really took and some room left over.

Write down the four numbers for your own traffic today. Then put them next to the ones in the last benchmark you trusted. If its prompts were much shorter than yours, or it had no chats at all, its chart was about somebody else's users.
