# Replay and compatibility

[Back to the beta docs](README.md)

**Generate once, reuse the verified answer.** The beta saves a finished answer against the identity of a supported request. A hit checks stored content against its hash, then serves the saved answer instead of asking the model. The answer can match even though response metadata records a different route.

| Change | Expected behavior |
| --- | --- |
| Same supported request, same model and settings, same intact store | Replay, including after a process restart. |
| Messages, system prompt, model name, output limit or other relevant settings change | A different request identity can miss and need generation. |
| Previous answer was unfinished or wasn't kept | No complete answer to replay. |
| Saved answer or its integrity records fail verification | The beta does not serve that damaged result as a verified hit; it may ask the model again. |

The local beta's model name is part of the key. Reusing independently verified artifacts across different coding tools is a separate research track, not automatic cross-model chat reuse in this client.

AISO does not improve a saved answer's factual accuracy. `aiso check` (or `sh run-aiso.sh check` from the ZIP) checks stored objects and audit links, not whether the model's answer is correct. Hosted provider prompt caching is also separate: AISO exact replay comes from disk without new inference on a hit.
