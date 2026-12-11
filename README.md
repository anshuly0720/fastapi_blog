# FastAPI Blog

A blog application built with FastAPI — server-rendered pages with Jinja2 alongside a JSON API.

## Stack

- **FastAPI** — web framework
- **Pydantic** — request and response validation
- **Jinja2** — server-side templates
- **Bootstrap 5** — styling, with a dark mode toggle
- **uv** — dependency management

## Running locally

Requires Python 3.13+ and [uv](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/anshuly0720/fastapi-blog.git
cd fastapi-blog
uv sync
uv run fastapi dev main.py
```

The app runs at `http://127.0.0.1:8000`, with interactive API docs at `/docs`.

## Routes

| Method | Path | Returns |
| --- | --- | --- |
| GET | `/`, `/posts` | Home page listing all posts |
| GET | `/posts/{post_id}` | Post detail page |
| GET | `/api/posts` | All posts as JSON |
| POST | `/api/posts` | Creates a post |
| GET | `/api/posts/{post_id}` | A single post as JSON |

HTML routes render templates; `/api/*` routes return JSON. Custom exception handlers inspect the request path and serve errors in whichever format suits the caller.

## Project structure

```
main.py            routes, exception handlers
schemas.py         Pydantic models
templates/         Jinja2 templates (layout, home, post, error)
static/            CSS, icons, images
```

## Status

Implemented:

- Routing and Jinja2 templates
- Static files and a shared base layout
- Post detail pages
- Custom error handling (HTML and JSON)
- Pydantic schemas and response models
- Creating posts through the API

Planned:

- Database with SQLAlchemy
- User accounts and authentication
- Editing and deleting posts
- Profile picture uploads
- Deployment

Posts currently live in an in-memory list and reset whenever the server restarts.
