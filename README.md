# JARVIS × CodeVerse

An original, interactive **3D code intelligence command center** by Krish Kumar Suthar.

Explore a codebase as a network of files, inspect relationships, and interact with a local command assistant. Built with React, Three.js, GSAP and Vite.

## Features

- Interactive 3D dependency graph with orbit, zoom, selection, layouts and category filters.
- Source-file explorer and connection inspector.
- Local project folder and ZIP imports; public GitHub repository imports.
- Rules-based Jarvis assistant for architecture summaries, review markers, line counts and testing plans.
- Browser speech recognition and speech synthesis where supported.
- JSON static-analysis report export.
- Three explicitly illustrative project fixtures: FurniView AR, LegalGraph and VaultX.

## Quick start

Prerequisites: Node.js 20.19+ or 22.12+ and npm. Node.js 22 LTS or newer is recommended.

```bash
npm ci
npm run dev
```

Open the local URL printed by Vite (usually http://localhost:5173).

```bash
npm test
npm run build
npm run preview
```

The production output is in `dist/`. It can be hosted as a static website. No secret or API key is required.

## Architecture

```mermaid
flowchart TD
    A[Local folder or ZIP] --> C[File import and limits]
    B[Public GitHub API] --> C
    D[Illustrative demo fixtures] --> E[Static code analyzer]
    C --> E
    E --> F[Graph model: file nodes and import links]
    F --> G[Three.js interactive universe]
    F --> H[React file and dependency inspector]
    F --> I[Local rules-based Jarvis]
    J[Text commands or browser voice input] --> I
    I --> K[Response and optional speech output]
    F --> L[JSON analysis report]
```

## Project structure

```text
jarvis-codeverse/
├── src/
│   ├── main.jsx           # React UI, imports and commands
│   ├── graph.jsx          # Three.js scene and GSAP animation
│   ├── analysis.js        # Static analyzer, fixtures and assistant
│   └── style.css          # Responsive command-center interface
├── test/
│   └── analysis.test.js   # Node test suite
├── index.html
├── package.json
├── package-lock.json
├── vite.config.js
├── LICENSE
└── README.md
```

## Usage

1. Open a demonstrative project, or select **Import repository**.
2. Select a local project folder, source files, ZIP archive, or enter a public GitHub repository as `owner/repository`.
3. Rotate and zoom the graph; select a file to examine its content and resolved import relations.
4. Try commands such as **Map architecture**, **Review markers**, **Largest files**, **Testing plan**, **focus App.jsx**, or **reset camera**.
5. Select **Export report** to download a JSON analysis summary.

## Verification and limitations

The automated analyzer suite has six tests covering import resolution, scan counts, file filtering, demo integrity, assistant command routing and report accuracy. The original production build passed. Browser rendering, live GitHub access and microphone functionality require manual verification.

- The demo fixtures are illustrative, not actual exports of the named projects.
- Jarvis is deterministic and rules-based. It does not call GPT-6.3 Astra or another LLM.
- No custom backend server is required; public GitHub reads use the GitHub API directly and are subject to API rate limits and connectivity.
- Local imports remain in browser memory. Voice recognition may use the browser provider's service.
- Analysis resolves relative JavaScript/TypeScript imports and scans TODO/FIXME/HACK markers. It does not execute repository code or certify security, bugs or QA results.
- Local imports are limited to 220 visible files and 300 KB per file, with a 30 MB ZIP limit. Public GitHub imports fetch content for up to 35 files.
- WebGL and voice availability depend on the browser.

## Roadmap

- Optional API-backed LLM assistance with server-side secret management.
- More language-aware dependency extraction.
- Automated browser tests and device compatibility checks.
- Larger-graph performance improvements and persistent project workspaces.

## License

MIT — see [LICENSE](LICENSE).
