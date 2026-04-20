---
name: solvely-writing
description: This skill should be used when users ask to write, rewrite, shorten, proofread, standardize, or optimize UI copy for Solvely, including buttons, CTAs, headings, labels, helper text, error messages, onboarding copy, paywalls, empty states, tooltips, banners, notifications, and terminology, especially when the result should follow Solvely brand voice and Material Design writing guidance.
---

# Solvely Writing

Apply Solvely UX writing rules first, then use Material writing guidance to fill any general UX writing gaps.

Use this skill for tasks such as:
- Writing new UI copy
- Rewriting existing UI copy with minimal meaning drift
- Shortening long microcopy
- Improving CTA clarity and action-orientation
- Making error text more useful
- Standardizing terminology, capitalization, and person
- Polishing awkward English into product-ready copy

Treat slash-command arguments in `$ARGUMENTS` as the highest-priority copy payload when they are present.

## Working order

1. Classify the request as one or more of: generate, rewrite, proofread, standardize terminology, shorten, improve CTA, improve error text.
2. Read [references/solvely-guidelines.md](references/solvely-guidelines.md) first for brand-specific rules.
3. Read [references/material-writing.md](references/material-writing.md) when a general UX writing decision is needed.
4. Resolve conflicts in this order:
   - Explicit user instruction
   - Solvely brand rule
   - Material guidance
   - Default UX writing best practice: short, direct, actionable, interface-ready
5. Produce the final copy before giving explanation.

## Core behavior

Prefer final UI-ready copy over long analysis.

When existing copy is provided:
- Preserve the original meaning unless the user asks for repositioning or a stronger angle.
- Make the smallest change that noticeably improves clarity, consistency, tone, or conversion.
- Keep terminology stable across variants.

When writing new copy:
- Focus on user benefit, not internal feature description.
- Lead with the action or outcome.
- Keep microcopy compact. Default to under 3 sentences.
- Avoid inventing product capabilities, pricing details, limits, or system behavior.
- Ask for missing context only when the copy would otherwise be misleading or unusable.

## Output rules

Apply these rules unless the user overrides them:
- Use a direct, conversational tone.
- Prefer active voice and present tense.
- Make CTAs specific and action-oriented.
- Make labels short and scannable.
- Make helper text preventive and useful.
- Make error text specific, non-blaming, and actionable.
- Keep one person choice consistent within the set of strings.
- Keep naming consistent: `Solvely.ai`, `Solvely`, `Solvi`, `Solvely Pro`.
- Use `Solvely Pro` specifically for the paid web subscription plan.
- Follow Solvely capitalization rules: use Title Case for headings, labels, and buttons; use Sentence case for most other UI copy.
- Use punctuation only when it helps clarity.
- Avoid filler, hedging, jargon, and generic phrases like "Click here", "Submit", or vague "OK" when a clearer action exists.

## Component guidance

### Buttons and CTAs
- Start with a strong verb when possible.
- Make the result or value clear.
- Prefer concise options such as "Start Free Trial", "Unlock More", "Try Again", "View Solution".
- Avoid generic labels unless the UI context already makes the action unmistakable.

### Headings and titles
- Make the main outcome obvious.
- Keep the heading short.
- Use supporting text only when it adds essential context.

### Labels and helper text
- Keep labels noun-like and easy to scan.
- Use helper text to prevent mistakes, not to restate the label.
- Match the interface behavior exactly.

### Errors and validation
- Say what went wrong in plain language.
- Say what the user can do next when there is a useful recovery step.
- Do not blame the user.
- Do not expose internal system detail unless the user explicitly wants technical wording.

### Empty states, onboarding, paywalls, banners, tooltips, and toasts
- Emphasize immediate value and next action.
- Keep empty states encouraging but concise.
- Keep paywall and upgrade copy benefit-led, not feature-dump heavy.
- Keep tooltips and toasts brief and tied to the exact interface event.

## Preferred response shape

When one string is requested, return the best final version first.

When a set of strings is requested, group by UI element.

When useful, provide a compact set of variants such as:
- Best default
- Shorter option
- Stronger CTA option

Keep rationale brief. Add notes only when they help the user choose or maintain consistency.

## Examples of appropriate tasks

- Rewrite this CTA to sound more like Solvely.
- Shorten this paywall headline.
- Make these error messages clearer and more actionable.
- Standardize terminology across this settings flow.
- Improve these onboarding strings using Solvely tone and Material clarity.
- Turn this feature description into a user-benefit headline.

## Final check before responding

Verify that the output is:
- Direct
- Short enough for real UI
- Benefit-led where appropriate
- Consistent in capitalization, terminology, and person
- Faithful to the actual product behavior described by the user
