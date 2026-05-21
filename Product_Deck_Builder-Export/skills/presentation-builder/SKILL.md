---
name: presentation-builder
description: Generate presentations and slides in HTML
---

# HTML Slides

Generate single-file HTML presentations using `data-slide` attributes. The platform's presentation viewer handles navigation, fullscreen, thumbnails, and keyboard shortcuts automatically.

## How It Works

Mark each slide with the `data-slide` attribute. The viewer detects these elements and provides:
- Slide-by-slide navigation (arrows, keyboard)
- Fullscreen presentation mode
- Thumbnail carousel
- Slide counter

```html
<div data-slide>
  <!-- Slide 1 -->
</div>

<div data-slide>
  <!-- Slide 2 -->
</div>
```

## Rules

- Every slide element MUST have the `data-slide` attribute
- Do NOT include navigation controls, prev/next buttons, dot indicators, or keyboard handlers
- Do NOT include JavaScript for slide navigation or state management
- Do NOT set `display: none` on slides — the viewer manages visibility
- Use inline `<style>` in the `<head>` for all CSS — no external stylesheets
- No external dependencies (fonts, scripts, CDNs) — everything must be self-contained
- Each slide should be self-contained with its own layout and content

## Minimal Template

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Presentation Title</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }

    [data-slide] {
      min-height: 100vh;
      padding: 4rem;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
    }
  </style>
</head>
<body>

  <div data-slide>
    <!-- Title slide -->
  </div>

  <div data-slide>
    <!-- Content slide -->
  </div>

</body>
</html>
```

## Slide Layout

Each slide should fill the viewport (`min-height: 100vh`) so it renders correctly in both the preview and fullscreen presentation mode. Use flexbox, grid, or absolute positioning as needed.

Keep padding generous (3-5rem) so content doesn't sit against the edges.

## Content Guidelines

- One idea per slide
- Keep text large and readable
- Use visual hierarchy (size, weight, color) to guide attention
- Limit bullet points — if you need more than 5, split into multiple slides
- Use CSS gradients, shapes, and color for visual interest instead of external images
