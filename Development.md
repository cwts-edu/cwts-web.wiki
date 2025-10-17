### Prerequisites

- [Nodejs](https://nodejs.org/)
- [VS Code](https://code.visualstudio.com/) or any other text editors
- [Git](https://git-scm.com/)
- [Git LFS](https://git-lfs.com/)
- [GitHub Desktop](https://desktop.github.com/)

### Install the prerequisites

#### Use Scoop (Windows only)

1. Install Scoop
    1. Got to [scoop.sh](https://scoop.sh)
    2. Launch Powershell in Start menu
    3. Paste the install script from scoop.sh to Powershell

    ```powershell
    Set-ExecutionPolicy RemoteSigned -Scope CurrentUser # Optional: Needed to run a remote script the first time
    irm get.scoop.sh | iex
    ```

2. Run commands below in Powershell to install all the softwares

```powershell
scoop install git
scoop bucket add extras
scoop install nodejs git-lfs github vscode
```

#### Install from official sources

1. Install [Nodejs](https://nodejs.org/) latest version
2. Download and install [VS Code](https://code.visualstudio.com/), [Git](https://git-scm.com/), [Git LFS](https://git-lfs.com/) and [GitHub Desktop](https://desktop.github.com/)

### Project initial setup

1. In powershell run

```powershell
git clone https://github.com/cwts-edu/cwts-web.git
```

2. Open the project directory in VS Code
3. In VS Code terminal, run `npm install` under project directory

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

### Project Structure

<dl>
<dt>src/pages</dt>
<dd>Static routing and dynamic routing, e.g. homepage</dd>
<dt>src/layouts</dt>
<dd>Page template components</dd>
<dt>src/components</dt>
<dd>Reusable components used in pages and layouts</dd>
<dt>src/content</dt>
<dd>Content collections, e.g. sub-section pages, faculty bio, and configuration data files (YAML, CSV)</dd>
<dt>src/scripts</dt>
<dd>Client-side scripts</dd>
<dt>src/libs</dt>
<dd>Server-side scripts</dd>
<dt>src/icons</dt>
<dd>Icon svg files used by Icon component. They are included in html inline.</dd>
<dt>src/assets</dt>
<dd>Images and CSS imported by Astro. They will be optimized by Astro.</dd>
<dt>public</dt>
<dd>Static files</dd>
</dl>