# LaunchBrief

**Turn a rough website idea into a clear, shareable project brief.**

LaunchBrief is a lightweight, responsive planning tool for business owners and website teams. It guides someone through the essentials of a website project, then turns their answers into a structured Markdown brief that can be reviewed with a designer or developer.

**[Open the live app](https://chaos-eclipse.github.io/geshivo-launchbrief/)** · **[View the source](https://github.com/chaos-eclipse/geshivo-launchbrief)**

## Why I built it

Early website conversations often start with scattered ideas: a business goal, a few desired pages, visual references and launch expectations. LaunchBrief gives those details a simple structure before design or development begins.

## What it does

- **Guided four-step flow** — business basics, site structure, visual direction and launch planning.
- **Live project snapshot** — see the project name, goal, selected pages, visual direction and launch plan update as you work.
- **Input validation** — requires a project name and at least one page before allowing the user to move past those steps.
- **Draft autosave** — saves the current form in the browser so a refresh does not immediately erase the work.
- **Markdown brief generation** — creates a shareable outline with project details, requested features and pre-development considerations.
- **Copy and download** — copy the generated brief or download it as a Markdown file.
- **Responsive interface** — adapts the two-column workspace for smaller screens.

## Built with

- HTML5
- CSS3 (custom responsive layout; no CSS framework)
- Vanilla JavaScript
- Browser APIs: localStorage, Clipboard API with a fallback, and Blob-based file download

No framework, package installation, build step, backend or external API is required.

## Run locally

1. Clone this repository.
2. Open `index.html` in a modern browser.

```bash
git clone https://github.com/chaos-eclipse/geshivo-launchbrief.git
cd geshivo-launchbrief
```

Then open `index.html` directly, or serve the folder with any static local server.

## Deploy

LaunchBrief is a static site. GitHub Pages can publish the repository from the `main` branch and repository root (`/`). No build command is needed.

## Privacy and data handling

- Form data is saved in the current browser's `localStorage` under the key `launchbrief-draft-v1`.
- The app has no server or database and does not submit the brief to a remote service.
- Anyone using the same browser profile on the same device may be able to access that locally saved draft. Avoid entering confidential information on a shared device.

## Implementation notes

A few deliberate choices in this prototype:

- Kept the app dependency-free so it can be opened and hosted as a static page.
- Used semantic form controls and visible labels for the input flow.
- Escaped user-entered text before inserting selected values into the live preview.
- Added step-by-step validation so the navigation tabs cannot bypass required project details.
- Included a clipboard fallback for browsers where the Clipboard API is unavailable.

## Project status

A working independent prototype built as a self-directed project under **GESHIVO**. It is not presented as paid client work. The interface and functionality were built with HTML, CSS and JavaScript; no AI API is integrated into the app.

---

Built by **GESHIVO** · [GitHub](https://github.com/chaos-eclipse)
