# AISO Beta quickstart

[Back to the beta docs](README.md)

You need macOS or Linux, a supported CPython build and a C compiler. The local client handoff includes bytecode for CPython 3.10–3.14. On macOS the Command Line Tools provide the compiler. The beta does not include Ollama or model weights.

## Run the offline smoke test

Extract the client ZIP, open Terminal in the extracted folder, and read `START-HERE.md`. Then run:

```sh
sh smoke-test.sh
```

If needed, use `PYTHON=python3.12 sh smoke-test.sh` and use the same Python selection with the launcher. The smoke test writes to a temporary store. It generates a synthetic answer, reopens the store in a new process with no model, checks the answer byte for byte, checks that a changed prompt misses, and verifies the store. It needs no account, model download, or network.

## Ask a real local model twice

Start [Ollama](https://ollama.com/) and use the name of an installed local model from `ollama list`. Run these commands separately in the extracted folder. Replace the model name with one installed on your machine. The explicit home below keeps the demo separate from any existing AISO store.

```sh
export AISO_HOME="$HOME/.aiso-beta-demo"
export OLLAMA_HOST=127.0.0.1:11434
MODEL='your-installed-model'
sh run-aiso.sh doctor
sh run-aiso.sh ask --via library --model "$MODEL" 'What is 2 + 2? Answer with just the number.'
sh run-aiso.sh ask --via library --model "$MODEL" 'What is 2 + 2? Answer with just the number.'
sh run-aiso.sh check
```

In a fresh store, the first completed response should show `route=model` and the second should show `route=replay`. To use a local client with a custom OpenAI-compatible endpoint, start `sh run-aiso.sh serve --port 11435` and use `http://127.0.0.1:11435/v1` with the same Ollama model name. Keep the proxy on loopback. Stop it with Ctrl+C.
