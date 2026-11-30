# Personal website (erik-r-yverling)

Create React App site deployed to Firebase Hosting (`website-41939`, live at <https://website-41939.web.app>).

## Workflow

- Edit directly in the main checkout; skip the global worktree rule.
- Use `yarn`: `yarn build` is the only verification check (no test files exist, and `yarn.lock` is gitignored).
- Use `bin/build-and-run` for the dev server and `bin/build-and-deploy` to build and deploy.
- Confirm with the user before running `bin/build-and-deploy` — deploys go live immediately.
