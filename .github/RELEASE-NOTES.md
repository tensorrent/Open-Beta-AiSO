# Local beta release notes

[Back to the beta docs](README.md)

## 0.1.0b1 local handoff

The invite-only local client contains the CLI, loopback Ollama proxy, durable answer store, store verification, and optional setup, mirror, and motif tools. It ships without model weights, preloaded accounts, or prior conversation state.

**Verified for this handoff:** the packaged offline smoke test passed on macOS with CPython 3.10, 3.11, 3.12, 3.13, and 3.14. A fresh process with no model returned the exact kept answer, a changed request missed, and the store integrity check passed. This was a synthetic-answer test. It does not establish a live Ollama deployment, Linux test result, Windows or mobile release, hosted service availability, or measured cost savings.

Cross-tool verified patch replay, Pro Seeds, and the AGITHAJ mobile runtime are separate research work. They are not dependencies or bundled features of this local client.
