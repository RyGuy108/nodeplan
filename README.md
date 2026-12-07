# Nodeplan

Nodeplan is a browser-based planner that shows tasks and calendar events as a graph. Arrows represent blocking dependencies, and the flow view highlights the longest dependency chain. Tasks can also hold attachments and track time spent in focus sessions.

## How it works

[`index.html`](index.html) contains the interface, graph, importers, and timer. D3 renders the graph. The app checks for cycles before adding a dependency and uses timestamps to restore the focus timer after a reload. A regular browser session saves tasks and attachments in local storage. Inside a supported Claude artifact, the app can also use account storage, an assistant, and live connectors.

## Run locally

Open `index.html` directly, or run the following from the repository root and visit <http://localhost:8000>. No build step is needed. The page loads graph and import libraries from a CDN.

```bash
python3 -m http.server 8000
```

Add a task with `Essay draft fri 3pm p1 #Writing ~90m`. Shift-drag between two tasks to add a dependency. Drop in an ICS calendar or a supported CSV, ZIP, JSON, or Markdown export to import existing work.

The browser tests need Python, npm, and Chromium through Playwright.

```bash
python3 -m pip install playwright
python3 -m playwright install chromium
npm i d3@7.9.0 jszip@3.10.1 --prefix tests/vendor
python3 tests/test_app.py
```

[MIT license](LICENSE).
