---
name: prototype-ui
description: Prototype UI as a single self-contained HTML page laid out like a Figma canvas. Use whenever the user wants to mock up, prototype, explore or compare UI: one widget or component in several variations, or a whole user flow across multiple screens. Trigger even if they don't say "prototype", e.g. "show me a few takes on a pricing card" or "sketch the onboarding flow".
---

# Prototype UI

## Pick the mode

- **Variations**: one widget, 3 to 6 versions side by side for comparison.
- **Flow**: several screens connected in order, showing a user journey.

If unclear, use Variations for a single component and Flow for anything with steps.

## Canvas layout (both modes)

- A page in the existing application, if the diretory is an existing application. Otherwise, one HTML file with inline CSS/JS and no external dependencies.
- Neutral light-gray canvas background with a subtle dot grid.
- Each variation or screen sits in a white **frame** with a small label above it (e.g. "A · Minimal").
- Group related frames into **sections** with a heading and a thin divider between sections. Vertically stack different sections for easy scrolling.
- Top bar shows the prototype name and a mode toggle (Variations / Flow) if both exist.
- Leave generous spacing between frames. Don't add zoom or pan unless asked.

## Variations mode

- Show 3 to 6 variants in a grid, all at the same size so they compare fairly.
- Make each one meaningfully different (layout, density, hierarchy, style), not just recolored.
- Under each frame, add a one-line note on what that variant optimizes for.
- Include states where they matter (default, hover, empty, error) as small sub-frames.

## Flow mode

- Lay screens left to right in frames sized to the device (mobile 375×812, desktop 1280×800, scaled down).
- Connect screens with arrows labeled by the triggering action ("Tap Sign up").
- Put branches (error, alternate path) on a row below the main path.
- Number the screens (1, 2, 3a, 3b) so feedback is easy to reference.

## Content

- Use realistic placeholder copy and data, not lorem ipsum.
- Use the same style as the rest of the application.
