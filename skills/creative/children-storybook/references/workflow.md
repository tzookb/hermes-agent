# Full Workflow

## Step-by-Step Guide

---

## Step 1: Setup & Analyze

1. **Save topic/source** to `storybook/{slug}/source-{slug}.md`
2. **Identify key story elements**:
   - Protagonist name, age, and trait
   - Setting (where does the story take place?)
   - Emotional arc (what does the character learn or achieve?)
   - Target age group
3. **Detect language** (priority: user-specified → conversation language → content language)
4. **Choose page count** (default 12 story pages + cover = 13 images total)
5. **Check existing directory**: if `storybook/{slug}/` exists, ask user before overwriting

---

## Step 2: Confirm Style & Options

Use `clarify` for each question in order.

**Question 1 — Illustration style**:
```
options:
  - "Photorealistic (Recommended) — lifelike, warm, cinematic scenes"
  - "Watercolor — soft, painterly, dreamy illustrations"
  - "Cartoon — bold outlines, bright flat colors, playful"
  - "Soft pastel — gentle rounded shapes, soothing palette"
```

**Question 2 — Age group**:
```
options:
  - "4–7 Early reader (Recommended) — short sentences, clear action"
  - "2–4 Toddler — 3–6 words per page, very simple scenes"
  - "7–10 Reader — richer vocabulary, layered scenes"
```

**Question 3 — Aspect ratio**:
```
options:
  - "Portrait 3:4 (Recommended) — classic picture book format"
  - "Landscape 4:3 — panoramic scenes, more background detail"
```

On timeout: use defaults (photorealistic, early-reader, portrait) and surface them visibly.

---

## Step 3: Write Story

Write `storybook/{slug}/story.md` following [storyboard-template.md](storyboard-template.md).

**For each page, produce**:
1. One sentence of story text (age-appropriate length)
2. A Scene Description with:
   - Character action (active verb)
   - Foreground details
   - Midground (character + immediate surroundings)
   - Background (environment, other characters)
   - Lighting and mood
   - Camera angle

**Scene check**: before finishing each page, verify it passes the Scene Composition Checklist from [scene-composition-guide.md](scene-composition-guide.md). The character must be doing something, and the scene must have depth.

---

## Step 4: Define Characters

Write `storybook/{slug}/characters/characters.md` following [character-template.md](character-template.md).

Include:
- Full protagonist description (hair, eyes, skin, outfit, distinguishing features)
- Supporting characters (briefer)
- Reference sheet prompt (for Step 6.1)

---

## Step 5: Generate Prompts

For each page (cover + 12 pages), write a prompt file at `prompts/NN-{cover|page}-[slug].md`.

**Prompt construction** (use this structure):

```markdown
# Page NN: [Short title]

## Character Reference
[Protagonist]: [hair], [skin], [outfit], [distinguishing feature].

## Scene
[ACTIVE VERB] [character] [where/what], [immediate surroundings].
[Supporting elements]. [Background environment].
[Lighting]. [Mood/atmosphere].

## Style
[Style modifier]: photorealistic / watercolor / cartoon / soft-pastel.
[Quality suffix]: warm cinematic lighting, sharp detail, 8K / soft illustration, vibrant.

## Full Prompt
[Combine all above into one flowing paragraph for image_generate]
```

**Forbidden patterns** — rewrite immediately if you catch these:
- "standing in front of"
- "posing with"
- "[name] in [location]" (with no action verb)
- Character description only, no environment

**Required patterns** — at least one per prompt:
- "[Character] [active verb] [action], [environment], [other elements]"
- Foreground + midground + background all described

---

## Step 6: Generate Images

### 6.1 Character Reference Sheet

1. Read reference sheet prompt from `characters/characters.md`
2. Call `image_generate(prompt=<reference_sheet_prompt>, aspect_ratio="landscape")`
3. Download: `curl -fsSL "<url>" -o /abs/path/storybook/{slug}/characters/characters.png`
4. Verify non-empty

This PNG is a human review artifact. It is NOT fed back into subsequent image_generate calls (the tool is prompt-only). Character consistency is maintained by embedding text descriptions in every page prompt.

### 6.2 Story Pages

For each page (cover first, then pages 1–12):

1. Read prompt from `prompts/NN-{cover|page}-[slug].md`
2. Verify the prompt contains:
   - Character description embedded inline
   - Active scene description (not just a pose)
   - Background details
3. Call `image_generate(prompt=<full_prompt>, aspect_ratio="portrait")`  (or "landscape" if chosen)
4. Download: `curl -fsSL "<url>" -o /abs/path/storybook/{slug}/NN-page-{slug}.png`
5. Verify non-empty (`test -s <path>`)
6. Report progress: "Generated X/13: [page title]"

**Always use absolute paths for curl -o**. CWD is not reliable across batches.

On failure: retry once with the same prompt before reporting error.

---

## Step 7: Completion Report

```
Storybook Complete!
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Title:    [title]
Style:    [style]
Pages:    [count] + cover
Age:      [age group]
Language: [language]
Location: storybook/{slug}/
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Files generated:
  ✓ source-{slug}.md
  ✓ story.md
  ✓ characters/characters.md
  ✓ characters/characters.png
  ✓ 00-cover-{slug}.png
  ✓ 01-page-{slug}.png ... 12-page-{slug}.png
  ✓ prompts/ (13 prompt files)
```

---

## Regenerating a Single Page

To regenerate one page (e.g., page 4):

1. **Update prompt file** `prompts/04-page-{slug}.md` first
   - Apply scene-composition-guide.md rules
   - Ensure active verbs and three-layer scene
2. **Backup existing image**: rename `04-page-{slug}.png` → `04-page-{slug}-backup-YYYYMMDD-HHMMSS.png`
3. Call `image_generate` with updated prompt
4. Download to absolute path
5. Verify non-empty
