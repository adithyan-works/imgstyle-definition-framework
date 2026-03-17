# Phase 3: Generate Test Prompt

Create a prompt based on analysis, then TEST it with the image generation API.

---

## Important Principle

> **"Describe the scene, don't just list keywords. The model's core strength is its deep language understanding. A narrative, descriptive paragraph will almost always produce a better, more coherent image than a simple list of disconnected words."**
> — Google Gemini Documentation

---

## Prompt Structure

Use `templates/prompt-template.md` as the base structure.

The final prompt should be a **descriptive paragraph** that includes:

1. **Style reference** (if a known style exists)
2. **Overall description** of what the image shows
3. **Specific elements** to include
4. **Visual characteristics** (line work, colors, composition)
5. **Mood/feel**
6. **What to avoid** (if critical)

---

## Building the Test Prompt

### Step 1: Choose a Simple Test Subject

Don't test with complex content. Use something simple:

**Good test subjects:**
- "A person working at a desk with a laptop"
- "A simple diagram showing three connected boxes"
- "Two people having a conversation"
- "A single object on a plain background"

**Why simple?** 
Complex subjects introduce variables. If the output fails, you won't know if it's the style prompt or the subject complexity.

### Step 2: Write the Prompt

Combine your analysis into a descriptive paragraph:

```
A [style reference] illustration of [simple test subject]. 

[Visual characteristics]: The image uses [line work description], with [color approach]. [Shape language description]. 

[Composition]: [Layout description] with [spacing/density description].

[Characters if applicable]: [How characters should look].

[Mood]: The overall feeling is [mood adjectives].

[Critical avoids]: Do not include [things to avoid].
```

### Step 3: Set API Parameters

Based on your image generation tool:

**For Gemini/Imagen:**
```python
config = {
    "number_of_images": 1,
    "aspect_ratio": "[match your reference ratio]",
    "output_mime_type": "image/png"
}
```

---

## Running the Test

### Call the API

Generate the image using your configured API.

### Save the Output

Save the generated image for comparison.

### Show the User

Display both:
1. The prompt you used
2. The generated output

Say:
> "Here's the test image I generated. Take a look and compare it to your reference images."

---

## Example Test Prompt

Based on the Stitchflow Editorial style:

```
A modern editorial illustration in the Google Workspace / Slack blog style showing a person working at a desk with a laptop.

The image uses clean vector lines in warm brown (#2d201d), with flat color fills inside shapes. Shapes have rounded corners and a friendly, approachable feel.

The composition is balanced with generous whitespace on a warm beige (#f7f5f2) background. A single human character is shown with simplified features - minimal face details, flat colored clothing in muted blue.

The overall mood is warm, professional, and clean. Modern SaaS aesthetic.

Do not include: pure black lines, drop shadows, gradients, complex textures, or harsh contrast.
```

---

## If API Call Fails

**Rate limit:** Wait and retry
**Invalid prompt:** Simplify the prompt, remove complex instructions
**Content filter:** Remove potentially flagged content
**API error:** Check configuration, try again

---

## Output of This Phase

- Generated test image saved
- Prompt documented
- Ready for comparison

---

## Transition to Phase 4

Once image is generated, say:
> "Here's the test output. Now let's compare it to your reference images and see how close we got."

Then proceed to `workflow/4-compare-output.md`
