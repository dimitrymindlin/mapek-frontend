# MAPEK Conversational XAI System - Frontend

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE) [![Node.js](https://img.shields.io/badge/Node.js-18.14%2B-43853d.svg)](package.json)

> Official frontend for the HAI 2025 paper "Towards Co-Constructed Explanations: A Multi-Agent Reasoning-Based Conversational System for Adaptive Explanations".

## Quick Links
- Paper (preprint coming soon)
- [Backend repository](https://github.com/dimitrymindlin/mapek-backend)
- [Design assets](./static/adult_intro)
- [Experiment log schema](./src/routes/api)

## Requirements & Installation

### Prerequisites
- Node.js 20-alpine
- npm 9 or newer
- Running instance of the MAPEK backend (default `http://localhost:4555/`)
- PostgreSQL 14+ for logging study events (optional during UI development)

### Environment variables
Copy `.env.template` to `.env` and adjust as needed:

```bash
PUBLIC_BACKEND_URL=http://localhost:4555/
PUBLIC_DATASET_NAME=adult
PUBLIC_INTRO_TEST_CYCLES=2
PUBLIC_TEACH_TEST_CYCLES=2
PUBLIC_FINAL_TEST_CYCLES=2
POSTGRES_HOST=127.0.0.1
POSTGRES_PORT=5432
POSTGRES_USER=postgres
POSTGRES_PASSWORD=example
POSTGRES_DB=mapek
```

- `PUBLIC_BACKEND_URL` must end with a trailing slash and point to the Flask backend.
- PostgreSQL credentials are consumed by `src/lib/pg.ts` to persist experiment logs through the SvelteKit endpoints under `src/routes/api`.

### Installation
1. Install dependencies
   ```bash
   npm install
   ```
2. Start the development server (served under the `base` path configured in `svelte.config.js`)
   ```bash
   npm run dev
   ```
3. Navigate to `http://localhost:3000/prolific-xai-904dm` to access the participant flow.

## Quick Start
1. Ensure the backend is reachable (`curl http://localhost:4555/init?user_id=TEST&study_group=chat` should return JSON).
2. Launch the frontend via `npm run dev`.
3. Step through the intro wizard. The first animated example is served from `static/adult_intro`, and the consent PDF is bundled as `Consent.pdf`.

## Project structure
```
mapek-frontend/
├── src/
│   ├── lib/                 # Shared utilities, backend client, custom components
│   ├── routes/              # SvelteKit pages and server endpoints
│   │   ├── api/             # API routes proxying to Postgres and backend
│   │   ├── intro/           # Multi-step onboarding and consent flow
│   │   └── experiment/      # Core teaching/testing experience
│   └── lib/components/TTM-* # Chatbot, datapoint, and UI widgets
├── static/                  # Consent PDF, onboarding GIFs, favicon
├── svelte.config.js         # SvelteKit configuration (includes base path)
└── vite.config.ts           # Vite bundler configuration
```

## Troubleshooting
- **Failed to load resource (init)** - confirm `PUBLIC_BACKEND_URL` is reachable. The backend defaults to port 4555 (`python -m flask --app flask_app run --port=4555`).
- **`ECONNREFUSED 127.0.0.1:5432` in `src/lib/pg.ts`** - start PostgreSQL or update the `.env` to point to an accessible instance; the UI can run without logging by skipping the API calls, but study data will not be captured.
- **Static assets return 404** - `assetBase` relies on `$app/paths.assets`. Ensure `svelte.config.js` base matches the deployment path and that the corresponding files exist in `static/`.

## Known Limitations
- `npm run check` currently reports TypeScript and accessibility errors across the questionnaire and chat components. These diagnostics were present in the study build and can be ignored when reproducing the experiment; no runtime issues were observed.
- The stylesheet uses PostCSS nesting (`@apply` inside nested selectors). Vite will log warnings during `npm run dev`/`npm run build`; they do not block the Docker or local workflow used in the paper.

```
@inproceedings{Mindlin2025MAPEK,
  author    = {Mindlin, Dimitry, Meisam Booshehri, and Philipp Cimiano},
  title     = {Towards Co-Constructed Explanations: A Multi-Agent Reasoning-Based Conversational System for Adaptive Explanations.},
  booktitle = {Proceedings of the 13th International Conference on Human-Agent Interaction. 2025},
  year      = {2025},
}
```

## License
Released under the [MIT License](./LICENSE). The backend repository uses the same license to simplify redistribution of the combined system.

## Contact
For questions about the UI or experiment deployment, email dimitry.mindlin@uni-bielefeld.de.
