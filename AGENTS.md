# Personal website (erik-r-yverling)

React site built with Create React App, deployed to Firebase Hosting under the project `website-41939` (live at <https://website-41939.web.app>).

## Workflow

- Edit directly in the main checkout; this repo skips the global worktree rule.
- Run the fish scripts in `bin/` rather than raw npm/yarn commands:
  - `bin/build-and-run` — starts the CRA dev server
  - `bin/build-and-deploy` — production build followed by `firebase deploy`
- There is no test suite and no lockfile; `npm run build` (run as part of `build-and-deploy`) is the only verification.
- Deploys go live immediately — confirm with user before running `bin/build-and-deploy`.
