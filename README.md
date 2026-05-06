[English](README.md) | [日本語](README.ja.md)

# html-to-svg

**Convert your HTML preview files into clean, ready-to-use SVGs for GitHub READMEs.**

For example, take a typographic banner like this and ship it as an SVG instead
of a PNG:

![brand-hero example](examples/brand-hero.svg)

This is a skill for [Claude Code](https://claude.com/code). Once installed,
you can ask Claude Code to "convert this HTML to SVG" and it will read the
HTML and generate the SVG automatically.

## Who is this for?

- **People who designed brand assets in Claude Design.**
  Anthropic's [Claude Design](https://claude.ai) lets you generate hero
  images, logos, OG images and more, then export them as HTML. This skill
  turns those HTML files into SVGs you can drop into a GitHub README.

- **People who tried free web-based HTML-to-SVG tools and ran into problems.**
  Most free converters break on custom fonts, ignore Variable Font weight
  settings, and produce text that wraps in the wrong place. This skill
  embeds every glyph as a `<path>`, so nothing breaks regardless of which
  font you use.

- **Solo developers polishing their GitHub READMEs.**
  PNGs blur on high-DPI displays, balloon in size, and resist edits. SVGs
  solve all three.

- **Engineers receiving HTML mockups from designers.**
  You get an SVG that matches what the designer saw in their browser, ready
  to paste into your project.

## Why does it matter?

Banner images in a README are usually PNGs. PNGs have downsides:

- **They blur on some screens.** (Retina displays magnify them, and the
  file gets heavy if you compensate.)
- **You have to re-export when one color changes.**
- **The text is baked in.** No editing.

SVGs are different:

- **Crisp at any resolution** (vector format)
- **Smaller files** (often half the PNG size for the same content)
- **Editable as code** for text, color, and layout

Converting HTML to SVG sounds simple, but in practice you hit:

- Bold / SemiBold weights don't render correctly
- Wrap points drift compared to the browser
- GitHub's SVG sandbox strips your fonts and the text disappears

This skill handles all of that.

## What does it do?

| Capability | Detail |
|------------|--------|
| HTML → SVG conversion | Reads your preview HTML and writes out an SVG. |
| Font path embedding | Every glyph becomes a `<path>`, so it survives any environment. |
| Weight & optical sizing | Reproduces Variable Font axes (`wght`, `opsz`) accurately. |
| Wrap parity | Line breaks match what the browser produces, character for character. |
| Visual verification | Rasterizes the SVG back to PNG and shows it next to the original for diffing. |

## Example

### The source HTML (`brand-hero.html`)

A typographic banner like this:

```html
<div class="hero">
  <div class="eyebrow">winsmux · v0.24.5 · apache 2.0</div>
  <h1 class="title">Governance for<br>AI agents <span class="em">on Windows.</span></h1>
  <p class="sub">Permissions, approval workflows, and audit logging…</p>
  ...
</div>
```

### What you ask Claude Code

> "Convert preview/brand-hero.html into an SVG"

### What you get

An SVG (`examples/brand-hero.svg`) that matches the browser rendering — the
image at the top of this README. The file shrinks from 139 KB (PNG) to
56 KB (SVG).

## Compare PNG vs SVG side-by-side

The skill produces SVGs that look identical to the PNG you'd get from a
browser screenshot — but at a fraction of the file size, and crisp at any
resolution.

| Original PNG | This skill's SVG |
|:---:|:---:|
| <img src="examples/brand-hero.png" width="100%" alt="brand-hero PNG"> | <img src="examples/brand-hero.svg" width="100%" alt="brand-hero SVG"> |
| 139 KB · 1280×640 raster | **56 KB** · vector (any size) |

Both render the same content. The SVG is **60 % smaller** and stays crisp on
Retina, 4K, and zoomed-in views — try right-clicking the SVG and "Open image
in new tab", then zoom to 400 %.

## Installation

This skill follows the official [Claude Code skill convention](https://code.claude.com/docs/en/skills).
Pick the install location that matches the scope you want.

| Location | Path | Available in |
|----------|------|--------------|
| **Personal** *(recommended)* | `~/.claude/skills/html-to-svg/` | All your projects |
| **Project** | `<repo>/.claude/skills/html-to-svg/` | One repository only |
| **Plugin** | `<plugin>/skills/html-to-svg/` | Wherever the plugin is enabled |

The directory layout matches the official skill structure:

```
html-to-svg/
├── SKILL.md                   # required — the skill manifest Claude reads
├── references/                # optional — loaded only when needed
│   ├── fontkit-vf.md
│   └── template-script.md
└── examples/                  # optional — for human reference, not loaded
    ├── brand-hero.png
    └── brand-hero.svg
```

Only `SKILL.md` and `references/` are required for Claude. `examples/` is just
for humans browsing the repo.

### Quick install (Personal)

Pick whichever fits your shell:

**Windows (PowerShell)**
```powershell
git clone https://github.com/Sora-bluesky/html-to-svg "$HOME\.claude\skills\html-to-svg"
```

**macOS / Linux (bash / zsh)**
```bash
git clone https://github.com/Sora-bluesky/html-to-svg ~/.claude/skills/html-to-svg
```

That's it. Claude Code watches `~/.claude/skills/` and picks up new skills
**without a restart** (the only exception is when you create the top-level
`~/.claude/skills/` directory for the very first time).

### Verify it loaded

In a Claude Code session:

```
What skills are available?
```

You should see `html-to-svg` listed. You can also auto-complete `/html-` and
the menu will show it.

### Update later

```bash
cd ~/.claude/skills/html-to-svg && git pull
```

## How to use

The skill is triggered three ways. Pick whatever feels natural.

### Way 1 — Just describe what you want

Claude Code reads the skill's description and decides on its own. Any of these
work:

- "Convert preview/brand-hero.html into a GitHub-ready SVG"
- "Make an SVG from this banner HTML"
- "Turn this HTML into an SVG that won't break on GitHub"
- "I exported assets from Claude Design — convert them to SVG"

### Way 2 — Invoke the slash command directly

Type `/` in Claude Code and pick `html-to-svg`, or just type:

```
/html-to-svg preview/brand-hero.html
```

The slash command always works regardless of phrasing.

### Way 3 — Reference the file by path

Drop a path into the chat and ask for SVG conversion:

```
@preview/brand-hero.html convert this to SVG
```

### What happens next

Whichever route you take, Claude Code runs the full pipeline:

1. Reads the HTML and any linked CSS
2. Inspects font files to detect Variable Font axes
3. Installs `fontkit`, `playwright`, `svgo` in a temp workspace (first run only)
4. Generates the SVG with all glyphs as paths
5. Rasterizes the result back to PNG and shows you both side-by-side
6. Minifies with SVGO (typically halves the size)
7. Drops the verified SVG into your `assets/` folder

### Use the SVG in your README

```markdown
![hero](assets/brand-hero.svg)
```

Works on GitHub, GitLab, and anywhere `<img src="*.svg">` is supported.

## Requirements

- Windows, macOS, or Linux (all three work)
- Node.js (with `npm`)
- Claude Code

The npm packages (`fontkit`, `svgo`, `playwright`) are installed
automatically on first run.

## How it works (for the technically curious)

Under the hood the skill uses [`fontkit`](https://github.com/foliojs/fontkit)
for font handling. `fontkit` was chosen over the more popular `opentype.js`
because `fontkit` actually applies Variable Font weight (`wght`) and optical
sizing (`opsz`) settings correctly. `opentype.js` silently ignores them and
returns the default-instance glyph paths.

Details:
- [`references/fontkit-vf.md`](references/fontkit-vf.md) — why fontkit, with
  proof-of-failure code for opentype.js
- [`references/template-script.md`](references/template-script.md) — full
  reference scripts for generation, rasterization, and minification

## License

[MIT License](LICENSE) — free for commercial use and modification.

## Author

Sora ([@sora_biz](https://x.com/sora_biz))
