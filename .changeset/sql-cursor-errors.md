---
"workers-rs": patch
---

`SqlCursor::one`, `SqlCursor::to_array` and the cursor iterators now return `Err` when the runtime throws while a cursor is being consumed (`one()` on zero or several rows, or a row-level SQLite error) instead of letting the JavaScript exception escape, which left the Durable Object request hanging.
