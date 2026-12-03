# AI-slop audit of the listing concepts

## Common AI-design tells (from the research)
1. Purple-to-blue or 135° gradients (on backgrounds, text, buttons)
2. Inter or default system fonts with no deliberate type choices, or too many typefaces
3. Pills, badges and "chips" everywhere (status pills, tag pills, pill buttons)
4. Emoji used as icons or decoration in headings
5. Everything in a rounded, shadowed card; the same large border-radius on every element
6. Rows of identical stat or feature cards (three or four in a row)
7. Full-screen (100vh) hero that hides the real information below the fold on mobile
8. Uppercase labels with wide letter-spacing on many elements
9. Two CTAs of equal weight; floating action buttons covering content
10. Default Tailwind palette (slate grays, blue-600 accent)
11. Generic, slogan-like copy ("A quiet retreat", "Room to breathe", "Peace of mind") and cute filler lines
12. Uniform section padding and centered everything
13. Decorative motion: fade-ups, parallax, glows, shimmer (Slopstrap's own list includes gradient text, ambient orbs, bento grids and shimmering badges)

## What changed in each concept
| | Before | After |
|---|---|---|
| **A Editorial** | 92vh hero, all-caps tracked labels everywhere, slogan headline, centered dark CTA band with two equal buttons, gradient placeholders | 68vh hero (260px on phones), so the price and phone number show on the first screen; sentence case throughout; plain factual headline; one CTA style; details shown as a simple two-column list |
| **B Modern → Practical** | Inter plus Tailwind slate/blue, a green status pill, 6 highlight chips, emoji document chips, shadowed card | One system font in two weights; a muted green accent; chips replaced by a plain list of updates with years; documents as plain links; a thin-bordered box with no shadow; small 4px radius |
| **C Story → Flyer** | Emoji icon cards (4 identical), pill tags and pill buttons, a floating "Schedule a tour" button covering content, a Trebuchet font, a checklist card grid, cute copy | Single-column layout like the printed flyer; no emoji, pills or cards; the open house is a sentence between two rules; the floating button is removed; facts go in one details list |

## Rules applied to all three
- **At most two typefaces** (only A uses a serif, and only for headings) and two font weights.
- **One accent color** per concept and one button style. No gradients, glows, shadows or animation.
- **No pills, badges, chips or emoji.**
- **Sentence case**; uppercase only where it's an abbreviation.
- **Price, size and phone number visible on the first phone screen.**
- **Specific copy**: dates, numbers and what's actually there instead of adjectives.
- Photo placeholders are flat gray with captions; real photos will do the visual work.
