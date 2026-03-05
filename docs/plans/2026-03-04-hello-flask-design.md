# hello-flask Design

**Date:** 2026-03-04

## Purpose

A minimal Flask "Hello, World!" web app for testing purposes. Git-ready and pushed to GitHub.

## Structure

```
hello-flask/
├── app.py            # Flask app with GET / returning "Hello, World!"
├── requirements.txt  # flask
├── .gitignore        # Standard Python ignores
└── README.md         # How to run it
```

## Architecture

- Single `app.py` with one route: `GET /` returns plain text "Hello, World!"
- No database, no templates, no auth
- `flask run` to start the dev server

## Git / GitHub

- `git init` + initial commit in `hello-flask/`
- New public GitHub repo `hello-flask` created via `gh` CLI
- Push `main` branch to remote
