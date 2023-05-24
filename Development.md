### Prerequisites

- [Nodejs](https://nodejs.org/)
- [VS Code](https://code.visualstudio.com/) or any other text editors
- [GitHub Desktop](https://desktop.github.com/)

### First time setup

1. Install Nodejs
2. Use Github Desktop to clone the [repo](https://github.com/saintfish/cwts-www)
3. Open the project directory in VS Code
4. In VS Code terminal, run `npm install` under project directory

### Run dev server for the first time

1. Run `npm run dev` to start the dev server
2. Click the link `http://localhost:3000/` in the terminal output
3. Press ctrl+c to stop the server

The first few steps only need to be done once. Running the `npm` command to start the development.

### Commands

All commands are run from the root of the project, from a terminal:

| Command                | Action                                           |
| :--------------------- | :----------------------------------------------- |
| `npm install`          | Installs dependencies                            |
| `npm run dev`          | Starts local dev server at `localhost:3000`      |
| `npm run build`        | Build your production site to `./dist/`          |
| `npm run preview`      | Preview your build locally, before deploying     |
| `npm run astro ...`    | Run CLI commands like `astro add`, `astro check` |
| `npm run astro --help` | Get help using the Astro CLI                     |
