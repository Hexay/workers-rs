---
"workers-rs": patch
---

`JsCast` type checks (`has_type`, `is_instance_of`, `dyn_into`, `dyn_ref`) on `Queue`, `Fetcher` and `AnalyticsEngineDataset` no longer overflow the stack. Their `instanceof` called itself; it now checks the underlying `worker-sys` type, as the other binding wrappers do.
