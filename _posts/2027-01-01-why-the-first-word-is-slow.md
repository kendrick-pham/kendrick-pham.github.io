---
title: "Time to first token: your LLM isn't thinking, it's reading"
date: 2027-01-01 14:11:27 +0700
last_modified_at: 2027-01-02 19:26:42 +0700
description: Time to first token (TTFT) is mostly the model reading your prompt. See why the first word is slow, and why very long prompts are slower still.
tldr:
  - A language model works in two phases. It reads your whole prompt, then writes one token at a time.
  - The pause before the first word is mostly reading, so a longer prompt means a longer pause. The exceptions are a queue, and a model that writes hidden thinking tokens first.
  - Very long prompts can be slower than you'd expect. Sparse attention reads less of them, but it still has to search all of it.
tags: [latency, attention]
cover: /assets/posts/sample-first-word/two-phases.svg
cover_alt: One long block for reading the prompt, then short blocks for writing the answer
image:
  path: /assets/posts/sample-first-word/share.png
  alt: One long block for reading the prompt, then short blocks for writing the answer. The first word appears after the first short block.
---

You paste a long document into a chatbot and ask for a summary. Nothing happens for a few seconds. Then the words start to flow, quickly and evenly.

It looks like the model stopped to think. If there was no queue, and the model doesn't write hidden thinking first, most of that pause was reading.

## Two phases, two speeds

The reading phase is called **prefill**. The model takes in every token of your prompt together, in one large step. A token is a piece of text, often a short word or part of a longer one.

The writing phase is called **decode**. Here the model produces a single token, looks at everything so far, and produces the next.

{% include figure.html src="/assets/posts/sample-first-word/two-phases.svg" alt="A timeline. One long block for reading the prompt, then six short blocks for writing the answer. The first word appears after the first short block." caption="The first word can only appear once the whole prompt has been read." %}

{% include video.html src="/assets/posts/sample-first-word/one-word-at-a-time.mp4" poster="/assets/posts/sample-first-word/poster.jpg" alt="Prompt tokens fill in one after another, then the words of the answer appear one by one." caption="Reading fills the top rows. Only then does the first word show up." %}

## Try the arithmetic

These speeds are invented to keep the sums easy. Real ones depend on the model and the machine.

```python
READ_PER_SECOND = 4_000   # made-up speed for reading the prompt
WRITE_PER_SECOND = 50     # made-up speed for writing the answer

def wait(prompt_tokens, answer_tokens):
    first_word = prompt_tokens / READ_PER_SECOND
    whole_answer = first_word + answer_tokens / WRITE_PER_SECOND
    return round(first_word, 2), round(whole_answer, 2)

print(wait(200, 300))     # a short question
print(wait(20_000, 300))  # the same answer after a long document
```

It prints:

```text
(0.05, 6.05)
(5.0, 11.0)
```

Both answers have the same length. The second one starts five seconds in, because there was a hundred times more to read.

## Sparse attention: why very long prompts are still slow

By that sum, 20 times more text takes 20 times longer. Real tests can be worse. In [one public test](https://arxiv.org/abs/2603.12201), on a model with 30 billion parameters, a prompt of 10,000 tokens took 0.57 seconds and one of 200,000 took 19.5 seconds. That's 34 times longer.

The model keeps notes on every token it has read. To see where the extra time comes from, think of those notes as books in a library, one book per token. To make sense of a new token, the model looks back at the earlier ones, which is called **attention**. Ordinary attention opens every book, every time.

**Sparse attention** gives it a small desk instead. In [one published design](https://arxiv.org/abs/2512.02556) the desk fits 2,048 books and never grows. However, to pick those books, the model still checks a box of index cards, with one short card for every book.

{% include figure.html src="/assets/posts/sparse-attention-still-searches/read-search-store.svg" alt="Three pairs of bars comparing a prompt of 10,000 tokens with one of 200,000. Reading: 2,048 books in both. Searching: 10,000 cards against 200,000. Storing: 0.8 GiB against 16 GiB." caption="Work for the last token of the prompt, and storage for the whole prompt. Only reading stays the same. Storage is worked out from the per-token sizes in the memory paper linked below." %}

Checking a card is much cheaper than opening a book, so it's a good trade. But if the prompt is twice as long, twice as many tokens do a search, and each of them has about twice as many cards to check. That's about four times the checks. On a short prompt you hardly notice, and on a long one they take over.

The same test then removed 75% of the searching. The long prompt went from 19.5 to 10.7 seconds, and the short one only from 0.57 to 0.45.

Everything still has to be stored too, because the next token may need other books. In [another paper](https://arxiv.org/abs/2611.41127), on a different and larger model, one request of 128K tokens takes up 10.5 GiB.

This is about the kind of sparse attention that searches first, and other kinds choose in other ways. With a prompt under 2,048 tokens it has nothing to skip, because every book already fits on the desk.

## When it really is thinking

Some models do think before they answer. They write hidden thinking tokens first, and only then the answer you see. [OpenAI's docs](https://developers.openai.com/docs/guides/reasoning) say these tokens aren't visible through the API, that you pay for them as output, and that there can be anywhere from a few hundred to tens of thousands.

With the same made-up speeds, a 200-token prompt takes 200 / 4,000 = 0.05 seconds to read. If the model then writes 1,000 thinking tokens at 50 per second, you wait another 20 seconds for the first visible word.

So a short prompt with a long pause points to thinking, and a long prompt with a long pause points to reading. A queue can cause either one.

Also check what your tool calls the first token, because it may be the first thinking token or the first one the user can see. In OpenAI's API, the number of thinking tokens is in `output_tokens_details.reasoning_tokens`.

## What to measure

| What you feel | Name | What makes it worse |
| --- | --- | --- |
| The pause before the first word | Time to first token (TTFT) | Long prompts, a queue |
| How fast the words flow | Inter-token latency (ITL) | Many people writing at once |

One average over both would hide which phase is slow. Keep them apart, and look at the slowest few percent as well as the middle.

## Conclusion

When a chatbot goes quiet, it's usually reading. Shorten what it has to read, or let it reuse what it has already read, and the first word comes sooner. If the prompt is short and the pause is still long, check for hidden thinking tokens or a queue.

If you want to try the reuse part, one line in the wrong place can stop it from working. I wrote about that in [Prompt caching not working? Find out what broke it]({{ '/blog/dont-put-the-time-at-the-top-of-your-prompt/' | relative_url }}).
