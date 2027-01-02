---
title: "LLM deployment pipeline: six checks from evaluation to production"
date: 2027-01-02 22:12:42 +0700
description: An LLM deployment pipeline has six checks between offline evaluation and all your users. See each one, and count servers while both models run.
tldr:
  - "A new model has to answer three questions in order: are the answers better, can our servers carry it, and does it hold up with real users?"
  - Evaluate the same setup you'll serve. If you compress the model or change the engine afterwards, test the answers again.
  - Keep the old model's servers running until you trust the new one. Count both before you start, because that's what makes going back quick.
tags: [capacity-planning, load-testing]
cover: /assets/posts/llm-deployment-pipeline/six-gates.svg
cover_alt: Six gates on a loop. Models A and B enter gate 1, offline evaluation. Model B stops at gate 2, the load test. Model A goes on through ready to serve, shadow traffic, a small share and everyone. Bad answers from users lead back to gate 1 as new questions.
image:
  path: /assets/posts/llm-deployment-pipeline/share.png
  alt: Six numbered gates in a row. Gate 1 asks if the model is better, gates 2 and 3 if it fits, and gates 4 to 6 if it holds up.
---

A new open model comes out on Monday and goes to the top of a public leaderboard. Somebody on the team asks, "Can we have it in production this week?"

The simple way is to change the model name and restart the servers. Let's see how that goes for an invented team with 10 servers.

The answers are good, and everyone is happy until the busy hour. The new model writes longer answers, so each server carries less, and all 10 fill up. People wait. Now the team wants the old model back, but it isn't loaded anywhere, so every server has to start again while users watch.

The model wasn't the problem. They found out about the longer answers from their users, when a test could have told them on Tuesday.

## The LLM deployment pipeline in one table

Each step is a gate with one question, and the cheap gates come first. A failed offline test costs you an afternoon. A failed launch costs your users.

| Gate | The question | Stop if |
| --- | --- | --- |
| 1. Offline evaluation | Are the answers better on our own tasks? | It loses on a task that matters |
| 2. Load test | Can it meet our speed targets at the busy hour? | It needs more servers than we have while the old model still runs |
| 3. Ready to serve | Does the final setup start, answer and pass gate 1 again? | It scores worse than it did in gate 1 |
| 4. Shadow traffic | Does it cope with real requests nobody sees? | Errors, or much longer answers |
| 5. A small share of users | Do real users do as well with it? | It crosses a limit written down before |
| 6. Everyone | Is it still fine after a full week? | Same limits, and the old model is still there |

Guides on switching models, [like this one](https://learnetto.com/switch-llm-models), use about the same order. Many are for teams that call a model through an API, where going back is one setting. If you run the model yourself, the old one only comes back quickly when its servers are still on, so this post counts those too.

How long does it take? AWS says a migration with its own framework takes [two days to two weeks](https://aws.amazon.com/blogs/machine-learning/aws-generative-ai-model-agility-solution-a-comprehensive-guide-to-migrating-llms-for-generative-ai-production/), depending on how complex the use case is.

## Before gate 1, write down two things

First, why you want to switch. It can be better answers, more speed or a lower cost, and a model that wins on one may lose on another.

Second, the limit for each gate, the result that would make you stop. If you wait until you've seen the numbers, it's tempting to choose limits the model already meets.

## Gate 1: offline evaluation

Ask both models the same questions, and take them from your own traffic with personal data removed. [MLflow's guide](https://mlflow.org/articles/continuous-llm-evaluation) passes on Airbnb's advice to start with 50 to 100 examples and include bad ones. So put in some questions that your current model gets wrong.

Then compare question by question, and look only at the ones where the result changed. Say you have 100 questions. The new model fixes 4 that the old one got wrong, and breaks 1 that it got right. That looks like a win, but there are only 5 changes to judge from. If the two models were equally good, a split at least that uneven would still happen about 38% of the time.

| Fixed | Broken | By luck alone |
| --- | --- | --- |
| 4 | 1 | About 38% |
| 10 | 1 | About 1% |

So 4 to 1 isn't proof yet, and you need more questions.

Read the broken ones too. One wrong answer about a payment can matter more than ten better greetings.

If another LLM grades the answers, have people grade a sample as well. [A preprint from December 2026](https://arxiv.org/abs/2612.43286) found on two public datasets that LLM judges agree with people less on close calls. Two good models will give you many of those.

## Test the model you'll serve

The model you download and the model you serve may not be the same. You may compress it to FP8, which stores smaller numbers so it runs faster. The engine, its version and the chat template, which turns a chat into the text the model reads, can change the answers too.

So decide on the setup first and give that one the questions. Databricks and Superhuman [did this well](https://www.databricks.com/blog/how-superhuman-and-databricks-built-200k-qps-inference-platform-together). They could turn compression on and off for one part of the model, and they ran the quality tests both ways before they chose.

## Gate 2: the load test

Send the new model a busy hour of your own traffic, and see if it meets your speed targets. I wrote about the steps in [How to benchmark an LLM for your own workload]({{ '/blog/will-this-model-fit-your-workload/' | relative_url }}). Here we need one number from it: how much of your busy hour one server can carry. A model with better answers may also write longer ones, and then that number goes down.

Don't pass this gate yet just because the new model fits on its own. The old one is still running, so 13 servers may be fine and 23 may not. We'll do that sum after gate 3.

## Gate 3: ready to serve

Now tune the settings, as in [vLLM parameter tuning with your own production logs]({{ '/blog/vllm-parameter-tuning/' | relative_url }}). If you change anything that can change an answer, run gate 1 again. The wording will almost always move a little, for example after compression. What counts is whether the score gets worse.

New settings also change how much one server carries, so repeat the load test and use the new number from here on.

Speculative decoding, where a small model guesses ahead for the big one, shouldn't change the answers. A bug can, though, so [test your server]({{ '/blog/does-speculative-decoding-reduce-accuracy/' | relative_url }}) with it on and off.

Last, check that a server is ready before it gets traffic. In vLLM, [`/health_generate`](https://github.com/vllm-project/vllm/blob/main/docs/deployment/k8s.md) shows that the engine can run the model. It arrived in [v0.35.0](https://github.com/vllm-project/vllm/releases/tag/v0.35.0). On Kubernetes, raise the timeout of that check, because the default of 1 second can be too short. vLLM's docs use 30.

It can't tell you that the answers are right, and a server with the wrong chat template still passes. So send one real question as well, and read the answer.

## Count the servers for both models

This sum decides if the plan is possible. The numbers are invented.

One old server carries 10% of the busy hour, so you need 10. The new model writes longer answers, and one server carries 8%. That's 100 / 8 = 12.5, so you need 13. You also keep all 10 old ones, so you can go back at once.

| On the new model | New | Old | Total |
| --- | --- | --- | --- |
| 0%, before you start | 0 | 10 | 10 |
| 0%, with a copy of 10% | 2 | 10 | 12 |
| 10% | 2 | 10 | 12 |
| 50% | 7 | 10 | 17 |
| 100% | 13 | 10 | 23 |

For 10% it's 10 / 8 = 1.25, so 2 servers. For 50% it's 50 / 8 = 6.25, so 7. There are no spare servers in here, so add yours.

{% include figure.html src="/assets/posts/llm-deployment-pipeline/both-models.svg" alt="Five stacked bars of servers. Before you start: 10 old. With a copy of 10 percent: 10 old and 2 new, 12 in total. At 10 percent: 12. At 50 percent: 10 old and 7 new, 17. At 100 percent: 10 old and 13 new, 23." caption="The new model needs 13 servers, but the move needs 23 if all the old ones stay. The numbers are invented." %}

The percentages are shares of the traffic. A few people can send most of the requests, so 10% of your users may bring much more than 10% of the work.

Most teams don't have 23 servers. I see two honest choices:

- Rent the extra ones for a week or two.
- Give back old servers step by step as the new model takes over. With small steps you stay much closer to 13 than to 23. However, going back then takes as long as starting a server, and that can be [minutes for a large model](https://www.databricks.com/blog/ai-serving-platform-adapts-your-model).

In that same post, Databricks says its customers' updates work like the first choice. All the servers with the new version are up and ready before traffic leaves the old ones.

## Gate 4: shadow traffic

The new model gets a copy of real requests, and users only see the old model's answers. Look at errors and answer length first. Longer answers are what filled up the servers in our story.

If your model can use tools, [don't run them for the copy](https://routiar.com/articles/shadow-test-new-llm). Otherwise the same email gets sent twice.

Size the new servers for the share you copy. A copy of 10% needs 2. A copy of everything needs all 13, so you'd be at 23 before a single user has seen the new model.

There's a limit here. In a long chat, the history holds the old model's answers, so this doesn't show how a whole chat with the new one goes.

## Gate 5: a small share of users

Choose people instead of single requests, so nobody changes models in the middle of a chat. Compare both models on the same days and within the same prompt lengths. I explained why in [Is the new model really slower? How to compare two LLMs on live traffic]({{ '/blog/is-the-new-model-really-slower/' | relative_url }}).

Then look at whether people got what they came for, for example by how often they ask the same thing again. A worse model often gives no errors at all.

## Gate 6: everyone

Raise the share in steps, and hold each one long enough to include a busy hour. Before the last step, [send some traffic back](https://zettabyte.com/blog/switch-llm-models-production) to the old model once, so you know the way back works.

Keep the old servers for at least one full week after that. A problem that only comes with Monday's traffic doesn't show on a Tuesday.

During that week, [vLLM monitoring: which metrics to read together]({{ '/blog/vllm-monitoring/' | relative_url }}) shows what to watch. For how many servers to keep afterwards, see [How many GPUs does your LLM service need?]({{ '/blog/how-many-gpus-does-your-llm-service-need/' | relative_url }}).

## Then it starts again

Every bad answer that users find becomes a question in the set for gate 1. So the next model is tested on what went wrong with this one. The second time should be faster too, because the questions, the limits and the load test are already there.

{% include figure.html src="/assets/posts/llm-deployment-pipeline/six-gates.svg" alt="Six gates on a loop. Models A and B enter gate 1, offline evaluation. Model B stops at gate 2, the load test. Model A goes on through ready to serve, shadow traffic, a small share and everyone. Bad answers from users lead back to gate 1 as new questions." caption="Two models go in and one comes out. What users find wrong with it goes into the next test." %}

## When you don't need all six

For a small internal tool, gates 1 and 2 and a quick way back may be enough.

Sometimes you can't wait either. If the old model is being switched off or has a security problem, you may have to move before you're sure.

And passing gate 1 only says the model does well on the questions you put in. It knows nothing about the ones you didn't think of, which is why gates 4 to 6 are there.

## Conclusion

Getting an LLM into production takes more than better answers. Your servers have to carry it, and they have to carry the old one at the same time until you trust the new one.

You can start today without a new model. Write the six questions down for your own service, and next to each one the limit that would make you stop. Then do the server sum with your own numbers. If the total is more than you have, it's better to know that before Monday's model comes out.
