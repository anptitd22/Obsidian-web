Streams All the Way Down

**Purpose:** Simplify Lambda by treating *everything* as a stream. No separate batch layer.

Reprocessing history? Just replay the log. One codebase, one paradigm.

**Trade-off:** Cleaner than Lambda, but it assumes your stream processor and storage can replay large volumes efficiently.

**Used in:** Kafka, Apache Flink, Spark Structured Streaming.

> **Lambda vs. Kappa in one line:** Lambda runs two pipelines for correctness; Kappa runs one for simplicity. Pick Kappa unless you have a hard reason to keep batch separate.
