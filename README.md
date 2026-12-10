# fun-artefacts

Self-contained single-file HTML toys — open any `.html` file directly in a browser.

**[Explore the gallery →](https://johnoscott.github.io/fun/)**

## GitHub Pages

The gallery is published automatically on every push to `main` by
[Publish artefact gallery](.github/workflows/pages.yml). It can also be run manually
from the Actions tab. The repository's Pages publishing source is **GitHub Actions**.

The build discovers HTML artefacts in `html-screensaver/`, `remotion/`, `games/`, `design/`, `write-ups/` and `experiments/`, groups
versions into project cards with an edition picker, and copies the artefacts and their supporting files.
New HTML files appear automatically. Experiments with server templates or missing
assets link to their source instead of offering a broken launch button.

To preview locally with Node.js 22 or later:

```sh
npm run build                     # same as node scripts/build-pages.mjs
python3 -m http.server 8000 --directory _site
```

Open `http://localhost:8000`. Rebuild after every change; the server shows `_site/`, not the
source folders. Edit `site/index.html` to change the gallery design, or `scripts/build-pages.mjs`
to change project names and descriptions. Generated `_site/` files are ignored by Git.

### Thumbnails

Gallery cards show screenshots from `site/thumbs/`, which mirrors the artefact paths
(`html-screensaver/aquarium/aquarium-v2.html` → `site/thumbs/html-screensaver/aquarium/aquarium-v2.jpg`).
The build attaches a screenshot to every artefact that has one and copies them into `_site/thumbs/`.
Cards without a screenshot keep their generated artwork.

### Featured projects and the carousel

A project is **featured** when its main edition has a screenshot, unless its slug is in `notFeatured` in
`scripts/build-pages.mjs` (screenshots that don't fill the frame). Featured projects carry a *Featured* tag
in the grid. The carousel at the top of the page shows the eight most recently added featured projects,
each with its title, description and a *New* tag for its first three weeks.

"Added" dates come from Git: the first commit that added each HTML file, with a project dated by its newest
edition. The Pages workflow checks out the full history so the dates are right.

Carousel slides use 1600×900 images from `site/heroes/`, which are captured alongside thumbnails for featured
projects. Slides fall back to the thumbnail when there isn't one.

Screenshots are captured **locally, not in CI**, and committed. CI only copies them.
Capturing needs Google Chrome; set `CHROME_PATH` if it lives elsewhere.

```sh
npm install
npm run thumbnails                                    # build, then every screensaver and experiment
npm run thumbnails -- --only aquarium                 # just paths containing "aquarium"
npm run thumbnails -- --only spirograph --wait 30     # try a different capture time
npm run thumbnails -- --out /tmp/shots                # write somewhere else to compare
```

How capturing works (`scripts/capture-thumbnails.mjs`):

- It covers `html-screensaver/`, `remotion/`, `games/` and `experiments/`, using the same playability rules as the build.
  Design and write-up cards keep their generated artwork.
- It serves the repository on a temporary local port and opens each page in headless Chrome with the
  real GPU (Metal) so WebGL renders.
- Pages are laid out at 1280×720 and saved as 800×450 JPEGs at quality 80.
- Each page is captured 10 seconds after it loads. Slow starters have longer times in the `waits` map.
  Pages with nothing worth showing are listed in `skip`.
- Featured projects (read from the last build's `_site/catalogue.json`) are rendered at 1600×900. One
  screenshot gives both the carousel image in `site/heroes/` and the thumbnail. `npm run thumbnails`
  builds first, so a project that has just gained its screenshot needs a second run to get its carousel image.
- Captures run one at a time. `--jobs` can raise this, but heavy WebGL pages running together starve
  each other and capture black frames.
- Each line of output starts with `✓` for a clean capture, `!` when the page threw errors (printed
  after it), or `✗` when the capture failed.

After adding or changing an artefact, capture it with `--only`, check the images, then commit the JPEGs
with the artefact.

## `html-screensaver/`

| Project | Files |
|---|---|
| aquarium | [aquarium-v1.html](html-screensaver/aquarium/aquarium-v1.html), [aquarium-v2.html](html-screensaver/aquarium/aquarium-v2.html) ([changelog](html-screensaver/aquarium/CHANGELOG.md)) |
| cmatrix | [cmatrix.html](html-screensaver/cmatrix/cmatrix.html) ([changelog](html-screensaver/cmatrix/CHANGELOG.md)) |
| crt-weather-pong | [crt-weather-pong.html](html-screensaver/crt-weather-pong/crt-weather-pong.html) ([changelog](html-screensaver/crt-weather-pong/CHANGELOG.md)) |
| dna-screensaver | [dna-screensaver-v1.html](html-screensaver/dna-screensaver/dna-screensaver-v1.html), [dna-screensaver-v2.html](html-screensaver/dna-screensaver/dna-screensaver-v2.html) ([changelog](html-screensaver/dna-screensaver/CHANGELOG.md)) |
| evolution-screensaver | [evolution-screensaver-zoom-track.html](html-screensaver/evolution-screensaver/evolution-screensaver-zoom-track.html), [evolution-screensaver.html](html-screensaver/evolution-screensaver/evolution-screensaver.html) ([changelog](html-screensaver/evolution-screensaver/CHANGELOG.md)) |
| fuji-screensaver | [fuji-screensaver.html](html-screensaver/fuji-screensaver/fuji-screensaver.html) ([changelog](html-screensaver/fuji-screensaver/CHANGELOG.md)) |
| khamsin-attract-mode | [khamsin-attract-mode.html](html-screensaver/khamsin-attract-mode/khamsin-attract-mode.html) ([changelog](html-screensaver/khamsin-attract-mode/CHANGELOG.md)) |
| lawnmower-screensaver | [lawnmower-screensaver.html](html-screensaver/lawnmower-screensaver/lawnmower-screensaver.html) ([changelog](html-screensaver/lawnmower-screensaver/CHANGELOG.md)) |
| lemonade-stand-screensaver | [lemonade-stand-screensaver.html](html-screensaver/lemonade-stand-screensaver/lemonade-stand-screensaver.html) ([changelog](html-screensaver/lemonade-stand-screensaver/CHANGELOG.md)) |
| mandelbrot-screensaver | [mandelbrot-screensaver.html](html-screensaver/mandelbrot-screensaver/mandelbrot-screensaver.html) ([changelog](html-screensaver/mandelbrot-screensaver/CHANGELOG.md)) |
| misprint-day | [misprint-day.html](html-screensaver/misprint-day/misprint-day.html) ([changelog](html-screensaver/misprint-day/CHANGELOG.md)) |
| northern-lights | [northern-lights.html](html-screensaver/northern-lights/northern-lights.html) ([changelog](html-screensaver/northern-lights/CHANGELOG.md)) |
| one-minute-of-light | [one-minute-of-light-v1-four-chapters.html](html-screensaver/one-minute-of-light/one-minute-of-light-v1-four-chapters.html), [one-minute-of-light-v2-titles-and-credits.html](html-screensaver/one-minute-of-light/one-minute-of-light-v2-titles-and-credits.html), [one-minute-of-light-v3-five-chapters.html](html-screensaver/one-minute-of-light/one-minute-of-light-v3-five-chapters.html), [thirty-seconds-of-light.html](html-screensaver/one-minute-of-light/thirty-seconds-of-light.html) ([changelog](html-screensaver/one-minute-of-light/CHANGELOG.md)) |
| origami-drive | [origami-drive.html](html-screensaver/origami-drive/origami-drive.html) ([changelog](html-screensaver/origami-drive/CHANGELOG.md)) |
| origami-fps | [origami-fps-v1.html](html-screensaver/origami-fps/origami-fps-v1.html), [origami-fps-v2.html](html-screensaver/origami-fps/origami-fps-v2.html), [origami-fps-v3.html](html-screensaver/origami-fps/origami-fps-v3.html), [origami-fps-v4.html](html-screensaver/origami-fps/origami-fps-v4.html), [origami-fps-v5.html](html-screensaver/origami-fps/origami-fps-v5.html), [origami-fps-v6.html](html-screensaver/origami-fps/origami-fps-v6.html) ([changelog](html-screensaver/origami-fps/CHANGELOG.md)) |
| paper-metropolis | [paper-metropolis.html](html-screensaver/paper-metropolis/paper-metropolis.html), [paper-metropolis-v2.html](html-screensaver/paper-metropolis/paper-metropolis-v2.html) ([changelog](html-screensaver/paper-metropolis/CHANGELOG.md)) |
| paper-savanna | [paper-savanna.html](html-screensaver/paper-savanna/paper-savanna.html) ([changelog](html-screensaver/paper-savanna/CHANGELOG.md)) |
| paper-savanna-pov | [paper-savanna-pov.html](html-screensaver/paper-savanna-pov/paper-savanna-pov.html) ([changelog](html-screensaver/paper-savanna-pov/CHANGELOG.md)) |
| paper-savanna-rainbow | [paper-savanna-rainbow.html](html-screensaver/paper-savanna-rainbow/paper-savanna-rainbow.html) ([changelog](html-screensaver/paper-savanna-rainbow/CHANGELOG.md)) |
| phosphor-pasture | [phosphor-pasture.html](html-screensaver/phosphor-pasture/phosphor-pasture.html) ([changelog](html-screensaver/phosphor-pasture/CHANGELOG.md)) |
| retro-80s-video-games-screensaver | [retro-80s-video-games-screensaver.html](html-screensaver/retro-80s-video-games-screensaver/retro-80s-video-games-screensaver.html) ([changelog](html-screensaver/retro-80s-video-games-screensaver/CHANGELOG.md)) |
| rose-day | [rose-day.html](html-screensaver/rose-day/rose-day.html) ([changelog](html-screensaver/rose-day/CHANGELOG.md)) |
| space-news-billboards | [space-news-billboards.html](html-screensaver/space-news-billboards/space-news-billboards.html) ([changelog](html-screensaver/space-news-billboards/CHANGELOG.md)) |
| spirograph | [spirograph-v1.html](html-screensaver/spirograph/spirograph-v1.html), [spirograph-v2.html](html-screensaver/spirograph/spirograph-v2.html) ([changelog](html-screensaver/spirograph/CHANGELOG.md)) |
| sputnik-ground-track | [sputnik-ground-track.html](html-screensaver/sputnik-ground-track/sputnik-ground-track.html) ([changelog](html-screensaver/sputnik-ground-track/CHANGELOG.md)) |
| swiss-station-clock | [swiss-station-clock.html](html-screensaver/swiss-station-clock/swiss-station-clock.html) ([changelog](html-screensaver/swiss-station-clock/CHANGELOG.md)) |
| vector-combat-screensaver | [vector-combat-screensaver.html](html-screensaver/vector-combat-screensaver/vector-combat-screensaver.html) ([changelog](html-screensaver/vector-combat-screensaver/CHANGELOG.md)) |

## `remotion/`

Short animations written in React with [Remotion](https://www.remotion.dev/). Each folder holds the Remotion
project (`src/`, `package.json`) and a self-contained page that plays the composition live with
`@remotion/player`. The pages are bundled locally and committed:

```sh
npm install
npm run animations      # rebuilds remotion/<slug>/<slug>.html from each project's src/
```

`scripts/build-remotion.mjs` lists each sample's composition settings, which must match its `src/Root.tsx`.
Each page bundles the React, Remotion and Player versions pinned in the root `package.json`. To render a
sample as an MP4 instead, run `npm install` and `npm run render` inside its folder.

| Project | Files |
|---|---|
| agent-pop | [agent-pop.html](remotion/agent-pop/agent-pop.html) ([changelog](remotion/agent-pop/CHANGELOG.md)) |
| bar-chart | [bar-chart.html](remotion/bar-chart/bar-chart.html) ([changelog](remotion/bar-chart/CHANGELOG.md)) |
| countdown | [countdown.html](remotion/countdown/countdown.html) ([changelog](remotion/countdown/CHANGELOG.md)) |

## `games/`

Playable games.

| Project | Files |
|---|---|
| polypong | [polypong.html](games/polypong/polypong.html) ([changelog](games/polypong/CHANGELOG.md)) |

## `design/`

UI mockups, prototypes and design systems.

| Project | Files |
|---|---|
| accounts-redesign | [accounts-redesign-full.html](design/accounts-redesign/accounts-redesign-full.html), [accounts-redesign-simpler.html](design/accounts-redesign/accounts-redesign-simpler.html), [accounts-redesign-simplest.html](design/accounts-redesign/accounts-redesign-simplest.html) ([changelog](design/accounts-redesign/CHANGELOG.md)) |

## `write-ups/`

Explainers, reports, bake-offs and diagrams.

| Project | Files |
|---|---|
| chat-surface-streamline | [chat-surface-streamline.html](write-ups/chat-surface-streamline/chat-surface-streamline.html) ([changelog](write-ups/chat-surface-streamline/CHANGELOG.md)) |
| claude-model-sheet | [claude-model-sheet.html](write-ups/claude-model-sheet/claude-model-sheet.html) ([changelog](write-ups/claude-model-sheet/CHANGELOG.md)) |
| is-brim-the-same-as-s-4hana | [is-brim-the-same-as-s-4hana.html](write-ups/is-brim-the-same-as-s-4hana/is-brim-the-same-as-s-4hana.html) ([changelog](write-ups/is-brim-the-same-as-s-4hana/CHANGELOG.md)) |

## `experiments/`

Scratch projects from AI-tool sessions (calendars, egg timer, prime finder, todo list, starship bridge, flowchart, voronoi, force-directed graph, cyber rain, etc.). `.deck/ai/` checkpoint files are git-ignored.
