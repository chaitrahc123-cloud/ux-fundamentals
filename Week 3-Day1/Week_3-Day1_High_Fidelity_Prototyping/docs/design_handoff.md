# Developer Handoff — TaskFlow

## Foundations
| Token | Value |
|---|---|
| Primary | `#6257D9` |
| Background | `#F6F7FB` |
| Surface | `#FFFFFF` |
| Main text | `#20243A` |
| Muted text | `#7C8298` |
| Soft accent | `#EEECFF` |
| Border | `#E8EAF2` |
| Spacing rhythm | 8pt |
| Corner radius | 12–18px |

Use the approved Week 2 Figma tokens as the source of truth if any values differ.

## Components
- Primary button: indigo fill, white semibold label, 12px radius.
- Secondary button: soft accent fill, indigo label.
- Task card: white surface, subtle border, 14–16px radius.
- Status pill: soft accent background, indigo text, fully rounded.
- Bottom navigation: fixed bottom bar, active item uses indigo/soft accent.
- Modal: centered surface, dimmed scrim, close and confirm actions.
- Bottom sheet: bottom-aligned surface with rounded top corners and clear dismissal.

## Layout and behavior
- Mobile frame target: 390 × 780.
- Maintain consistent 8pt spacing increments.
- Keep touch targets comfortably sized (aim for at least 44 × 44 CSS px).
- Provide visible focus states and accessible labels for icon-only controls.
- Do not rely on colour alone to communicate status.
- Respect reduced-motion preferences; use short, non-essential transitions.

## Handoff checklist
- Confirm component names and variants in Figma.
- Confirm text styles and colour styles are linked to tokens.
- Export only required assets; prefer SVG for simple icons/illustrations.
- Confirm overlay close behavior and navigation destinations.
- Test key flows at mobile width and check text wrapping.
