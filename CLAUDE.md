# CLAUDE.md

This file provides guidance for AI assistants working with this codebase.

## Project Overview

**currency-names** is a minimal Flask web application that fetches daily currency exchange rates from the Central Bank of Russia (CBR) API and displays them in an HTML table.

- **Language:** Python 3
- **License:** GNU General Public License v3
- **Data source:** `https://www.cbr-xml-daily.ru/daily_json.js`

## Repository Structure

```
currency-names/
├── 111.py      # Entire application: Flask app, API fetch, HTML generation
└── LICENSE     # GPL v3
```

There is no package manager manifest (`requirements.txt`, `pyproject.toml`, `setup.py`), no test suite, and no CI/CD configuration.

## Dependencies

The application uses three libraries:

| Library    | Role                                                     |
|------------|----------------------------------------------------------|
| `flask`    | HTTP server and routing                                  |
| `requests` | HTTP client for fetching currency data from the CBR API  |
| `json`     | Parsing the JSON response (Python standard library)      |

Install manually before running:

```bash
pip install flask requests
```

## Running the Application

```bash
python 111.py
```

Flask starts a development server (default: `http://127.0.0.1:5000`). Visiting `/` fetches current exchange rates and returns an HTML table.

## Code Structure (`111.py`)

| Component          | Description                                                                                  |
|--------------------|----------------------------------------------------------------------------------------------|
| `get_valutes_list()` | Calls the CBR JSON API, parses the response, returns a list of currency dicts from `data['Valute']` |
| `app`              | Flask application instance                                                                   |
| `create_html(valutes)` | Builds an HTML string with an `<h1>` heading and a `<table>` of currency data             |
| `index()`          | Route handler for `/`; orchestrates fetch → render → return                                  |

## Known Issues in the Current Code

- **Line 22 — malformed table header:** `f'<th><th>'` does not interpolate the column key. The closing tag is also wrong (`<th>` instead of `</th>`). Correct form: `f'<th>{key}</th>'` (requires iterating `valutes[0].keys()` instead of `valutes[0]`).
- **No error handling:** network failures or API changes will raise unhandled exceptions.
- **No input validation or sanitization:** API values are inserted directly into HTML.
- **HTML via string concatenation:** no templating engine (Jinja2 is available via Flask but unused).
- **Debug mode not configured:** `app.run()` uses Flask defaults; add `debug=True` only in development.

## Conventions

- Function names use `snake_case`.
- The project has no linter, formatter, or pre-commit hooks configured.
- In-code comments are written in Russian (e.g., `Курс валют` = "Currency exchange rates").

## Development Workflow

There is no automated tooling. The typical workflow is:

1. Edit `111.py`.
2. Run `python 111.py` to test manually in a browser.
3. Commit and push changes.

If adding tests in the future, `pytest` is the recommended framework for Python projects of this style.

## Branch Information

Active development branch: `claude/claude-md-mm3lge7dyo5xnrga-s6103`
