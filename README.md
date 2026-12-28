# Docr — web application

Docr is the web client for a documentation workflow that connects to GitHub repositories and presents repository activity, generated documentation work, and related project controls.

This repository contains the Next.js frontend. The API and background processing live in the companion repository: [docr-api](https://github.com/thatcreativetayo/docr-api).

## Stack

- Next.js 16
- React 19
- Zustand for client state
- Axios for HTTP requests
- Framer Motion for interface animation
- Tailwind CSS 4

## Requirements

- Node.js compatible with Next.js 16
- pnpm

## Run locally

```bash
git clone https://github.com/thatcreativetayo/Docr.git
cd Docr
pnpm install
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000).

## Scripts

| Command | Purpose |
| --- | --- |
| `pnpm dev` | Start the development server |
| `pnpm build` | Build the application |
| `pnpm start` | Run the production server |
| `pnpm lint` | Run ESLint |

## Frontend and API boundary

The frontend communicates with the Docr API over HTTP. Run the API separately and configure the frontend's API base URL to match the local or deployed API origin. Keep credentials and server-only secrets in the API environment; browser-exposed variables must never contain private keys.

The API repository documents its own services, persistence, queues, and environment configuration: [Docr API README](https://github.com/thatcreativetayo/docr-api#readme).

## Development notes

- Keep UI state and presentation concerns in this repository.
- Keep GitHub credentials, database access, queue workers, and AI provider secrets on the server.
- When changing API contracts, update the frontend and API together and document the request/response shape.
- Run `pnpm lint` and `pnpm build` before submitting changes.

## Scope

This repository is the frontend application, not the complete Docr deployment. A successful local frontend build does not by itself verify OAuth, webhook processing, queue workers, AI generation, or GitHub write operations.

## License

No license is declared in the current package manifest. Contact the repository owner before reuse or redistribution.

## Architecture

See [ARCHITECTURE.md](ARCHITECTURE.md) for the frontend/API boundary, component responsibilities, and local development notes.
