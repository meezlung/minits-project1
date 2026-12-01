# KLang Tools for VS Code (`klang-tools-0.4.1.vsix`)

A VS Code extension for KLang `.kl` files. It gives completions, hover docs, go-to-definition across `include`s, syntax coloring, dialect-aware snippets and warnings, and a **KLang: Run Current File** command. It is not on the VS Code Marketplace, so install it from this file.

## Install

1. In VS Code, open the Command Palette (Cmd+Shift+P / Ctrl+Shift+P) and run **Extensions: Install from VSIX...**
2. Pick `tools/klang-vscode/klang-tools-0.4.1.vsix` and reload VS Code if asked.
3. Open a `.kl` file and check that the language mode in the bottom-right corner says **KLang**.

From a terminal: `code --install-extension tools/klang-vscode/klang-tools-0.4.1.vsix`

## Dialect

The extension defaults to **func-dynamic**. This repo's `.vscode/settings.json` sets `"klang.dialect": "pure-hm"`, so it uses pure-hm here. Without that setting it marks every `letrec` as wrong and suggests the wrong snippets. To work in the func-hm or func-dynamic folders, click the KLang item in the status bar and pick that dialect.

## Running

**KLang: Run Current File** needs the official bridge, `klangb` (Python 3.12+):

```sh
python3 -m venv ~/.venvs/klang
~/.venvs/klang/bin/python -m pip install "git+https://github.com/UPD-DCS/klang-bridge-public.git"
```

Then set `klang.executablePath` to that environment's `bin/klangb`, or put `klangb` on your PATH.

The MiniTS `tests.kl` files are too big for the bridge: the compiled program is over its 1 MiB message limit, so the run prints nothing. Run them with the compiler in `../klang/` instead (see `../klang/README.md`):

```sh
cd minits-project1-pure-hm
python -I ../tools/klang/klang-browser.py --run -d pure-hm tests.kl
```

## File

| | |
|---|---|
| Extension ID | `local-klang.klang-tools` |
| Version | 0.4.1 |
| SHA-256 | `afa72bacaa61831463f9eab1623e63def05a78c34dd835f27df63db7b2bbc7c4` |
