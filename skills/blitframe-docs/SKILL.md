---
name: blitframe-docs
description: Finds and reads the Blitframe documentation. Covers the list of docs pages, fetching any page or one section of it as Markdown, llms.txt, the OpenAPI document, and the MCP tools and resources that return the same pages. Use when a Blitframe question is not answered by the other blitframe skills, when an exact field, limit, error code, endpoint or webhook event is needed, or before telling the user that Blitframe cannot do something.
license: MIT
---

# Blitframe docs

The docs are the source of truth for fields, limits and error codes. Look a fact up instead of guessing it. MCP tools are written `blitframe:<tool>`.

## How to read a page

| You want | Fetch |
|---|---|
| A page as Markdown | `https://blitframe.com/docs/blitframe/<page>.md` |
| One section of a page | `https://blitframe.com/docs/blitframe/<page>/<section>.md`, where `<section>` is the id of a `##` heading: its words in lower case, joined by hyphens |
| The list of pages | `https://blitframe.com/docs/blitframe/llms.txt` |
| Every product's docs | `https://blitframe.com/docs/llms.txt` |
| The same page for people | `https://blitframe.com/docs/blitframe/<page>` |

Over MCP, without fetching anything:

- `blitframe:read_docs` without arguments lists every page with its section ids. With `page`, it returns that page; with `page` and `section`, one section.
- `blitframe:read_data_json_reference` returns the composition format reference: without arguments the editing rules and a section index, then one `section` at a time.
- The pages are also MCP resources: `blitframe://docs/<page>`, and `blitframe://docs/data-json-format/<section>` for each section of the format reference.

A few pages show pictures, as Markdown images with a description. An image address that starts with `/docs/` is on the same host as the page, `blitframe.com`; the description says what the picture shows, so you rarely need to fetch it.

Prefer one section over a whole page: the format reference alone is very long. A section fetched on its own keeps the page's links, so a link such as `(#blend-modes-and-effects)` points at another section of the same page: fetch it as `<page>/blend-modes-and-effects.md`.

## Pages

| Page | What it answers |
|---|---|
| [`quickstart`](https://blitframe.com/docs/blitframe/quickstart.md) | A first video with the API, from a sample composition to a saved MP4, in curl, Python, Node.js, PHP, Ruby, Go, C# and Java, and what to check when it fails |
| [`quickstart-agent`](https://blitframe.com/docs/blitframe/quickstart-agent.md) | A first video with an AI agent: connecting Claude, Codex, Cursor, VS Code or Gemini CLI, then asking for a video in plain words |
| [`examples`](https://blitframe.com/docs/blitframe/examples.md) | The whole flow as one program, in the same languages |
| [`creative-dashboard`](https://blitframe.com/docs/blitframe/creative-dashboard.md) | An example app: one ad template as a campaign of cards, each a variation, saved with batches of variations and rendered in one batch |
| [`sheet-to-videos`](https://blitframe.com/docs/blitframe/sheet-to-videos.md) | An example app: a product sheet rendered as one video per row, in one batch render with replacements |
| [`live-ad-builder`](https://blitframe.com/docs/blitframe/live-ad-builder.md) | An example app: changing an ad's pictures and text, or uploading your own image, and watching the new video play while it renders |
| [`concepts`](https://blitframe.com/docs/blitframe/concepts.md) | The terms (project, version, head, variation, render, replacement, upload, render seconds) and how they fit together; the free trial and plans |
| [`authentication`](https://blitframe.com/docs/blitframe/authentication.md) | API keys: creating, listing, revoking, who can revoke which |
| [`projects`](https://blitframe.com/docs/blitframe/projects.md) | Projects, editing a project, paths and file types, undo, duplicating a project, versions, exporting a version |
| [`variations`](https://blitframe.com/docs/blitframe/variations.md) | A second edition of a template in the same project: creating a variation or many at once (a batch of variations), editing, rendering and deleting one, its history, and when a copy or replacements fit better |
| [`uploads`](https://blitframe.com/docs/blitframe/uploads.md) | Large files, multipart uploads, ZIP import, copying files, file capabilities |
| [`after-effects`](https://blitframe.com/docs/blitframe/after-effects.md) | Installing Blitframe for After Effects, connecting it to a workspace, exporting a composition to Blitframe (or locally, then uploading the ZIP) and rendering it, importing a Blitframe project back into After Effects, exporting with Bodymovin, tips for fast renders |
| [`after-effects-support`](https://blitframe.com/docs/blitframe/after-effects-support.md) | Which After Effects features render: layers, transforms, masks, shapes, blend modes, text, expressions, layer styles, effects; the media files a template can use; what the Validator list gets wrong |
| [`data-json`](https://blitframe.com/docs/blitframe/data-json.md) | A complete small composition, and what Blitframe checks |
| [`data-json-format`](https://blitframe.com/docs/blitframe/data-json-format.md) | The full composition format reference |
| [`fonts`](https://blitframe.com/docs/blitframe/fonts.md) | Project fonts, the font library, license confirmation |
| [`layers`](https://blitframe.com/docs/blitframe/layers.md) | Finding a version's layers, and what a replacement can change in text, fonts, images and video |
| [`text-fitting`](https://blitframe.com/docs/blitframe/text-fitting.md) | Keeping replaced copy inside its space |
| [`renders`](https://blitframe.com/docs/blitframe/renders.md) | Formats, quality, status, output, renders with replacements, batch renders (each row its own version or variation), archives, HTML5 ads, pricing, plan limits |
| [`render-links`](https://blitframe.com/docs/blitframe/render-links.md) | Render links |
| [`webhooks`](https://blitframe.com/docs/blitframe/webhooks.md) | Events, delivery, signatures, the delivery log |
| [`errors`](https://blitframe.com/docs/blitframe/errors.md) | Every error code and what to do, and what is safe to retry |
| [`limits`](https://blitframe.com/docs/blitframe/limits.md) | Sizes, durations, counts, rate limits, plan limits, the render-second balance, retention |
| [`api`](https://blitframe.com/docs/blitframe/api.md) | Every REST endpoint, the conventions they share, and retrying safely with an `Idempotency-Key` |
| [`mcp`](https://blitframe.com/docs/blitframe/mcp.md) | Connecting an agent with an API key, signing in, the tools |
| [`agent-reference`](https://blitframe.com/docs/blitframe/agent-reference.md) | Every MCP tool, and the rules for using them: safety, workflow, editing, rendering, cost, retries, uploads, composition rules, errors |
| [`ai-agents`](https://blitframe.com/docs/blitframe/ai-agents.md) | What an agent gets: the MCP server, the skills and the plugin, and what to ask for |
| [`own-agent`](https://blitframe.com/docs/blitframe/own-agent.md) | Blitframe's tools in an agent built on Claude's or OpenAI's API, tool results and MCP protocol details |

Sections that are asked for often:

- Pricing and refunds: `https://blitframe.com/docs/blitframe/renders/pricing.md`
- Plan limits: `https://blitframe.com/docs/blitframe/limits/plan-limits.md`
- Render-second balance (`GET /v1/usage`): `https://blitframe.com/docs/blitframe/billing/balance.md`
- Retrying safely (idempotency keys): `https://blitframe.com/docs/blitframe/api/retrying-safely.md`
- Variations: `https://blitframe.com/docs/blitframe/variations.md`
- Webhook events: `https://blitframe.com/docs/blitframe/webhooks/events.md`
- Verifying webhook signatures: `https://blitframe.com/docs/blitframe/webhooks/verifying-signatures.md`
- Editing a project: `https://blitframe.com/docs/blitframe/projects/editing-a-project.md`
- Text and fonts in `data.json`: `https://blitframe.com/docs/blitframe/data-json-format/text-and-fonts.md`

## The REST API as a schema

- OpenAPI 3.1: `https://blitframe.com/docs/openapi/blitframe.json`.
- A page for every endpoint, with its fields and a request in curl, Python, Node.js, PHP, Ruby, Go, C# and Java: `https://blitframe.com/reference/blitframe`.
- Over MCP, each tool's input schema is the request's shape, and a tool runs the same operation as its REST endpoint.

## The account, not the product

Learn about workspaces, roles and signing in to Blitframe: `https://blitframe.com/docs/blitframe/workspaces.md` and `https://blitframe.com/docs/blitframe/account.md`; connecting agents is `https://blitframe.com/docs/blitframe/mcp.md`. Plans and prices are at `https://blitframe.com/pricing`; billing, the team and API keys are managed in the console at `https://app.blitframe.com/blitframe/`.

## If the docs do not answer it

Say so, and say what you checked. Do not present a guess about Blitframe as a fact. For a render or version that misbehaves, `blitframe:report_problem` (`POST /problem-reports`) reaches Blitframe support.
