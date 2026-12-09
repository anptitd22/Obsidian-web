The Refinement Ladder

**Purpose:** Serve both accurate historical views and low-latency live views at once.

**Pros:** Handles massive scale, fault-tolerant, accurate batch + fast streaming. **Cons:** You maintain the *same logic twice* — once in batch, once in streaming. That duplication is the classic Lambda tax.

**Used in:** Hadoop + Spark + Kafka ecosystems, large-scale analytics shops.

Đọc thêm: [[Kappa Architecture]]