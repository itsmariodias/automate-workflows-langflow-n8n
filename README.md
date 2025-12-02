# Automate Workflows with n8n and LangFlow

This repository provides a demo of developing automated workflows using n8n and LangFlow as well as integrating LangFlow flows into n8n workflows. It includes a `pyproject.toml` for dependency management (used with the `uv` package manager) and example workflow JSON files you can import into the LangFlow and n8n UIs.

**Contents:** project code, `pyproject.toml`, and demo workflows in `langflow-workflows/` and `n8n-workflows/`.

**Note:** This README focuses on setting up LangFlow using `uv` (and the included `pyproject.toml`) and running n8n locally using `npx n8n`.

## Prerequisites
- Python 3.12+ (required by `pyproject.toml`)
- Node.js and npm (for running `npx n8n`)
- Git (to clone or update the repo)
- The `uv` package manager (install per your platform) — optional if you prefer using `pip`/`venv` directly

If you don't have `uv`, either install it following the official project docs or use a plain virtual environment and `pip` as shown below.

## Quick setup (recommended)
1. Clone the repo (if needed):

```bash
git clone https://github.com/itsmariodias/automate-workflows-langflow-n8n.git
cd automate-workflows-langflow-n8n
```

2. Create and activate a virtual environment (macOS / Linux / zsh):

```bash
python -m venv .venv
source .venv/bin/activate
```

3. Install dependencies using `uv` (preferred if you have `uv` installed). This will use the provided `pyproject.toml`:

```bash
# installs dependencies declared in pyproject.toml
uv install

# for production-only install
uv install --production
```

If you don't have `uv`, you can install the dependencies with `pip` after activating the venv. For this repo the main dependency is `langflow`:

```bash
pip install -U pip
pip install "langflow>=1.6.8"
```

## Environment variables

- The demo references environment variables. See the provided `.env.example` for the variables expected by the demo workflows (API keys, credentials, etc.).
- Copy the example to create your local `.env` and edit it with your values:

```bash
cp .env.example .env
# edit .env with your preferred editor, e.g.:
nano .env
```

## Running LangFlow (local)
With the virtual environment active and dependencies installed, start LangFlow using Python's module runner:

```bash
python -m langflow run --env-file .env
```

This will launch LangFlow. Use the web UI to import the LangFlow JSON workflow(s) located in `langflow-workflows/`.

## Running n8n (local)
You can run n8n directly with `npx` (no global install required):

```bash
npx n8n
```

Once n8n is running, open the n8n UI in your browser and import the JSON workflows found in `n8n-workflows/`.

If you prefer a global install use:

```bash
npm install -g n8n
n8n
```

## Demo workflows included
- LangFlow workflows (import into LangFlow UI):
  - `langflow-workflows/Student QnA Agent Demo.json`

- n8n workflows (import into n8n UI):
  - `n8n-workflows/Student Email Classifier + QnA Agent Demo.json`
  - `n8n-workflows/Student Email Classifier Demo.json`

Use the web UIs for each tool to import these JSON files and test the demo automation flows.

## Tips & notes
- Python version: `pyproject.toml` specifies `requires-python = ">=3.12"`. Use a compatible interpreter.
- `uv` is a modern package manager — consult its docs for platform-specific install commands.
- Use a virtual environment when testing locally to avoid polluting your global Python environment.

## Troubleshooting
- If `uv install` fails, confirm `uv` is installed and on your `PATH`, or use the `pip` fallback shown above.
- If `python -m langflow run` errors, ensure the venv is active and `langflow` is installed in that environment.
- For n8n issues, ensure your Node/npm version meets n8n requirements; consult n8n docs for upgrades.
- If you are on MacOS and face issues with LangFlow, ensure KMP_DUPLICATE_LIB_OK is set to TRUE in your environment to avoid library conflicts.

## Contributing
Open issues or PRs with clear descriptions and tests when applicable.
