# Style Definition Framework

A reusable framework for defining, testing, and locking in visual styles for AI image generation.

---

## What This Framework Does

Takes your reference images → Tests prompts with your AI tool → Iterates until output matches reference → Locks in a working style definition you can reuse.

---

## Quick Start

1. Upload 3-5 reference images (the style you want to replicate)
2. Say: **"I want to define a new style using the style-definition-framework"**
3. Follow the workflow (I'll guide you through each step)
4. End result: A locked-in style definition saved in `/styles/`

---

## The Workflow

```
┌─────────────────────────────────────────────────────────────────┐
│ PHASE 1: GATHER                                                 │
│ You upload 3-5 reference images                                 │
│ You tell me any constraints (brand colors, etc.)                │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│ PHASE 2: ANALYZE                                                │
│ I analyze each reference image systematically                   │
│ I identify patterns across images                               │
│ I ask clarifying questions                                      │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│ PHASE 3: GENERATE TEST PROMPT                                   │
│ I create an initial prompt based on analysis                    │
│ I call the image generation API                                 │
│ I show you the output                                           │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│ PHASE 4: COMPARE                                                │
│ I compare output to your reference images                       │
│ I identify gaps (what matched, what didn't)                     │
│ I ask you: "Does this match? What's different?"                 │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│ PHASE 5: REFINE                                                 │
│ Based on gaps, I adjust the prompt                              │
│ I regenerate and compare again                                  │
│ Repeat until output matches reference                           │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│ PHASE 6: LOCK IN                                                │
│ I document the WORKING prompt structure                         │
│ I save the style definition to /styles/                         │
│ You can now use this style for any content                      │
└─────────────────────────────────────────────────────────────────┘
```

---

## Commands

| Command | What It Does |
|---------|--------------|
| "Define a new style" | Start the full workflow from Phase 1 |
| "Redefine the current style" | Restart from Phase 3 with new approach |
| "Compare this output" | Jump to Phase 4 with a generated image |
| "Use [style-name] for this" | Apply a locked-in style to new content |
| "List my styles" | Show all styles saved in /styles/ |
| "Show style [name]" | Display a specific style definition |

---

## File Structure

```
style-definition-framework/
├── SKILL.md                      ← You are here
├── workflow/
│   ├── 1-gather-references.md    # How to collect references
│   ├── 2-analyze-references.md   # Systematic analysis template
│   ├── 3-generate-test-prompt.md # Create and test prompts
│   ├── 4-compare-output.md       # Score output vs reference
│   ├── 5-refine-iterate.md       # Identify gaps and adjust
│   └── 6-lock-in-style.md        # Finalize and save
├── templates/
│   ├── analysis-template.md      # Blank analysis form
│   ├── prompt-template.md        # Base prompt structure
│   ├── comparison-rubric.md      # Scoring criteria
│   └── style-definition.md       # Final style doc format
├── styles/                       # Saved style definitions
│   └── (your styles go here)
└── examples/
    └── stitchflow-editorial.md   # Real example from testing
```

---

## Requirements

- **Image generation API** configured (Gemini/Imagen, Midjourney, DALL-E, etc.)
- **Reference images** for the style you want
- **Your feedback** during the compare/refine loop

---

## For Claude: Execution Instructions

When user wants to define a style:

1. **Read** `workflow/1-gather-references.md` → Guide user to upload references
2. **Read** `workflow/2-analyze-references.md` → Analyze each image systematically
3. **Read** `workflow/3-generate-test-prompt.md` → Create and run test prompt
4. **Read** `workflow/4-compare-output.md` → Compare output to references
5. **Read** `workflow/5-refine-iterate.md` → Adjust based on gaps
6. **Read** `workflow/6-lock-in-style.md` → Save final style definition

**Critical**: The goal is a WORKING prompt, not a theoretical analysis. Test, compare, refine until output matches reference.

---

*Style Definition Framework v1.0*
