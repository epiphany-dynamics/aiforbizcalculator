---
title: "Claude API Pricing: Turn Per-Token Rates Into a Monthly Cost"
description: How Anthropic bills the Claude API per million tokens, including cache writes and cache hits, with a worked monthly cost estimate for a small-business task.
seoTitle: "Claude API Pricing: Monthly Cost From Token Rates"
focusKeyword: claude api pricing
tags:
  - claude api pricing
  - ai api costs
  - token pricing
  - prompt caching
  - small business automation
  - ai budgeting
pubDate: "2026-12-03"
image: /images/blog/claude-api-pricing.webp
imageAlt: "Claude API Pricing: Turn Per-Token Rates Into a Monthly Cost: claude api pricing"
imageWidth: 1536
imageHeight: 1024
draft: false
networkLinks: []
---

**Anthropic bills Claude API use per million tokens (MTok), with separate rates for input, output, cache writes and cache hits. On the 2026-11-25 published prices, a 3,000-ticket monthly support task costs about $18 on Sonnet 5.5 and $9 on Haiku 4.5 before caching. Use the formula to price your own task.**

## How Anthropic bills Claude API use

**Claude API billing counts tokens, not messages or seats. You pay a set price per million tokens (MTok) for what you send in, what the model writes back, and, if you use caching, for cache writes and cache hits. Output tokens cost more than input tokens, so reply length matters as much as prompt size.**

Anthropic defines the unit plainly: MTok means million tokens, so $1 / MTok is $1 for every million tokens. A token is a small chunk of text, often a short word or part of a longer one. Your bill is the sum of four meters:

- **Input:** everything you send, including instructions, documents and the customer's message.
- **Output:** everything the model writes back.
- **Cache write:** input you ask the API to store so later requests can reuse it.
- **Cache hit:** reading that stored input back on a later request.

## Published Claude rates per million tokens

**As published on 2026-11-25, Claude Sonnet 5.5 costs $2 per MTok for input and $10 for output. Claude Haiku 4.5 costs $1 input and $5 output. Both charge $0.10 per MTok for cache hits. Anthropic can change prices, so check the pricing page before you budget.**

| Rate (per MTok) | Sonnet 5.5 | Haiku 4.5 |
|---|---|---|
| Base input | $2 | $1 |
| Cache write, 5 minute | $2.50 | $1.25 |
| Cache write, 1 hour | $4 | $2 |
| Cache hit | $0.10 | $0.10 |
| Output | $10 | $5 |

Source: Anthropic's published pricing documentation, captured 2026-11-25. This article does not state rates for any other Claude model. If you are comparing vendors, our guide to [OpenAI API pricing and how token rates become a monthly cost](/blog/openai-api-pricing/) uses the same method.

## The monthly cost formula, with a worked example

**Monthly cost equals input tokens times the input rate, plus output tokens times the output rate, all divided by one million. Multiply tokens per request by requests per month first. The example below is illustrative: 3,000 support emails a month, 1,500 input tokens and 300 output tokens each.**

The formula:

`monthly cost = (requests x input tokens x input rate + requests x output tokens x output rate) / 1,000,000`

### Illustrative task: first-draft replies to support emails

These numbers are assumptions, not a benchmark. Suppose a small business sends each incoming email to Claude with a 1,000-token instruction block and a 500-token email, and gets a 300-token draft reply.

- Input: 3,000 x 1,500 = 4.5 million tokens
- Output: 3,000 x 300 = 0.9 million tokens

| Model | Input cost | Output cost | Monthly total |
|---|---|---|---|
| Sonnet 5.5 | 4.5 x $2 = $9.00 | 0.9 x $10 = $9.00 | $18.00 |
| Haiku 4.5 | 4.5 x $1 = $4.50 | 0.9 x $5 = $4.50 | $9.00 |

Notice that output is half the bill even though it is only a fifth of the tokens. Cutting a 300-token reply to 200 tokens saves more than trimming the same 100 tokens from the prompt.

### Compare the bill to the labor it replaces

Again illustrative: if each draft saves 1 minute of a $25-per-hour loaded wage, 3,000 emails save 50 hours, or $1,250. Against an $18 API line, the token bill is not the deciding number. Work out your own loaded rate with our guide to [fully loaded labor rate](/blog/fully-loaded-labor-rate/), then compare the result with [cost per resolved contact in customer service outsourcing](/blog/customer-service-outsourcing-pricing/).

## What cache writes and cache hits change

**Cache hits cost $0.10 per MTok, far below the $2 Sonnet input rate, while a cache write costs more than plain input: $2.50 for a 5-minute write and $4 for a 1-hour write on Sonnet 5.5. Caching pays off only when the same prompt prefix repeats often enough.**

Take the support example. Assume, illustratively, that the 1,000-token instruction block is cached and read on every request, and that it is written 100 times in the month.

| Sonnet 5.5 line | Tokens | Rate | Cost |
|---|---|---|---|
| Cache hits | 3.0 million | $0.10 | $0.30 |
| Uncached email text | 1.5 million | $2 | $3.00 |
| Cache writes (5 minute) | 0.1 million | $2.50 | $0.25 |
| Output | 0.9 million | $10 | $9.00 |
| **Total** | | | **$12.55** |

The same assumptions on Haiku 4.5 give $0.30 for hits, $1.50 for uncached text, $0.125 for writes and $4.50 for output, about $6.43. Caching trimmed the input line from $9.00 to $3.55 on Sonnet, but output stayed the same. Caching lowers the repeated part of your bill only. It does not touch the output meter.

This article stays at the rate level. How long a cache lasts and how batch discounts work are separate topics, so read Anthropic's documentation before you build around them.

## When this estimate misleads you

**The token bill can be a small line in an AI project. This estimate leaves out build time, error review, retries, longer inputs than you planned, and prices for models not listed here. Treat it as a floor for the API line only, never a total project cost.**

Real traffic is messier than a clean average. Long email threads, attached documents and retries can push input well past 1,500 tokens. A cheaper model that needs more human fixes can cost more overall. For a fuller view of everything around the API line, read [what drives AI agent cost](/blog/ai-agent-cost/).

Build your own estimate in order:

1. Count requests per month from last month's real volume.
2. Measure average input and output tokens from a sample of 20 real items.
3. Multiply by the input and output rates for the model you will use.
4. Add cache lines only if the same instructions repeat on most requests.
5. Add a 30 percent buffer for retries and long outliers (an assumption, so adjust it).
6. Compare the total with the hours or revenue the task returns.

## Frequently Asked Questions

### How much does the Claude API cost?

It depends on tokens used. On the 2026-11-25 published rates, Sonnet 5.5 costs $2 per million input tokens and $10 per million output tokens. Haiku 4.5 costs $1 and $5. Your monthly bill is volume times those rates.

### What is an MTok?

MTok means million tokens. Anthropic's example reads the same way: $5 / MTok is $5 for every million tokens. Divide your token count by one million, then multiply by the rate.

### What is the difference between a cache write and a cache hit?

A cache write stores input for reuse and costs more than plain input. A cache hit reads that stored input back and costs $0.10 per MTok on both models listed here. Hits only help when the same content repeats.

### Is Haiku 4.5 always cheaper than Sonnet 5.5?

Per token, yes: its published input and output rates are half of Sonnet's here. Total cost also depends on retries and human review, which a lower per-token price does not cover.

### Will these prices stay the same?

Not necessarily. These are the published prices on 2026-11-25. Recheck Anthropic's pricing page before you commit to a budget.

[AI automation ROI calculator](/calculator/)
