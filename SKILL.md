---
name: portfolio-slide-update
description: Build or update a portfolio case-study slide in Figma by cloning the user's reference slide, keeping its colors and layout, and replacing only the phone mockups and the text content. Use when the user sends a Figma slide link and asks to make one like it for another app or project.
---

# Portfolio slide update (Figma)

Reply to the user in the language they write in (usually Vietnamese, casual).

## Goal

The user keeps a portfolio deck of 1920x1080 slides in Figma. Given one reference slide
(for example "06 - Better Sleep"), produce a new slide for another project that looks like
the same deck: same layout, same colors, same fonts, same HUD. Only two things change:

1. the mockups on the right (real app screens in phone frames),
2. the content on the left (title, subtitle, description, feature pills, labels).

Never recolor, restyle or "improve" the reference unless the user asks. If the user says
"keep the original colors", the clone must keep every fill, gradient, glow and font as is.

## Inputs to collect (ask only what you cannot find)

- Reference slide URL or node id (parse `node-id=3144-36614` into `3144:36614`).
- Source app screens: node ids or a page/section to pick from. If the user says "use the app UI",
  search the file pages for the main flows and choose 3 screens (one hero screen in the middle,
  two supporting screens left and right).
- Content: project name, one-line subtitle, 2-3 line description, 6 feature names. If the user
  gives none, write them from the app screens and mark guessed items in the final message.
- Chapter and page number for the HUD (for example "07 / 23").

## Workflow

1. Open the Figma session (`create_session`) and load the figma-use skill before `use_figma`.
2. Inspect the reference with `get_screenshot` and `get_metadata`. Note the structure:
   `Background` (glows, grid, vignette), `Content` (Kicker, Title, Title 2, Subtitle,
   Description, Features label, Features pills, bottom Pill, Platform, Artboard glow,
   Artboard, Selection, Cursor), `HUD` (Name, Chapter, Page, Role, Year, corner marks),
   `Film grain`.
3. Clone the reference frame, name it `NN - <Project name>`, and place it below the reference
   (`y = ref.y + ref.height + 120`).
4. Remove editor chrome that was only there to fake a Figma canvas: the `Selection` frame
   and the `Cursor` frame.
5. Load every font used by the text nodes before editing (`getRangeAllFontNames` then
   `loadFontAsync`). The deck usually mixes a display sans, an italic serif and a mono.
6. Replace text only by setting `characters`. Do not touch fills, sizes or letter spacing:
   - Kicker: change the index and the label, keep the line between them.
   - Title / Title 2: two lines, the second one carries the gradient.
   - Subtitle: the italic serif tagline.
   - Description: at most three lines at the reference width.
   - Features: six pills. The `Features` frame is a wrapping auto-layout; set its width to the
     reference width plus about 60 (for example 640) so the pills form two rows of three.
   - Bottom pill and Platform label: after changing the pill text, set
     `Platform.x = pill.x + pill.width + 20`.
   - HUD Page: update to the new page number.
7. Rebuild the artboard (the big rounded rectangle on the right):
   - Delete all its children (the old mockup images) and keep its stroke, radius and shadow.
   - Keep `clipsContent = true` so phones bleed off the edges.
   - Give it a gradient fill that matches the reference scene. Pick stops from the reference
     palette (for a purple deck: about `#544A9E` to `#211A4D`). Do not invent a new hue.
8. Build the phone mockups from real app screens:
   - For each screen make a wrapper frame: bezel 10, corner radius 40, near-black fill, 2px
     inside stroke at 28% white, soft drop shadow (y 24, blur 48, 45% black).
   - Put a clipped inner frame (radius 31) inside, then a clone of the source screen rescaled
     with `rescale()` so its height is `H - 20`. `rescale` works on frames and instances.
   - Layout that works in a 1040x790 artboard: left phone H 600 at center (225, 470), rotated 7
     degrees; right phone H 620 at (815, 480), rotated -7; hero phone H 720 at (520, 420),
     unrotated and added last so it sits on top.
   - To rotate around the center set `relativeTransform` directly:
     `[[cos, sin, cx - (cos*w/2 + sin*h/2)], [-sin, cos, cy - (-sin*w/2 + cos*h/2)]]`
     with theta in radians (positive = counter-clockwise).
9. Check the result with `get_screenshot` at about 1400 px. Look for: clipped or overlapping
   text, pills wrapping into three rows, phones cut in a way that hides the key UI, the right
   phone overlapping the artboard edge too much.
10. Report in one short message: where the new frame is, what was changed, which texts were
    guessed, and whether Figma AI credits were used (none if no image was generated).

## Pitfalls learned in this file

- Cross-page node lookup: use `await figma.getNodeByIdAsync(id)`. The synchronous
  `getNodeById` returns null for nodes on pages that are not loaded. Call
  `await page.loadAsync()` for each page you need, never `loadAllPagesAsync`.
- A script that throws is rolled back completely, so a failed run leaves no half-built frame.
  Re-run the whole script after fixing it.
- Set the page with `await figma.setCurrentPageAsync(page)` at the top of every script.
- Binding a variable to a paint: create the paint with the variable's resolved color
  (`variable.resolveForConsumer(node).value`), not black. Paints bound from a black base
  rendered black on some nodes even though the variable resolved to white.
- Screenshots can lag one step behind a write. If the render contradicts the node data,
  read the node's `fills` and retake the screenshot with a different `maxDimension`.
- Recoloring by swapping green and blue channels works for a quick palette change, but only
  do it when the user asks for the app's colors. If they say "keep the slide colors", do not.
- If the user's earlier boards were removed from the page, source screens must come from the
  app pages (use the node ids from the user's own screens), not from old showcase boards.
- Do not generate AI images for a slide unless asked; they cost Figma AI credits.
- Do not download or embed photos of real people. Use the app screens only.

## Output checklist

- New frame sits next to the reference, named with the next number.
- Colors, fonts, glows, grid and HUD identical to the reference.
- Only mockups and content differ.
- Six pills in two rows, description at most three lines, no text overflow.
- Phones show real, current app screens and are not blurred or stretched.
- Final message is short, in the user's language, and lists guessed content.
