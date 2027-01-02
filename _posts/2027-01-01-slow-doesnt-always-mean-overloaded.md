---
title: "Why is your LLM slow? Check TTFT before you add GPUs"
date: 2027-01-01 20:29:00 +0700
last_modified_at: 2027-01-02 19:54:17 +0700
description: A long answer takes longer even on an empty server, so compare TTFT, ITL and answer length before you add GPUs.
tldr:
  - The total time of an answer is the wait for the first word plus the time to write the rest.
  - A long answer and a short answer stuck in a queue can take exactly the same time. Only the second one means the server is behind.
  - Before you add machines, compare the wait, the writing speed and the answer length for the same hour. Watch the answer length over time too, because it can grow while the number of calls stays flat.
tags: [latency]
cover: /assets/posts/slow-doesnt-always-mean-overloaded/waiting-and-writing.svg
cover_alt: Three bars split into waiting and writing. A long answer and a short answer behind a queue are the same length.
image:
  path: /assets/posts/slow-doesnt-always-mean-overloaded/share.png
  alt: Three bars. A short answer takes 1.5 seconds. A long answer and a short answer behind a queue both take 20.5 seconds, one from writing and one from waiting.
---

Two people use the same chatbot on a quiet day. One asks a quick question and has the reply in about a second. The other asks for a full report and waits about 20 seconds for all of it.

Nothing is broken. The second answer is just longer, and the server writes it one piece at a time.

## Two parts in one number

The total time of an answer has two parts. First you wait for the first word, which is called **time to first token**, or TTFT. A token is a word or a piece of a word. Then the model writes the rest, token by token, and the gap between two tokens is the **inter-token latency**, or ITL.

If you want to know what happens during each part, I wrote about it in [Time to first token: your LLM isn't thinking, it's reading]({{ '/blog/why-the-first-word-is-slow/' | relative_url }})

Let's do the sum with invented speeds. Say the first word takes 0.5 seconds, and every token takes 20 milliseconds to write.

- 50 tokens: 0.5 s + 50 × 0.02 s = 1.5 s
- 1,000 tokens: 0.5 s + 1,000 × 0.02 s = 20.5 s

It's the same server at the same speed, but one answer takes almost 14 times longer because it has 20 times more to write.

## The same 20 seconds, for another reason

Now take the short answer again, and put it behind a queue. It waits 19 seconds for its turn, then 0.5 seconds for the first word, then 1 second for its 50 tokens. That's 20.5 seconds too.

{% include figure.html src="/assets/posts/slow-doesnt-always-mean-overloaded/waiting-and-writing.svg" alt="Three bars split into waiting and writing. Short answer: 0.5 seconds waiting, 1 second writing. Long answer: 0.5 seconds waiting, 20 seconds writing. Short answer behind a queue: 19.5 seconds waiting, 1 second writing. The last two both end at 20.5 seconds." caption="The last two take the same time for different reasons. The speeds are invented." %}

If you only look at the total, you can't tell these two apart. More machines would help the queue, because the server really is behind. They wouldn't do much for the long answer, which still has 1,000 tokens to write one after another.

## Dividing by length hides the wait

One shortcut is to divide the total time by the number of tokens, so long and short answers can be compared. However, it can hide the queue. In an example from [a paper on measuring these systems](https://arxiv.org/abs/2507.09019), two requests wait 10 seconds to start, then write at 20 milliseconds per token.

| Answer | Wait to start | Total | Total divided by tokens |
| --- | --- | --- | --- |
| 10 tokens | 10 s | 10.2 s | 1.02 s |
| 1,000 tokens | 10 s | 30 s | 0.03 s |

The long answer looks 34 times better, but both people stared at an empty screen for the same 10 seconds.

## How to read the signs

So keep the parts separate. [TTFT includes the time in the queue](https://developer.nvidia.com/blog/llm-benchmarking-fundamental-concepts), which is why it's the first place to look.

You'll often see these numbers as a p95, the time that 95 of every 100 requests stay under. With only 10 requests in the window, one long answer can move it by itself, so show the count next to it.

| What changed | TTFT | ITL | Answer length |
| --- | --- | --- | --- |
| Only the answers got longer | Same | Same | Up |
| Requests are waiting in a queue | Up | Can stay the same | Same |
| Only the prompts got longer | Up | About the same | Same |

The last two rows look alike. A longer prompt raises TTFT too, because there's more to read before the first word. So check the prompt length before you blame the queue. Longer prompts can also make a new model look slower than the old one, which I wrote about in [Is the new model really slower? How to compare two LLMs on live traffic]({{ '/blog/is-the-new-model-really-slower/' | relative_url }}).

Also check how your tool counts ITL. Some tools include the first token in that average, and then a long wait leaks into it.

## Same number of calls, longer answers

Answers can also get longer little by little while the number of calls stays flat, for example because people's questions got harder. TTFT and ITL look the same, but each answer takes longer and the server fills up. [vLLM monitoring: which metrics to read together]({{ '/blog/vllm-monitoring/' | relative_url }}) shows which metrics to chart and how to notice this early.

## Conclusion

A slow answer may just be a long one, or it may have sat in a queue, and the total time won't tell you which. The wait for the first word will, as long as you also know how long the prompt was.

Before you add machines, take one slow hour and put TTFT, ITL and answer length side by side. If only the length went up, the server isn't slower, but check that it still has room for the longer answers. If TTFT went up and the prompts didn't get longer, you probably have a queue, and then more machines are worth a look. To work out how many, see [How many GPUs does your LLM service need?]({{ '/blog/how-many-gpus-does-your-llm-service-need/' | relative_url }}).
