# AISO Beta

**Artifactual Intelligence State Orchestration** (pronounced “eye-so”), from TensorRent.

AISO Beta sits in front of a local Ollama model. On a new request, it can keep the completed answer locally. Send the same supported request again and AISO can return the verified stored answer without running the model again, even after a restart.

## Start here

- [Quickstart](QUICKSTART.md): unzip the local beta, run the offline test, and connect Ollama.
- [Replay and compatibility](REPLAY.md): what counts as the same request, what can miss, and what an integrity check proves.
- [Privacy and data handling](PRIVACY.md): what stays local and which features can send data.
- [FAQ and troubleshooting](FAQ.md): Python, the local endpoint, and common replay misses.
- [Release notes](RELEASE-NOTES.md): what is tested and what is still separate research.

The client is distributed by invitation. Request beta access at [info@koba42.com](mailto:info@koba42.com?subject=AISO%20beta%20access). Once you have the client ZIP, the basic local workflow needs no beta account or hosted API key. This repository documents the beta; the public docs do not include the client ZIP, model weights, or any user's stored answers.
