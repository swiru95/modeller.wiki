## Before you start: the knowledge base is not in the repository

A clone of the repository **does not run on its own**. The controls, threats and risk script live in
`data-schema/`, which is kept out of git because much of the source material is licensed. The tool
needs these four files there:

    data-schema/scripts/risk.py
    data-schema/rag/baselines.jsonl
    data-schema/rag/threats.jsonl
    data-schema/rag/relations.jsonl

## Requirements

- VS Code 1.101 or newer
- Python 3 with the `jsonschema` package
- Tested on macOS only

## Set up Python

From the repository folder:

    python3 -m venv data-schema/.venv
    data-schema/.venv/bin/pip install -r framework/requirements.txt

## Install the extension

Build the package (no npm needed):

    python3 extension/package.py

Then in VS Code run **Extensions: Install from VSIX…** from the Command Palette and choose
`extension/threat-model-0.4.0.vsix`.

The installed extension runs the Python code from the folder it was built in. If you move the folder,
build and install again, or set `threatModel.home` in your settings.

### Try it without installing

Open the repository folder in VS Code and press **F5**. A second VS Code window opens with the
extension loaded and the example review.

## Open a review

Click the hexagon icon in the activity bar. With no review in the folder it offers to open the
example, create a review or read this guide. Otherwise it loads the `review.json` it finds.
If you have several reviews, use **Select Review…** at the top of the Review view.

## Settings

| Setting | Meaning |
|---|---|
| `threatModel.home` | Folder that holds `framework/` and `data-schema/`. Empty: the one the package was built from |
| `threatModel.pythonPath` | Python to use. Empty: `data-schema/.venv`, otherwise `python3` |
| `threatModel.reviewer` | Your name, recorded with answers, decisions and sign-offs. Asked for when first needed |
| `threatModel.modelsFile` | File that adds AI models. Empty: `~/.config/threat-model/models.json` |

The extension does not run in an untrusted (Restricted Mode) workspace.

## Problems

Error messages have a **Show details** button, which opens the *Threat Model* output channel.
