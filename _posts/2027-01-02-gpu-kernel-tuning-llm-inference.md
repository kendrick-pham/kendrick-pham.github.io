---
title: "GPU kernel tuning for LLM inference: which kernel should you speed up first?"
date: 2027-01-02 18:43:52 +0700
description: GPU kernel tuning for LLM inference starts with a share, not a speedup. Work out the best possible gain from one trace before you write any code.
tldr:
  - Start with the kernel that takes the largest share of GPU time and still has room to improve, not the one that is easiest to speed up.
  - Making a kernel twice as fast saves half of its share. If it takes 5% of a step, the step gets 2.5% shorter.
  - Record a trace under your own traffic, write down each kernel's share, and work out the best possible gain before you write any code.
tags: [latency]
cover: /assets/posts/gpu-kernel-tuning-llm-inference/two-kernels.svg
cover_alt: Three bars for the same step. Now it takes 20 ms. With kernel A 2 times faster it takes 19.5 ms. With kernel B 1.2 times faster it takes 18 ms.
image:
  path: /assets/posts/gpu-kernel-tuning-llm-inference/share.png
  alt: Three bars for the same step. Now it takes 20 ms. With kernel A 2 times faster it takes 19.5 ms. With kernel B 1.2 times faster it takes 18 ms.
---

An engineer opens a GPU profile of their model server for the first time. It lists dozens of kernel names, and they have one week to make the server faster. Which name do they start with?

A **kernel** here is a small program that runs on the GPU, and one step of a language model runs many of them. It has nothing to do with the Linux kernel.

Two kernels look promising. Kernel A can be made 2 times faster. Kernel B can only be made 1.2 times faster. Most people would pick A, I think. Let's do the sum first.

## Two kernels, one week

The engineer and the numbers are invented. One step takes 20 ms. Kernel A takes 1 ms of it and kernel B takes 12 ms.

| | Kernel time | Whole step | Step gets shorter by |
| --- | --- | --- | --- |
| Now | A 1 ms, B 12 ms | 20 ms | |
| A is 2 times faster | A 0.5 ms | 19.5 ms | 2.5% |
| B is 1.2 times faster | B 10 ms | 18 ms | 10% |

{% include figure.html src="/assets/posts/gpu-kernel-tuning-llm-inference/two-kernels.svg" alt="Three bars for the same step. Now it takes 20 ms. With kernel A 2 times faster the bar is 19.5 ms and barely moves. With kernel B 1.2 times faster it is 18 ms and clearly shorter." caption="The smaller speedup saves four times as much. The numbers are invented." %}

B wins, because it's most of the step. Even if A took no time at all, the step would still be 19 ms.

This is called **Amdahl's law**, and it fits on one line:

Time saved = the kernel's share × (1 − 1 / speedup)

For A that's 5% × (1 − 1/2) = 2.5%. For B it's 60% × (1 − 1/1.2) = 10%. The share is also the ceiling: no amount of work on A can save more than 5%.

So when a report leads with the speedup of one kernel, look for the share. For example, [a 2026 paper on automatic kernel tuning](https://arxiv.org/abs/2608.20711) reports up to 3.88 times on a benchmark and up to 1.34 times on kernels used by LLM servers. It doesn't give the latency or throughput of a server, so we can't tell what a user would notice.

## A faster kernel that saved nothing

[A profiling report from July 2026](https://github.com/ROCm/rocm-blogs/blob/f277658f19113ee0f5c468d2f888a546ad322f45/blogs/software-tools-optimization/fp8-stall-diagnosis/README.md) shows how this can go. The server keeps its work on earlier tokens in a cache. The authors stored that cache in a smaller number format, and one attention kernel went from 0.190 to 0.125 ms per call. That's 34% less time.

However, attention was only 0.02% of GPU time, so the saving was 0.094 seconds out of about 20 minutes. The new format also had to be converted back and forth, and that added about 8.6 seconds. Other work happened to take a little less time in that run, but the total still went up by 0.08%.

The report was removed from the vendor's blog in December 2026 without a stated reason, so the link goes to the old copy in its public repository. I'd treat it as one example, on one setup.

It shows a second thing to check. A change can speed up one row and add new rows, so compare the whole list before and after.

## A large share isn't enough

[A paper from September 2026](https://arxiv.org/abs/2609.21058) profiled seven workloads on one type of GPU. It sorted the kernels into those already close to optimal and those that could still be improved. AI models wrote the new kernels. These are three of the workloads, all while answering requests. "Gain" is how much shorter the authors expect the whole workload to get.

| Workload | Well tuned | Can improve | Gain |
| --- | --- | --- | --- |
| Recommender | 37.4% | 58.2% | 8.63% |
| Small LLM | 79.8% | 16.8% | 2.49% |
| Large LLM | 85.9% | 8.9% | 1.32% |

In the recommender, one of the kernels that can improve took 37.4% of the time by itself, so there was an obvious place to start. The gains are the authors' projections, so they weren't measured on the whole workload.

The language models had large kernels too. But most of their time, about 80% and 86%, was in library kernels that are already close to optimal, so a week there probably won't buy much.

## How to get the list

On a test server, vLLM can record a trace for you:

```bash
vllm serve <your-model> \
  --profiler-config '{"profiler": "torch", "torch_profiler_dir": "./vllm_profile"}'

curl -X POST http://localhost:8000/start_profile
# send a few requests
curl -X POST http://localhost:8000/stop_profile
```

It writes the trace and a summary table into that folder. The table is the file that ends in `profiler_out.txt`, and it adds up the GPU time for each name.

[vLLM's docs](https://docs.vllm.ai/en/latest/contributing/profiling/) warn that profiling slows the server a lot, so never turn it on for real users. Send only a few requests, because traces get large.

## The shares change with your traffic

Reading a long prompt and writing one token are different kinds of steps, and different kernels can be on top in each. If you profile with one short prompt, you get the list for one short prompt.

So use the mix of prompt lengths and batch sizes that your users send. It matters again when you tune, because a kernel tuned for one input shape may gain nothing on another.

## Check the win three times

Change one thing at a time, and measure at each level:

1. The kernel alone. First compare its output with the old one, then its speed.
2. The whole step. Is the saving close to what the formula said? If it isn't, look for new rows in the list.
3. Requests on the server. [How to benchmark an LLM for your own workload]({{ '/blog/will-this-model-fit-your-workload/' | relative_url }}) shows how to replay your own traffic for this.

Turn the profiler off for the last one, since it slows everything down.

## When a faster kernel won't help

The formula assumes that the GPU is what you're waiting for. If requests wait in a queue, or the CPU can't hand out work fast enough, a faster kernel changes little. Check that first with [Why is your LLM slow? Check TTFT before you add GPUs]({{ '/blog/slow-doesnt-always-mean-overloaded/' | relative_url }}).

## Conclusion

Pick the kernel by its share and by how much room it has left. The share comes straight from a trace, so you can rule out most of the list before you write any code.

Today, take one trace and write down the top five kernels with their shares. Then cross out every kernel whose whole share is smaller than the gain you need.
