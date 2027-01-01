# 3D Developer Portfolio

The personal portfolio website of **Mohammadreza Javaheri**, an AI engineer and software engineer with a C#/.NET background. It is an interactive 3D portfolio built with **Next.js**, **React Three Fiber** and **Tailwind CSS**, with a 3D mechanical keyboard hero scene, seasonal themes, English/Persian language support, and an admin panel backed by a small FastAPI content API.

## Highlights

- **Interactive 3D keyboard**: a mechanical keyboard rendered with React Three Fiber and Three.js. Keys react to real key presses with animations and sound effects.
- **Seasonal themes**: four visual themes (winter, spring, summer, autumn) that restyle the UI and the 3D scene.
- **Project showcase**: project cards with images, details and links, with a compact layout and a show-more control on desktop and a swipeable carousel on mobile.
- **Bilingual (English / Persian)**: a lightweight i18n layer with a language picker.
- **Admin panel** at `/admin` to add, edit, reorder and manage project images.
- **Content API**: a FastAPI service that stores projects in PostgreSQL and images in MinIO/S3-compatible storage, and returns signed image URLs.
- Smooth scrolling, reveal animations, custom cursor and responsive layout.

## Tech stack

| Layer | Technology |
|-------|------------|
| Frontend | Next.js 16 (App Router), React 19, TypeScript |
| 3D | React Three Fiber, drei, Three.js |
| Styling | Tailwind CSS v4 |
| Scroll | Lenis |
| Backend | FastAPI (Python), PostgreSQL, MinIO |
| Deployment | Docker Compose |

## Architecture

```mermaid
graph LR
    Browser[Browser] --> Web[Next.js app<br/>3D scene, projects, /admin]
    Web -->|/api routes proxy| API[FastAPI content API]
    API --> PG[(PostgreSQL)]
    API --> MinIO[(MinIO / S3 storage)]
```

## Getting started

```bash
git clone https://github.com/mmrzjavv/3d-developer-portfolio.git
cd 3d-developer-portfolio
npm install
npm run dev
```

### Content API

```bash
cd backend
uv venv .venv
uv pip install --python .venv/bin/python -r requirements.txt
cp .env.example .env   # fill in PostgreSQL, MinIO and ADMIN_TOKEN values
.venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000
```

The Next.js app proxies requests to `PORTFOLIO_API_URL` (default `http://127.0.0.1:8000`). See [backend/README.md](backend/README.md) for details.

### Docker

```bash
docker compose -f docker-compose.server.yml up -d --build
```

The compose file expects an external Docker network named `chat-app-net` and a `backend/.env.server` file, and publishes the web app on port 3050.

## Project structure

```text
app/            Next.js pages, /admin and API routes
components/     3D keyboard, project showcase, theme and language pickers
lib/            i18n, seasons, skills, project helpers
data/           bundled project data
public/         images, fonts, sounds, CV PDFs
backend/        FastAPI content API (PostgreSQL + MinIO)
```

## Credits and license

Based on a template by Txema Albero, adapted and extended for this portfolio.

Released under the [MIT License](LICENSE). The original copyright notice is kept in the license file.
