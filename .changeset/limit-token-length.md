---
"branca-rs": minor
---

Breaking: `decode` now rejects tokens over 16,384 characters (payloads over 12,149 bytes) with `INVALID_TOKEN`, so a long junk token can no longer block the event loop for seconds. If you issue larger tokens, pass a higher `maxTokenLength` to `decode`; a value that is not a positive integer throws the new `INVALID_MAX_TOKEN_LENGTH`.
