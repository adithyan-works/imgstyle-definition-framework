# Phase 4: Compare Output

Systematically compare generated output to reference images.

---

## Comparison Process

Use `templates/comparison-rubric.md` to score the output.

---

## Side-by-Side Comparison

For each characteristic, compare:

| Characteristic | Reference | Output | Match? |
|----------------|-----------|--------|--------|
| Line color | [What reference has] | [What output has] | ✓ / ✗ |
| Line weight | [What reference has] | [What output has] | ✓ / ✗ |
| Fill approach | [What reference has] | [What output has] | ✓ / ✗ |
| Color palette | [What reference has] | [What output has] | ✓ / ✗ |
| Color saturation | [What reference has] | [What output has] | ✓ / ✗ |
| Background | [What reference has] | [What output has] | ✓ / ✗ |
| Shape language | [What reference has] | [What output has] | ✓ / ✗ |
| Composition | [What reference has] | [What output has] | ✓ / ✗ |
| Character style | [What reference has] | [What output has] | ✓ / ✗ |
| Texture/effects | [What reference has] | [What output has] | ✓ / ✗ |
| Mood/feel | [What reference has] | [What output has] | ✓ / ✗ |

---

## Scoring

Count matches vs mismatches:

| Score | Meaning | Action |
|-------|---------|--------|
| 9-11 / 11 | Excellent match | Minor tweaks, close to lock-in |
| 6-8 / 11 | Partial match | Identify gaps, refine prompt |
| 3-5 / 11 | Poor match | Major revision needed |
| 0-2 / 11 | No match | Restart with different approach |

---

## Identify Specific Gaps

For each MISMATCH, document:

### Gap Analysis Template

```
**Gap #[X]: [Characteristic]**
- Reference shows: [What the reference has]
- Output shows: [What the output has]
- Severity: [Critical / Important / Minor]
- Likely cause: [Why the prompt failed to produce this]
- Fix hypothesis: [What to change in the prompt]
```

### Common Gaps and Causes

| Gap | Common Cause | Typical Fix |
|-----|--------------|-------------|
| Wrong line color | Didn't specify, or AI defaulted | Explicitly state line color with hex |
| Fills vs outlines | Ambiguous description | Say "flat fills inside shapes" or "outline only" |
| Wrong colors | AI interpreted loosely | Provide specific hex codes |
| Too complex | Over-described | Simplify, focus on key elements |
| Too simple | Under-described | Add more detail about what you want |
| Wrong mood | Adjectives not clear | Use more specific mood words |
| Shadows present | Didn't say to avoid | Add to "do not include" list |
| Wrong style family | Reference style unclear | Add explicit style reference (e.g., "Google Workspace style") |

---

## Get User Feedback

After your analysis, ask the user:

> "Here's my comparison. I scored it [X/11]. The main gaps I see are:
> 1. [Gap 1]
> 2. [Gap 2]
> 3. [Gap 3]
>
> Do you agree? Is there anything else that doesn't match that I missed?"

**Listen to their feedback.** They may notice things you didn't.

---

## Decision Point

Based on score and feedback:

### If Score ≥ 9/11 and User Happy
→ Proceed to Phase 6 (Lock In)

### If Score 6-8/11 or Minor Gaps
→ Proceed to Phase 5 (Refine)

### If Score ≤ 5/11 or Major Gaps
→ Proceed to Phase 5 (Refine) with significant changes

### If User Says "This is completely wrong"
→ Return to Phase 2, re-analyze with fresh perspective
→ Or ask user to clarify what they want differently

---

## Output of This Phase

- Comparison table completed
- Score assigned
- Gaps identified with severity
- User feedback incorporated
- Decision on next step

---

## Transition

**If refining:**
> "I've identified [X] gaps to fix. Let me adjust the prompt and generate a new test."
> Proceed to `workflow/5-refine-iterate.md`

**If locking in:**
> "This looks like a strong match. Let me document this as your locked-in style."
> Proceed to `workflow/6-lock-in-style.md`
