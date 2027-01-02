---
title: "Is the new model really slower? How to compare two LLMs on live traffic"
date: 2027-01-02 10:13:00 +0700
description: To compare two LLMs in production, group their requests by prompt length first. If one model got more long prompts, its average latency misleads you.
tldr:
  - A new model can be faster on every kind of request and still look slower on the dashboard, because it was given more of the long ones.
  - Before you roll back, split both models by prompt length and compare short with short and long with long.
  - For a fair test, pick users at random, or send a copy of the same requests to both models.
tags: [basics, latency]
cover: /assets/posts/is-the-new-model-really-slower/same-hundred-requests.svg
cover_alt: 100 dots for each model. The old model got 90 short questions and 10 long documents and averages 2.8 seconds. The new one got 50 of each and averages 5.4.
image:
  path: /assets/posts/is-the-new-model-really-slower/share.png
  width: 1200
  height: 630
  alt: 100 dots for each model. The old model got 90 short questions and 10 long documents and averages 2.8 seconds. The new one got 50 of each and averages 5.4.
---

A team gives a new language model to its beta customers first. A day later the dashboard says its average answer takes 5.4 seconds. The old model's takes 2.8. Somebody asks for a rollback.

Before they do it, let's look at what those two averages are made of.

## What's inside the two averages

The team and all its numbers are invented. There are two kinds of requests, short questions and long documents, and each model got 100 requests.

| | Old model | New model |
| --- | --- | --- |
| Short questions | 90 requests, 2 s each | 50 requests, 1.8 s each |
| Long documents | 10 requests, 10 s each | 50 requests, 9 s each |
| Average | 2.8 s | 5.4 s |

The new model takes 10% less time on both rows. It looks almost twice as slow because half of its requests were long, and only a tenth of the old model's were.

{% include figure.html src="/assets/posts/is-the-new-model-really-slower/short-long-overall.svg" alt="Three pairs of bars. Short questions: old 2 seconds, new 1.8. Long documents: old 10 seconds, new 9. Overall average: old 2.8 seconds, new 5.4. The new model is faster in the first two pairs and slower in the last." caption="Faster on short, faster on long, slower overall. The numbers are invented." %}

A rollback here would take the faster model away.

## It's called Simpson's paradox

**Simpson's paradox** is when one side wins in every group and still loses in the total, because the groups are mixed differently.

[Slides from Microsoft's experiment team](https://ai.stanford.edu/~ronnyk/2009-09ExPSeattleTechStartup.pdf) have a simplified example, made years before LLMs. It uses conversion rate, the share of users who do what a website hopes for, so higher is better. On Friday 1% of users get the new version, and on Saturday 50%.

| | Old version | New version |
| --- | --- | --- |
| Friday | 2.02% | 2.30% |
| Saturday | 1.00% | 1.20% |
| Both days | 1.68% | 1.22% |

The new version wins on both days and loses in the total. Saturday is the weaker day for both, and almost all of the new version's users come from it.

## Why it happens so easily with LLMs

One LLM request can take many times longer than another. In our example it's five times, 10 seconds against 2, so the average moves a lot when the mix changes.

Early users often aren't typical either. They may be your keenest customers, or your own team, and they might paste in whole reports while everyone else asks one-line questions.

## p95 doesn't protect you

**p95** is the time that 95 of every 100 requests finish within. It shows slow requests that an average hides, but it depends on the mix too.

Say only 4 of the old model's 100 requests are long this time. Sort them from fastest to slowest, and number 95 is still a short question, so p95 is 2 seconds. With 50 long ones, the new model's number 95 is a long document, and its p95 is 9 seconds.

With the 10 long ones from the table, the old p95 would be 10 seconds and the new one would correctly look faster. So p95 can be right, but you can't tell until you've seen the mix.

## Check it with one small table

1. Put both models' requests into the same three or four groups by prompt length.
2. Count them. If the shares differ, don't compare the overall numbers.
3. Compare the two models inside each group.

Measure the length the same way for both, for example in characters. Two models can cut the same text into a different number of tokens, the small pieces they read.

If you still need one number for each model, give them both the same mix. With the old model's mix, the new one gets 0.9 × 1.8 + 0.1 × 9 = 2.52 seconds, against 2.8. That's 10% less, the same as in the rows.

[Yelp's engineers](https://engineeringblog.yelp.com/2021/07/analyzing-experiments-with-changing-cohort-allocations.html) do something similar when the share of users on a new version changes during a test. They compare inside each period, then combine the periods with the same weights for both versions.

## Don't group by answer length

This part is my own reasoning. Group by something the model can't change. The user wrote the prompt before either model saw it, so it's a fair way to sort.

The model decides how long its answer is. If the new one writes twice as much, people really do wait longer. Comparing only answers of equal length would hide that. I wrote about why long answers take longer in [Why is your LLM slow? Check TTFT before you add GPUs]({{ '/blog/slow-doesnt-always-mean-overloaded/' | relative_url }}).

Long chats need some care, because the prompt usually includes the model's earlier answers. There, I'd group by the length of the first message.

## Two ways to A/B test LLM latency fairly

The table helps with data you already have. For the next test, you can give both models a similar mix from the start.

| | Random split by user | Shadow traffic |
| --- | --- | --- |
| How it works | Each user is given one model at random | The new model gets a copy of real requests, and users see only the old one's answers |
| What you gain | You also see what users do next | Same requests for both, and users aren't affected |
| What it costs | Time, until both have enough traffic | Running a second model |
| Watch out for | If you change the share, compare day by day | It can't tell you how users would react |

Split by user, because picking at random for every request lets one person jump between models. [LaunchDarkly's guide](https://launchdarkly.com/docs/guides/experimentation/shipping-llm-changes) calls that a common error, and suggests users, sessions, teams or organizations instead. [GrowthBook's guide](https://www.growthbook.io/insights/ab-testing-llms) also splits by user. It suggests starting with 1 to 5% of traffic, tracks latency and cost, and covers how long a test should run.

For shadow traffic, [AWS](https://aws.amazon.com/blogs/aws/new-for-amazon-sagemaker-perform-shadow-tests-to-compare-inference-performance-between-ml-model-variants) charges for the machines that run the second model. [Together AI](https://docs.together.ai/docs/dedicated-endpoints/shadow-experiments) can copy only a share of the requests, and tells you to size the new model's servers for the copies. If you copy a share, compare the two models on those requests only.

In a chat, the next message was written in reply to the old model's answer. The new model gets that message too, even if its own answer would have led somewhere else.

## What the table can miss

Prompt length isn't the only difference. Time of day, language and how busy each server is matter too. A new model with 5% of the traffic may be fast just because its server is nearly empty.

Small groups also jump around. An average of 9 seconds from 6 requests can change a lot with the next one, so show the count beside every number.

## Conclusion

Two averages are only comparable when the requests behind them are. A slower line on the dashboard may mean a slower model, or just more long documents.

Take the last two models you compared and count their requests by prompt length. If the shares don't match, compare again inside each group before you trust the result.
