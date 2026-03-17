# Style: Ligne Claire

**Locked in:** March 5, 2026
**Iterations to define:** 4 (2 focused scene, 2 crowd scene)
**Final score:** 9/11 (crowd scene v2)
**Generation model:** Gemini 3 Pro Image Preview
**Reference artist:** Herge (Georges Remi) — Tintin series

---

## Quick Reference

**One-line description:**
Clean-line ink illustrations with uniform black outlines, flat color fills, and technically precise environments — Herge's ligne claire style adapted for modern IT storytelling.

**Use for:**
Social media backgrounds (full bleed behind text card overlay), blog hero images, editorial content showing IT life scenarios for Stitchflow.

**Reference styles:**
Herge / Tintin, ligne claire school (Joost Swarte, Yves Chaland, Edgar P. Jacobs)

**Mood words:**
Precise, adventurous, narrative-rich, retro-charming, lively

---

## The Working Prompt Structure

This JSON structure is the baseline for testing with both Gemini and ChatGPT:

```json
{
  "prompt": {
    "overview": "[Single sentence: what the scene shows + 'in Herge ligne claire comic illustration style']",

    "style": {
      "medium": "2D ink illustration, ligne claire (clear line) comic style",
      "reference_feel": "Herge / Tintin comic book illustration — retro-tinged modern",
      "linework": {
        "presence": "every single shape is outlined — characters, objects, architecture, props",
        "weight": "uniform medium weight throughout — no variation in thickness",
        "color": "pure black ink",
        "notes": "Clean, precise, mechanical quality. Same line weight for foreground and background elements. No sketchy, loose, or tapered lines."
      },
      "shading": {
        "type": "none inside shapes",
        "notes": "Flat color fills only. No gradients. Occasional flat shadow shapes allowed for ground shadows only."
      },
      "texture": "none — completely clean, no noise, no grain",
      "rendering": "precise, technical. Objects and architecture drawn with engineering-level accuracy. Machinery, furniture, and buildings are detailed and correct.",
      "era_feel": "retro-tinged modern — modern IT subjects (laptops, SaaS dashboards, cloud icons) rendered with mid-century aesthetic charm, as if Herge were drawing today's tech world"
    },

    "composition": {
      "framing": "[Scene layout — see Type A / Type B below]",
      "camera": "[Elevated bird's eye for crowd scenes, or dramatic single-point perspective for focused scenes]",
      "depth_layers": [
        "[foreground elements]",
        "[midground elements]",
        "[background elements]"
      ],
      "balance": "[Dense crowd OR focused mid-detail depending on scene type]",
      "layout_note": "Full bleed illustration — fill entire canvas edge to edge. No dead zones needed."
    },

    "scene": {
      "setting": "[Where the scene takes place — office, server room, conference, etc.]",
      "time_of_day": "[If relevant]",
      "main_landmarks": [
        "[Key visual anchors in the scene]"
      ],
      "props": [
        "[Detailed list of objects — be specific about each item]"
      ]
    },

    "characters": {
      "count": "[Number — 1-3 for focused, 10-20+ for crowd]",
      "look": "Herge-style simplified cartoon faces — small dot or circle eyes, simple nose line, minimal mouth. Bodies have normal realistic adult proportions.",
      "detail_contrast": "Characters are SIMPLIFIED while environments are DETAILED — this contrast is signature Herge",
      "wardrobe": "Bold flat color clothing using Stitchflow brand palette. Each character has distinct outfit colors.",
      "activities": [
        "[What each character or group is doing — be specific and varied]"
      ],
      "facial_detail": "minimal — simplified features, NOT realistic. Expressions through simple lines."
    },

    "color_palette": {
      "mood": "Bold, clean, warm — Herge meets Stitchflow brand",
      "dominant_colors": [
        "[List 4-6 key colors with hex codes from hybrid palette below]"
      ],
      "rules": [
        "Every shape filled with ONE flat color inside its black outline",
        "No gradients within shapes — ever",
        "Strong color separation between adjacent areas",
        "Backgrounds can use flat washes but NOT gradients",
        "Use Stitchflow brand-shifted palette (see Color Palette section)"
      ]
    },

    "typography": {
      "include_text": false,
      "notes": "No text, labels, or signage in the illustration. Text will be overlaid via Figma."
    },

    "negative_prompt": [
      "soft shading",
      "airbrush effects",
      "gradient fills or blending",
      "line weight variation",
      "sketchy or loose linework",
      "tapered brush strokes",
      "3D rendering",
      "photorealistic",
      "anime or manga style",
      "watercolor bleed or wash effects",
      "painterly texture",
      "noise or grain",
      "drop shadows",
      "glow effects",
      "lens flare",
      "blur or depth of field",
      "cinematic lighting",
      "chibi or baby proportions",
      "dot-only faces with no features",
      "thick outlines (outlines should be medium uniform weight)",
      "colored outlines (outlines must be black)",
      "any existing comic characters (Tintin, Haddock, Snowy, etc.)",
      "artist signatures or comic brand logos",
      "copyrighted character likenesses or references"
    ]
  },

  "output_specifications": {
    "aspect_ratio": "[16:9 for social, 1:1 for square, etc.]",
    "format": "PNG",
    "canvas": "fill edge-to-edge, no frames, no borders, no rounded corners"
  }
}
```

### Proven Narrative Prompt Format (for Gemini)

The JSON structure above is the conceptual framework. For **Gemini 3 Pro**, convert to this narrative format which scored 9/11:

```
Create a 2D ink illustration in the ligne claire (clear line) comic illustration style.

THE SCENE: [Describe the scene — what's happening, where, the overall energy]

LIGNE CLAIRE STYLE — NON-NEGOTIABLE RULES:
1. EVERY shape has a uniform-weight black ink outline — same thickness everywhere
2. Inside each outline is exactly ONE flat solid color — no gradients, no shading, no tonal variation
3. NO atmospheric effects — no light glow, no soft shadows, no ambient occlusion
4. Walls are ONE flat color. Floor is ONE flat color. No darkening in corners or under furniture
5. The drawing has a mechanical, precise quality — like technical illustration meets comic art
6. Characters have simplified comic-style faces: small simple dot eyes, a small curved line for a nose, and either no visible mouth or a tiny simple line. Normal adult body proportions.

IMPORTANT — ORIGINAL CHARACTERS ONLY:
- All characters must be ORIGINAL — do NOT reference, copy, or include any existing comic characters
- No Tintin, no Captain Haddock, no Thomson and Thompson, no Snowy the dog, no characters from any existing comic
- No existing comic book logos, titles, figurines, or merchandise in the scene
- No artist signatures or comic brand references
- Characters should have DIVERSE appearances — different hair colors, styles, skin tones, builds
- Do NOT give any character Tintin's signature blond quiff hairstyle

COMPOSITION: [Camera angle, density, depth layers]

ENVIRONMENT (retro-tinged modern):
[Bulleted list of specific environmental details and props]

CHARACTERS ([count] people):
[Numbered list — each character with SPECIFIC hair color/style, outfit color, position, and activity]

COLOR PALETTE — FLAT FILLS ONLY:
[List each surface/element with its hex color and "flat fill" reminder]

FORBIDDEN: gradients, soft shading, glow effects, light rays, atmospheric lighting, airbrush, texture, noise, blur, drop shadows, watercolor effects, anime style. Also forbidden: any existing comic characters, Tintin references, artist signatures, or copyrighted character likenesses.
```

### Placeholder Guide

| Placeholder | Description | Example |
|-------------|-------------|---------|
| overview | Scene + style reference | "A bustling open-plan office with IT workers at their desks, in Herge ligne claire comic illustration style" |
| composition.framing | Scene layout type | "elevated bird's-eye view of a crowded office floor" |
| composition.camera | Perspective approach | "slightly elevated perspective looking down at 30 degrees" |
| scene.setting | Location | "modern open-plan tech office with mid-century design touches" |
| characters.count | How many people | "12-15" for crowd, "2-3" for focused |
| characters.activities | Specific actions | ["someone staring at a massive dashboard", "a person carrying a stack of laptops"] |
| color_palette.dominant_colors | Key hex colors | ["blue #72a5cf", "emerald #618d57", "beige #e0d5c8", "red-orange #eb6548"] |

### Scene Type A: Dense Crowd (Marlinspike-style)

Use when the story is about chaos, team dynamics, busy IT life:
- 10-20+ characters each doing different activities
- Rich environmental detail (desks, screens, cables, whiteboards, coffee cups)
- Elevated bird's-eye camera angle
- "Where's Waldo" energy — a micro-story in every corner
- **Examples:** Migration day chaos, audit prep, onboarding week, shadow IT discovery

### Scene Type B: Focused (Objectif Lune-style)

Use when the story has a clear hero moment or dramatic reveal:
- 1-3 characters with one dominant focal object
- Strong single-point perspective
- Dramatic scale contrast (small person vs. massive server rack, giant dashboard, towering SaaS logos)
- Large flat color areas for graphic impact
- **Examples:** Feature launches, "the problem" reveals, before/after, single-hero moments

---

## Example Prompt (Complete)

For a social post about "IT admin dealing with shadow IT":

```json
{
  "prompt": {
    "overview": "A bustling open-plan tech office viewed from an elevated angle, with many IT workers and employees at desks surrounded by screens, cables, and devices, in Herge ligne claire comic illustration style.",

    "style": {
      "medium": "2D ink illustration, ligne claire (clear line) comic style",
      "reference_feel": "Herge / Tintin comic book illustration — retro-tinged modern",
      "linework": {
        "presence": "every single shape is outlined — characters, objects, architecture, props",
        "weight": "uniform medium weight throughout — no variation in thickness",
        "color": "pure black ink",
        "notes": "Clean, precise, mechanical quality. Same line weight for foreground and background elements."
      },
      "shading": {
        "type": "none inside shapes",
        "notes": "Flat color fills only. No gradients. Occasional flat shadow shapes for ground shadows."
      },
      "texture": "none — completely clean",
      "rendering": "precise, technical. Desks, monitors, office furniture drawn with accuracy.",
      "era_feel": "retro-tinged modern — modern laptops and SaaS dashboards but office has mid-century charm (vintage desk lamps, retro-style office chairs, classic filing cabinets alongside modern screens)"
    },

    "composition": {
      "framing": "elevated bird's-eye view of a crowded office floor, slightly tilted, showing rows of desks and activity areas",
      "camera": "elevated perspective looking down at approximately 30 degrees",
      "depth_layers": [
        "foreground: a desk with an overwhelmed IT admin surrounded by sticky notes and multiple screens showing app logos",
        "midground: rows of employees at desks, some waving for help, some installing unauthorized apps",
        "background: glass-walled server room, whiteboard with network diagram, coffee station"
      ],
      "balance": "dense and busy — every desk has a story happening",
      "layout_note": "Full bleed illustration — fill entire canvas edge to edge."
    },

    "scene": {
      "setting": "modern open-plan tech office with mid-century design touches",
      "time_of_day": "daytime, office hours",
      "main_landmarks": [
        "central IT admin desk piled high with tickets and screens",
        "glass-walled server room in the background",
        "large whiteboard with a messy network diagram"
      ],
      "props": [
        "multiple laptop screens showing different SaaS app dashboards",
        "sticky notes everywhere on the IT admin's desk",
        "tangled ethernet cables under desks",
        "coffee cups scattered around",
        "a printer with a paper jam and blinking red light",
        "a potted plant on a filing cabinet",
        "a stack of unopened hardware boxes",
        "vintage desk lamps alongside modern monitors"
      ]
    },

    "characters": {
      "count": "12-15",
      "look": "Herge-style simplified cartoon faces — small dot eyes, simple nose line, minimal features. Normal adult proportions.",
      "detail_contrast": "Characters simplified, environments detailed",
      "wardrobe": "Bold flat color clothing — emerald green sweaters, blue shirts, rose jackets, yellow scarves. Each character distinct.",
      "activities": [
        "the IT admin at center desk holding their head in frustration while 3 screens show different dashboards",
        "an employee sneakily installing an app on their laptop",
        "someone waving a hand trying to get IT's attention",
        "a person carrying a stack of old laptops",
        "two people at a whiteboard arguing over a diagram",
        "someone at the coffee station pouring coffee while looking at their phone",
        "a person crawling under a desk to fix a cable",
        "someone on a video call with headphones on, oblivious to the chaos"
      ],
      "facial_detail": "minimal — simple lines for expressions. Frustration, confusion, and sneakiness conveyed through body language and simple facial lines."
    },

    "color_palette": {
      "mood": "Bold, clean, warm — Herge meets Stitchflow",
      "dominant_colors": [
        "warm beige #e0d5c8 for walls and surfaces",
        "blue #72a5cf for screens and calm elements",
        "emerald #618d57 for plants and success indicators",
        "red-orange #eb6548 for alerts and the printer jam light",
        "yellow #f8ba51 for sticky notes and highlights",
        "rose #d66b99 for clothing accents"
      ],
      "rules": [
        "Every shape filled with ONE flat color inside its black outline",
        "No gradients within shapes",
        "Strong color separation between adjacent areas"
      ]
    },

    "typography": {
      "include_text": false
    },

    "negative_prompt": [
      "soft shading",
      "airbrush effects",
      "gradient fills",
      "line weight variation",
      "sketchy linework",
      "3D rendering",
      "photorealistic",
      "anime style",
      "watercolor effects",
      "painterly texture",
      "noise or grain",
      "drop shadows",
      "glow effects",
      "blur",
      "cinematic lighting"
    ]
  },

  "output_specifications": {
    "aspect_ratio": "16:9",
    "format": "PNG",
    "canvas": "fill edge-to-edge, no frames, no borders"
  }
}
```

---

## Technical Specifications

### Line Work

| Attribute | Specification |
|-----------|---------------|
| Color | Pure black ink (`#000000` or near-black `#1a1a1a`) |
| Weight | Uniform medium weight — consistent across ALL elements (foreground, background, characters, objects) |
| Quality | Clean, precise, mechanical. No hand-drawn wobble, no sketch quality |
| Presence | Every shape outlined. No shape exists without a black outline |
| NOT | Tapered lines, variable weight, colored outlines, sketchy/loose lines, thick outlines |

### Color Palette (Herge x Stitchflow Hybrid)

| Role | Hex | Usage |
|------|-----|-------|
| Canvas/walls | `#f7f5f2` (beige-50) | Light backgrounds, wall surfaces |
| Surfaces/architecture | `#e0d5c8` (beige-200) | Desks, buildings, floors |
| Dark surfaces | `#ccbaa5` (beige-300) | Borders, secondary surfaces |
| Earth/wood | `#805d4e` (beige-700) | Furniture, ground, dark accents |
| Sky/calm/data | `#72a5cf` (blue-500) | Skies, screens, trust elements |
| Nature/success | `#618d57` (emerald-500) | Plants, green indicators, automation |
| Light green | `#85ad7b` (emerald-400) | Secondary green, lighter foliage |
| Alert/accent | `#eb6548` (red-orange-500) | Error states, warm accents, bold objects |
| Warmth/clothing | `#d66b99` (rose-500) | Pink accents, some clothing |
| Highlights | `#f8ba51` (yellow-300) | Sticky notes, attention areas, highlights |
| Attention | `#f07e10` (yellow-500) | Strong attention, warnings |
| Special accent | `#9d88cc` (violet-500) | Purple accents, differentiation |
| Dark text/outlines | `#2d201d` (beige-950) | Alternative to pure black for fills (NOT for outlines) |

### Fills & Shapes

| Attribute | Specification |
|-----------|---------------|
| Fill approach | ONE flat solid color per shape, contained inside black outlines |
| Shading | None inside shapes. Flat shadow shapes on ground only if needed |
| Shape edges | Defined by black outlines (not by color meeting color) |
| Shape style | Precise, technical — objects drawn accurately, not abstracted or simplified |
| Color separation | Strong — adjacent shapes have clearly different colors |

### Characters

| Attribute | Specification |
|-----------|---------------|
| Proportions | Normal realistic adult proportions — NOT chibi, NOT exaggerated |
| Face detail | Extremely simplified — dot/circle eyes, simple nose line, minimal mouth. Expressions through body language |
| Body detail | More detail than faces — clothing folds, distinct outfits, correct anatomy |
| NOT | Chibi, baby-like, bald, dot-only faces, anime, realistic/detailed faces |
| Wardrobe | Bold flat brand colors — each character has a distinct color outfit |
| Key principle | **Characters simplified, environments detailed** — this contrast defines Herge |

### Composition

| Attribute | Specification |
|-----------|---------------|
| Canvas | Edge-to-edge, no frames, no borders, no rounded corners |
| Depth | Through perspective, overlapping, and scale — NEVER through shading |
| Camera options | Elevated bird's eye (Type A) or dramatic single-point perspective (Type B) |
| Density | Dense crowd (Type A) or focused single-subject (Type B) |
| Layout | Full bleed — entire canvas filled with scene content |

### Effects

| Effect | Allowed? |
|--------|----------|
| Shadows | Flat shape shadows on ground only — no drop shadows, no soft shadows |
| Gradients | NEVER — not in fills, not in backgrounds, not anywhere |
| Textures | NEVER — completely clean |
| 3D/depth | NO — 2D flat illustration only |
| Noise/grain | NEVER |
| Atmospheric effects | NO — no fog, no blur, no depth of field |

---

## Critical Rules

1. **Every shape has a uniform-weight black outline** — this is THE defining feature of ligne claire
2. **Flat color fills inside outlines** — one color per shape, no exceptions
3. **No gradients anywhere** — not in shapes, not in backgrounds
4. **Characters simplified, environments detailed** — the signature ligne claire contrast
5. **Normal adult proportions** — not chibi, not exaggerated
6. **Objects drawn with technical precision** — machinery, furniture, architecture are accurate
7. **Canvas fills edge-to-edge** — no frames, borders, or empty margins
8. **Retro-tinged modern subjects** — modern IT world drawn with mid-century charm
9. **No text in illustrations** — text overlay happens in Figma
10. **ALL CHARACTERS MUST BE ORIGINAL** — no existing comic characters (Tintin, Haddock, Snowy, etc.), no copyrighted likenesses, no artist signatures, no comic brand references. Diverse appearances — varied hair colors/styles, skin tones, builds. Never copy Tintin's blond quiff hairstyle.

---

## Must Avoid

1. Soft shading or airbrush effects
2. Gradient fills or color blending of any kind
3. Line weight variation (thicker/thinner lines)
4. Sketchy, loose, or hand-drawn-feeling linework
5. Colored outlines (outlines must be black)
6. Chibi/baby proportions or exaggerated bodies
7. Anime or manga styling
8. Realistic or detailed faces (keep faces minimal)
9. Noise, grain, or texture
10. Drop shadows, glow effects, lens flare
11. Blur, depth of field, or atmospheric effects
12. Cinematic or dramatic lighting
13. Watercolor, gouache, or painterly effects
14. 3D rendering or perspective distortion
15. Thick heavy outlines (outlines should be medium, consistent)
16. **Any existing comic characters** — Tintin, Captain Haddock, Snowy, Thomson/Thompson, or any other copyrighted character
17. **Tintin's signature blond quiff hairstyle** on any character
18. **Artist signatures** (e.g., "Hergé") or comic brand logos/references
19. **Comic book merchandise** in scenes — no figurines, books, or posters of existing comics

---

## API Settings

```
Model: gemini-3-pro-image-preview (Gemini 3 Pro Image Preview)
Prompt format: Narrative paragraph with structured sections (see Working Prompt below)
Aspect ratio: 16:9 for social creatives (primary), 1:1 for square formats
Output format: PNG
Response modalities: ["image", "text"]
```

**Key finding:** Unlike the colorful-smooth style (which requires ChatGPT), ligne claire works well with Gemini. The black outlines are in Gemini's comfort zone — it's flat vector WITHOUT outlines that Gemini struggles with.

---

## Usage Examples

### Example 1: Type B Focused — Server Room Discovery

**Content goal:** IT admin discovers the massive scale of their server infrastructure

**Complete prompt:**
```json
{
  "prompt": {
    "overview": "A single IT administrator standing in a doorway, dwarfed by a massive room filled with towering server racks stretching to the ceiling, in Herge ligne claire comic illustration style.",
    "style": {
      "medium": "2D ink illustration, ligne claire (clear line) comic style",
      "reference_feel": "Herge / Tintin — like the observatory telescope scene. Dramatic scale contrast.",
      "linework": {
        "presence": "every shape outlined",
        "weight": "uniform medium weight",
        "color": "pure black ink",
        "notes": "Clean, precise. Server rack details (blinking lights, cable routing, ventilation) drawn with technical accuracy."
      },
      "shading": { "type": "none inside shapes", "notes": "Flat fills only." },
      "texture": "none",
      "rendering": "precise, technical — server racks drawn with engineering accuracy",
      "era_feel": "modern server hardware but room has retro architectural details — arched doorway, vintage floor tiles"
    },
    "composition": {
      "framing": "dramatic interior perspective — doorway in lower-left, server racks towering and receding into depth",
      "camera": "low angle looking up at the server racks, emphasizing their height",
      "depth_layers": [
        "foreground: the doorway frame and the small IT admin figure with their dog (a nod to Tintin/Snowy)",
        "midground: first row of server racks with blinking status lights",
        "background: rows of racks receding into the distance, ceiling infrastructure"
      ],
      "balance": "dominated by the server racks — the human is intentionally small",
      "layout_note": "Full bleed, edge to edge."
    },
    "scene": {
      "setting": "large enterprise server room / data center",
      "main_landmarks": ["towering server racks", "cable management overhead", "blinking LED status lights"],
      "props": ["server racks with detailed front panels", "overhead cable trays", "small rolling cart with tools", "floor tiles in a grid pattern", "a clipboard hanging on the wall near the door"]
    },
    "characters": {
      "count": "1",
      "look": "Herge-style — small figure with simple dot eyes, wearing a branded polo shirt",
      "detail_contrast": "Character tiny and simplified, server room massive and detailed",
      "wardrobe": "emerald green polo, beige pants",
      "activities": ["standing in doorway looking up at the racks in awe, slight surprise marks above head"]
    },
    "color_palette": {
      "mood": "Cool and technical with warm accent on the character",
      "dominant_colors": [
        "cool blue-gray #72a5cf for server rack faces",
        "beige #e0d5c8 for walls and floor",
        "emerald #618d57 for status LEDs and the admin's shirt",
        "red-orange #eb6548 for a few alert LEDs",
        "yellow #f8ba51 for the warm doorway light"
      ]
    },
    "typography": { "include_text": false },
    "negative_prompt": ["soft shading", "gradient fills", "line weight variation", "sketchy lines", "3D rendering", "photorealistic", "anime style", "noise", "drop shadows", "blur"]
  },
  "output_specifications": { "aspect_ratio": "16:9", "format": "PNG", "canvas": "fill edge-to-edge" }
}
```

**Expected output:** Dramatic scale scene with a tiny IT admin dwarfed by massive server racks — the observatory telescope scene reimagined for IT.

---

### Example 2: Type A Dense — Migration Day Chaos

**Content goal:** The chaos of a company-wide SaaS migration day

**Complete prompt:**
```json
{
  "prompt": {
    "overview": "A crowded open-plan office seen from an elevated bird's-eye angle, with dozens of workers in various states of confusion, celebration, and panic during a company-wide software migration, in Herge ligne claire comic illustration style.",
    "style": {
      "medium": "2D ink illustration, ligne claire (clear line) comic style",
      "reference_feel": "Herge / Tintin — like the Marlinspike crowd scene. Dense, narrative-rich.",
      "linework": {
        "presence": "every shape outlined",
        "weight": "uniform medium weight",
        "color": "pure black ink",
        "notes": "Clean and precise even at high density."
      },
      "shading": { "type": "none inside shapes" },
      "texture": "none",
      "rendering": "precise — every desk, chair, screen, and cable drawn accurately",
      "era_feel": "modern SaaS tools on screens but office has retro charm — mid-century desks, vintage clocks, classic water coolers"
    },
    "composition": {
      "framing": "elevated bird's-eye view looking down at the entire office floor",
      "camera": "elevated at approximately 30-degree angle",
      "depth_layers": [
        "foreground: reception desk with bewildered front-desk person",
        "midground: rows of desks with workers in various states",
        "background: glass meeting rooms, server closet, kitchen area"
      ],
      "balance": "extremely dense — every desk tells a different story",
      "layout_note": "Full bleed, edge to edge."
    },
    "scene": {
      "setting": "large open-plan tech office during migration day",
      "time_of_day": "midday chaos",
      "main_landmarks": [
        "a large countdown timer/screen on the wall showing 'MIGRATION IN PROGRESS'",
        "a glass-walled meeting room where leadership watches nervously",
        "a help desk station being mobbed by employees"
      ],
      "props": [
        "laptops showing loading spinners and error screens",
        "a whiteboard with a crossed-out migration timeline",
        "pizza boxes stacked on a table (fuel for the long day)",
        "tangled cables everywhere",
        "a broken printer with paper jam",
        "coffee cups on every surface",
        "sticky notes falling off monitors",
        "a fire extinguisher on the wall (visual metaphor)",
        "vintage wall clock showing late afternoon"
      ]
    },
    "characters": {
      "count": "15-20",
      "look": "Herge simplified faces, normal adult proportions",
      "detail_contrast": "Characters simplified, office environment detailed",
      "wardrobe": "varied bold colors — blue, emerald, rose, yellow, violet clothing. Each person distinct.",
      "activities": [
        "IT lead at center standing on a chair directing traffic",
        "3-4 employees mobbing the help desk",
        "someone celebrating at their desk (migration worked for them)",
        "someone with head on desk in despair (their data is gone)",
        "two people arguing while pointing at a screen",
        "person on phone looking panicked",
        "someone sneaking to the kitchen to avoid the chaos",
        "a person carrying a monitor that's still plugged in, trailing cables",
        "leadership in glass room looking at charts nervously",
        "intern quietly working, oblivious, headphones on"
      ]
    },
    "color_palette": {
      "mood": "Bold, warm, energetic chaos",
      "dominant_colors": [
        "beige #e0d5c8 for walls and desks",
        "blue #72a5cf for screens",
        "emerald #618d57 for success indicators and plants",
        "red-orange #eb6548 for error screens and the countdown",
        "yellow #f8ba51 for sticky notes and pizza boxes",
        "rose #d66b99 for clothing accents",
        "violet #9d88cc for a few accent items"
      ]
    },
    "typography": { "include_text": false },
    "negative_prompt": ["soft shading", "gradient fills", "line weight variation", "sketchy lines", "3D rendering", "photorealistic", "anime style", "noise", "drop shadows", "blur"]
  },
  "output_specifications": { "aspect_ratio": "16:9", "format": "PNG", "canvas": "fill edge-to-edge" }
}
```

**Expected output:** Dense, narrative-rich office chaos scene — the Marlinspike crowd energy applied to IT migration day.

---

### Example 3: Type B Focused — The Dashboard Wall

**Content goal:** An IT admin facing a wall of SaaS dashboards

**Complete prompt:**
```json
{
  "prompt": {
    "overview": "A single IT administrator sitting in a chair, seen from behind, facing an enormous wall covered floor-to-ceiling with dozens of different SaaS application dashboards and monitoring screens, in Herge ligne claire comic illustration style.",
    "style": {
      "medium": "2D ink illustration, ligne claire (clear line) comic style",
      "reference_feel": "Herge / Tintin — dramatic scale, like facing an overwhelming technical challenge",
      "linework": {
        "presence": "every shape outlined",
        "weight": "uniform medium weight",
        "color": "pure black ink"
      },
      "shading": { "type": "none inside shapes" },
      "texture": "none",
      "rendering": "precise — each screen shows a simplified but distinct dashboard layout",
      "era_feel": "modern SaaS dashboards but the admin sits in a retro-style office chair, room has vintage touches"
    },
    "composition": {
      "framing": "centered composition — small admin in chair at bottom center, massive screen wall filling the top 70%",
      "camera": "straight-on, slightly below eye level looking up at the screen wall",
      "depth_layers": [
        "foreground: the back of the admin's chair, a coffee cup on the floor, a small dog sleeping",
        "midground: the admin figure, desk with keyboard",
        "background: the massive wall of screens — 30+ monitors showing different dashboards"
      ],
      "balance": "dominated by the screen wall — human is intentionally small",
      "layout_note": "Full bleed, edge to edge."
    },
    "scene": {
      "setting": "IT operations room / monitoring center",
      "main_landmarks": ["floor-to-ceiling wall of monitors", "single desk with keyboard and mouse"],
      "props": ["30+ screens each showing different simplified dashboard layouts", "one coffee cup on the floor", "a small sleeping dog next to the chair", "a single desk lamp", "a few cables running along the floor"]
    },
    "characters": {
      "count": "1",
      "look": "Seen from behind — small figure in chair facing the massive screen wall",
      "wardrobe": "blue shirt, visible from behind",
      "activities": ["sitting and staring at the overwhelming wall of screens, one hand on chin"]
    },
    "color_palette": {
      "mood": "Cool, technical, slightly overwhelming",
      "dominant_colors": [
        "blue #72a5cf for screen glow and various dashboards",
        "beige #e0d5c8 for walls and floor",
        "emerald #618d57 for green status indicators on screens",
        "red-orange #eb6548 for alert indicators on some screens",
        "yellow #f8ba51 for the warm desk lamp light"
      ]
    },
    "typography": { "include_text": false },
    "negative_prompt": ["soft shading", "gradient fills", "line weight variation", "sketchy lines", "3D rendering", "photorealistic", "anime style", "noise", "drop shadows", "blur"]
  },
  "output_specifications": { "aspect_ratio": "16:9", "format": "PNG", "canvas": "fill edge-to-edge" }
}
```

**Expected output:** A single overwhelmed admin facing a massive wall of SaaS dashboards — the scale contrast of the observatory telescope scene applied to modern IT.

---

## Iteration History

| # | Model | Test | Prompt Approach | Score | Key Learning |
|---|-------|------|----------------|-------|---|
| 1 | Gemini 3 Pro | Server Room (Type B) | Narrative paragraph with JSON-informed structure | 7.5/11 | Good ligne claire basics. Gemini adds gradient glow on doorway light. Character face too rounded/cartoon. Scale contrast needs work. |
| 2 | Gemini 3 Pro | Server Room (Type B) v2 | Added explicit "no glow" + Herge face specifics + hair instruction | 7.5/11 | Hair fixed (no longer bald). Gradient glow persists — Gemini really wants to light doorways. Face improved slightly. |
| 3 | Gemini 3 Pro | Office Crowd (Type A) | Dense crowd scene with specific character activities | 8.5/11 | Crowd scenes work better than focused! Narrative density is excellent. Minor soft shading on some surfaces. |
| 4 | Gemini 3 Pro | Office Crowd (Type A) v2 | Stronger Herge face instructions, numbered character list, explicit flat-fill-per-wall rule | 9/11 | **Locked.** Faces much closer to Herge. Flat fills improved. Storytelling details exceptional — ERROR screens, trailing cables, help desk mob. |

### Consistency Validation (March 5, 2026)

Tested 4 additional diverse scenes to validate style holds across topics:

| # | Scene | Environment | Type | Score |
|---|---|---|---|---|
| 5 | Home Office / Remote Worker | Interior, residential | B | 9/11 |
| 6 | IT Conference / Expo Hall | Interior, large open space | A | 9/11 |
| 7 | SaaS Ocean (conceptual/metaphorical) | Surreal | B | 9.5/11 |
| 8 | Outdoor Fire Drill | Exterior, parking lot | A | 8.5/11 |

**Result: CONSISTENT.** All scenes score 7.5+ /11. The style anchor holds across indoor, outdoor, residential, commercial, literal, and surreal/metaphorical scenes.

**Key insights:**
- Gemini handles ligne claire (with black outlines) FAR better than flat vector (without outlines)
- Crowd scenes score higher than focused scenes — the narrative density plays to Gemini's strengths
- Numbered character activity lists produce better variety than descriptive paragraphs
- "Must look like a panel from a Tintin comic book" is an effective framing instruction
- Gemini still sneaks in subtle gradients on light sources — explicitly call out "no glow, no gradient" for any light/window/doorway
- **Conceptual/metaphorical scenes work exceptionally well** — the SaaS ocean scored highest (9.5/11). The flat, graphic nature of ligne claire is perfect for visual metaphors
- **Outdoor scenes work** but Gemini may add comic panel insets — acceptable stylistic choice
- Style is production-ready for any IT scenario: office, home, expo, outdoor, surreal

---

## Known Limitations

- **Gradient creep on light sources:** Gemini tends to add subtle gradient glow on doorways, windows, and light sources even when told not to. Mitigate by explicitly stating "flat color, no glow" for every light-emitting area.
- **Character faces lean "modern cartoon":** Faces are close to Herge but slightly more expressive/rounded than true Tintin dot-eyes. Acceptable trade-off — the overall style reads as ligne claire.
- **Focused scenes (Type B) score lower than crowd scenes (Type A):** The scale-contrast compositions are harder for Gemini to nail. Crowd scenes are the sweet spot.
- **Text in images:** Any text Gemini generates (like "HELP DESK", "ERROR") may be slightly rough. Works at social media sizes but not pixel-perfect.
- **Very specific face expressions:** Herge conveys emotion through body language more than faces. Prompt for body language over facial expressions.

**Workarounds:**
- For Type B focused scenes, consider running 2-3 generations and picking the best
- For light sources, add explicit "flat yellow rectangle, no glow effect" in the prompt
- Any text labels needed should be added in Figma post-processing

---

## Reference Images

1. Herge — Marlinspike crowd scene (dense crowd, elevated perspective, narrative density)
2. Herge — Objectif Lune book cover (focused scene, dramatic perspective, bold flat colors)
3. Herge — Observatory telescope interior (scale contrast, architectural precision, muted palette)

---

*Style Definition Framework v1.0 — ligne-claire*
