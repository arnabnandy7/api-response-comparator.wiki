# Getting Started

## Prerequisites

- A current Node.js release compatible with Next.js 16
- npm
- Git, when cloning the repository

No environment variables or hostname allowlist are required. Remote targets are
validated dynamically by the server-side proxy.

## Run locally

```bash
git clone https://github.com/arnabnandy7/api-response-comparator.git
cd api-response-comparator
npm install
npm run dev
```

Open <http://localhost:3000>. Stop the server with `Ctrl+C`.

## First comparison

Paste these responses into the Dev and QA JSON fields.

**Dev**

```json
{"user":{"id":42,"name":"Ada","active":true}}
```

**QA**

```json
{"user":{"id":"42","name":"Ada Lovelace","active":true,"role":"admin"}}
```

Leave Prod blank and select **Compare**.

| Path | Type | Why |
| --- | --- | --- |
| `user.id` | `TYPE_CHANGE` | Number `42` became string `"42"`. |
| `user.name` | `CHANGED` | The string value changed. |
| `user.role` | `ADDED` | The path exists only in QA. |

Dev is the baseline because it is the first populated environment. See
[[Comparison Model]] for the full rules.

## Production build

```bash
npm run build
npm run start
```

The production server uses port 3000 by default. Set the standard `PORT`
environment variable before `npm run start` when another port is required.

Next, learn the three input workflows in [[User Guide]].

