# Your Build Companion website

Static site for yourbuildcompanion.co.uk. No build step: deploy the folder as-is (Netlify).

- `index.html`: the homepage. CSS and JS are inline, with no framework, for a fast first paint.
- `demo/index.html`: the live demo, carried over unchanged.
- `img/stages/`: the 13 stage renders, colour-graded, as WebP (560px and 960px) plus a JPG fallback.
- `img/today.*`, `img/finished.*`: the before/after images.

To add Martin's photo, put a portrait at `img/martin.jpg` and uncomment the `<img class="photo">` line in the "Guidance from a builder" section.
