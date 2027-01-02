---
title: "How many GPUs does your LLM service need?"
date: 2027-01-02 09:27:00 +0700
last_modified_at: 2027-01-02 18:43:33 +0700
description: Traffic can drop while the number of GPU servers you need triples. Size an LLM service by requests running at once, with one sum on your own request log.
tldr:
  - LLM requests can take 2 seconds or 10, so the same requests per second can need one GPU server or several.
  - "What fills a server is the number of requests running at once: arrivals per second × seconds each one stays."
  - Scale on requests running or waiting, and check latency too, because long and short requests don't weigh the same.
tags: [capacity-planning]
cover: /assets/posts/how-many-gpus-does-your-llm-service-need/running-at-once.svg
cover_alt: Ten short requests per second keep 20 running and need one server. Six long requests per second keep 60 running and need three.
image:
  path: /assets/posts/how-many-gpus-does-your-llm-service-need/share.png
  alt: Ten requests per second at 2 seconds each keep 20 running on one server. Six per second at 10 seconds each keep 60 running on three.
---

Every team that runs a language model gets this question sooner or later: how many GPUs do we need?

A common first answer is to count requests per second. Say one server handles 10 per second, so the autoscaler, the tool that adds and removes servers, adds one for every 10. One afternoon the traffic drops from 10 to 6 per second. The autoscaler sees nothing to do, and users start waiting.

There are fewer requests than before, but people have stopped asking quick questions and started asking for long reports.

First the model has to fit in GPU memory. In [NVIDIA's example](https://developer.nvidia.com/blog/mastering-llm-techniques-inference-optimization/), 7 billion parameters at 16 bits each take about 14 GB. The KV cache, where the model keeps what it has already read, comes on top, and it grows with the number of requests and their length. If one copy of your model needs several GPUs, "one server" in this post means that whole group, so the number of GPUs is servers × GPUs in each server. The rest of this post is about the next question: how many of those servers your traffic needs.

## Fewer requests, three times the servers

Let's work it out with invented numbers. One server can hold 20 requests at once.

- Before: 10 per second, 2 seconds each. 10 × 2 = 20 are running, so one server is enough.
- After: 6 per second, 10 seconds each. 6 × 10 = 60 are running, so you need three.

{% include figure.html src="/assets/posts/how-many-gpus-does-your-llm-service-need/running-at-once.svg" alt="Two rows. Top: 10 requests per second at 2 seconds each, drawn as short bars, keep 20 running at once and fill one server. Bottom: 6 requests per second at 10 seconds each, drawn as long bars, keep 60 running at once and fill three servers." caption="The bars are the requests that arrive in one second. The numbers are invented." %}

If you stay on one server, it finishes 20 / 10 = 2 requests per second while 6 arrive. The other 4 join the line every second, and after a minute that's 240 waiting.

A request can stay longer just because its answer is longer, since the model writes it piece by piece. I wrote about that in [Why is your LLM slow? Check TTFT before you add GPUs]({{ '/blog/slow-doesnt-always-mean-overloaded/' | relative_url }}). To notice when that happens to all your answers, see [vLLM monitoring: which metrics to read together]({{ '/blog/vllm-monitoring/' | relative_url }}).

Ordinary web requests often cost about the same as each other, so requests per second works well enough there. Here the next request can be a one-line question or a ten-page report.

## Little's Law

The multiplication is a known rule, **Little's Law**. The average number inside equals the average arrival rate times the average time each one stays.

A restaurant follows it too. If 10 groups arrive every hour and stay 30 minutes, about 5 tables are full. If they stay 2 hours, it's 20 tables. The door is just as busy, but you need four times the furniture.

The rule is about averages, so give it a long enough period, and one where the line isn't growing the whole time. If it is growing, the time each request stays keeps going up, and there's no steady average to use.

An average also hides the peaks. Twenty running on average means more than 20 at some moments, so leave some room above the number you get.

## Get the number from your own log

You only need the start time and duration of each request. Pick a window, add up how long all its requests took, and divide by the length of the window.

For example, 300 requests of 4 seconds each in one minute is 1,200 seconds of work. 1,200 / 60 = 20 running at once.

Be careful at the edges. If a request takes 10 seconds and only the last 2 fall inside your window, count 2. [Little's own paper, 50 years after his proof](https://people.cs.umass.edu/~emery/classes/cmpsci691st/readings/OS/Littles-Law-50-Years-Later.pdf), shows that the rule is exact for any window when you count this way. If you'd rather add up full durations, use a window much longer than a request, such as an hour for requests of a few seconds. Then the edges hardly matter.

Also check what "duration" means in your log. If it includes time spent in the queue, your result is running plus waiting. That's still useful, but it isn't the number on the GPUs.

Then divide by how many requests one server can hold while still being fast enough for you. A load test that keeps a fixed number running can find that, and I compared it with the other kind under [Open loop vs closed loop]({{ '/blog/will-this-model-fit-your-workload/' | relative_url }}#open-loop-vs-closed-loop-should-the-test-wait).

## Which number should add a server?

The same count can drive the autoscaler, but it isn't the only choice. **Latency** in this table is how long a request takes from start to finish.

| Signal | What it tells you | What it misses |
| --- | --- | --- |
| Requests per second | How busy the door is | How long each one stays |
| GPU utilization | How much of the time the GPU is active | How much work it does in that time |
| Requests running | How full the servers are | How big each request is |
| Requests waiting | That the servers are full | Anything before the line starts |
| Latency | What users feel | Whether it's a queue or just a long answer |

[Google's guide](https://docs.cloud.google.com/kubernetes-engine/docs/best-practices/machine-learning/inference/autoscaling) recommends requests waiting if you want the most work for your money, and requests running, which it calls batch size, if that doesn't react fast enough. [AWS's guide](https://docs.aws.amazon.com/eks/latest/userguide/ml-inference-autoscaling-hpa-keda.html) uses requests waiting too, and adds a second trigger on p95 latency, the time that 95% of requests stay under.

## A count still treats every request as one

Requests running is better than requests per second, because it includes time. However, a tiny request and a huge one still count as one each.

[Red Hat tested this](https://developers.redhat.com/articles/2025/11/26/autoscaling-vllm-openshift-ai-model-serving) with mixed request sizes and a target for the time between tokens, the small pieces of text a model writes one by one. Scaling on a count of 10 per server stopped at 5 servers out of 7 and missed the target. Scaling on the time between tokens, the queue and how full the cache was used all 7 and settled under it. It was one model on one cluster, so I wouldn't copy their numbers.

So I think the count is a good way to size the service, and the queue or latency should be there to catch what it misses.

## A new server doesn't help right away

In [one public test](https://github.com/kaito-project/kaito/issues/2325), a new GPU server took 966 seconds, about 16 minutes, before it was ready:

- 410 seconds to get and prepare the machine
- 101 to pull the container image
- 62 to download and load the model
- 195 to set up and warm up the engine

The rest was smaller steps and a benchmark that the tool runs by itself. It was one run on one setup, so yours will differ.

Go back to the first example, where 4 requests join the line every second. In 16 minutes that's 4 × 960 = 3,840 waiting.

So start the new server before the old one is full, or keep one ready. Time your own start once, because that number tells you how early to begin.

## Conclusion

Requests per second tells you how many people come in. To know how many servers you need, you also have to know how long they stay.

Take last week's log and rank the hours by requests per second. Then rank them again by requests running at once. If the busiest hour changes, your scaling signal needs to change too.
