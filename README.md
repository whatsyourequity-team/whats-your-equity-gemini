# What's Your Equity? for Gemini CLI

Live HELOC rates, home value estimates and home equity math inside Gemini CLI, from [What's Your Equity?](https://whatsyourequity.com).

## Install

```
gemini extensions install https://github.com/whatsyourequity-team/whats-your-equity-gemini
```

## What it does

Connects Gemini to the public, read-only What's Your Equity MCP server at `https://whatsyourequity.com/mcp`. No sign-in and no API key.

Nine read-only tools:

- `get_live_heloc_rates`: dated HELOC quotes from a licensed lender's current rate sheet
- `get_home_valuation`: index-based home value estimate (not an appraisal)
- `calculate_home_equity`: equity and borrowing room
- `calculate_heloc_payment`: draw and repayment payments, with rate-change scenarios
- `compare_heloc_offers`: compare an offer you already have
- `compare_heloc_vs_refinance`: HELOC vs cash-out refinance
- `get_state_product_availability`: what is offered in your state
- `generate_home_intelligence_report`: one-page home equity report
- `get_home_equity_market_intelligence`: market data from FHFA and Census

## Try it

- "What are HELOC rates in Texas for a $250,000 line?"
- "My home is worth $900,000 and I owe $400,000. How much equity can I borrow?"
- "My credit union offered 7.19% with $2,500 closing costs on $250,000. How does that compare?"

## Disclosures

What's Your Equity is a branch of C2 Financial Corporation, NMLS #135622. Estimates are not offers or appraisals. Rates are variable, subject to credit approval and can change daily. Equal Housing Opportunity.

[Privacy](https://whatsyourequity.com/privacy) · [Terms](https://whatsyourequity.com/terms)
