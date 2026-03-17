# Phase 5: Refine and Iterate

Adjust the prompt based on gaps, regenerate, and compare again.

---

## The Iteration Loop

```
┌─────────────────────────────────────────┐
│ Identify Gaps (from Phase 4)           │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│ Adjust Prompt (fix specific issues)     │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│ Regenerate Image                        │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│ Compare Again                           │
└─────────────────────────────────────────┘
                    ↓
          Match? ──────────────────┐
            │                      │
           NO                     YES
            │                      │
            ↓                      ↓
    [Loop back to top]      [Proceed to Phase 6]
```

---

## Refinement Strategies

### Strategy 1: Fix One Gap at a Time

**When to use:** Score 6-8/11, only a few gaps

Change ONE thing in the prompt, regenerate, see if it fixed the issue. This isolates what works.

### Strategy 2: Rewrite Key Sections

**When to use:** Score 3-5/11, multiple related gaps

If several gaps relate to the same thing (e.g., all color-related), rewrite that entire section of the prompt.

### Strategy 3: Add Explicit Style Reference

**When to use:** Output is in wrong style family entirely

Add a direct reference to a known style:
- "in the style of Google Workspace blog illustrations"
- "like Slack's editorial illustrations"
- "similar to Notion's minimal line art"

### Strategy 4: Strengthen Avoids

**When to use:** Output has things you don't want

Make the "do not include" section more explicit:
- Instead of "no shadows" → "absolutely no drop shadows, no shading, completely flat"
- Instead of "no black" → "never use pure black (#000000), only warm brown (#2d201d)"

### Strategy 5: Simplify

**When to use:** Output is chaotic or inconsistent

The prompt may be too complex. Remove instructions, focus on essentials only.

### Strategy 6: Add Specificity

**When to use:** Output is too generic

Add concrete details:
- Specific hex colors instead of color names
- Exact counts ("3-4 elements, not more")
- Explicit measurements or ratios

---

## Prompt Adjustment Template

For each gap, document your change:

```
**Gap:** [What was wrong]
**Original prompt section:** "[What the prompt said]"
**New prompt section:** "[What you changed it to]"
**Reasoning:** [Why you think this will fix it]
```

---

## Tracking Iterations

Keep a log:

| Iteration | Changes Made | Result | Score |
|-----------|--------------|--------|-------|
| 1 | Initial prompt | [Brief description] | X/11 |
| 2 | Fixed line color, added style ref | [Brief description] | X/11 |
| 3 | Simplified, stronger avoids | [Brief description] | X/11 |
| ... | ... | ... | ... |

---

## When to Stop Iterating

### Stop and Lock In When:
- Score ≥ 9/11
- User says "this is good enough"
- Output captures the essence even if not perfect

### Stop and Reassess When:
- 5+ iterations with no improvement
- Score stuck below 6/11
- Changes make it worse

**If stuck, consider:**
1. Going back to Phase 1 - maybe references aren't clear enough
2. Asking user for more/different references
3. Trying a completely different prompt approach
4. Accepting that this exact style may be hard for the AI to replicate

---

## Common Refinement Patterns

### Pattern: AI Uses Black Lines Despite Instructions

**Try:**
```
Original: "Use warm brown lines"
Refined: "All line work must be warm brown (#2d201d). NEVER use pure black (#000000) for any lines or outlines."
```

### Pattern: AI Adds Unwanted Effects

**Try:**
```
Original: "Simple, flat style"
Refined: "Completely flat style with no shadows, no gradients, no textures, no 3D effects, no glows, no outlines shadows."
```

### Pattern: Colors Are Wrong

**Try:**
```
Original: "Muted blue and green accents"
Refined: "Accent colors limited to: muted blue (#72a5cf) and sage green (#618d57). No other colors except the beige background (#f7f5f2) and brown lines (#2d201d)."
```

### Pattern: Style Feels Wrong Despite Correct Elements

**Try:**
Adding an explicit style reference:
```
"A modern editorial illustration in the style of Google Workspace / Slack blog illustrations..."
```

---

## Output of This Phase

- Refined prompt documented
- New test image generated
- Comparison updated
- Either:
  - Ready to lock in (proceed to Phase 6)
  - Need another iteration (loop back)

---

## Transition to Phase 6

When output matches reference:
> "This iteration looks good - score [X/11] and the key characteristics match. Ready to lock this in as your '[style-name]' style?"

If user confirms, proceed to `workflow/6-lock-in-style.md`
