# CodeViz Agent: Algorithm Visualisation for Programming Teaching

English · [中文](README.zh-CN.md)

A three-person team project for programming teachers, exploring how code understanding, algorithm animation and reusable teaching material can sit in one workflow. Entered in the preliminary round of the GOAI Global Open-source AI Challenge 2026 (Boundless Agents track, AI + Education). This repository is the frontend prototype.

## What it does

- Dashboard, code analysis, algorithm library and AI lesson-preparation pages.
- Paste or upload code; local keyword rules recognise bubble sort, binary search and breadth-first search (BFS).
- Interactive animations for the three built-in algorithms: play, pause, step forward and back, reset and speed control, with the code line, variable state and an explanation for each step.
- Save algorithms to a demo library kept in the browser's localStorage.
- Pick a courseware file to see a preset lesson-preparation result that demonstrates the intended flow.

## Scope of this prototype

There is no backend or LLM call yet, and uploaded programs are not executed. Animations come from built-in implementations of the three algorithms, not from tracing arbitrary code. When recognition finds no match it falls back to bubble sort, and the confidence shown on the page is a fixed demo value. Courseware uploads are not parsed.

The [technical proposal](docs/方案说明.pdf) (Chinese) describes the planned full system: an agent that plans visualisations through an intermediate trace representation, sandboxed execution and a teaching-resource library. The code in this repository is the proof of concept.

## Tech stack and running locally

Vue 3, TypeScript, Vite, Vue Router, Pinia, Element Plus.

Requires Node.js 22.12 or later and npm:

```bash
cd web
npm ci
npm run dev
```

Open the local address printed in the terminal. Production build and preview:

```bash
npm run build
npm run preview
```

The build is written to `web/dist/`. Routing uses HTML5 history mode, so a deployment must fall back to `index.html` for unknown paths; deploying under a sub-path also needs the Vite `base` and router base set.

## Layout

```text
web/                  frontend source, dependency list and lockfile
  src/algorithms/     step generators for the three algorithms
  src/components/     animation, player and code panels
  src/views/          pages
  src/stores/         state and the local library
  src/mock/           demo data
docs/方案说明.pdf      technical proposal (Chinese)
docs/作品介绍.txt      competition entry description (Chinese)
demo/demo.mp4         competition demo video
```

[Technical proposal](docs/方案说明.pdf) · [Entry description](docs/作品介绍.txt) · [Demo video](demo/demo.mp4)

## Source

Collected from the team's source folder and competition materials. The original source repository is https://github.com/ThreeCircles666/algrithm-drawer. Business logic is unchanged. No open-source licence has been chosen yet.
