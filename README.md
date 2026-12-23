# LLM Playground — Groq API

An interactive single-file prompt workbench built around the Groq API (`index.html`), featuring latency/token telemetry (time to first token, tokens/sec, input/reasoning/output token counts), web search & reasoning controls, and code snippets.

## Run Locally

Open `index.html` directly in your browser:

```sh
open index.html
```

Or serve it locally:

```sh
python3 -m http.server 8080
```

Paste your own Groq API key (`GROQ_API_KEY`) into the input field in the UI at runtime—no API keys are stored in this repository.
