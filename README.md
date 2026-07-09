# figma-make-extract

![Python](https://img.shields.io/badge/python-3.8%2B-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Dependencies](https://img.shields.io/badge/deps-stdlib%20(%2Bzstandard%20for%20new%20files)-lightgrey)

Turn a **Figma Make (`.make`)** export back into something you can actually use:
a faithful **HTML preview** for humans, and a compact **structure digest** that an
LLM can read to understand and discuss the page. One command, no build step.

Works as a **Claude Code skill**, inside a **ChatGPT Custom GPT**, or as a plain
CLI script anywhere Python runs.

```bash
python scripts/figmake_extract.py yourfile.make
# → yourfile-preview.html   (faithful rendered page)
# → yourfile-structure.md   (semantic outline for an LLM)
```

---

## Why

A `.make` file is a zipped Figma binary — you can't open it, diff it, or hand it
to an assistant. This tool cracks it open and produces two complementary outputs:

- **`*-preview.html`** — the original page markup converted 1:1 to HTML (the
  captured styles are preserved as inline CSS + Tailwind classes). This is a
  *faithful extraction*, not a reconstruction: the tool never re-authors the page.
- **`*-structure.md`** — a lossy-but-compact semantic outline (landmarks,
  headings, nav, buttons, media, and the real copy, with wrapper `<div>` noise
  collapsed). Small enough to load into an LLM's context so it can reason about
  and discuss the page's structure.

## Features

- Faithful 1:1 HTML extraction from `canvas.fig` (no page regeneration)
- Compact semantic structure digest for LLM consumption
- Handles both container variants: **deflate** (older) and **zstd** (newer) chunks
- `--localize-icons` — inline remote images as data URIs (offline-proof previews)
- `--responsive` — fit the fixed-width desktop capture to any viewport
- `--dump-jsx` — export the exact source JSX before HTML conversion
- Identifies `.h2d` (html.to.design) files and explains why they aren't renderable
- Prints a version stamp and clear diagnostics on failure
- Pure standard library (only newer zstd files need the `zstandard` backend)

## Install

### Claude Code (skill)

```bash
mkdir -p ~/.claude/skills
cp -r figma-make-extract ~/.claude/skills/          # personal (all projects)
# or, per-project & shareable via git:
# mkdir -p .claude/skills && cp -r figma-make-extract .claude/skills/
```

`SKILL.md` sits at the folder root, so cloning/copying this repo into
`~/.claude/skills/figma-make-extract/` is a valid skill. Run `/skills` in Claude
Code to confirm it loaded, then drop a `.make` file in and ask to preview it.
(If `~/.claude/skills/` didn't exist before, restart Claude Code once.)

### ChatGPT (Custom GPT)

See [`chatgpt-instructions.md`](chatgpt-instructions.md). In short: create a
Custom GPT, enable **Code Interpreter & Data Analysis**, upload
`scripts/figmake_extract.py` as Knowledge, and paste in the provided instruction
block. Note: ChatGPT's sandbox has no internet, so newer **zstd** files only work
there if `zstandard` is preinstalled in the sandbox.

### Standalone CLI

No install — just run `scripts/figmake_extract.py` with Python 3.8+. For newer
(zstd) `.make` files: `pip install zstandard` (the script also auto-installs it
when it has network access).

## Usage

```bash
python scripts/figmake_extract.py file.make                 # preview + structure digest
python scripts/figmake_extract.py file.make --outdir out/   # choose output directory
python scripts/figmake_extract.py file.make --localize-icons# inline remote images (offline-proof)
python scripts/figmake_extract.py file.make --responsive    # fit capture to any viewport
python scripts/figmake_extract.py file.make --dump-jsx      # also export the raw source JSX
python scripts/figmake_extract.py file.make --no-preview    # digest only
python scripts/figmake_extract.py file.make --no-digest     # preview only
python scripts/figmake_extract.py file.make --summary-only  # quick inspect, no files
python scripts/figmake_extract.py file.make --json          # summary as JSON
python scripts/figmake_extract.py file.h2d                  # report the .h2d format
```

| Flag | Effect |
|------|--------|
| `--outdir DIR` | Where to write outputs (default: alongside the input) |
| `--localize-icons` | Download remote images and inline them as data URIs |
| `--responsive` | Scale the fixed-width capture to fit the viewport |
| `--dump-jsx` | Save the exact source JSX (`file.jsx`) |
| `--no-preview` / `--no-digest` | Skip one of the two artifacts |
| `--summary-only` | Print a summary; write nothing |
| `--json` | Emit the summary as JSON |

## How it works

1. A `.make` is a ZIP: `meta.json`, `canvas.fig`, `thumbnail.png`, `images/`.
2. `canvas.fig` is Figma's `fig-make` binary — an 8-byte magic, a version, then
   length-prefixed compressed chunks. Chunk 0 is the kiwi schema; a later chunk
   holds the generated React/JSX for the page. Chunks are **deflate** in older
   exports and **zstd** in newer ones (auto-detected).
3. The tool decompresses every chunk, extracts the JSX region, and converts it to
   HTML (`className`→`class`, `style={{…}}` objects → inline CSS).
4. It wraps that in a self-contained preview (Tailwind CDN + a few shims), and
   separately parses it into a collapsed semantic outline for the digest.

Full format notes: [`docs/FILE-FORMAT.md`](docs/FILE-FORMAT.md).

## Fidelity & limitations

- **Faithful:** layout, structure, and text match the source.
- **Fixed-width:** captures are desktop snapshots — they scroll horizontally
  rather than reflowing to mobile (use `--responsive` to fit them).
- **Remote assets:** icons/logos are remote `<img>` URLs on html.to.design's
  bucket; they render only while those URLs stay live (use `--localize-icons`).
- **`.h2d` files** are html.to.design's encrypted import package and are **not**
  renderable — the renderable content is always in the `.make`.

## Contributing

Issues and PRs welcome — especially sample `.make` files that expose new
container variants. Please don't include private/proprietary page content in
test fixtures.

## License

MIT — see [`LICENSE`](LICENSE).
# figma-make-extract
