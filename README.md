# Aegis: security scanner for AI-generated code

A single-file, browser-based tool that checks AI- and LLM-generated code for flaws that traditional static analysis tends to miss. Everything runs locally in your browser; no code is uploaded.

## What it does

1. **LLM-aware rules**: flags model output passed to `eval` or a shell, agents with excessive tool permissions, disabled TLS or token checks, secrets in prompts, retrieved content interpolated into prompts, hallucinated security helpers, unverified package installs (slopsquatting), and missing token or time limits.
2. **Taint tracing**: follows user input, model output and retrieved content into sensitive sinks (code execution, shell, HTML, SQL, file paths, outbound requests, deserialization, prompts).
3. **Adversarial tests**: generates canary-based prompt-injection probes and a pytest harness matched to your findings.
4. **Risk report**: a 0–100 score with explanations and fixes, exportable as JSON.

## Usage

Open `index.html` in a browser, paste code, and click **Run security pipeline**. Or host it with GitHub Pages (Settings → Pages → deploy from `main` / root).

## Limitations

The rules are heuristic and line-based, and analysis covers a single file. It will miss flows across files or helper functions and can raise false positives. Treat a clean result as a prompt for further review, not proof of safety. Run the adversarial tests only against systems you own or are authorized to test.
