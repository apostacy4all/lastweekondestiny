# Last Week on Destiny

The Destiny Week Map site, served at https://lastweekondestiny.com. It's a static site with no build step:
`index.html` loads `weeks/*.json` and stills from `frames/`. It's updated every Sunday night by the weekly Week Map run.

## Changing how the site looks

Everything visual lives in **`style.css`**: colours, fonts, spacing, card sizes, the mobile layout. Edit it here
on GitHub (open the file, click the pencil icon, commit) and the site updates within a minute or two.

- The top of the file lists its sections. **Section 1 (Colours and fonts)** covers most changes: the page,
  card and text colours, the green accent, and the three typefaces. The dark theme has its own block just below.
- Class names say what they are: `.topic` is a topic card, `.still` its video still, `.storyline-button` a row in
  the Storylines list, `.tag-chip` a person/group/event pill, `.day-marker` the box that opens each stream, and so on.
- The weekly update **keeps your `style.css`**: it copies this file into the build before publishing, so your
  edits carry over to both lastweekondestiny.com and the claude.ai copy of the site.
- Card positions on the timeline are calculated by the page script, so changing the width or position of
  `.topic` cards can make them overlap. Colours, fonts, borders and spacing inside cards are safe to change.
