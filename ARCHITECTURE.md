# Docr web application architecture

This repository is the browser-facing Next.js application. The API and asynchronous processing are maintained separately in [docr-api](https://github.com/thatcreativetayo/docr-api).

## Component boundary

```mermaid
flowchart LR
  USER["User"] --> WEB["Docr Next.js app"]
  WEB <-->|HTTP requests| API["Docr API"]
  API --> DB[("MongoDB")]
  API --> QUEUE["BullMQ / Redis"]
  QUEUE --> WORKER["Background workers"]
  WORKER --> GH["GitHub API"]
  WORKER --> AI["Configured AI provider"]
  WORKER --> EMAIL["Resend"]
```

## Frontend responsibilities

- Render the product interface and repository/documentation workflows.
- Manage browser-side interaction state.
- Make HTTP requests to the API.
- Present API results and asynchronous job state.

## Backend responsibilities

The API owns authentication, GitHub integration, persistence, webhook handling, job queues, AI-provider access, patch application, and email delivery. Those responsibilities should not be moved into browser code because they require secrets or privileged access.

## Local development

Run the frontend and API as separate applications:

```bash
# frontend
pnpm install
pnpm dev
```

Then follow the API repository's README to configure and start its server and workers. Set the frontend API origin using the variable referenced by the HTTP client in this repository; verify the exact name in source before adding it to your local environment.

## Contract changes

When changing an endpoint, update both repositories in the same change set where practical. Document:

- HTTP method and path
- Authentication requirements
- Request body and query parameters
- Response shape
- Error responses
- Whether the operation completes synchronously or returns a background job

A running frontend does not prove that OAuth, webhooks, queues, AI generation, or GitHub writes are functioning. Verify those flows against a configured backend.
