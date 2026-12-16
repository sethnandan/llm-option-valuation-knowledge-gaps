# What the Trading Desk Knows: Knowledge and Practice Gaps in LLM Option Valuation

**Abhinav Arora, Nandan Seth, Min Heo** (Columbia University) and **Neisarg Dave** (Independent Researcher)

AAAI 2027 Workshop on Financial Foundation Models (FinFM). [Paper (PDF)](what_the_trading_desk_knows.pdf) · [OpenReview](https://openreview.net/forum?id=bo01zw92SD)

## TL;DR

On 65 option-valuation questions, a document added to the prompt supplies missing **formulas** to a weaker model but missing **trading-desk conventions** to a stronger one, which otherwise refuses despite knowing the fix.

## Question

Adding a reference document to the prompt is a common way to fix a language model's errors on technical calculations. What does that document actually need to contain? We separate two causes of error:

- **Knowledge gap:** the model does not know the method.
- **Practice gap:** several valid methods exist, and the answer depends on which one a trading desk uses in practice, a choice the question never states.

## Setup

- **Models:** Claude Opus 5 and Gemini 3.1 Flash-Lite.
- **Questions:** 65 option-valuation questions covering volatility surfaces, lattice pricing and higher-order Greeks.
- **Design:** each question is asked twice, with and without one inserted document, and graded against a reference answer fixed before any model call.

## Findings

1. **The two models need different things from the document.** It closes Flash-Lite's knowledge gaps on the Greek questions, which Opus already answers correctly without it.
2. **It closes Opus's practice gaps** on the surface and lattice questions, where Opus knows the method but not which convention to use. On the lattice questions, Flash-Lite stays wrong either way.
3. **Opus's lattice failures are refusals.** It finds the gap in the question and names the standard fix, but applies it only once the document states the convention.
4. **Self-checks catch some errors but not others.** A model's own numerical self-check catches a missing formula but often misses a misread question.

As models get stronger, what they need from a document shifts from methods to conventions.

## License

The paper is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
