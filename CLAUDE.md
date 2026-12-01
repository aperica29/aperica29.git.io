# UI work in this repo

Any task that adds or changes visible UI follows this process. The look comes from `style.md`, never from a component library's defaults.

@style.md

## Process

1. **Fetch the parts.** Pull the source for the components the task needs (button, input, card, nav, dialog, and so on) from these libraries rather than writing them from scratch:
   - https://ui.shadcn.com
   - https://beui.dev
   - https://rareui.com

   This site is plain HTML and CSS with no build step, so port the component's structure, states and accessibility behaviour into plain markup and CSS. Do not add React, Tailwind or a bundler unless asked.
2. **Read `style.md`.** Replace every default token in the fetched code (font, color, radius, shadow, spacing) with the values in it before placing anything on the page. No library default survives this step.
3. **Write the layout spec in words first.** State what goes where, the hierarchy, and the spacing rhythm, and check it against the banned list in `style.md`.
4. **Build.**
5. **Screenshot** the result at desktop and phone widths.
6. **List 5 things in the screenshot that a default shadcn page also has.** Fix each one, screenshot again, and repeat until the list is empty.

## Rules

- If a library can't be reached, say so and name which component was written by hand instead.
- If `style.md` has no value for something, ask rather than falling back to a default.
- The reference sections in `style.md` are written by the site owner. Do not rewrite them or invent references.
