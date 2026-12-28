# GenAI Resume Assistant

<!-- live-demo:start -->
[![Live Demo](https://img.shields.io/badge/LIVE_DEMO-Open_App-087F6D?style=for-the-badge)](https://resume-assistant-seven.vercel.app/)

🌐 **Live App:** [https://resume-assistant-seven.vercel.app/](https://resume-assistant-seven.vercel.app/)

<!-- live-demo:end -->


[![GitHub repository](https://img.shields.io/static/v1?label=GitHub&message=kalyan870%2FGEN-AI-RESUME-ASSISTANT&color=181717&style=flat-square&logo=github)](https://github.com/kalyan870/GEN-AI-RESUME-ASSISTANT) [![Hosted preview](https://img.shields.io/badge/Hosted%20preview-Open-2ea44f?style=flat-square)](https://resume-assistant-seven.vercel.app/)

<p align="center"><strong>A generative-AI resume-writing concept for improving clarity, tailoring content to a role, and surfacing skills to consider.</strong></p>

## Live preview

![Live screenshot of GenAI Resume Assistant](docs/screenshots/live-preview.png)

[Open the live app →](https://resume-assistant-seven.vercel.app/)

## Demo

The repository notes list [the hosted resume assistant](https://resume-assistant-seven.vercel.app/). Hosting status may change.

## Project overview

The repo contains project copy, screenshots, and a workflow image. The application source and build/deployment files are not tracked here, so this is a project showcase rather than a locally reproducible codebase.

## Intended workflow

```mermaid
flowchart LR
  R[Resume draft] --> A[AI-assisted review — intended]
  J[Target role] --> A
  A --> S[Suggestions and skill guidance — intended]
  S --> U[User edits and approves]
```

The flow represents the intended user experience, not verified implementation details. AI-written content should be checked for factual accuracy and should not invent qualifications.

## Visuals

![Resume assistant workflow](RAG%20FOR%20GEN%20AI%20RESUME.png)

![Interface capture](IMG-20260508-WA0012.jpg)

![Interface capture](IMG-20260508-WA0013.jpg)

![Interface capture](IMG-20260508-WA0014.jpg)

## Reproduce locally

Source code is not included in this repository. Add the application source, configuration, install steps, and model/provider details before presenting it as a reproducible project.

## Architecture


![GEN-AI-RESUME-ASSISTANT architecture map](docs/images/gen-ai-resume-assistant-architecture.png)

[Architecture notes](docs/architecture.md) · [Editable SVG](docs/images/gen-ai-resume-assistant-architecture.svg)
