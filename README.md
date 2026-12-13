# Nodeplan

Nodeplan is a browser-based planner that shows tasks and calendar events as a graph. Arrows represent blocking dependencies, and the flow view highlights the longest dependency chain. Tasks can also hold attachments and track time spent in focus sessions.

## Screenshots

These come from opening `index.html` in Chromium with the example plan the app loads on a first visit.

![Graph view of the example plan with tasks, events and dependency arrows](docs/images/graph-web.png)

1. **Quick add:** type a task in one line; dates, priority, project and estimate are parsed from the text.
2. **Pressing bar:** overdue and due-today tasks, shown above the graph.
3. **Layouts:** switch between the force-directed web, the dependency flow and a timeline by due date.
4. **Next up:** open tasks that are not blocked, with counts of open and blocked tasks.
5. **Focus dock:** the Pomodoro timer stays in the corner while you work in the graph.

![Flow layout with the critical path highlighted and quick-add chips](docs/images/graph-flow.png)

1. **Parsed chips:** "Essay draft fri 3pm p1 #Writing ~90m" is read as Friday 3pm, P1, project Writing and a 1h 30m estimate.
2. **Flow layout:** tasks are placed left to right in dependency order; tasks with no links go to "Not linked yet".
3. **Critical path:** the longest chain of blocking tasks (here 4 tasks, 3h 30m) is drawn in red.

![Task detail panel for Problem set 6](docs/images/task-detail.png)

1. **Selected task:** the node for "Problem set 6", dashed because it is still blocked.
2. **Focus time:** time tracked against the estimate, with a button to start a focus session on this task.
3. **Blocked by:** the tasks that must finish first; new dependencies are checked for cycles before they are added.
4. **Subtasks:** child tasks, shown with a progress count.
5. **Attachments and evidence:** links, files and notes kept with the task.

![Focus mode running a Pomodoro on a task](docs/images/focus-mode.png)

1. **Timer modes:** Pomodoro, stopwatch or countdown, plus focus, short break and long break.
2. **Running timer:** the session started a few seconds earlier; it is restored from timestamps after a reload.
3. **Task link:** the session counts toward "Read chapter 5" and shows time spent against its 40m estimate.
4. **Stats:** time focused today, Pomodoros, streak and the last 7 days.

To reproduce, serve the folder (`python3 -m http.server 8000`) and open it in a fresh browser profile so the example plan loads.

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
