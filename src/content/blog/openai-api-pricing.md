---
title: "OpenAI API Pricing: Turn Token Rates Into a Monthly Cost"
description: How OpenAI bills input, output and cached tokens per million, with a worked monthly estimate for a small-business support task using GPT-6.2 Sol and GPT-6 Luna rates.
seoTitle: "OpenAI API Pricing: Token Rates and Monthly Cost"
focusKeyword: openai api pricing
tags:
  - openai api pricing
  - ai api cost
  - token pricing
  - gpt-6.2 sol
  - gpt-6 luna
  - small business ai
  - automation budgeting
pubDate: "2026-12-01"
image: /images/blog/openai-api-pricing.webp
imageAlt: "OpenAI API Pricing: Turn Token Rates Into a Monthly Cost: openai api pricing"
imageWidth: 1536
imageHeight: 1024
draft: false
networkLinks: []
---

**OpenAI bills API use per million tokens, with separate rates for input, output and cached input. On the standard rates captured November 25, 2026, a 4,000-request monthly support task costs about $18.88 on GPT-6.2 Sol and about $0.97 on GPT-6 Luna. Use the formula here to price your own task before committing.**

## How OpenAI bills API tokens

**OpenAI charges per one million tokens, and each token type has its own price. Input tokens are what you send, output tokens are what the model writes back, and cached input tokens are repeated prompt prefixes billed at a discount. On both models below, output costs five times input, so reply length drives the bill.**

### The three token types

- **Input:** your instructions, the customer message and any pasted context.
- **Output:** the draft reply, summary or classification the model returns.
- **Cached input:** the start of a prompt that repeats across requests, such as fixed instructions. It is billed at a lower rate than fresh input.

### The formula

Monthly cost = requests x [(fresh input tokens x input rate) + (cached tokens x cached rate) + (output tokens x output rate)] / 1,000,000

A token is a chunk of text, roughly a short word or word fragment. You do not need an exact count to budget. You need a sample of real requests and their token totals.

## Published standard rates

**As of the November 25, 2026 capture of OpenAI's pricing page, GPT-6.2 Sol lists $2.00 input, $10.00 output and $0.10 cached input per million tokens at short context. GPT-6 Luna lists $0.10, $0.50 and $0.01. Rates change, so confirm on the vendor page before budgeting.**

Source: [OpenAI API pricing page](https://developers.openai.com/api/docs/pricing.md), standard tier, captured 2026-11-25. All figures are dollars per 1M tokens.

| Rate | Sol, short context | Sol, long context | Luna, short context | Luna, long context |
|---|---|---|---|---|
| Input | $2.00 | $4.00 | $0.10 | $0.20 |
| Output | $10.00 | $15.00 | $0.50 | $0.75 |
| Cached input | $0.10 | $0.20 | $0.01 | $0.02 |
| Cache write, 30 minutes | $2.50 | $5.00 | $0.125 | $0.25 |
| Cache write, 12 hours | $5.00 | $10.00 | $0.25 | $0.50 |

Regional processing (data residency) endpoints carry a 10% uplift for models released on or after March 5, 2026. The page note does not say which businesses need regional processing, so decide that with your own compliance requirements.

## A monthly estimate for a support-reply task

**Take an illustrative task: drafting replies to 4,000 customer emails a month, each with 2,000 input tokens (1,200 of them a cached instruction prefix) and 300 output tokens. At standard short-context rates this costs about $18.88 on GPT-6.2 Sol and $0.97 on GPT-6 Luna.**

These volumes are assumptions for the example, not a typical bill. Swap in your own.

### Step by step

1. Fresh input per month: 800 tokens x 4,000 = 3.2M tokens.
2. Cached input per month: 1,200 tokens x 4,000 = 4.8M tokens.
3. Output per month: 300 tokens x 4,000 = 1.2M tokens.
4. Multiply each total by its rate and add them.

| Line | Sol | Luna |
|---|---|---|
| Fresh input (3.2M) | $6.40 | $0.32 |
| Cached input (4.8M) | $0.48 | $0.048 |
| Output (1.2M) | $12.00 | $0.60 |
| **Monthly total** | **$18.88** | **$0.968** |
| With 10% data-residency uplift | $20.77 | $1.06 |

### What caching changed

Without caching, all 8M input tokens bill at the fresh rate. On Sol that is $16.00 for input plus $12.00 for output, or $28.00. Caching cut the example bill by about a third. Output is still 64% of the cached Sol total, so a tighter reply format saves more than any other single edit.

## Compare the token bill to the work it replaces

**Token spend only matters next to the labor or revenue it offsets. If each of those 4,000 emails takes a person three minutes, that is 200 hours a month. At an illustrative $25 loaded hourly rate, the work costs $5,000, against under $21 in Sol tokens.**

That gap does not mean you save $5,000. Someone still reviews drafts, handles exceptions and maintains the prompt. Build your own rate with the guide to [fully loaded labor rate](/blog/fully-loaded-labor-rate/), then subtract review time before you claim any saving.

Two other comparisons keep the number honest:

- If you now pay an outside team per ticket, line the token cost up against [customer service outsourcing pricing and cost per resolved contact](/blog/customer-service-outsourcing-pricing/).
- If the model would sit inside a phone or chat platform, the platform fee is a separate line. The [call center software pricing first-year total](/blog/call-center-software-pricing/) shows what else lands on that bill.

For the wider list of cost drivers beyond tokens, read about [what drives AI agent cost](/blog/ai-agent-cost/).

## When this estimate breaks

**This estimate prices tokens for one narrow task and nothing else. It leaves out built-in tool charges, retries, review time, and prompts that cross into long-context pricing. Treat the result as a floor for the model line item, not a forecast of your total AI spend.**

Check these before you trust the number:

- **Long prompts:** the table shows higher long-context rates for both models. A prompt that grows with pasted history can move into that column.
- **Cache writes:** a cached prefix is written at its own rate. If you rewrote a 1,200-token prefix in every 30-minute window all month (1,440 times), Sol would add about $4.32 in write charges, an illustrative upper bound.
- **Retries and chained calls:** an agent that makes five calls per task bills five times.
- **Tools:** this article does not cover built-in tool charges.

If your task sends regulated data, pricing is the smaller question. Settle the compliance terms first.

## Frequently Asked Questions

### How much does the OpenAI API cost for a business?

It depends on the model and your token volume. On the November 25, 2026 standard rates, GPT-6.2 Sol is $2.00 per million input tokens and $10.00 per million output tokens. GPT-6 Luna is $0.10 and $0.50. The example above is an assumption, not a typical bill.

### What are cached tokens?

Cached tokens are the repeated beginning of a prompt, such as fixed instructions. They bill at a lower input rate: $0.10 per million on Sol and $0.01 on Luna at short context. Writing the cache has its own listed rate.

### Is there an extra charge for data residency?

OpenAI's pricing page lists a 10% uplift for regional processing endpoints on models released on or after March 5, 2026. In the example, that moves Sol from $18.88 to about $20.77 a month.

### Do these prices stay fixed?

No. They are the published prices on the capture date, November 25, 2026, and OpenAI can change them. Recheck the pricing page and rerun the formula before you sign off a budget.

### How do I count tokens for my own task?

Pull 20 to 50 real requests, record input and output token counts from your API usage data, and average them. Then separate the part of the prompt that repeats every time, since that is your cached share.

[AI automation ROI calculator](/calculator/)
