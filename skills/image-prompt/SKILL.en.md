---
name: image-prompt
description: Use when the user needs Image Prompt (image-prompt). AI image results miss the mark: vague descriptions, unstable style, no negative prompts.
---

# Image Prompt (image-prompt)

## When to use

AI image results miss the mark: vague descriptions, unstable style, no negative prompts.

## Workflow

1. Break down: subject, scene, style, lighting, composition, palette, use case, aspect ratio.
2. Assemble in order: subject details → environment → style/medium → light/mood → composition → quality terms.
3. Provide Chinese and English versions with replaceable variable slots.
4. Negative prompt for common failures (extra fingers, distortion, blur, watermark), tailored by subject.
5. Three variants (realistic/illustration/minimal) with use cases.

## Output format

Main prompt (ZH/EN) → negative prompt → parameter suggestions → 3 style variants.

## Example prompt

```text
Use image-prompt for a girl holding an orange-white cat studying at a desk, warm illustration style, vertical phone wallpaper.
```

## Boundaries

No prompts impersonating real people or infringing characters; flag brand/likeness risks.
