---
name: pm-measure-usage
description: Measure how a product feature is used with a visit, activate, return funnel. Use when asked how a feature is doing or why it isn't getting engagement.
---

# Measure Usage

Measure each feature as a funnel:

1. **Visit**: the user saw the feature. For features embedded in a page, use an exposure event, not a page view.
2. **Activate**: the user got value from the feature. A click doesn't count.
3. **Return**: the user used the feature again within its natural cycle. A repeat page visit doesn't count.

## Diagnose drops with Fogg (B = MAP)

A behavior happens only when Motivation, Ability, and a Prompt all occur together. Check them in this order:

- **Low visits**: missing prompt. Users don't find the feature.
- **Low activation**: low ability or low motivation. Using it is too hard, or the value isn't clear.
- **Low return**: missing recurring prompt, or the first use wasn't worth repeating.
