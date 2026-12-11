# Storage And Query Design

## Preserve The Authoritative Record

- Compare relational, document, key-value and search stores using required operations, constraints, scale and operational evidence. A flexible document schema still requires validation and compatible evolution; no store category alone guarantees consistency, transactions or economical scaling.
- Model keys, relationships, uniqueness, nullability and deletion constraints explicitly. For Prisma, TypeORM or another mapper, inspect emitted migrations and queries rather than inferring database constraints from object types. Bound relationship loading and verify whether joins, aggregation or pagination duplicate or omit records.
- Separate initial reference records from synthetic test fixtures. Require idempotent, environment-scoped initialisation, with no production credentials or personal records in sample data. Confirm constraints and initial records independently after migration.
- For soft deletion, define query and uniqueness semantics, relationship access, restoration and eventual purging. Exclude deleted records from search, caches and exports as required. A soft-delete marker does not itself satisfy an erasure requirement.

## Optimise A Measured Access

- Record the query and representative cardinality, selectivity and execution plan; investigate scans, repeated remote calls, ordering operations, joins and row estimates. Verify an index with comparable data and account for write, storage and maintenance costs. Derive composite-column order from the effective predicates and ordering requirements.
- Use bounded aggregation stages and result sets in SQL or MongoDB. Inspect which filters can use an index and verify that grouping, ordering and application-side processing preserve the intended result.
- For Redis or another cache, select the structure, key namespace, expiration, eviction and maximum size from the operation. Define invalidation after commit and tenant isolation, tolerate cache loss, and prevent simultaneous refreshes from saturating the authority. A distributed lock also requires expiry, identity checks and, where stale owners can act, fencing at the resource.
- Treat Elasticsearch or another search projection as derived data. Version mappings, define ingestion and deletion lag, and establish a rebuild and alias-transition procedure. Bound query complexity and field access; verify the authoritative record's access rules during retrieval.
- For distributed analytical queries, inspect partition pruning, shuffle volume, per-partition skew and spill. Compare on equivalent data and capacity; verify result equivalence before retaining a partition, caching or join-strategy change. For chunked arrays, derive dimensions and compression from representative reads and writes, then measure storage requests, decompression and concurrent-writer compatibility.
- For cache inspection, restrict access to the intended environment and namespace. Use bounded read-only enumeration and inspect types and expiry before requesting values. Avoid collecting payloads containing protected data, and distinguish an expired key from an application-level miss.
