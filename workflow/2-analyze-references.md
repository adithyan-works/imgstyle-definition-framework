# Phase 2: Analyze References

Systematic extraction of visual characteristics from reference images.

---

## Analysis Process

For EACH reference image, extract the following characteristics.

Use the template in `templates/analysis-template.md` for each image.

---

## What to Analyze

### 1. Line Work

| Attribute | What to Look For |
|-----------|------------------|
| **Color** | Black? Brown? Colored? What hex approximate? |
| **Weight** | Thin, medium, thick? Consistent or varied? |
| **Quality** | Clean vector? Sketchy? Hand-drawn feel? |
| **Presence** | Strong outlines? Subtle? No outlines? |

### 2. Color

| Attribute | What to Look For |
|-----------|------------------|
| **Palette size** | How many colors? Limited or rich? |
| **Saturation** | Muted? Vibrant? Pastel? |
| **Temperature** | Warm (reds, oranges, browns)? Cool (blues, greens)? |
| **Application** | Flat fills? Gradients? Textured? |
| **Relationship** | Colors inside shapes? As accents? As backgrounds? |

### 3. Shapes & Forms

| Attribute | What to Look For |
|-----------|------------------|
| **Edges** | Rounded? Sharp? Mixed? |
| **Geometry** | Organic? Geometric? Hybrid? |
| **Complexity** | Simple shapes? Detailed? |
| **Consistency** | Same shape language throughout? |

### 4. Composition

| Attribute | What to Look For |
|-----------|------------------|
| **Layout** | Centered? Asymmetric? Grid-based? |
| **Density** | Sparse? Balanced? Dense/busy? |
| **Whitespace** | Generous? Tight? None? |
| **Focal point** | Clear hierarchy? Multiple focuses? |

### 5. Characters (if present)

| Attribute | What to Look For |
|-----------|------------------|
| **Proportions** | Realistic? Stylized? Exaggerated? |
| **Faces** | Detailed? Minimal? Dots for eyes? |
| **Poses** | Static? Dynamic? Natural? |
| **Clothing** | How rendered? What colors? |

### 6. Texture & Effects

| Attribute | What to Look For |
|-----------|------------------|
| **Texture** | Flat? Paper grain? Noise? |
| **Shadows** | None? Drop shadows? Soft shadows? |
| **Depth** | Flat 2D? Layered? Isometric? 3D? |
| **Special effects** | Gradients? Glows? Patterns? |

### 7. Mood & Feel

| Attribute | What to Look For |
|-----------|------------------|
| **Adjectives** | What 3-5 words describe this? |
| **Tone** | Professional? Playful? Serious? Warm? |
| **Energy** | Calm? Dynamic? Energetic? Peaceful? |

---

## Cross-Reference Analysis

After analyzing each image individually, identify:

### Patterns (Present in ALL images)
These are NON-NEGOTIABLES for the style.

| Pattern | Observation |
|---------|-------------|
| Line work | "All images use [X]" |
| Color approach | "All images have [X]" |
| Shape language | "All images show [X]" |
| ... | ... |

### Variables (Differ between images)
These can FLEX depending on content.

| Variable | Range |
|----------|-------|
| Color count | "Ranges from X to Y" |
| Complexity | "Simple to detailed" |
| ... | ... |

### Unique Elements
Things that appear in only one image - may or may not be important.

---

## Output of This Phase

Create a summary:

```
## Style Analysis: [Style Name]

### Non-Negotiables (Must Have)
- [Pattern 1]
- [Pattern 2]
- [Pattern 3]

### Variables (Can Flex)
- [Variable 1]: Range from X to Y
- [Variable 2]: Range from X to Y

### Brand Constraints (If Any)
- [Constraint 1]
- [Constraint 2]

### Reference Description
[2-3 sentence description of what this style looks like, written as if describing to someone who can't see the images]
```

---

## Transition to Phase 3

Once analysis is complete, say:
> "I've analyzed all [X] reference images. Here's what I found: [summary]. Now I'll generate a test prompt based on this analysis and run it through the image API."

Then proceed to `workflow/3-generate-test-prompt.md`
