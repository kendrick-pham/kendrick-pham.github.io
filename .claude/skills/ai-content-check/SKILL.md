---
name: ai-content-check
description: Analyze text, documentation, or context files to determine if they were likely written by AI. Use when asked to check for AI writing, audit content authenticity, or detect LLM patterns.
---

# AI Content Detector

## Objective
Evaluate the provided text or file for signs of AI generation without rewriting it unless requested.

## Evaluation Criteria
1. **Vocabulary & Clichés:** Flag overused LLM transitions and buzzwords (e.g., "delve," "tapestry," "testament," "crucial," "it's worth noting," "in conclusion").
2. **Sentence Rhythm (Burstiness):** Check if sentences have uniform length and structure rather than natural human variation.
3. **Formatting Tells:** Look for excessive bold lead-ins, formulaic "rule of three" lists, em-dash overuse, and overly diplomatic hedging.
4. **Substance vs. Fluff:** Check whether the text gives concrete, specific details or relies on generic, high-level summaries.
5. **Technical Artifacts:** Check for leftover LLM formatting, tracking query parameters (`utm_source=chatgpt.com`), or citation placeholders.

## Output Format
- **Verdict:** Likely Human / Mixed or AI-Assisted / Likely AI-Generated (with confidence level: Low, Medium, High)
- **Key Signals Found:** Bullet points citing exact quotes or patterns from the text.
- **Caveats:** Note if the sample is under 200 words (higher false-positive risk) or written in a formal/non-native style.
