# The Reference Library — Guide & Insights

The skill ships with **1,656 real-world SVG files** across 1,361 catalogued brands, including 250 paired
main logos and icons. Visual labels cover mark type, technique, geometry, subject, typography, mood and industry.
Use the library to study construction and compare conventions within a sector.

> **The logos are trademarks of their respective owners.** They are included only as study material.
> Never copy, trace or lightly modify them for a client. If your concept resembles one, change it.

## Contents
1. What's inside & where
2. How to use it well
3. Data-driven insights
4. Curated lessons by technique (with example files)
5. Catalog schema & extending the library

---

## 1. What's inside & where

```
assets/library/
  svg/                  1,656 logo files in one directory
  catalog.json          one record per file: structure + colours + complexity + visual classification
  classifications.json  the visual labels (source of truth for mark_type, techniques, subject, …)
  stats.json            distributions used by svg_audit.py (anchors, colours, types …)
  gallery.html          filterable visual browser for humans — open locally in a browser
```
The largest categories are developer tools 18 %, frameworks/libraries 15 %, cloud infrastructure 6 %, databases/data 6 %, testing/monitoring 5 %.
The library also covers automotive, fashion, food and beverage, and restaurants. For sectors with sparse coverage,
use `--subject` or `--query` to find related forms, then pass hand-picked references to `preview_sheet.py --refs …`.

## 2. How to use it well

- **Study a technique before using it**: pull 5–8 exemplary files and *read the SVG* to see how the geometry is
  built (how few anchors, which primitives, how negative space is cut):
  `python3 scripts/search_library.py --technique negative-space --exemplary --format paths`
- **Map a category's conventions** before designing, then decide where to conform and where to depart:
  `python3 scripts/search_library.py --industry security-identity --summary`
- **Check your idea isn't already taken**: `python3 scripts/search_library.py --subject "rocket"`
- **Shelf test your concept** against real marks:
  `python3 scripts/preview_sheet.py concept.svg --refs-industry developer-tools -o shelf.html`
- **Calibrate complexity**: `svg_audit.py` compares your anchor count and colour count with the library.
- For inspiration by feel: `--mood friendly`, `--mood technical`, `--type-style serif`, `--case lowercase`.

Useful filters: `--type`, `--symbol-type`, `--technique`, `--geometry`, `--industry`, `--color`, `--primary-color`,
`--max-colors`, `--aspect`, `--variant icon`, `--type-style`, `--case`, `--mood`, `--subject`, `--query`,
`--exemplary`, `--no-gradient`, `--summary`, `--list-values`.

## 3. Data-driven insights

**Mark types per file.** abstract 22 %, combination 21 %, pictorial 19 %, letterform 14 %, wordmark 12 %, emblem 5 %, lettermark 4 %, mascot 4 %.
Among combination marks with a classified symbol, the breakdown is abstract 42 %, pictorial 33 %, letterform 17 %, mascot 5 %, lettermark 1 %, emblem 1 %.

**Proportions.** 55 % of SVGs are near-square (0.8–1.25 : 1). Among paired entries, 87 % of main logos
are wider than 2.5 : 1, and 76 % of icons are near-square.

**Colour.** The median is 2 colours. 76 % use three or fewer, 52 % of standalone icons use one colour, and
17 % of SVGs use gradients. The most common palette groups are multi-hue 26 %, blue 21 %, monochrome 16 %, red 13 %, orange 6 %.

**Geometry.** The most common tags are circle 23 %, organic 13 %, square 12 %, freeform 11 %, triangle 7 %, hexagon 7 %, rounded-square 6 %.

**Techniques.** The most common tags are containment 29 %, negative-space 18 %, line-monoline 15 %, gradient 13 %, color-segments 13 %, dimensional-shading 9 %, geometric-construction 8 %, modular-repetition 7 %, hidden-meaning 6 %, overlap-transparency 6 %.

**Typography.** Among 611 files with a type style recorded, the most common are geometric-sans 44 %, display-custom 21 %, grotesque-sans 16 %, humanist-sans 7 %, script 5 %, serif 4 %.
Among 599 files with letter case recorded, the breakdown is uppercase 37 %, lowercase 34 %, titlecase 18 %, mixed 12 %.

**Complexity.** Near-square SVGs have a median of 57 anchor points, with 109 at the 75th percentile
and 228 at the 90th.

**Mood.** The most common labels are technical, friendly, bold, modern and playful.

## 4. Curated lessons by technique (with example files)

Every file below is in `assets/library/svg/`. Read them as SVG to study construction.

**Negative space** — figure and ground both carry meaning.
- `auth0-icon.svg` star carved from a shield · `apache-camel.svg` camel cut from a circle · `doctrine.svg` arrow cut
  from a teardrop · `esdoc.svg` owl face entirely from negative space · `houndci.svg` dog profile in a square ·
  `npm-icon.svg` letter carved from a solid square · `khan_academy-icon.svg` sprout that reads as a person.

**Hidden meaning / double reading** — one form, two ideas.
- `airbnb.svg` one loop = pin + heart + A · `amplitude-icon.svg` A = sound wave · `astro.svg` A = rocket ·
  `gnome-icon.svg` footprint = G · `spidermonkey-icon.svg` monkey = S · `kissmetrics.svg` heart + bar chart ·
  `botanalytics.svg` speech-bubble edge = chart line · `twitch.svg` speech bubble with eyes.

**Letter substitution & custom wordmarks** — make a name ownable.
- `hubspot.svg` sprocket as the "o" · `fastly.svg` stopwatch in a letter · `tor.svg` onion as "o" · `sparkpost.svg`
  flame for "O" · `mozilla.svg` URL syntax in the name · `100tb.svg` double zero as infinity · `adyen.svg` fully
  custom squared letters · `nextjs.svg` extended X stroke · `go.svg` italic + speed lines · `stripe.svg` tight custom
  lowercase.

**Letterform symbols** — one letter, one idea.
- `kotlin-icon.svg` K from one triangular cut · `patreon.svg` P = bar + circle · `pagekit.svg` P from a notched square ·
  `gatsby.svg` G from circle + diagonal · `pinterest.svg` P as a pin · `zendesk-icon.svg` Z from triangles and
  semicircles · `mesos.svg` M from triangles · `metabase.svg` M from a dot grid · `mobx.svg` `]v[` reads as M.

**Geometric construction** — primitives, consistent radii, clean angles.
- `elm.svg` tangram square · `framer.svg` squares and triangles · `google-photos.svg` four half-circles ·
  `circleci.svg` notched ring · `vercel-icon.svg` a single triangle · `twitter.svg` bird from circle arcs ·
  `buck.svg` monoline deer from strict geometry · `tsuru.svg` origami crane · `figma.svg` modular circles.

**Modular repetition & radial symmetry**
- `slack-icon.svg` rotated modules forming a hash · `dropbox.svg` five rhombi · `openai-icon.svg` one module rotated
  six times · `cardano-icon.svg` graduated dots · `centos-icon.svg` pinwheel · `ibm.svg` stripes unifying letters ·
  `tidal-icon.svg` four diamonds · `ubuntu.svg` three figures in a ring.

**Dimension with flat means** — depth without realism.
- `ethereum.svg` faceted octahedron · `sketch.svg` faceted gem · `codesandbox.svg` cube from cuts · `unity.svg` cube
  from negative space · `webpack.svg` cube in cube · `tensorflow.svg` one form reads T and F · `laravel.svg` monoline
  isometric L.

**Overlap & colour segments**
- `mastercard.svg` two overlapping circles · `dreamhost.svg` crescent from two circles · `chrome.svg` three segments +
  core · `google-icon.svg` segmented G · `lit-icon.svg` faceted flame · `playwright.svg` two masks.

**Pictorial reduction** — objects reduced to their most characteristic silhouette.
- `apple.svg` · `redhat-icon.svg` · `couchbase.svg` · `docker-icon.svg` · `swift.svg` · `snowpack.svg` ·
  `stackoverflow-icon.svg` · `trello.svg` · `youtube-icon.svg` · `whatsapp.svg` · `gitlab.svg` (faceted animal).

**Mascots done simply**
- `android-icon.svg` built from rounded primitives · `discord-icon.svg` controller = face · `github-icon.svg` strong
  silhouette in a circle · `giantswarm.svg` terminal glyphs as eyes.

**Emblems & containers**
- `markdown.svg` M + arrow in a frame · `jupyter.svg` orbits framing the name · `lua.svg` moon orbiting a planet.

**Combination systems**
- `soundcloud.svg` cloud built from sound bars · `tableau.svg` plus-sign cluster echoed in the name · `aws.svg` smile
  arrow under plain type · `arduino.svg` infinity loop holding − and + · `microsoft.svg` four squares.

Get more: `python3 scripts/search_library.py --exemplary --type <type>` (154 files are flagged exemplary).

## 5. Catalog schema & extending the library

Each record in `catalog.json`:

| Field | Meaning |
|---|---|
| `file`, `brand`, `variant` (`main`/`icon`), `pair` | identity of the file and its counterpart |
| `width`, `height`, `aspect`, `aspect_class` | canvas proportions |
| `bytes`, `shapes`, `anchors` | size and complexity |
| `colors`, `n_colors`, `color_families`, `primary_family`, `gradients`, `has_mask`, `has_filter` | colour data |
| `mark_type`, `symbol_type` | wordmark · lettermark · letterform · pictorial · abstract · mascot · emblem · combination |
| `subject` | what it depicts, in a few words |
| `geometry`, `techniques` | construction vocabulary (see `--list-values`) |
| `type_style`, `case` | typography, when present |
| `mood`, `industry`, `exemplary`, `note` | tone, sector, teaching flag and why |

Place new SVGs directly in `assets/library/svg/` and add one record per filename to `classifications.json`.
Use a descriptive suffix for distinct editions or lockups. Filenames ending in `-icon.svg` are catalogued as icons
and paired with the matching base filename when present. Set `brand` to group a named edition under its base brand.
Set `variant` to `icon` for a standalone symbol whose filename uses another suffix or the base name.

Run `python3 scripts/build_catalog.py` to rebuild the catalog, stats and gallery, then run it with `--check` to verify
classification coverage. Only add marks you have the right to redistribute for reference.
