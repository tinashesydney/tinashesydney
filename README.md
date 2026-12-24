# Tinashe Sydney

Open-source maintainer building Scripture verification, MCP servers, and digital humanities tools.

I maintain a small suite of MIT-licensed tools for checking, publishing, and exploring Bible study material, plus a video tool for dialogue-driven stories.

## Projects

### [scripture-verify](https://github.com/tinashesydney/scripture-verify)

A deterministic linter for Scripture citations, dated publisher quotation profiles, rabbinic references, Strong's numbers, and Open Study Format (OSF v1) studies.

- Home of the OSF v1 JSON Schema, with RFC 8785 content-hash validation
- SARIF 2.1.0 output and a GitHub Action for code scanning and pull request annotations
- Read-only stdio MCP server (`uvx scripture-verify mcp`) with an MCP Registry `server.json` — [M8ven Verified Publisher](https://m8ven.ai/mcp/tinashesydney/scripture-verify)
- Current version on `main`: 3.0.0

### [open-bible-magazine-builder](https://github.com/tinashesydney/open-bible-magazine-builder)

Turns Markdown Bible study notes into magazine-style A4 teaching books.

- Print-ready A4 PDF output through WeasyPrint, with an optional Typst renderer
- EPUB 3 export built with the Python standard library
- Compliance checks through `scripture-verify` and export to validated OSF v1 JSON
- Current version on `main`: 3.0.0

### [covenant-explorer](https://github.com/tinashesydney/covenant-explorer) · [Live Demo](https://covenant-explorer.apps.grok.bot)

An interactive web workspace for OSF v1 studies, live on Grok Build.

- Reads covenant passages beside Septuagint word bridges, rabbinic voices, Second Temple parallels, and an ancient Near East map
- Loads bundled studies, a remote `https` study by URL, or a dropped file, with share links
- Validates OSF v1 structure, ids, and content hashes in the browser
- Current version on `main`: 3.0.0

### [dialogue-reel](https://github.com/tinashesydney/dialogue-reel)

Turns a dialogue script and a folder of pictures into a narrated, captioned video with Python and FFmpeg.

- A voice per character through edge-tts, with slow zoom and pan on still pictures
- Burned-in captions with speaker names, plus an SRT file
- Background music that ducks under the voices, and loudness normalisation to -14 LUFS
- Landscape, vertical, and square output

## How the Scripture tools fit together

`open-bible-magazine-builder` compiles Markdown studies and exports OSF v1 JSON. `scripture-verify` checks citations, quotation limits, and OSF documents. `covenant-explorer` displays the resulting OSF v1 study in the browser.

## Contact

- X: [@tinashe_pastor](https://x.com/tinashe_pastor)
- GitHub: [github.com/tinashesydney](https://github.com/tinashesydney)

































