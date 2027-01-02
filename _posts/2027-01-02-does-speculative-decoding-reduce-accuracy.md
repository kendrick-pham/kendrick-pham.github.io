---
title: "Does speculative decoding reduce accuracy? Test your server"
date: 2027-01-02 13:43:22 +0700
description: In theory no, but a server bug can change your answers. Test speculative decoding on your own questions, alone and with prefix caching on.
tldr:
  - "In theory, no: the big model checks every guess. But a bug in the server can still change your answers without showing an error."
  - Testing one setting at a time can miss it. In one public report, two speedups were fine alone and lost about 19 points together.
  - "Test four setups on your own questions: both settings off, each one alone, then both on. Run the first one three times to see the normal difference."
tags: [latency, kv-cache]
cover: /assets/posts/does-speculative-decoding-reduce-accuracy/four-setups.svg
cover_alt: Four boxes, one for each setup. Both off, speculative decoding only and prefix caching only are green at 94%. Both on is red at 75%.
image:
  path: /assets/posts/does-speculative-decoding-reduce-accuracy/share.png
  alt: Four boxes, one for each setup. Both off, speculative decoding only and prefix caching only are green at 94%. Both on is red at 75%.
---

A team turns on speculative decoding. Their language model writes faster and every chart stays green. A week later, users say the answers got worse. Did the speedup do that?

The team is invented, but the question is a fair one. The method is safe on paper, but a server can still get it wrong.

## Why the answers should stay the same

Normally a big model writes one **token** at a time, a small piece of text. With **speculative decoding**, a small helper guesses the next few tokens and the big model checks them all together. It keeps the good ones and throws out the rest.

{% include figure.html src="/assets/posts/does-speculative-decoding-reduce-accuracy/guess-and-check.svg" alt="The helper guesses four words: the, cat, sits, down. The big model keeps the first two and crosses out the third. The fourth goes with it, and the big model writes its own third word." caption="A wrong guess costs some work, but it never reaches the answer." %}

The big model has the last word, so the answers should be as good as before. [The 2022 paper](https://arxiv.org/abs/2211.17192) promises the same outputs, only faster. [vLLM's docs](https://github.com/vllm-project/vllm/blob/main/docs/features/speculative_decoding/README.md) call it lossless in theory, up to small rounding differences.

Those rounding differences are there without the speedup too. A server groups requests together, and [a different group can change the rounding a little](https://github.com/vllm-project/vllm/blob/main/docs/usage/faq.md), so the same question may get a slightly different answer twice. That's why I wouldn't compare word by word. Count right and wrong answers.

## Two speedups, each safe alone, made the answers worse together

In May 2026 someone [reported a problem in vLLM](https://github.com/vllm-project/vllm/issues/43559). They had 2,600 labelled examples and tried four setups. The second setting was **prefix caching**, where the server saves what it has read so the next request with the same start can reuse it.

With both settings off, or only one of them on, accuracy was about 94%. With both on it was about 75%. That's roughly 2,444 right answers before and 1,950 after, so about 494 more wrong ones.

Others saw it too, and some couldn't reproduce it. The server showed no error.

A fix was merged in August 2026 and the report was closed. However, [a follow-up report](https://github.com/vllm-project/vllm/issues/53912) says some answers still break in a later version. It was open on 2 January 2027.

## How two safe settings can break each other

Prefix caching saves the server's work, and speculative decoding works on guesses that may be thrown out. The author of [one proposed fix](https://github.com/vllm-project/vllm/pull/48375) says the saved state could include guesses that were rejected later. The next request then starts from it.

That's the author's explanation, and the fix wasn't merged on 2 January 2027. [The fix that was merged](https://github.com/vllm-project/vllm/pull/51113) describes another way: the server saved its state partway through a prompt and labelled it as further along. Either way, a later request starts from a saved state that's wrong.

So testing each setting alone wouldn't have found it. [A November 2026 paper](https://arxiv.org/abs/2611.29663) did test them alone, with one small model and 3,380 questions, and each kept accuracy within one point. It didn't test the two together.

## The test: four setups, six runs

Take questions with known answers and run them through each setup. All the numbers here are invented, with 200 questions. "Changed" counts answers that went from right to wrong, or from wrong to right, compared with run 1.

| Setup | Right | Changed |
| --- | --- | --- |
| Both off, run 1 | 188 (94%) | |
| Both off, run 2 | 186 | 4 |
| Both off, run 3 | 187 | 5 |
| Only speculative decoding | 187 | 5 |
| Only prefix caching | 188 | 4 |
| Both on | 150 (75%) | 44 |

Four or five changed answers is normal on this server, because it happens with both settings off. 44 isn't.

You need both columns. If 2 answers get worse and 2 get better, the score stays the same but 4 answers changed. You can see that in the "only prefix caching" row.

The first setup runs three times because the paper found that one repeat isn't enough to know what's normal, and asks for at least three runs. Shuffle the questions in one of them, since the order alone can change some answers.

The four setups come from the report and the three repeats from the paper. Putting them together is my own idea, and I haven't run it on a real server yet.

## Make the test hard enough

An easy test can pass while the bug is still there.

- Use questions that share a long start, as in a real app. Otherwise the cache has nothing to reuse. [How to benchmark an LLM for your own workload]({{ '/blog/will-this-model-fit-your-workload/' | relative_url }}) covers how to pick them from your own traffic.
- Send question A, then a question B with a different start, then A again, and grade both A's. One person in the report saw no problem until they used this order.
- Send several requests at once. The author of the merged fix says a single request was safe by accident.
- Look at the server's metrics. In vLLM, `vllm:prefix_cache_hits` counts tokens that came from the cache, and `vllm:spec_decode_num_accepted_tokens` counts guesses that were kept. If either one stays at zero, that setting wasn't tested.
- Keep the model, version, questions and temperature the same in every run.

If the cache count stays at zero, the start of your prompt may be changing on every request. I wrote about that in [Prompt caching not working? Move the time to the end]({{ '/blog/dont-put-the-time-at-the-top-of-your-prompt/' | relative_url }}). Or the server may have run out of room, which is in [KV cache eviction: why an unchanged prompt is slow again]({{ '/blog/kv-cache-eviction/' | relative_url }}).

## Look for broken answers too

Some failures are easy to see once you open the answers: empty ones, the same sign repeated, or text that runs until the length limit.

They can be rare. In the follow-up report 4 of 495 answers were broken, about 0.8%. If each answer breaks on its own at that rate, 200 questions have about a 20% chance of showing no broken answer at all. With 50 questions it's about 67%.

## If only "both on" is bad

Turn one of them off. Keep the one that saves more time on your own traffic, and compare them fairly, as in [Is the new model really slower?]({{ '/blog/is-the-new-model-really-slower/' | relative_url }}) Then look for a version with a fix, and run the test again after each upgrade.

If speculative decoding is bad on its own, check how it's set up. Some methods relax the check on purpose to go faster, and those can change the answers by design. vLLM has one called FLy, and its docs mark it as lossy.

## Will your server have this bug?

Maybe not. These reports are mostly about hybrid models, which keep a running summary of the text next to the usual **KV cache**, the model's notes on what it has read. Many servers will never see it.

I think the test is still worth the time. It only looks at the answers, so it can catch other bugs too.

## Conclusion

Speculative decoding shouldn't reduce accuracy, because the big model checks every guess. However, your users get answers from a server with other settings turned on too, and that's the part you have to test.

Today, take 50 questions with known answers from your own app and do the three "both off" runs. That's enough to learn the steps, and to catch a big drop like 19 points when you run the other three setups. It isn't enough to call the setting safe, so add more questions before you turn it on for everyone.
