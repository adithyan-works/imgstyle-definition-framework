# Prompt Template

Base structure for image generation prompts.

---

## Core Principle

> **Describe the scene, don't just list keywords.**
> The model's core strength is its deep language understanding. A narrative, descriptive paragraph will almost always produce a better, more coherent image than a simple list of disconnected words.

---

## Prompt Structure

### Basic Template

```
A [STYLE REFERENCE] illustration of [SUBJECT DESCRIPTION].

[VISUAL CHARACTERISTICS]: The image uses [line work description], with [color approach]. [Shape/form description].

[COMPOSITION]: [Layout description] with [spacing/density description] on a [background description].

[CHARACTERS - if applicable]: [Character description including proportions, features, clothing, pose].

[MOOD]: The overall feeling is [mood adjectives].

Do not include: [list of things to avoid].
```

---

## Placeholder Definitions

### [STYLE REFERENCE]
A known style the AI can anchor to:
- "modern editorial"
- "Google Workspace blog style"
- "minimal line art"
- "children's book illustration"
- "technical diagram"
- "flat vector"

### [SUBJECT DESCRIPTION]
What the image shows:
- Keep it clear and simple for tests
- Add complexity only for final outputs

### [VISUAL CHARACTERISTICS]
Technical details about the style:
- Line work: color, weight, quality
- Color: palette, saturation, application
- Shapes: rounded/sharp, organic/geometric

### [COMPOSITION]
How elements are arranged:
- Layout: centered, asymmetric, grid
- Density: sparse, balanced, dense
- Whitespace: generous, tight

### [CHARACTERS]
If humans are in the image:
- Proportions: realistic, stylized
- Features: detailed face, minimal face
- Clothing: colors, style
- Pose: what they're doing

### [MOOD]
Emotional quality:
- Use 2-4 specific adjectives
- "Warm, professional, approachable"
- "Clean, minimal, modern"

### [THINGS TO AVOID]
Critical exclusions:
- Be explicit
- Repeat important avoids
- Use "never" and "absolutely no" for emphasis

---

## Example: Editorial Illustration

```
A modern editorial illustration in the Google Workspace / Slack blog style showing an IT administrator reviewing a dashboard on their computer.

The image uses clean vector lines in warm brown (#2d201d), never pure black. Colors are flat fills inside shapes - no gradients, no textures. The palette is limited: warm beige background (#f7f5f2), muted blue accent (#72a5cf), and subtle green for positive indicators (#618d57).

The composition is balanced with generous whitespace. A single human figure is positioned to the left, with the dashboard taking up the right portion of the frame.

The character has simplified proportions with minimal facial features - small dots for eyes, no detailed expressions. Clothing is flat-colored: blue shirt (#72a5cf), gray pants (#7b7481). The pose is natural and engaged - sitting, looking at the screen.

The overall feeling is warm, professional, clean, and approachable.

Do not include: pure black lines, drop shadows, gradients, complex textures, harsh contrast, 3D effects, or overly detailed faces.
```

---

## Tips for Effective Prompts

### DO:
- Use specific hex codes for colors
- Reference known styles the AI understands
- Describe what you WANT, not just what to avoid
- Keep sentences clear and direct
- Include human characters for warmth

### DON'T:
- List disconnected keywords
- Use vague terms like "nice" or "good"
- Over-complicate with too many instructions
- Forget to specify important details
- Assume the AI knows your preferences

---

## API Configuration

Include these settings when calling the image API:

```
aspect_ratio: [Match your use case - 16:9, 1:1, 4:3, etc.]
output_format: "image/png" [or jpeg, webp]
number_of_images: 1 [for testing, more for final]
```

---

## Iteration Notes

When refining prompts:

1. Change ONE thing at a time
2. Document what you changed
3. Compare results to previous
4. Keep what works, discard what doesn't
