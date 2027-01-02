---
title: "vLLM parameter tuning with your own production logs"
date: 2027-01-02 19:12:55 +0700
description: Tune max_num_seqs and max_num_batched_tokens on your own logs. First check that the replay matches production, then compare settings.
tldr:
  - The best vLLM settings depend on your traffic, so tune them on your own logs. In one study, the best settings for one service could fail on another.
  - First replay the log with today's settings. If the test doesn't show about the same latency and cache hits as production did, fix the test before you tune.
  - Keep a second hour that you never tune on. Only change production if the new settings win there too.
tags: [load-testing, latency]
cover: /assets/posts/vllm-parameter-tuning/same-as-yesterday.svg
cover_alt: A log table feeds a test server, which shows two dials for first word and pace. An arrow goes back from the dials to the log and asks, same as yesterday?
image:
  path: /assets/posts/vllm-parameter-tuning/share.png
  alt: A log table feeds a test server, and an arrow goes back from the test to the log and asks, same as yesterday?
---

A team copies two vLLM settings from a blog post. They run a benchmark with random prompts, and it gets faster. They put the settings in production, and it gets slower.

The team is invented, but the mistake is easy to make. Their users send long chats that share a long beginning, so the server can reuse a lot of what it has already read. Random prompts share nothing. The benchmark tuned the server for traffic that they don't have.

[A study at Ant Group](https://arxiv.org/pdf/2408.04323) tuned vLLM for five services with recorded traffic. Against the default settings, the wait for the first word fell by up to 98.9%, and the time per token by up to 49.9%. However, the best settings for one service could do badly on another, or even cause errors. It used an older vLLM, so don't copy its settings either.

You can do the same with your own log. I haven't run these exact steps for this post, so read them as a method. Every result table below is invented.

## Step 1: log the right things

Many platforms can save requests into an **inference table**: one row for each request, with what came in, what went out and how long it took. You can also build one yourself. These are the columns you need:

| Column | Why you need it |
| --- | --- |
| Request ID | To remove rows that were saved twice |
| Chat ID and turn number | To keep whole chats together |
| Arrival time | To replay bursts and pauses |
| Prompt, or its token IDs | The shared beginnings are in here |
| Prompt, answer and cached token counts | To check the replay |
| TTFT, total time, finish reason | The numbers to repeat |
| Model, settings, prompt version | So you don't mix two different weeks |

TTFT is the wait for the first token, a small piece of text. The last row is easy to forget, but without it you can't tell which settings made the numbers.

Then check what the table misses. For example, [Databricks says](https://docs.databricks.com/aws/en/ai-gateway/inference-tables) that its tables don't log requests over 10 MiB, and that requests ending in errors such as 429 or 500 may be missing. Rows are delivered at least once, so the same one can come twice. So count the rows against your gateway first. The requests that were refused in your worst minute are part of the load too.

## Step 2: protect the private text

The prompts are your users' words. Keep the file where the log lives, with the same access rules and a date to delete it.

If you can't keep the text, cut each prompt into blocks of tokens and swap every block for made-up tokens. The same block always gets the same made-up tokens. The lengths and the shared beginnings stay, and the words are gone. vLLM's benchmark can [replay a public trace](https://github.com/vllm-project/vllm/blob/main/docs/benchmarking/cli.md) that works this way: the file has a hash for each block and no text.

## Step 3: choose two hours

Take one busy hour to tune on, and a busy hour from another day to check with. Keep whole chats and the pauses inside them, as I explained in [How to benchmark an LLM for your own workload]({{ '/blog/will-this-model-fit-your-workload/' | relative_url }}).

Check this in your tool as well. vLLM's trace replay sends each request at its recorded time, so it doesn't wait for the answer before the next turn.

## Step 4: make every run do the same work

A model can stop earlier in one run than in another. Then a setting may look faster only because its answers came out shorter.

So pin each answer to the length in the log. In vLLM's benchmark, you give it the recorded length and add `--ignore-eos`, which tells the server to keep writing when the model wants to stop.

This has a cost. The next turn of a chat holds the old answer from the log, but your test server wrote a different one. It can reuse the chat up to that answer, and not the answer itself. So expect a few fewer cache hits than in production. That's my own reasoning, so check it on your numbers.

## Step 5: repeat yesterday first

Don't change any setting yet. Run the file with the settings you have today, and put the result next to what production did in that hour. ITL is the time between two tokens, and **p95** is the time that 95 of every 100 requests stay under.

| | Live | First try | Fixed |
| --- | --- | --- | --- |
| TTFT, p95 | 2.6 s | 0.9 s | 2.5 s |
| ITL, p95 | 42 ms | 40 ms | 43 ms |
| Tokens from cache | 61% | 12% | 58% |

The first try looks great: the first word comes almost three times sooner. But the settings are the same as in production, so a big win only means that the test is easier than real life.

Look at the cache row. In production 61% of the prompt tokens were reused, and in the test only 12%. That should make the first word slower, and it came sooner. So two things are wrong at once.

This team has four servers in production and one for tests, so they cut the traffic down by picking random requests. That broke the chats apart, and the server couldn't reuse the earlier turns. They also picked too few, so there was no queue. A test can hide the queue in other ways too, which I wrote about under [Open loop vs closed loop]({{ '/blog/will-this-model-fit-your-workload/' | relative_url }}#open-loop-vs-closed-loop-should-the-test-wait).

The fix is to take a quarter of the chats, each one whole. Now the three rows are close to production, and the test can be trusted to compare settings.

How close is close enough? Run the same settings three times. If TTFT moves between 2.4 and 2.6 seconds by itself, a new setting that gives 2.5 hasn't won anything. The spread between those runs is the smallest difference that means something.

If the numbers still don't match, go through the usual suspects: different hardware, another vLLM version, missing rows, or an hour in which the settings changed.

## Step 6: tune `max_num_seqs` and `max_num_batched_tokens`

`max_num_seqs` is how many requests can run at once. `max_num_batched_tokens` is how many tokens the server works on in one step. They affect each other, so try them together as a small grid.

Count the cost first. 3 values × 3 values = 9 setups. With 3 runs of 10 minutes each, that's 9 × 3 × 10 = 270 minutes, or 4.5 hours, plus the restarts. It fits in one night, so start here before you reach for a tool that searches by itself.

In the benchmark post I said to change one thing at a time. A grid is still fair, because every setup gets the same file, and you can compare two setups that differ in only one setting.

[`vllm bench sweep serve`](https://github.com/vllm-project/vllm/blob/main/docs/benchmarking/sweeps.md) can do this loop for you, with three runs for each setup by default. Be careful with its cache, though. It clears the cache after every run, so each run starts cold. The warm-up option doesn't help, because [the cache is cleared after the warm-up too](https://github.com/vllm-project/vllm/blob/main/vllm/benchmarks/sweep/serve.py). I read this in the code on 2 January 2027 and haven't run it.

Instead, let the first few minutes of the file fill the cache, and leave them out of the result. Don't just turn the clearing off. The next run plays the same file, so it would find far more in the cache than real traffic does.

## Step 7: choose by your targets

Say the team wants the first word within 2 seconds and at most 50 ms between tokens, both at p95. Here are four of the nine setups. "Seqs" is `max_num_seqs` and "Tokens" is `max_num_batched_tokens`.

| Seqs | Tokens | TTFT | ITL | Both? |
| --- | --- | --- | --- | --- |
| 128 | 8,192 | 2.5 s | 43 ms | No |
| 128 | 16,384 | 1.7 s | 61 ms | No |
| 256 | 8,192 | 1.8 s | 48 ms | Yes |
| 256 | 16,384 | 1.5 s | 74 ms | No |

{% include figure.html src="/assets/posts/vllm-parameter-tuning/four-setups.svg" alt="Four dots on a chart with the wait for the first word on one side and the time between tokens on the other. The corner that meets both targets is shaded. Only the setup with 256 and 8,192 is inside it. Today's setup, 128 and 8,192, is too far right. The two setups with 16,384 are too high." caption="Lower and further left is better. The numbers are invented." %}

The first row is today's setup, and its first word comes too late. The last row has the fastest first word, but its writing is too slow, so it doesn't win. The third row is the only one that meets both.

This fits what [vLLM's docs](https://docs.vllm.ai/en/latest/configuration/optimization/) say: a higher `max_num_batched_tokens` helps the first word, and a smaller one helps the pace after it.

## Step 8: try the winner on the other hour

Replay the hour you kept, with today's settings and with the winner. If the winner gets 1.9 seconds and 49 ms there, it still meets both targets and you can go on. If it doesn't, you tuned for one hour and not for your users.

Then give it to a small part of the real traffic, and compare the two groups at the same time of day. The mistakes you can make here are the ones in [Is the new model really slower? How to compare two LLMs on live traffic]({{ '/blog/is-the-new-model-really-slower/' | relative_url }}).

## When to tune again

The settings fit the traffic that you logged. When prompts or answers get longer, they may stop fitting. So save the average lengths next to the settings you chose, and tune again when the live numbers move away from them. [vLLM monitoring: which metrics to read together]({{ '/blog/vllm-monitoring/' | relative_url }}) shows how to notice that.

## What this can't tell you

A replay can't show people who leave because it's slow. It also says little about production if the test server has other hardware or another vLLM version.

And this is only about speed. Leave out settings that can change the answers, because this test doesn't read them.

## Conclusion

Most of the work here is building a test that behaves like production. Once it does, comparing nine setups takes one night.

Today, open your request log and check if it has a chat ID and the number of cached tokens. If one is missing, start saving it now, because you can't go back and log last week's traffic.
