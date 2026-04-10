---
name: fengniao-search-github
description: Query China company information including registration, shareholders, executives, judicial records, and business risk data via Fengniao (Riskbird) API.
---

# Fengniao China Company Search | 风鸟企业查询

## When to Use This Skill

Use when the user needs to look up Chinese company information, verify a business partner, screen suppliers, or conduct due diligence on a company operating in China.

## What This Skill Does

Queries structured data from Fengniao (Riskbird), a China company intelligence platform, covering:

- Basic registration info: legal representative, registered capital, incorporation date, address, business scope
- Shareholders and equity structure
- Senior executives: directors, supervisors, legal reps
- External investments
- Business registration changes
- Court enforcement (被执行人)
- Dishonest persons subject to enforcement (失信被执行人)
- High-consumption restrictions (限制高消费)
- Abnormal business operations (经营异常)
- Serious violations (严重违法)
- Administrative penalties (行政处罚)
- Full due diligence report generation

Built-in public API key included — no configuration required. Optional private key via `FN_API_KEY` env variable.

## How to Use

### Basic Usage

```
帮我查一下腾讯的股东和对外投资
Check this company's background before we sign a contract
Do a supplier risk check on this business
帮我做比亚迪的企业尽调报告
```

### Advanced Usage

```bash
# Discover available tools
node scripts/tool.mjs discover 企业基本信息

# Search for a company
node scripts/tool.mjs call biz_fuzzy_search --params '{key:腾讯}'

# Query a specific dimension using entid
node scripts/tool.mjs call biz_shareholders --params '{entid:AerjZTfkSh0}'
```

## Example

> 用户: 我要跟这家供应商签合同，帮我查一下背景和风险
> Claude: 好的，我会通过风鸟查询该企业的工商信息、司法记录和风险数据...

## Tips

- Supports both company full name and abbreviation as search input
- If the name is ambiguous (e.g. a common abbreviation), Claude will ask for confirmation before querying
- Public API key has a daily quota of 1000 calls; check https://www.riskbird.com/skills for real-time quota

## Common Use Cases

- Pre-contract partner background check
- Supplier onboarding risk screening
- Investment due diligence
- Customer risk identification
- Legal representative and shareholder lookup
