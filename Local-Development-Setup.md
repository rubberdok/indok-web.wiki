# Local Development Setup and Workflow

## Table of Contents

- [Preface](#preface)
- [Preqreuisites](#prerequisites)
  - [Python](#python)
  - [Node.js](#nodejs)
- [Visual Studio Code](#visual-studio-code-vscode)
  - [Shell Command](#shell-command)
  - [Extensions](#extensions)
- [Workflows / Frequently Asked Questions](#workflows--frequently-asked-questions)

## Preface

This document is intended to be a guide for setting up a local development environment for the project in order to
enable autocompletion, linting, and testing. Furthermore, it also serves as a guide for common workflows when working on the project.

It is **not** intended to replace the documentation for the tools used in the project. The vast majority of the tools used in this project are _very well documented_, and actively using the documentation for these tools is an excellent way of understanding and resolving issues. The documentation for the most important tools can be found here:

While reading documentation may seem daunting and boring at first, I promise that it is an extremely effective tool and an important skill, so it is worthwhile to learn it.

- Django: https://docs.djangoproject.com/en/3.2/
- React: https://react.dev
  - Honorable mentions:
    - https://react.dev/learn/managing-state
    - https://react.dev/learn/you-might-not-need-an-effect
- Next.js: https://nextjs.org/docs
- Material UI: https://mui.com/material-ui/getting-started/overview/
- Apollo Client: https://www.apollographql.com/docs/react/

The document assumes that the reader has completed the [Project Installation](https://github.com/rubberdok/indok-web/wiki/Project-Installation). Otherwise,
complete the [Project Installation](https://github.com/rubberdok/indok-web/wiki/Project-Installation) before returning to this document.

## Prerequisites

### Python

Installing the Python dependencies locally enables linting and autocompletion in VSCode, making the local development significantly easier. There are many ways to accomplish this (e.g. devcontainers), but we're just outlining one way to do it here.

#### MacOS/Unix-like

<details>
<summary>Click to expand</summary>

1. Install [pyenv](https://github.com/pyenv/pyenv), a Python version manager

   ```shell
   $ brew install pyenv
   ```

2. Install and use the latest version of Python 3.9

   ```shell
   $ pyenv install 3.9:latest
   $ pyenv use local 3.9:latest
   ```

3. Set up and activate a virtual environment

   ```shell
   $ python -m venv .venv
   $ source .venv/bin/activate
   ```

4. Install dependencies locally
`shell
    $ pip install -r backend/requirements/local.txt
    `
</details>

#### Windows

<details>
<summary>Click to expand</summary>

Please refer to steps 1-5 in [Project Installation | Server (Django) | Without Docker | Django](https://github.com/rubberdok/indok-web/wiki/Project-Installation#django).

</details>

### Node.js

Please refer to steps 1-5 in [Project Installation | Application (Next.js) | Without Docker (recommended)](https://github.com/rubberdok/indok-web/wiki/Project-Installation#without-docker-recommended)

## Visual Studio Code (VSCode)

We recommend using [Visual Studio Code](https://code.visualstudio.com). Simply install the editor and open the project folder.

### Shell Command

For MacOS users, we recommend installing the `code` shell command in PATH by opening VSCode, click `⌘ + ⇧ + P` and selecting `Shell Command: Install 'code' command in PATH`. This enables you to open files and directories in VSCode by running `code <file or directory>` in the terminal.

### Extensions

See [`.vscode/extensions.json`](.vscode/extensions.json)

### Settings

We have defined settings for the project in [`.vscode/settings.json`](.vscode/settings.json). If you for some reason want to override these settings, please change your workspace settings in VSCode.
