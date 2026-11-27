---
"workers-rs": patch
---

`Request::path()` is normalized again for incoming requests whose URL the runtime passes through as received: dot segments (including `%2e`) are resolved, `\` is treated as `/`, and non-ASCII and other unsafe characters are percent-encoded, matching `Request::url()?.path()` and the behavior before 0.8.6. `Router` matches on this path, so `/public/../admin` routes as `/admin` once more. Paths that are already in serialized form keep the allocation-free fast path and the `url` crate stays out of binaries that do not use it.
