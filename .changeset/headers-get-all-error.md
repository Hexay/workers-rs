---
"workers-rs": patch
---

`Headers::get_all` now returns `Err` when the runtime rejects the header name (anything other than `Set-Cookie`) instead of letting the JavaScript exception escape, which failed the request and reset the Wasm instance. `worker_sys::ext::HeadersExt::get_all` returns a `Result` accordingly.
