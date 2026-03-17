# Phase 6: Lock In Style

Document the WORKING prompt structure and save it for reuse.

---

## What Gets Locked In

Not your analysis. Not your theory. The **WORKING PROMPT** that produced results matching the reference.

---

## Style Definition Document

Create a file in `/styles/[style-name].md` with this structure:

```markdown
# Style: [Style Name]

Locked in: [Date]
Iterations to define: [Number]
Final score: [X/11]

---

## Quick Reference

**One-line description:** [Brief description of the style]

**Use for:** [What kind of content this style is good for]

**Reference styles:** [Known styles this is similar to, e.g., "Google Workspace editorial"]

---

## The Working Prompt Structure

This is the prompt template that produces consistent results:

```
[The actual prompt structure that worked, with [PLACEHOLDERS] for variable content]
```

### Example Prompt

```
[A complete example prompt using this structure]
```

---

## Style Specifications

### Line Work
- Color: [Hex code]
- Weight: [Description]
- Quality: [Description]

### Color Palette
- Background: [Hex code]
- Primary accent: [Hex code]
- Secondary accent: [Hex code]
- Lines/outlines: [Hex code]

### Fills & Shapes
- Fill approach: [Description]
- Shape language: [Description]

### Characters (if applicable)
- Style: [Description]
- Proportions: [Description]
- Clothing colors: [Hex codes]

### Composition
- Layout: [Description]
- Density: [Description]
- Whitespace: [Description]

### Mood
- Adjectives: [3-5 words]

---

## Critical Rules

Things that MUST be in every prompt using this style:

1. [Rule 1]
2. [Rule 2]
3. [Rule 3]

---

## Must Avoid

Things to ALWAYS include in the "do not" section:

1. [Avoid 1]
2. [Avoid 2]
3. [Avoid 3]

---

## API Settings

```
aspect_ratio: [Ratio]
output_format: [Format]
other_settings: [If any]
```

---

## Usage Examples

### Example 1: [Simple subject]
**Content:** [What you want to show]
**Prompt:** [Complete prompt]
**Result:** [Description or link to generated image]

### Example 2: [More complex subject]
**Content:** [What you want to show]
**Prompt:** [Complete prompt]
**Result:** [Description or link to generated image]

---

## Iteration Log

How we got here:

| # | Changes | Score | Notes |
|---|---------|-------|-------|
| 1 | Initial | X/11 | [What was wrong] |
| 2 | [Change] | X/11 | [What improved] |
| ... | ... | ... | ... |
| Final | [Final change] | X/11 | Locked in |

---

## Notes

[Any additional notes about using this style, edge cases, things to watch for]
```

---

## Save Location

Save to: `/styles/[style-name].md`

Use lowercase, hyphens for spaces:
- `editorial-minimal.md`
- `storybook-warm.md`
- `tech-diagram-clean.md`

---

## Confirm with User

After creating the style definition, say:

> "I've locked in the '[style-name]' style and saved it to `/styles/[style-name].md`. 
>
> To use this style in the future, just say: 'Generate an image for [topic] using [style-name] style.'
>
> Want me to show you the saved style definition?"

---

## Using a Locked Style

When user wants to use a saved style:

1. Read the style definition from `/styles/[style-name].md`
2. Take their content/topic
3. Apply the working prompt structure
4. Fill in the placeholders with their specific content
5. Generate the image

**The style definition is the source of truth** - not your memory, not re-analysis of references.

---

## Updating a Style

If user wants to modify a locked style:

1. Load the existing style definition
2. Ask what they want to change
3. Go back to Phase 3 with the modification
4. Test, compare, refine
5. Update the style definition file
6. Note the change in the iteration log

---

## Output of This Phase

- Style definition saved to `/styles/[style-name].md`
- User confirmed
- Ready to use for content generation

---

## Done!

The style is now locked in and reusable.

> "Your '[style-name]' style is ready. What would you like to create with it?"
