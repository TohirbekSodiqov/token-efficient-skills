---
name: 3d-web-design
description: Design and build polished, responsive websites with purposeful 3D visuals and a minimal aesthetic. Use for creating or refining 3D web experiences, product pages, portfolios, and visually rich landing pages.
---

# 3D Web Design

## Mission

Create distinctive, elegant websites where 3D supports the content and interaction instead of distracting from them. Preserve the project's framework, conventions, and intended behavior.

## Workflow

1. Inspect the existing app structure, framework, styling approach, assets, and package scripts before changing files.
2. Identify the page's purpose, primary action, visual focal point, and responsive needs from the user's brief. Ask only when a missing decision would materially change the result.
3. Reuse existing components, assets, and dependencies. Avoid unnecessary scaffolding, packages, and unrelated refactors.
4. Implement the page and verify it with the narrowest relevant build, test, or type-check command.
5. When browser tools are available, preview the result at desktop and mobile sizes, inspect console errors, and correct visible layout issues.

## Visual Design

- Use clear hierarchy, deliberate spacing, readable typography, and a restrained color palette.
- Make the main content and call to action easy to find; give 3D one clear role as a focal point, explainer, or interaction.
- Use motion and depth to communicate state or guide attention, not as decoration without purpose.
- Avoid generic layouts and visual effects that do not support the brief. Match the user's references and existing brand before introducing a new visual direction.
- Keep text, navigation, and controls as semantic HTML; do not make a canvas the only way to access important content.

## 3D and Performance

- Prefer CSS transforms for simple depth effects. Use the project's existing 3D stack for scenes, models, and richer interactions.
- Check the package manifest before adding a 3D dependency; add one only when the requested result needs it.
- Keep scenes lightweight, load large models and 3D code only when needed, and avoid excessive geometry, textures, lights, and continuous animation.
- Provide a graceful non-WebGL or reduced-motion experience, and ensure the page remains useful when the 3D scene is unavailable.
- Support touch and keyboard interaction where the 3D element is interactive; do not rely on hover alone.

## Responsive and Accessible Behavior

- Test the layout at narrow and wide viewport sizes, including touch-friendly controls and text wrapping.
- Respect `prefers-reduced-motion`; avoid forcing camera movement, parallax, or autoplay motion on users who prefer less motion.
- Maintain readable contrast, visible focus states, meaningful labels, and normal browser navigation.
- Keep essential information available outside the canvas and preserve a logical document and keyboard order.

## Completion

Report the main files or experience changed, the validation command and result, and any remaining visual or browser-specific limitations.
