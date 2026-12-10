# Frontend brief — TA-app

Status: historical draft. It fed ADR-0010 (TA-workspace), which supersedes it where they differ.

## Goal

A web app where a learner or career-changer explores the skill/task/occupation
graph and talks to the Talent Angels assistant. Inspiration for the *interactions*
(not the look or content): https://gitaviswa.vercel.app/ — a knowledge-graph app
with an explore view, step-by-step chains, search, and an "ask" box with cited
sources.

## Screens (v1, in build order)

1. **Chat** — ask a question, get the answer with cited graph nodes.
   API: `POST /v1/query`.
2. **Search + node page** — find a skill/occupation (Ctrl K), see its details.
   API: `POST /v1/capabilities/locate`.
3. **Graph explorer** — interactive neighbourhood of a node; hover/click to expand.
   Always a bounded neighbourhood, never the whole taxonomy.
   API: `connect`, `map`.
4. **Path view** — "I am X, I want to become Y" → learning route as steps.
   Equivalent of GitaViśva's "Lineage". API: `pathfind`, `roadmap`.
5. **Landing page** — story-style intro and guided entry points. Polish, last.

Out of v1: user accounts, saved notes/reflections, mobile app.

## Proposed stack (to confirm in the ADR)

- React + Vite + TypeScript + Tailwind + shadcn/ui (same as Lovable output).
- Graph: `react-force-graph` or Cytoscape.js (pick in ADR).
- Types generated from the FastAPI `/openapi.json` (`openapi-typescript`).
- Tests: Playwright, one smoke test per screen.
- Hosting: frontend on Vercel; FastAPI on a host that reaches Neo4j (Fly/Render).

## Workflow

- Lovable for visual prototyping with mock data, synced to a `TA-app` feature branch.
- Claude Code for API wiring, types, tests, DCO-signed PRs against `dev`.
- Installed tools: frontend-design plugin, Playwright / Context7 / shadcn MCPs.

## Rules that already apply

- App talks only to the TA-agents FastAPI edge; never Neo4j or `ta_taxonomies`.
- No scaffolding in TA-app before the stack ADR is merged.
- Only graph data is shown as taxonomy fact; model inference is labeled.
- Evidence is a pointer, not a payload (licensing). Own visual design; don't copy GitaViśva.

## Open questions

- Graph library choice.
- Where the FastAPI is hosted for the demo, and CORS origins.
- Do the capability endpoints return node/edge-shaped data a graph view can draw directly?
