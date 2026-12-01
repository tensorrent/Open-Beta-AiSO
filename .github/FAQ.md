# FAQ and troubleshooting

[Back to the beta docs](README.md)

**Do I need an account or API credits?** Not for the basic local workflow. Beta account features require an invitation. Ollama model downloads are separate from the AISO ZIP.

**Why does the launcher reject my Python?** Use CPython 3.10–3.14 for this handoff. Try `PYTHON=python3.12 sh run-aiso.sh --help`. If the hashing core does not build, check that a C compiler is installed and run the offline smoke test again.

**Why does Ollama appear offline?** Start Ollama and confirm `ollama list` shows your model. Use the exact model name and a loopback Ollama address. The AISO proxy's default port is 11435; Ollama normally listens on 11434.

**Why am I not seeing a replay?** Keep the same store, model, settings, and prompt. A truncated, empty, or unkept answer will not replay as a completed result. If those inputs match, run `sh run-aiso.sh check` and inspect the route in the response.

**Why did a client setting get rejected?** An OpenAI-compatible endpoint does not imply support for every option. The beta refuses unsupported settings rather than silently serving an answer created under different conditions.
