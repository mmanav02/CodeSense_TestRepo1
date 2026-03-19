# Test repo for CodeSense Hunter → Coder → Evaluator flow

Use this as a checklist to create a **small GitHub repository** that exercises your local CodeSense backend (webhook → queue → workflow graph).

## What CodeSense expects (your server)

- **Webhook:** GitHub **Issue comment** on a **pull request** whose body contains `@CodeSense` (case-insensitive).
- **Token:** `GITHUB_TOKEN` in CodeSense `.env` must read the PR and clone the repo.
- **Evaluator:** Docker runs tests using the command in **CodeSense’s** [`codesense.yaml`](codesense.yaml) (not the test repo’s file):

  `PYTHONDONTWRITEBYTECODE=1 pytest -q -p no:cacheprovider`

- **Sandbox:** Only **pytest** is installed in the container (`setup_command` in CodeSense `codesense.yaml`). **Do not** depend on NumPy, requests, etc., unless you change CodeSense’s sandbox setup.

---

## 1. Create the GitHub repo

1. On GitHub: **New repository** → e.g. `codesense-flow-test` → public (simplest for token scopes) → create.
2. Clone it locally:

   ```bash
   git clone git@github.com:<you>/codesense-flow-test.git
   cd codesense-flow-test
   ```

---

## 2. Add minimal Python package + failing test (stdlib only)

Layout:

```text
codesense-flow-test/
  README.md
  codesense.yaml          # optional: documents intent; CodeSense still uses *its* yaml for the command
  src/
    __init__.py
    mathy.py              # module under test
  tests/
    test_mathy.py         # pytest
```

**`src/__init__.py`** — empty file.

**`src/mathy.py`** — intentional bug so tests fail until “fixed”:

```python
def add(a: int, b: int) -> int:
    return a - b  # wrong on purpose
```

**`tests/test_mathy.py`**

```python
from src.mathy import add


def test_add():
    assert add(2, 3) == 5
```

**`README.md`** — one line describing the repo.

**`codesense.yaml`** (optional, for humans / future use; mirror what CodeSense runs):

```yaml
testing:
  command: "PYTHONDONTWRITEBYTECODE=1 pytest -q -p no:cacheprovider"
```

**`pytest` discovery:** With `src/` layout, either:

- Run pytest from repo root with `PYTHONPATH=.` or install editable package, **or**
- Keep it simpler: put `mathy.py` at repo root and `tests/test_mathy.py` with `from mathy import add`.

Simplest tree (recommended):

```text
mathy.py
tests/test_mathy.py
README.md
```

**`mathy.py`**

```python
def add(a: int, b: int) -> int:
    return a - b
```

**`tests/test_mathy.py`**

```python
from mathy import add


def test_add():
    assert add(2, 3) == 5
```

Commit on `main`:

```bash
git checkout -b main
git add .
git commit -m "Initial: failing test for add()"
git push -u origin main
```

---

## 3. Open a PR so “changed files” exist

```bash
git checkout -b fix/add-bug-demo
# touch mathy.py or add a comment so the PR has a diff
echo "# demo" >> README.md
git add README.md
git commit -m "PR: touch README for CodeSense file list"
git push -u origin fix/add-bug-demo
```

On GitHub: **Compare & pull request** → `fix/add-bug-demo` → `main` → create PR.  
Note the **PR number** (e.g. `#1`).

---

## 4. Wire GitHub → your local CodeSense

1. Run CodeSense locally (with `.env` containing `GITHUB_TOKEN`, `OPENROUTER_API_KEY` if you use LLM):

   ```bash
   uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
   ```

2. Expose with ngrok:

   ```bash
   ngrok http 8000
   ```

3. In the **test repo**: **Settings → Webhooks → Add webhook**

   - **Payload URL:** `https://<your-ngrok-host>/webhook/github`
   - **Content type:** `application/json`
   - **Events:** choose **Issue comments** (not “everything”).
   - Save.

---

## 5. Trigger the graph

On the **PR** (conversation tab), add a comment:

```text
@CodeSense hello
```

Watch CodeSense logs: Hunter (PR file list + optional LLM dossier) → Coder (patch) → Evaluator (Docker + pytest).  
With the bug in `add()`, tests should **fail** until the model (or your manual patch) fixes `mathy.py`.

---

## 6. Revert / clean up after testing

1. **Close** the PR (or merge if you want to keep changes).
2. **Delete** the branch `fix/add-bug-demo` on GitHub if you no longer need it.
3. On `main`, restore `mathy.py` / tests if you merged a bad patch:

   ```bash
   git checkout main
   git pull
   # edit files back or git revert <sha>
   git push
   ```

4. **Disable or delete** the test-repo webhook when done so it does not hit ngrok.

---

## 7. Quick sanity checks before relying on the full LLM loop

- From repo root locally:

  ```bash
  PYTHONDONTWRITEBYTECODE=1 pytest -q -p no:cacheprovider
  ```

  Should **fail** with `assert add(2, 3) == 5` (expected for the broken `add`).

- `GITHUB_TOKEN` can `GET /repos/<owner>/<repo>/pulls/<n>/files` for that PR.

---

## Summary

| Piece | Role |
|-------|------|
| Small repo + pytest | Evaluator runs the same pytest command as CodeSense `codesense.yaml` |
| PR with changed files | Hunter gets a non-empty file list from GitHub |
| Webhook **issue_comment** + `@CodeSense` | Starts your local workflow |
| Optional `codesense.yaml` in test repo | Documents the test command; server still uses **CodeSense’s** yaml |

Feed this file to another agent or follow it step-by-step to scaffold `codesense-flow-test` and validate Hunter → Coder → Evaluator end-to-end.
