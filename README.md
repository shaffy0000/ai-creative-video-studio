# AI Creative Video Studio

**A production workspace for building short films from AI-generated images and video: plan scenes, generate takes, pick the best ones and export one rough-cut MP4.**

> 🔒 Source code is private. This repository is a showcase of the project.

![Asset library](screenshots/01-asset-library.png)

## Overview

AI Creative Video Studio is a full-stack web app (final-year project) that turns a written production brief into a finished rough cut. A **Project** is one film with a target runtime. It holds **Characters** (a master image plus ordered reference images), **Scenes** (each with a 9-section production brief) and **Shots** (one clip each, with its own generation method, prompts, references and takes).

Images and video are generated through Alibaba Cloud Model Studio (DashScope: `wan2.7-image` for stills, `happyhorse-1.1` for text-, image- and reference-to-video). The approved take of every shot is then normalized and joined into a single H.264/AAC MP4 with FFmpeg.

The app runs in **Mock Mode** by default: every generation produces a clearly labelled placeholder, so the whole flow can be learned and tested without spending API credits.

## Key features

- **Project / Character / Scene / Shot model** with a live runtime tracker (target vs. selected runtime, gap, completed shots).
- **Production brief workflow**: paste the sections of a production PDF (What the Viewer Sees, Image Prompt, Video Prompt, Narration, On-Screen Text, Sound, Cut into Next Scene, Watch Out) and create a pre-filled Shot from the brief in one click.
- **Six shot methods**: Generate Image then Animate, Reference-to-Video, Text-to-Video, Still + Ken Burns, Built-in Editor placeholder, and Existing / Uploaded Video. Only the actions that fit the chosen method are shown, and each Generate button lists exactly what is still missing.
- **Ordered reference images with roles** (Identity, Product, Composition, Style, Previous-Frame Continuity) sent to the model in a fixed order, with a per-model reference limit enforced.
- **Takes and approval**: each request keeps 1 to 4 takes; approve an image, animate it, compare takes and choose a Final Take per shot.
- **Async job pipeline**: provider task submission, background polling with timeout and retry, cancel/resume polling, and job cards that show provider, model, HTTP status and the sanitized provider response (never the key).
- **Local FFmpeg clip tools (no credits)**: Ken Burns clip from a still, labelled placeholder clips, frame-accurate trim, extract last frame as a continuity reference.
- **Rough-cut export**: every clip is scaled, padded, re-timed and given an audio track if it has none, then concatenated, so mixed resolutions and aspect ratios join safely.
- **Asset library** with type filters (character images, scene images, uploads, generated videos, exports, Ken Burns clips, trims, extracted frames) and REF-n labels.
- **Safety by design**: nothing is generated until a button is pressed, a request preview shows the expected API calls first, the API key is never returned by the API or logged, and an optional PIN lock screen protects the app.
- **Project tools**: duplicate, archive and export a project backup.

## Tech stack

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2-D71F00?logo=sqlalchemy&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?logo=ffmpeg&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

- **Frontend:** React 18 + TypeScript, built with Vite; Playwright UI acceptance script
- **Backend:** FastAPI, Pydantic v2 / pydantic-settings, SQLAlchemy 2 on SQLite, httpx, Pillow
- **Media:** FFmpeg (bundled through `imageio-ffmpeg` when not on PATH)
- **AI providers:** Alibaba Cloud Model Studio / DashScope (image, T2V, I2V, R2V) behind a provider layer with a Mock provider
- **Testing / deploy:** pytest suite, Dockerfile and docker-compose (FastAPI also serves the built UI as a single process)

## Screenshots

| | |
|---|---|
| ![Asset library](screenshots/01-asset-library.png) **Asset library** with type filters and per-asset actions | ![Scenes and shots](screenshots/02-scenes-and-shots.png) **Scenes & Shots** with production brief and step tracker |
| ![Create](screenshots/03-create-generation.png) **Create**: character, image, animate, T2V and R2V generation | ![Characters](screenshots/04-characters.png) **Characters**: master image + ordered references |
| ![Export](screenshots/05-export-rough-cut.png) **Export**: ordered rough cut from Final Takes | ![Settings](screenshots/06-settings-mock-mode.png) **Settings**: provider, Mock Mode and models |

<sub>Screenshots taken locally in Mock Mode with a demo project.</sub>

## Architecture / how it works

```mermaid
flowchart LR
    UI["React + TS SPA<br/>(Vite build)"] -->|REST /api| API["FastAPI routes"]
    API --> DB[("SQLite<br/>projects, scenes, shots,<br/>jobs, assets")]
    API --> JOBS["Job worker<br/>submit + poll"]
    JOBS --> PROV{"Provider layer"}
    PROV -->|default| MOCK["Mock provider<br/>labelled placeholders"]
    PROV -->|opt-in| DS["DashScope<br/>wan2.7-image / happyhorse-1.1"]
    JOBS --> STORE["Local asset storage<br/>/media"]
    API --> FF["FFmpeg tools<br/>Ken Burns, trim, last frame,<br/>normalize + concat export"]
    FF --> STORE
```

1. The user creates a project, characters and scenes, and fills in each scene's production brief.
2. A shot's Generate button creates a **job**. The job worker submits it to the selected provider (Mock by default), polls the provider task until it finishes, downloads the result and stores it as an asset.
3. The user approves an image, animates it or generates video directly, then marks one take as the shot's **Final Take**.
4. Export walks the included scenes in order, normalizes every Final Take with FFmpeg and concatenates them into one rough-cut MP4.

## Status

Working prototype built as a final-year project. The full flow runs end to end in Mock Mode; live generation through DashScope is implemented and was verified against the provider's async task API. Backend covered by a pytest suite.
