# Pattern adoption

Suture is a patch-based version control system with structural merge.
Content addressing and the patch DAG live in suture-core; per-format
parsing sits behind the SutureDriver trait.

| Pattern | Status | Evidence |
|---|---|---|
| T1 | partial | crates/suture-driver/src/lib.rs:49 (drivers parse bytes into SemanticChange operations once; FileTree model in crates/suture-core/src/engine/tree.rs:14. Formats without a driver fall back to raw text via merge_raw at crates/suture-driver/src/lib.rs:87) |
| T28 | adopted | crates/suture-common/src/lib.rs:30 (BLAKE3 content hash; BlobStore in crates/suture-core/src/cas/mod.rs:51; DagNode parent edges in crates/suture-core/src/dag/graph.rs:64) |
