# Privacy and data handling

[Back to the beta docs](README.md)

The default local workflow sends model requests to Ollama on your machine. Prompts and answers can be saved in plain text on your own disk, so use a non-sensitive test prompt on shared computers. The beta refuses Ollama models it cannot confirm are local.

An optional account, mirror, and motif export have separate purposes and are not required for local replay. An encrypted mirror sends a copy only to the destination you configure. A beta account requires its own invitation. Motif export requires opting in; review the export preview and the privacy notice shipped with your client before enabling it. The invite-only account service does not receive the prompts or answers from the local replay flow.

The `--private` flag keeps a request out of the local engine map, but does not by itself prevent the answer store from retaining it. Use `--no-store` if you want to ask Ollama without recording that request or answer in the AISO store. The client ZIP contains the longer privacy and settings documentation.
