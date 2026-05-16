---
name: children-storybook
description: "Children's picture book generator: create illustrated storybooks for kids with lively, scene-rich images and simple engaging text. Each page has one full illustration and a short story sentence. Best for ages 2–10."
version: 1.0.0
author: tzookb
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [children, storybook, picture-book, creative, image-generation, kids]
    category: creative
    requires_toolsets: []
---

# Children's Storybook Creator

Generate illustrated picture books for children (ages 2–10). Each page features one full, lively illustration and a short sentence of story text. Images must feel warm, joyful, and alive — the character actively doing something within a rich, detailed scene.

## Core Principle: Lively Scenes Over Lonely Poses

**The single most important rule**: every image must show the character DOING something inside a rich environment. A character standing alone centered in front of a plain background is a failure mode.

| ❌ Avoid | ✓ Do Instead |
|---------|--------------|
| Character centered, arms at sides, plain backdrop | Character mid-leap among other dancers on a colorful stage with spotlights and cheering audience |
| Character floating in empty space | Character surrounded by props, scenery, other characters, and environmental details |
| Static pose, frontal | Dynamic action, interesting camera angle |
| Single figure with no context | Full scene: foreground props, midground action, background environment |

See [references/scene-composition-guide.md](references/scene-composition-guide.md) for detailed prompting rules.

## Options

| Option | Values | Description |
|--------|--------|-------------|
| Style | realistic (default), watercolor, cartoon, soft-pastel | Illustration style |
| Aspect | portrait 3:4 (default), landscape 4:3 | Page orientation |
| Ages | 2–4 (toddler), 4–7 (early reader), 7–10 (reader) | Vocabulary & scene complexity |
| Language | auto (default), en, he, es, fr, etc. | Story text language |
| Pages | 8–16 (default 12) | Number of story pages (not counting cover) |

## File Structure

Output directory: `storybook/{topic-slug}/`

| File | Description |
|------|-------------|
| `source-{slug}.md` | Saved story input / topic |
| `story.md` | Full story with page-by-page text and scene descriptions |
| `characters/characters.md` | Character visual definitions |
| `prompts/NN-{cover\|page}-[slug].md` | Image generation prompts |
| `NN-{cover\|page}-[slug].png` | Generated images |

## Workflow

```
Story Progress:
- [ ] Step 1: Setup & Analyze topic
- [ ] Step 2: Confirm style & options ⚠️ REQUIRED
- [ ] Step 3: Write story + scene descriptions → story.md
- [ ] Step 4: Define characters → characters/characters.md
- [ ] Step 5: Generate image prompts → prompts/*.md
- [ ] Step 6: Generate images
  - [ ] 6.1 Character reference sheet
  - [ ] 6.2 Story pages
- [ ] Step 7: Completion report
```

### Step 1: Setup & Analyze

1. Save topic / source to `source-{slug}.md`
2. Identify: protagonist, setting, emotional arc, target age group
3. Detect language (user → conversation → content priority)
4. Determine page count (default 12 story pages + cover)

### Step 2: Confirm Style & Options ⚠️

Use `clarify` to confirm:

```
Question 1: Illustration style?
- "Photorealistic (Recommended) — lifelike, warm, cinematic"
- "Watercolor — soft, painterly, dreamy"
- "Cartoon — bold lines, bright colors, playful"
- "Soft pastel — gentle, soothing, rounded shapes"

Question 2: Age group?
- "2–4 (Toddler) — very simple text (3–5 words), big bold scenes"
- "4–7 (Early reader) — short sentences, action-packed scenes"
- "7–10 (Reader) — richer vocabulary, layered scenes"

Question 3: Aspect ratio?
- "Portrait 3:4 (Recommended) — classic picture book"
- "Landscape 4:3 — panoramic scenes"
```

### Step 3: Write Story

Generate `story.md` with:
- A warm, engaging title
- 12 pages of story text (one sentence per page, age-appropriate)
- For each page: a **Scene Description** that explicitly describes the full illustration

**Scene descriptions must follow lively-scene rules** (see [scene-composition-guide.md](references/scene-composition-guide.md)):
- What is the character DOING (action verb, not just pose)
- What is in the foreground, midground, and background
- Who or what else is in the scene
- The emotional mood and lighting

Reference: [references/storyboard-template.md](references/storyboard-template.md)

### Step 4: Define Characters

Write `characters/characters.md` with:
- Physical description (hair, eyes, skin, height, build)
- Outfit and color palette
- Distinguishing features for consistency
- Reference sheet prompt for character sheet generation

Reference: [references/character-template.md](references/character-template.md)

### Step 5: Generate Prompts

For each page, write a prompt file at `prompts/NN-{cover|page}-[slug].md`.

**Every prompt MUST include**:
1. Character description (from characters.md)
2. Full scene description (foreground + action + background + mood)
3. Style modifier matching chosen illustration style
4. Lighting and color mood

**Forbidden prompt patterns** (will produce lonely, static images):
- "A girl standing in front of [backdrop]"
- "[Character name] posing with [something]"
- Single character with no environmental context

**Required prompt patterns**:
- "[Character] [active verb] [where], surrounded by [elements], [background] [mood] lighting"
- Full scene: foreground objects → character in action → background details → mood

Reference: [references/scene-composition-guide.md](references/scene-composition-guide.md)

### Step 6: Generate Images

Use Hermes' built-in `image_generate` tool. Accepts `prompt` (text) and `aspect_ratio` (`portrait` | `landscape` | `square`). Returns a URL — download every image to disk.

**Aspect ratio mapping**:
| Story setting | `image_generate` format |
|--------------|------------------------|
| `3:4` (portrait) | `portrait` |
| `4:3` (landscape) | `landscape` |

**6.1 Character reference sheet**: Generate `characters/characters.png` first (landscape). This is a human review artifact; text descriptions in prompts drive consistency, not this image.

**6.2 Story pages**: For each page:
1. Read prompt from `prompts/NN-{cover|page}-[slug].md`
2. Call `image_generate` with the prompt and aspect ratio
3. Download: `curl -fsSL "<url>" -o /abs/path/to/storybook/{slug}/NN-page-{slug}.png`
4. Verify file is non-empty before proceeding

Always use **absolute paths** for `curl -o`. Never rely on shell CWD.

### Step 7: Completion Report

```
Storybook Complete!
Title: [title] | Style: [style] | Pages: [count] | Age: [group] | Language: [lang]
Location: storybook/{slug}/
```

## References

- [scene-composition-guide.md](references/scene-composition-guide.md) — ⭐ Core lively-scene rules
- [storyboard-template.md](references/storyboard-template.md) — Story structure template
- [character-template.md](references/character-template.md) — Character definition format
- [workflow.md](references/workflow.md) — Full step-by-step workflow

## Pitfalls

- **Lonely character syndrome**: the #1 failure mode. Every scene needs depth, action, and context. Reread scene-composition-guide.md if unsure.
- **Static poses**: always use active verbs (leaping, spinning, laughing, splashing, reaching)
- **Empty backgrounds**: even a "simple" scene needs environmental details — floor, walls, props, weather, lighting
- **Centered composition**: vary camera angles and subject placement; use rule of thirds
- Image generation: 10–30 seconds per page; retry once on failure
- Use absolute paths for `curl -o` downloads
