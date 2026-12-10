# Extension Blueprint

Extension Blueprint is an LLM-assisted workflow for understanding what Chrome extensions do. It takes an unpacked extension and produces a structured report about its components, permissions, network requests, browser storage, messaging, and data handling. Findings include references to the code so a reviewer can check the evidence.

This repository accompanies my MSc thesis, *Extension Blueprint – LLM-Driven Reverse Engineering of Browser Extensions*, at LMU Munich. [LMU thesis defense listing](https://www.plai.ifi.lmu.de/teaching/oberseminar/index.html)

## Why this project exists

An extension's permissions show what it can access. Understanding what it actually does may require following the same data across a content script, a background worker, browser storage, and a network request. This is especially time-consuming when parts of the source are bundled or minified.

## How it works

1. **Inventory and extraction.** Node.js tools inventory the relevant files and flag candidate endpoints, messages, and storage accesses.
2. **Source review.** An LLM agent in OpenCode uses those candidates to inspect the relevant code and connect actions across components into workflows.
3. **Privacy review.** If a Chrome Web Store extension ID is supplied, a Python script using Playwright retrieves available privacy disclosures. The agent compares those disclosures with the behavior traced in the source.
4. **Report validation.** JSON Schema validation and project linters check report structure, evidence references, and review coverage. Assess the meaning of individual findings against the original source.

## Quick start

1. Install [OpenCode](https://opencode.ai/docs/) and configure a model provider. Install Node.js with npm and npx.
2. From the repository root, enter the current workflow directory and install its JavaScript dependencies.

   ```sh
   cd LatestVersion
   npm install ajv espree @typescript-eslint/typescript-estree acorn acorn-walk js-beautify
   ```

3. Put the unpacked extension in `LatestVersion/extension/` so that `LatestVersion/extension/manifest.json` exists.
4. If you want to compare the analysis with Chrome Web Store privacy disclosures, install Python and run these commands from the same directory.

   ```sh
   python -m pip install playwright
   python -m playwright install chromium
   ```

5. Open `LatestVersion/` in OpenCode and select the `build` agent. Ask it to analyze `./extension` following the project runbook. Include the Chrome Web Store extension ID for the optional privacy comparison. See the [runbook](LatestVersion/prompt.md) for the full setup and workflow.

## Where to look

| Path | Contents |
| --- | --- |
| [`LatestVersion/`](LatestVersion/) | Current workflow, agent instructions, and analysis scripts |
| [`LatestVersion/docs/opencode/workflow.md`](LatestVersion/docs/opencode/workflow.md) | Detailed workflow steps |
| [`LatestVersion/docs/opencode/output-contract.md`](LatestVersion/docs/opencode/output-contract.md) | Report formats and evidence requirements |
| [`oldProjects/`](oldProjects/) | Earlier project versions |

Each run writes to a separate `out_<NNN>_<MODEL>/` directory. Start with `extension_summary.json` for the report, `flows.puml` for the component diagram, and `scan_log.txt` for the run status. The CSV files contain intermediate observations about endpoints, messages, and storage.

## Thesis evaluation

The main experiment compared five models on 24 Chrome extensions across 120 runs. A second experiment added 36 runs to measure how consistently models found the same behavior. After grouping duplicate reports, I reviewed 260 distinct findings against the original source and tested selected cases in a browser. Of the 260 findings, 191 were supported in full or in part (73.5%). This figure measures support for the findings that were reviewed.
