---
title: "Sparse attention explained: why long prompts are still slow"
date: 2027-01-01 19:16:52 +0700
last_modified_at: 2027-01-02 12:01:12 +0700
description: Sparse attention lets the model read less of a long prompt. It still has to search and store all of it, so a long context can stay slow and heavy.
tldr:
  - Sparse attention puts a fixed limit on how much the model reads for each token. That's why long prompts get cheaper.
  - The search that picks what to read still grows with the prompt, and so does everything the model has to store.
  - When you see a "million tokens" claim, ask how the search grows and how much has to be stored.
tags: [attention, kv-cache]
cover: /assets/posts/sparse-attention-still-searches/read-search-store.svg
cover_alt: Bars for reading, searching and storing at 10,000 and 200,000 tokens. Only the reading bars are the same length.
image:
  path: /assets/posts/sparse-attention-still-searches/share.png
  alt: With a prompt 20 times longer, sparse attention reads the same amount but searches and stores 20 times as much.
---

You paste a long report into a chatbot and ask one question about it. Then you wait for the first word.

Sparse attention helps with that wait, because the model reads only a small part of your report for each step. However, it still has to search through all of it first, and it still has to store all of it.

If you're new to why there's a wait at all, start with [Time to first token: your LLM isn't thinking, it's reading]({{ '/blog/why-the-first-word-is-slow/' | relative_url }}).

## What the model does while you wait

A model takes in text as tokens, which are words or pieces of words. Take "the report was late because it had no summary". To make sense of "it", the model has to look back and find "the report". That looking back is called **attention**.

The model also keeps notes on every token it has seen, so it doesn't have to work them out again. Those notes are the **KV cache**. If the prompt is 20 times longer, there are 20 times more notes.

With ordinary attention, every new token looks at all the notes before it. At the end of a 200,000-token prompt, that's almost 200,000 notes for a single token, so long prompts get slow.

## A library with a small desk

Think of the notes as books in a library, one book per token. Ordinary attention opens every book in the building, every time.

Sparse attention gives you a small desk instead. In [one published design](https://arxiv.org/abs/2512.02556), the desk fits 2,048 books and never grows. For each new token, the model picks the 2,048 books that look most useful and reads only those.

To pick them, it uses a box of index cards, one short card per book. It checks every card, scores it, and takes the best ones to the desk. Checking a card is much cheaper than opening a book, so this is a good trade. Still, every new book adds a card to the box and takes up space on the shelf.

{% include figure.html src="/assets/posts/sparse-attention-still-searches/read-search-store.svg" alt="Three pairs of bars comparing a prompt of 10,000 tokens with one of 200,000. Reading: 2,048 books in both. Searching: 10,000 cards against 200,000. Storing: 0.8 GiB against 16 GiB." caption="Work for the last token of the prompt, and storage for the whole prompt. Only reading stays the same. Storage is worked out from the per-token sizes in the memory paper linked below." %}

There are other kinds of sparse attention that choose what to read in other ways. This post is about the kind that searches first.

## The search takes most of the wait

[One test](https://arxiv.org/abs/2603.12201) measured the wait for the first word on a model with 30 billion parameters. It then removed 75% of the search work and measured again.

| Prompt | Wait | Wait with 75% less searching |
| --- | --- | --- |
| 10,000 tokens | 0.57 s | 0.45 s |
| 200,000 tokens | 19.5 s | 10.7 s |

The prompt got 20 times longer, but the wait got 34 times longer. If reading were the only work, 20 times more tokens would mean about 20 times more waiting. The extra comes from the search.

Double the prompt and you have twice as many tokens doing a search. Each of them also has about twice as many cards to check. As a result, the number of checks goes up four times. On a short prompt you hardly notice, because each check is so cheap. On a long one, the checks take over.

That's why cutting the search helped the long prompt so much more: it saved 8.8 seconds there, and about a tenth of a second on the short one. It works because a model is a stack of layers, and layers close to each other tend to pick nearly the same books. Most of them can reuse a list that an earlier layer already made.

## Everything still needs a place on the shelf

It would be nice if the model could throw away the books it didn't read. It can't, because the next token may need a different 2,048.

So the notes stay, and the index cards come on top. In [another paper](https://arxiv.org/abs/2611.41127), on a different and larger model, one request of 128K tokens needs about 8.6 GiB for the notes and another 1.9 GiB for the cards. That's 10.5 GiB for one person's request, before anyone else shows up.

## When it doesn't help

With a short prompt, there's nothing to skip. If the whole prompt is under 2,048 tokens, every book already fits on the desk.

It also won't help if your problem is running out of memory. Sparse attention stores everything ordinary attention stores, plus the cards.

## Conclusion

Sparse attention limits how much the model reads. It doesn't limit how much the model has to search or store. I think it's still a good trade, because searching is much cheaper than reading.

Next time you see a model that takes "a million tokens", ask two questions:

1. How does the search grow when the prompt gets longer?
2. How much has to be stored for each request?
