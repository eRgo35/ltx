<p align="center">
  <img src="docs/images/readme/hero.svg" width="100%" alt="ltx: LaTeX projects from the command line. ltx new my-thesis with the thesis template and ltx build produce the PDF pages shown.">
</p>

<p align="center">
  <a href="https://github.com/eRgo35/ltx/releases/latest"><img src="https://img.shields.io/github/v/release/eRgo35/ltx" alt="Latest release"></a>
  <a href="https://github.com/eRgo35/ltx/actions/workflows/ci.yml"><img src="https://github.com/eRgo35/ltx/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-1F4FA3" alt="MIT license"></a>
</p>

<p align="center">
  <a href="#installation"><b>Installation</b></a> ·
  <a href="#usage">Usage</a> ·
  <a href="#features">Features</a> ·
  <a href="#how-it-works">How it works</a>
</p>

<p align="center">
  <img src="docs/images/readme/error.svg" width="100%" alt="Output of ltx build with a mistake in the source: error, undefined control sequence, at main.tex line 26, with the wrong command underlined">
</p>

<p align="center"><sub>Output of <code>ltx build</code> with a mistake on line 26. The pages above come from the <code>thesis</code> template.</sub></p>

# ltx

A command-line tool for managing LaTeX projects

## What is ltx?

`ltx` is a command-line tool designed to simplify the management of LaTeX projects. It provides commands for creating new projects, managing bibliographies, and more, all while integrating with Git for version control.

## Features

- **Project Creation**: Create a new LaTeX project from a template: `article` (default), `report`, `beamer`, `thesis` or `letter` (`ltx new my-thesis --template thesis`). Without a project name, `ltx new` asks for the name and the template.
- **Git Integration**: Automatically initializes a Git repository for your project.
- **Build**: Runs `xelatex`, adds a `biber` pass when the document cites sources, and reruns when LaTeX asks for it (TOC, cross-references).
- **Readable errors**: Errors and relevant warnings are read from the log and shown cargo-style, with the source line and location. Use `--verbose` for the full engine output.
- **Watch**: Rebuilds on changes to `.tex`, `.bib` and files under `images/`.
- **Clean / Run**: Removes intermediate files; builds and opens the PDF.
- **Doctor**: `ltx doctor` checks the configured engines, git and `ltx.toml`, and prints their versions.
- **Output directory**: New projects write the PDF and intermediate files to `build/` (`output = "build"` in `[document]`); `ltx clean` removes it. Without the key, outputs go to the project root.
- **Configuration**: Entry file, engines and output directory are set in `ltx.toml` (`--main-file` overrides the entry). Every section is optional.

## How it works

<p align="center">
  <img src="docs/images/readme/how-it-works.svg" width="100%" alt="ltx new creates a project from a template. You write in main.tex and chapters. ltx watch runs xelatex and biber on every save and points errors to the file and line. The PDF lands in build and opens with ltx run.">
</p>

## Installation

Prebuilt binaries for Linux, macOS and Windows are on the [releases page](https://github.com/eRgo35/ltx/releases).

```bash
# Linux / macOS
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/eRgo35/ltx/releases/latest/download/ltx-installer.sh | sh

# Windows (PowerShell)
powershell -ExecutionPolicy Bypass -c "irm https://github.com/eRgo35/ltx/releases/latest/download/ltx-installer.ps1 | iex"

# From source
cargo install --git https://github.com/eRgo35/ltx
```

`ltx build` requires a TeX distribution providing `xelatex` and `biber` (TeX Live, MacTeX or MiKTeX).

## Building

To build the project, you can use the following command:

```bash
cargo build --release
```

## Usage

```txt
$ ltx --help
A command-line tool for managing LaTeX projects

Usage: ltx [COMMAND]

Commands:
  new     Initialize a new LaTeX project
  build   Build the LaTeX document
  watch   Watch for changes and rebuild the LaTeX document
  clean   Clean build artifacts
  doctor  Check that the TeX engine, biber, git and ltx.toml are usable
  run     Run the compiled document
  help    Print this message or the help of the given subcommand(s)

Options:
  -h, --help     Print help
  -V, --version  Print version
```
