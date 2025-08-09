AGENTS GUIDE (lkpd)

Build/Serve:

- Local preview: npx docsify-cli serve docs
- Stop server: Ctrl+C. No CI build.
- No tests/linters configured. To run a single test (if added later), prefer: npm test -- <pattern>.

Style:

- Language: Markdown + HTML (Docsify). Keep pages in Bahasa Indonesia.
- Links: use hash routing (e.g., #/ma/README). Avoid absolute /docs paths.
- Structure: Content lives under docs/, downloads under docs/files/<jenjang>/<mapel>/.
- Formatting: Wrap lines reasonably; use heading levels consistently (H1 per page).
- Imports/Assets: Reference assets relative to docs/; use \_media/ for images, files/ for downloads.
- Types: Not applicable; no TS/JS build. Keep inline scripts minimal.
- Naming: kebab-case filenames; lowercase folders; descriptive file names for PDFs.
- Error handling: N/A at runtime; ensure links resolve and add \_404.md entries if needed.
- Navigation: Maintain \_navbar.md and \_sidebar.md; keep hash links consistent.

Agent notes:

- No Cursor/Copilot rules in repo. If you add tests/linters later, document commands here.
