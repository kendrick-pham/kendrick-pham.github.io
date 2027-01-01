---
title: "A token is not a word"
description: What a token is, and why a text's token count and its word count are different numbers.
tldr:
  - A token is a piece of text, often a short word or part of a longer one.
  - Limits and prices are counted in tokens, so a text can be longer in tokens than in words.
  - Paste a sentence into a public tokenizer page and count the pieces yourself.
tags: [basics]
sample: true
---

You open a pricing page, or you hit a limit on how much you can paste into a chatbot. The number is given in tokens, and you wonder what a token is.

## A token is a piece of text

A language model reads text in pieces. Before it sees your text, a program called a tokenizer cuts the text up, and each piece is a token.

A short, common word like "cat" is usually a single token. A long word often gets cut up. For example, "unbelievable" could become "un", "believ" and "able". I made that split up to show the idea, so a real tokenizer may cut the word differently.

## Why the count matters

Limits and prices are counted in tokens, because tokens are what the model works with. Long words get cut into several pieces, so a text usually has more tokens than words.

That's why a text that fits a limit when you count its words can still be too long. However, the gap changes with the language and with the kind of text, so I think it's safer to count than to guess.

## Conclusion

Tokens are pieces of text, and a long word can be several of them, so a token count and a word count are different numbers. To see it yourself, paste a sentence into any public tokenizer page and count the pieces against the words.
