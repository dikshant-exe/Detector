# Text Detection API (Legacy Prototype)

A Flask application that accepts text, forwards it to a third-party text-classification service, and returns the provider's response together with basic usage counters.

## What it contains

- A simple HTML form at `GET /api/detectText`.
- A JSON/form endpoint at `POST /api/detectText`.
- A health check at `GET /ping`.
- A usage summary at `GET /usage`.
- SQLAlchemy-backed request counters.
- A ZeroGPT web-service integration in `functions.py`.

## API

### `POST /api/detectText`

Send JSON:

```json
{ "text": "Text to submit for analysis." }
```

The response contains provider-derived fields such as `isHuman`, `fakePercentage`, `aiWords`, and `textWords`, plus a status and feedback message.

### Other endpoints

| Method | Path | Purpose |
|---|---|---|
| GET | `/` | Lists available endpoints |
| GET | `/ping` | Health check |
| GET | `/usage` | Returns aggregate usage counters |
| GET | `/api/detectText` | Serves the basic HTML form |
| POST | `/api/detectText` | Submits text for provider analysis |

## Run locally

Requires Python 3.10+.

```bash
git clone https://github.com/dikshant-exe/Detector.git
cd Detector
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

Set a private Flask secret before running:

```bash
# Windows PowerShell
$env:SECRET_KEY = "replace-with-a-long-random-value"
flask --app main run
```

The application defaults to a SQLite database under `/tmp` when `DATABASE_URL` is not supplied.

## Important limitations

- This is a **legacy integration prototype**, not an independently trained AI detector.
- It relies on a third-party service and its undocumented or changeable response format; the integration may stop working without notice.
- AI-text detectors can produce false positives and false negatives. Their scores are not proof of authorship and should not be used for grading, discipline, hiring, or other high-stakes decisions.
- Do not submit private, confidential, or personal text to a third-party service unless you have permission and understand that provider's data practices.
- The current usage model is a single aggregate counter, not authenticated per-user quotas.

The former filesystem-deletion endpoint has been removed. Do not reintroduce remote file-deletion functionality or hard-coded access keys.

## Stack

Python · Flask · Flask-SQLAlchemy · SQLite / SQLAlchemy · Requests · APScheduler

---

Maintained by [Dikshant Shrestha](https://github.com/dikshant-exe).
