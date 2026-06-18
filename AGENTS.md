# Capstone-Project (Diet Manager)

## Cursor Cloud specific instructions

### What's on `main`
The `main` branch is an early-stage skeleton, not a full application. It contains only:
- `diet_manager_notebook.ipynb` — a Jupyter notebook with placeholder Python functions (`recognize_food`, `retrieve_recipe`, `calculate_nutrition`, `check_diet_compliance`). The function bodies are stubs that reference undefined variables, so the cell only *defines* the functions; calling them as-is raises `NameError` until they are implemented.
- `diet_manager_workflow.json` — an n8n workflow definition (Telegram → image processing → Postgres → nutrition → compliance). Not runnable in this repo; import it into an n8n instance if needed.
- `README.md`

There is no `package.json` / `requirements.txt` on `main`. The full-stack implementation (Node/Express backend + React/Vite frontend) lives in unmerged `cursor/*` feature branches, not on `main`.

### Development environment
The only runnable artifact on `main` is the notebook, so the dev environment is Python + Jupyter inside a virtualenv at `.venv` (created/refreshed by the startup update script). It depends on the `python3.12-venv` system package (already present in the VM snapshot).

- Run Jupyter Lab: `.venv/bin/jupyter lab --ip=0.0.0.0 --port=8888 --no-browser --ServerApp.token="" --ServerApp.password=""` (serves at `http://localhost:8888/lab`).
- Execute the notebook headlessly (good for a quick check): `.venv/bin/jupyter nbconvert --to notebook --execute --stdout diet_manager_notebook.ipynb`.
- There are no automated tests, linters, or build steps configured on `main`.

Always invoke tools via the venv (`.venv/bin/...`); the system `python3` does not have Jupyter installed.
