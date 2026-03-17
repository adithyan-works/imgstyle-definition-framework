# Comparison Rubric

Scoring criteria for comparing generated output to reference images.

---

## Quick Score

| Score | Rating | Meaning |
|-------|--------|---------|
| 10-11 | Excellent | Nearly identical to reference |
| 8-9 | Good | Captures the style, minor differences |
| 6-7 | Partial | Some elements match, notable gaps |
| 4-5 | Weak | Few elements match, major gaps |
| 1-3 | Poor | Does not match reference style |

---

## Detailed Comparison Table

Fill this out for each comparison:

### Output: [Iteration #]

| # | Characteristic | Reference | Output | Match | Notes |
|---|----------------|-----------|--------|-------|-------|
| 1 | Line color | | | ☐ | |
| 2 | Line weight | | | ☐ | |
| 3 | Line quality | | | ☐ | |
| 4 | Fill approach | | | ☐ | |
| 5 | Color palette | | | ☐ | |
| 6 | Color saturation | | | ☐ | |
| 7 | Background | | | ☐ | |
| 8 | Shape language | | | ☐ | |
| 9 | Composition/layout | | | ☐ | |
| 10 | Character style (if applicable) | | | ☐ | |
| 11 | Overall mood/feel | | | ☐ | |

**Total matches: ___/11**

---

## Characteristic Details

### 1. Line Color
- **Match:** Same color (within tolerance)
- **Mismatch:** Different color (e.g., black vs brown)

### 2. Line Weight
- **Match:** Similar thickness/weight
- **Mismatch:** Noticeably thicker or thinner

### 3. Line Quality
- **Match:** Same quality (clean vector, sketchy, etc.)
- **Mismatch:** Different quality (smooth vs rough)

### 4. Fill Approach
- **Match:** Same approach (flat fills, gradients, outline only, etc.)
- **Mismatch:** Different approach

### 5. Color Palette
- **Match:** Similar colors used
- **Mismatch:** Different colors

### 6. Color Saturation
- **Match:** Similar saturation level (muted, vibrant, etc.)
- **Mismatch:** Noticeably more/less saturated

### 7. Background
- **Match:** Similar background treatment
- **Mismatch:** Different background

### 8. Shape Language
- **Match:** Similar shapes (rounded, sharp, organic, geometric)
- **Mismatch:** Different shape language

### 9. Composition/Layout
- **Match:** Similar arrangement and density
- **Mismatch:** Different layout or density

### 10. Character Style
- **Match:** Similar character proportions, features, style
- **Mismatch:** Different character treatment
- **N/A:** No characters in reference

### 11. Overall Mood/Feel
- **Match:** Evokes similar feeling
- **Mismatch:** Different emotional quality

---

## Gap Severity Rating

For each mismatch, rate severity:

| Severity | Definition | Action |
|----------|------------|--------|
| **Critical** | Fundamental to the style, must fix | Prioritize in next iteration |
| **Important** | Noticeable, should fix | Address in next iteration |
| **Minor** | Small difference, can accept | Fix if easy, otherwise accept |

---

## Gap Documentation

For each mismatch:

### Gap #[X]: [Characteristic Name]

**Severity:** [Critical / Important / Minor]

**Reference shows:**
[Describe what the reference has]

**Output shows:**
[Describe what the output has]

**Likely cause:**
[Why the prompt might have produced this result]

**Proposed fix:**
[What to change in the prompt]

---

## User Feedback Section

After your analysis, record user feedback:

**User agrees with gaps identified?** Yes / No

**Additional gaps user noticed:**
- 
- 

**User's priority for next iteration:**
- 

**User's overall sentiment:** [Happy / Getting closer / Not right / Completely wrong]

---

## Decision

Based on score and user feedback:

- [ ] **Lock in** (Score ≥ 9 and user happy)
- [ ] **Refine** (Score 6-8 or minor gaps)
- [ ] **Major revision** (Score ≤ 5 or major gaps)
- [ ] **Restart** (Completely wrong direction)

---

## Notes

[Any additional observations, patterns noticed, hypotheses to test]
