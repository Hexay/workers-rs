---
"workers-rs": patch
---

`Request::path()` is normalized again for incoming requests, as it was before 0.8.6: `..` segments (including `%2e%2e`) are resolved, `\` is treated as `/`, and unsafe characters are percent-encoded. `Router` matches on this path, so `/public/../admin` routes as `/admin` once more.
