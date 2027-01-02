---
title: "vLLM monitoring: which metrics to read together"
date: 2027-01-02 19:14:12 +0700
description: Which vLLM metrics to read together when users say it's slow, and how to spot longer answers while the number of calls stays flat.
tldr:
  - "Ask four questions in order: are requests waiting, is the memory full, is the server reading things twice, and has the work changed?"
  - One metric rarely gives the cause. Read them in pairs, such as the wait for the first word next to the time in the queue.
  - Latency can rise while the number of calls stays flat, because the answers got longer. Compare the average answer length with last week, since the median and p95 can hide how much it grew.
tags: [latency, capacity-planning]
cover: /assets/posts/vllm-monitoring/one-line-climbs.svg
cover_alt: Four small charts with flat lines, for calls, GPU, median answer and p95 answer. A fifth, larger chart shows the average answer length climbing from 500 to 900 tokens.
image:
  path: /assets/posts/vllm-monitoring/share.png
  alt: Calls, median and p95 are flat lines. The average answer climbs from 500 to 900 tokens.
---

It's Monday and users say the model is slow. The number of calls is the same as last week, and no server has crashed. The GPU chart says 100%, but it said that last week too. You have a dashboard with thirty charts. Which one do you open?

The Monday is invented. In this case the answer is a chart that most dashboards don't have: the average answer length, next to last week's.

We'll get there in four questions. They're about reading the metrics, so if you haven't collected any yet, start with [vLLM's own Grafana example](https://docs.vllm.ai/en/latest/examples/observability/prometheus_grafana/).

## Put what users feel at the top

vLLM publishes dozens of metrics at `/metrics`. Three of them show what users feel:

- `vllm:time_to_first_token_seconds`, or **TTFT**: the wait for the first word.
- `vllm:inter_token_latency_seconds`, or **ITL**: the gap between two pieces of the answer.
- `vllm:e2e_request_latency_seconds`: the total time.

Put these at the top of the dashboard and set your alerts on them. The rest show why one of the three moved, so they go below. [Why is your LLM slow?]({{ '/blog/slow-doesnt-always-mean-overloaded/' | relative_url }}) explains TTFT and ITL with one short answer and one long one.

## 1. Are requests waiting?

Look at `vllm:request_queue_time_seconds` and `vllm:num_requests_waiting`.

If TTFT and the queue time both went up, there's a line. A short one during a burst is normal, but one that stays for ten minutes isn't.

If TTFT went up and the queue time didn't, reading the prompt takes longer. Question 3 can tell you if the server is reading things twice, and question 4 if the prompts got longer.

## 2. Is the memory full?

Look at `vllm:kv_cache_usage_perc` next to `vllm:num_preemptions_total`.

The **KV cache** is where the server keeps what it has read. High usage by itself can be fine, because it means the memory is being used. It's a problem when preemptions rise too. In a **preemption**, the server runs out of room and pushes a running request out, and [that request is computed again later](https://docs.vllm.ai/en/latest/configuration/optimization/).

So I wouldn't copy a fixed limit from a guide. [Tensormesh's example alert](https://tensormesh.ai/learn/vllm-metrics) uses 90%, but only together with preemptions, and [Andrey Krisanov's guide](https://akrisanov.com/vllm-metrics) says that even 95% depends on what's normal for your server. Find your own normal level first.

## 3. Is the server reading things twice?

Divide `vllm:prefix_cache_hits_total` by `vllm:prefix_cache_queries_total` over the same period. Both count tokens, so this is the share of the prompt text that the server didn't have to read again.

If the share drops and the prompts didn't get longer, something may have broken the reuse:

- The start of the prompt changed. See [Prompt caching not working? Find out what broke it]({{ '/blog/dont-put-the-time-at-the-top-of-your-prompt/' | relative_url }}).
- The cache was too full to keep the chat. See the part on [KV cache eviction]({{ '/blog/dont-put-the-time-at-the-top-of-your-prompt/' | relative_url }}#kv-cache-eviction-the-server-threw-your-notes-out) in the same post.
- The next turn of a chat went to another server, which hasn't read it. See [KV cache aware routing: when to leave the warm server]({{ '/blog/kv-cache-aware-routing/' | relative_url }}).

`vllm:request_prefill_kv_computed_tokens` shows how many tokens each request really had to read, without the reused ones.

## 4. Has the work changed?

Look at `vllm:request_prompt_tokens` and `vllm:request_generation_tokens`, the lengths of the prompts and the answers.

Also look at how requests end, in `vllm:request_success_total`, split by `finished_reason`. Despite the name, it counts failed requests too. If more of them end with `length`, more answers are being cut off at the limit.

## The vLLM metrics to read in pairs

Here are the four questions in one table. The metric names start with `vllm:`, which I left out to save room.

| You see | Next to it | Check first |
| --- | --- | --- |
| TTFT up | `request_queue_time_seconds` up | Requests are waiting. Is it a burst? If not, look at capacity. |
| TTFT up | Queue flat, `request_prompt_tokens` up | There's more to read. Who sends longer prompts? |
| TTFT up | Queue flat, share of `prefix_cache_hits_total` down | It reads things twice. Look for a changed prompt or route. |
| ITL up | `num_requests_running` up | More people share each step. Check your limit on running requests. |
| All three up | `num_preemptions_total` rising | It's out of cache memory. Let in fewer at once, or add memory. |
| Total time up | TTFT and ITL flat | Answers got longer. Do the drift check below. |

It's a place to start, not proof. Two things can go wrong on the same day.

## LLM drift: same calls, more work

"Drift" often means that the quality of the answers changed. Here it means the amount of work. The number of calls stays the same, but each call asks for more, for example because the questions got harder and the model thinks longer. As I read [vLLM's metrics code](https://github.com/vllm-project/vllm/blob/main/vllm/v1/metrics/loggers.py) on 2 January 2027, `request_generation_tokens` counts the thinking tokens too, and there's no separate count for them.

It can go the other way too. In [one year of public traffic](https://arxiv.org/abs/2608.13573), 6.12 billion requests, the typical prompt stayed about the same length. The typical answer fell from a few hundred tokens to under one hundred (section 5.2).

[Why is your LLM slow?]({{ '/blog/slow-doesnt-always-mean-overloaded/' | relative_url }}) covers what longer answers do to the total time. What I want here is to see them early, before users write to us.

## Why the median and p95 miss it

Many guides tell you to chart the lengths as a median and a **p95**, the value that 95 of every 100 stay at or under. That's good for finding slow requests. For the total amount of work, it can mislead you.

Let's invent a log with the exact length of every answer. Easy questions get 300 tokens and hard ones get 2,300.

| | Last month | This month |
| --- | --- | --- |
| Hard questions | 10% | 30% |
| Calls per minute | 100 | 100 |
| Median answer | 300 | 300 |
| p95 answer | 2,300 | 2,300 |
| Average answer | 500 | 900 |

- Last month: 0.9 × 300 + 0.1 × 2,300 = 500
- This month: 0.7 × 300 + 0.3 × 2,300 = 900

The server has to write 80% more, and the calls, the median and the p95 didn't move. That's because the median sits in the easy group and the p95 in the hard group, in both months. Only the mix between them changed.

{% include figure.html src="/assets/posts/vllm-monitoring/same-median-same-p95.svg" alt="Two rows of ten dots, one dot for every ten answers. Last month 9 dots sit at 300 tokens and 1 at 2,300. This month it's 7 and 3. The median mark stays at 300 and the p95 mark at 2,300, but the average mark moves from 500 to 900." caption="Exact lengths from an invented log. Only the average moves." %}

A real chart is less exact. Prometheus, the tool that stores these metrics, doesn't keep each length. It counts how many answers fall in each **bucket**, a range of lengths, and guesses the position inside it.

With [vLLM's default buckets](https://github.com/vllm-project/vllm/blob/main/vllm/v1/metrics/buckets.py), 300 falls between 200 and 500, and 2,300 between 2,000 and 5,000.

| On the chart | Last month | This month |
| --- | --- | --- |
| Median | 367 | 414 |
| p95 | 3,500 | 4,500 |
| Average | 500 | 900 |

For example, the p95 is 2,000 + 3,000 × 5/10 = 3,500, and then 2,000 + 3,000 × 25/30 = 4,500. So the chart shows a p95 of 4,500 although no answer is longer than 2,300, and it moves by 29% while the work grew by 80%. The average is right, because it's the sum of the lengths divided by their count, and vLLM exports both.

## Compare the average with last week

Chart this line, for one model at a time:

```text
sum(rate(vllm:request_generation_tokens_sum[1h]))
/
sum(rate(vllm:request_generation_tokens_count[1h]))
```

Then add the same line for the same hour last week. `offset 1w` goes right after each `[1h]`:

```text
sum(rate(vllm:request_generation_tokens_sum[1h] offset 1w))
/
sum(rate(vllm:request_generation_tokens_count[1h] offset 1w))
```

A few huge answers can move an average, so chart the share of long answers too:

```text
1 -
sum(rate(vllm:request_generation_tokens_bucket{le="2000.0"}[1h]))
/
sum(rate(vllm:request_generation_tokens_count[1h]))
```

This is the part above 2,000 tokens. Because 2,000 is the edge of a bucket, nothing is guessed: in our example it's 10% before and 30% after. Check the edges on your own server first. They can be changed, and by default they stop at the longest length your model is set to accept.

These queries were tested on made-up data with Prometheus's own test tool, and they gave the numbers above. They weren't tested on a live vLLM server, so compare the names with your own `/metrics` page.

Do the same for prompt length and for the share of cache hits. I'd start with a note to look when the average is 25% above last week, rather than an alert that wakes someone up. The 25% is my own starting number.

If each call is more work, a server can take fewer calls. [How many GPUs does your LLM service need?]({{ '/blog/how-many-gpus-does-your-llm-service-need/' | relative_url }}) shows how to redo that sum.

## Find out who changed

Keep a small fixed set of questions and run it every week. Then there are three suspects:

- Your users: the fixed set gets answers of the same length as before, but live traffic doesn't.
- Your model or its settings: the answers to the fixed set got longer too.
- Your own prompt: the prompt length jumps at the minute of a release, instead of growing over weeks.

Draw each release on the chart as a vertical line. It takes little work, and you can see the third one right away.

## What metrics can't tell you

Metrics have no user, no question and no text. They can tell you that 30% of the answers are long now, but not which ones. For that you need a log of requests, and that's where [vLLM parameter tuning with your own production logs]({{ '/blog/vllm-parameter-tuning/' | relative_url }}) starts.

Percentiles also jump around when there's little traffic, so show the count next to them. And all of this is about speed. A fast server can still give bad answers.

## Conclusion

When users say it's slow, go through the four questions and read each metric next to its partner. If the first three find nothing, the work itself may have changed.

Today, add the average answer length to your dashboard, with last week's line behind it. If the two lines differ and the number of calls doesn't, you've found drift.
