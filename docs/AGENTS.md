# Landing, PDF and share-card guidance

Paths start at repository root. Apply the [master and propagation rules](../AGENTS.md) first. This folder is the production Pages root with `.nojekyll`. Preserve the source files and confirm the requested output locally before any authorized publication.

| Output | Edit and verify |
|---|---|
| Web | Keep `docs/index.html` self-contained with inline CSS and vanilla JS, one light studio theme and no build. Check RU and EN in Comfort (short default) and Sport (full). Every visible string needs a `data-i18n` key. Language persists in `localStorage`. Neither `?mode=comfort` nor `?mode=sport` persists. |
| PDFs | Use `docs/build-pdf.sh` for the two A4 sheets in `#print` via `?lang=<l>&print=1`. Inspect both fresh `docs/dist/*.{en,ru}.pdf` exports. Check page count, text, legibility and entire blocks across page breaks. Move a block that cannot fit to the next sheet, regenerate and inspect again. |
| Share image | When the name, role or headline metrics change, use the command inside `docs/assets/og-card.html` to regenerate `docs/assets/og.jpg`. Inspect the saved image against the current facts. |

A browser exit code, a previous export or the live-screen layout alone cannot establish PDF or image quality.
