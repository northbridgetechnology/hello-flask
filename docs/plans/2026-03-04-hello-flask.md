# hello-flask Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Create a minimal Flask "Hello, World!" app, git-initialized, and pushed to a new GitHub repo.

**Architecture:** Single `app.py` with one route. No templates, no DB, no extras. Flat file layout.

**Tech Stack:** Python 3, Flask, GitHub CLI (`gh`)

---

### Task 1: Create project files

**Files:**
- Create: `hello-flask/app.py`
- Create: `hello-flask/requirements.txt`
- Create: `hello-flask/.gitignore`
- Create: `hello-flask/README.md`

**Step 1: Write `app.py`**

```python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def hello():
    return "Hello, World!"

if __name__ == "__main__":
    app.run(debug=True)
```

**Step 2: Write `requirements.txt`**

```
flask
```

**Step 3: Write `.gitignore`**

```
__pycache__/
*.py[cod]
*.egg-info/
.env
venv/
.venv/
dist/
build/
.DS_Store
```

**Step 4: Write `README.md`**

```markdown
# hello-flask

A minimal Flask Hello World app.

## Run

```bash
pip install -r requirements.txt
flask run
```

Visit http://127.0.0.1:5000
```

---

### Task 2: Verify the app runs

**Step 1: Install dependencies**

Run: `pip install -r requirements.txt`
Expected: Flask installed successfully

**Step 2: Start the dev server**

Run: `flask run`
Expected: `Running on http://127.0.0.1:5000`

**Step 3: Verify the response**

Run: `curl http://127.0.0.1:5000`
Expected: `Hello, World!`

**Step 4: Stop the server** (`Ctrl+C`)

---

### Task 3: Initialize git and make initial commit

**Step 1: Init the repo**

```bash
cd hello-flask
git init
git branch -M main
```

**Step 2: Stage and commit**

```bash
git add app.py requirements.txt .gitignore README.md docs/
git commit -m "feat: initial hello-flask project"
```

Expected: commit succeeds, working tree clean

---

### Task 4: Create GitHub repo and push

**Step 1: Create repo via gh CLI**

```bash
gh repo create hello-flask --public --source=. --remote=origin --push
```

Expected: repo created at `https://github.com/<your-username>/hello-flask`, branch pushed

**Step 2: Verify**

```bash
git log --oneline
git remote -v
```

Expected: one commit, origin pointing to GitHub URL
