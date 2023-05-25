# Local Development Setup and Workflow

## Table of Contents

- [Preface](#preface)
- [Python](#python)
- [Node.js](#nodejs)
- [Visual Studio Code](#visual-studio-code-vscode)
  - [Shell Command](#shell-command)
  - [Extensions](#extensions)

## Preface

This document is intended to be a guide for setting up a local development environment for the project in order to
enable autocompletion, linting, and testing. 

The document assumes that the reader has completed the [Project Installation](https://github.com/rubberdok/indok-web/wiki/Project-Installation). Otherwise,
complete the [Project Installation](https://github.com/rubberdok/indok-web/wiki/Project-Installation) before returning to this document.

## Python

Installing the Python dependencies locally enables linting and autocompletion in VSCode, making the local development significantly easier. There are many ways to accomplish this (e.g. devcontainers), but we're just outlining one way to do it here.

### MacOS/Unix-like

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

### Windows

<details>
<summary>Click to expand</summary>

Please refer to steps 1-5 in [Project Installation | Server (Django) | Without Docker | Django](https://github.com/rubberdok/indok-web/wiki/Project-Installation#django).

</details>

## Node.js

Please refer to steps 1-5 in [Project Installation | Application (Next.js) | Without Docker (recommended)](https://github.com/rubberdok/indok-web/wiki/Project-Installation#without-docker-recommended)

## Visual Studio Code (VSCode)

We recommend using [Visual Studio Code](https://code.visualstudio.com). Simply install the editor and open the project folder.

### Shell Command

For MacOS users, we recommend installing the `code` shell command in PATH by opening VSCode, click `⌘ + ⇧ + P` and selecting `Shell Command: Install 'code' command in PATH`. This enables you to open files and directories in VSCode by running `code <file or directory>` in the terminal.

### Extensions

See [`.vscode/extensions.json`](.vscode/extensions.json)

### Settings

We have defined settings for the project in [`.vscode/settings.json`](.vscode/settings.json). If you for some reason want to override these settings, please change your workspace settings in VSCode.
