---
title: "Your LLM load test is too polite: open loop vs closed loop"
date: 2027-01-01 20:58:45 +0700
last_modified_at: 2027-01-02 12:01:12 +0700
description: If your LLM load test waits for an answer before it sends the next request, a slow server slows the test down too, and the numbers can look fine.
tldr:
  - A test that keeps a fixed number of requests running slows down together with the server, so the line never grows.
  - Real users don't wait for each other. A test that sends requests on a schedule shows when they start to pile up.
  - Find out which kind your last load test was, run the other kind once, and compare the slowest answers.
tags: [basics, load-testing]
cover: /assets/posts/your-load-test-is-too-polite/fixed-or-scheduled.svg
cover_alt: Two lines over one minute. With a fixed number of requests the line stays at 20. With requests on a schedule it climbs to 320.
image:
  path: /assets/posts/your-load-test-is-too-polite/share.png
  alt: Two lines over 60 seconds on a slowed server. Requests sent on a schedule climb to 320 in the system. A fixed number stays at 20.
---

Twenty friends go to a coffee shop and take turns. Each of them orders again only after getting a drink. However slow the barista gets, there are never more than twenty people waiting.

Real customers keep walking in, because they don't know the barista is having a bad day.

A lot of load tests behave like the twenty friends. You run one against an AI model, the numbers stay steady, and the server looks ready. Then real users arrive, and they aren't that polite.

## Two kinds of load test

A **closed-loop** test keeps a fixed number of requests running. When one finishes, it sends a new one. Those are the friends.

An **open-loop** test sends requests on its own schedule, for example 10 every second, whether or not the earlier ones are done. Those are the customers.

## What happens when the server slows down

Let's use invented numbers. A server normally finishes 10 answers per second, then something goes wrong and it drops to 5.

With 20 requests always running, each one used to take 20 / 10 = 2 seconds. Now it takes 20 / 5 = 4 seconds, and it stays there. The test sends less because it gets answers back less often, so the slow server is setting the pace of its own test.

With 10 new requests arriving every second, the server finishes 5 and the other 5 are left waiting. After a minute that's 300 more in line, and the last one waits about a minute for its answer.

{% include figure.html src="/assets/posts/your-load-test-is-too-polite/fixed-or-scheduled.svg" alt="A chart of requests in the system during the minute after the server slows down. With a fixed number of requests, the line stays flat at 20. With requests on a schedule, it starts at 20 and climbs steadily to 320." caption="The same slow server, seen by two tests. The numbers are invented." %}

So the first test says "a bit slower, 4 seconds instead of 2". The second says the server can't keep up.

## People noticed this long before AI models

[A study from 2006](https://www.usenix.org/legacy/event/nsdi06/tech/full_papers/schroeder/schroeder_html/index.html) compared the two kinds on web servers, the database behind an online shop and an auction site. At the same load, the average response time in an open system could be ten times higher than in a closed one, or more.

It didn't test AI models, so your gap may be smaller or larger than ten. However, the cause is the same line of waiting requests, and an AI server can have one too.

## Two guides that disagree

[NVIDIA's guide to benchmarking](https://developer.nvidia.com/blog/llm-benchmarking-fundamental-concepts) recommends the fixed number. If you send requests faster than the server can finish them, the line can grow without limit.

[A draft at the IETF](https://datatracker.ietf.org/doc/html/draft-gaikwad-llm-benchmarking-methodology-01), the group that writes internet standards, goes the other way. For its test of throughput against latency it requires open-loop, because closed-loop "cannot reveal behavior beyond capacity". It's one person's draft and still work in progress, so don't read it as a standard.

Both are talking about the same growing line. One wants to keep it out of the test, and the other wants to see it.

## Which one to use

It depends on what you want to know.

| Your question | Use |
| --- | --- |
| How many requests can it hold at once? | A fixed number |
| At what rate does it fall behind? | A schedule |

If you want to copy your real users, look at how many requests each one sends per visit. The 2006 study has a rule of thumb for this. With about 5 or fewer, traffic behaves like open-loop, because visits are short and new people keep coming in. With about 10 or more, it behaves like closed-loop, because most requests come from people who first wait for their last answer. In between, it's a mix.

You can also replay your own recorded traffic. The steps are in [How to benchmark an LLM for your own workload]({{ '/blog/will-this-model-fit-your-workload/' | relative_url }}).

## Conclusion

A test that waits for the server can't show you what happens when users don't. It still tells you how the server does with a fixed number of requests, so keep it, and add the other kind.

Find out which kind your last load test was. Then run the other kind once on the same server, and compare the slowest answers from both. If the scheduled one is much slower, you've found a line of requests that the first test was hiding.
