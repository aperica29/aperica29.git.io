# Style

One page. Every UI decision is checked against this file.

## References

Three references from outside the web (print, signage, packaging, film titles, architecture). Find them on fontsinuse.com, are.na or siteinspire.com, then describe each in your own words: five lines on how it handles space, type and contrast. The agent only ever reads these descriptions, never the references themselves.

### Reference 1: TODO name

- Space: TODO
- Space: TODO
- Type: TODO
- Type: TODO
- Contrast: TODO

### Reference 2: TODO name

- Space: TODO
- Space: TODO
- Type: TODO
- Type: TODO
- Contrast: TODO

### Reference 3: TODO name

- Space: TODO
- Space: TODO
- Type: TODO
- Type: TODO
- Contrast: TODO

## Tokens

Taken from the site as it stands. Update these once the references above are written.

- Font: `'Cormorant Garamond', serif`, weight 300, for display; `'DM Mono', monospace`, weight 300, for everything else (see the typeface note under Banned)
- Display size: `clamp(56px, 7vw, 96px)`, line-height 0.95, letter-spacing -0.02em
- Body size: 13px, line-height 1.8
- Label size: 10–11px, uppercase, letter-spacing 0.15–0.2em
- Background: `#F5F0E8`
- Text: `#0F0E0C`
- Muted text: `#8A8275`
- Accent: `#C4440A`
- Lines: 1px solid `#DDD8CE`
- Radius: 0 everywhere (50% only for circular images)
- Shadow: none; separate things with hairlines and space
- Spacing: 48px page gutter, 80px section padding, steps of 8px between
- Motion: 0.2s colour transitions; 0.8s fade-up on first load only

## Banned

- More than one typeface
- More than one accent colour
- Card grids
- A hero with two buttons

`index.html` currently breaks two of these: it pairs Cormorant Garamond with DM Mono, and its hero has two buttons. Existing sections stay as they are until the owner decides; new work follows the list.
