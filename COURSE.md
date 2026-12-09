# ClickHouse Certified Developer Roadmap and Reference Lectures

This is an eight-week study plan for a developer with about two years of ClickHouse experience. Spend roughly 10 hours a week: learn the mechanism, solve a task, check the result, then explain why it works. Use the diagnostic to skip familiar explanations, but complete every exam exercise.

This page is a self-contained written course: explanations, worked SQL, expected results, exercise solutions, source-mechanism walkthroughs and mock answers are included here. External links are optional provenance. The course covers the published exam objectives and major database internals; it does not claim to document every function or release-specific implementation branch.

**Reviewed 23 November 2026.** The official exam objectives and rules were rechecked. Earlier source walkthroughs retain the reproducible [25.8.1.5101 LTS snapshot](https://github.com/ClickHouse/ClickHouse/commit/4f2b50b8c9293522f2e9b593de8f709290fa8312). The detailed storage and modern execution lessons use [26.10.10.3, commit 875446283b0f988d5e86a93e7927cd1cd6071733](https://github.com/ClickHouse/ClickHouse/commit/875446283b0f988d5e86a93e7927cd1cd6071733), matching the runtime-validated build. These are identified teaching baselines, not a claim about the exam's server version. Record SELECT version() and relevant settings when reproducing a lab.

## Where to find the detailed internals

Read Chapter 4 for actual part directories, column serialization, decoded marks/compression frames, merge selection and recovery scenarios. Chapter 5 follows a read down to byte positions; Chapter 15 shows delete masks and mutation file reuse. Chapter 22 compares the historical and modern source contracts. Chapter 23 supplies the newer cache, spilling, grouping and filtering labs. The Validation results section records what was executed and what needs a different deployment. Every lesson includes the explanation and worked answers here; links remain optional provenance.

# Exam target and study order

The official exam is hands-on: 10–12 tasks, 120 minutes, English, using `clickhouse-client`. The published pass mark is 70%, with unequal task weights. It costs USD 200 per attempt. During the exam, external resources are limited to clickhouse.com, with translation permitted; AI assistance and external monitors are prohibited. Use this guide and GitHub during preparation, then rehearse with the permitted resources. Recheck the rules before booking. [Official exam and FAQ](https://clickhouse.com/learn/certification)

The published objectives map to the following chapters:

| Objective group | Required capabilities | Chapters |
|---|---|---|
| Modeling | Databases, tables, suitable types, query-aligned keys, dictionaries | 1, 3, 5, 9 |
| Ingestion | Local and cloud files; CSV, TSV, Parquet; transformations; table-to-table loading | 6 |
| Analysis | Required SQL results; string/time functions; aggregates; grouped time buckets | 7, 8 |
| Optimization | Nonaggregate and aggregate materialized views; Summing/AggregatingMergeTree; projections; set/minmax indexes | 10–12 |
| Changes | Lightweight deletion, replacing upserts, collapsing updates | 13–15 |

The additional chapters develop implementation knowledge beyond the explicitly listed objectives. [Exam objectives](https://clickhouse.com/learn/certification)

**My readiness target:** at least 85/100 on two fresh practice exams, each finished within 105 minutes, with no correctness failures on versioned rows or aggregate states. This is a study target, not an official grading rule or a guarantee of passing.

# Simple eight week roadmap

| Week | Work | Evidence you should produce |
|---|---|---|
| 1 | Chapters 1–5: diagnostic, column model, types, parts, keys | Two schema designs; explain index pruning |
| 2 | Chapters 6–9: ingestion, analysis, aggregation, dictionaries and joins | Import three file formats and solve ten SQL tasks |
| 3 | Chapters 10–12: materialized views, states, projections, skipping indexes | Correct rollup plus measured query optimization |
| 4 | Chapter 25: choose a MergeTree engine. Chapters 13–15: replacing, collapsing, deletion and TTL | Compare engine results before background merges finish |
| 5 | Chapters 16–17: execution pipeline and diagnosis; first mock in Chapter 24 | Explain a query from SQL to processors; error log |
| 6 | Repeat weak exam chapters; second mock in Chapter 24 | Two timed solutions with independent checks |
| 7 | Chapters 18–20: distribution, replication, Keeper, Cloud and storage | Trace a distributed read and acknowledged write |
| 8 | Chapters 21–23: security, recovery, extensibility and newer internals | Restore drill, source trace, version comparison |

Use each ten-hour week as approximately two hours of reading, five hours of labs, two hours of the in-page implementation walkthroughs, and one hour of recall. During Weeks 5–6, substitute timed mocks for some lab time. If your exam is urgent, finish Weeks 1–6 first; continue the deeper internals track afterward.

For each chapter: read the orientation and expanded lesson, predict the result, execute the exercise in a fresh sandbox, then compare with the worked solution and acceptance check on this page. Keep a notebook with the question, SQL, result, explanation and one mistake to avoid. Revisit missed items after one day, one week and three weeks. Source browsing is optional.

Optional companion videos/courses: the official [Real-time Analytics Level 1](https://learn.clickhouse.com/visitor_catalog_class/show/1872073/Real-time-Analytics-with-ClickHouse-Level-1), [Level 2](https://learn.clickhouse.com/visitor_catalog_class/show/1896608/Real-time-Analytics-with-ClickHouse-Level-2), and [Level 3](https://learn.clickhouse.com/visitor_catalog_class/show/1914307/Real-time-Analytics-with-ClickHouse-Level-3) can supplement this page if you prefer another teaching format. They are not required reading; the complete study lessons and solutions are included here.

# Shared sandbox and data

Use a dedicated practice service and an account limited to the practice database. Remote connections should use TLS and credentials supplied through your existing secure client configuration or an interactive password prompt. The examples contain only synthetic data. Do not point mutation, TTL, or failure exercises at production.

The following setup runs once in a fresh sandbox and fails on a name collision rather than dropping existing data. On 23 November 2026, 49 core SQL blocks were executed using ClickHouse 26.10.10.3 through clickhouse-local, with exact-result checks and additional storage/modern-feature exercises. The Validation results section identifies the tested scope and the cluster, Cloud, security and recovery checks that still need the corresponding deployment.

```sql
CREATE DATABASE ch_cert;

CREATE TABLE ch_cert.events
(
    tenant_id UInt32,
    event_id UInt64,
    event_time DateTime('UTC'),
    user_id UInt64,
    event_type LowCardinality(String),
    amount Decimal(12, 2),
    latency_ms UInt32
)
ENGINE = MergeTree
PARTITION BY toYYYYMM(event_time)
ORDER BY (tenant_id, event_time, event_id);

INSERT INTO ch_cert.events VALUES
(1, 1, '2026-01-01 00:05:00', 11, 'view',     0.00, 10),
(1, 2, '2026-01-01 00:15:00', 11, 'purchase', 20.00, 20),
(1, 3, '2026-01-01 01:05:00', 12, 'purchase', 30.00, 30),
(2, 4, '2026-01-01 00:10:00', 21, 'view',     0.00, 40),
(2, 5, '2026-01-01 01:10:00', 22, 'purchase', 50.00, 50),
(2, 6, '2026-01-02 00:10:00', 21, 'refund',  -5.00, 60);
```

Expected invariants: six rows, six event IDs, four distinct users, total amount 95.00. Tenant 1 has amount 50.00, two users, and average latency 20; tenant 2 has amount 45.00, two users, and average latency 50. Preserve this table as the tiny correctness fixture; make separate tables for deletion and performance exercises.

Six rows cannot demonstrate pruning performance. For performance labs, generate a separate bounded dataset, starting at 100,000 rows and increasing only within your service budget:

```sql
CREATE TABLE ch_cert.events_perf AS ch_cert.events;

INSERT INTO ch_cert.events_perf
SELECT
    toUInt32(number % 100),
    number,
    toDateTime('2026-01-01 00:00:00', 'UTC')
        + toIntervalSecond(number),
    toUInt64(number % 10000),
    if(number % 10 = 0, 'purchase', 'view'),
    toDecimal64(number % 100, 2),
    toUInt32(number % 1000)
FROM numbers(100000);
```

This has 100,000 rows and 1,000 rows per tenant. The synthetic columns are correlated: that makes pruning observable, but it is not a representative production benchmark. Record your version, settings, row count, parts, and query result alongside every measurement.

# How to use this as a self-contained course

All required explanations, worked examples, result predictions, exercise solutions and mock-answer routes are on this page. Links are optional evidence and further investigation, not assigned reading. Read each chapter's short orientation and then its expanded lesson before attempting the exercise. Some solutions appear after the exercise so you can first test yourself.

The syllabus covers the published developer-exam objectives and the major internal mechanisms that explain them. It does not claim to document every implementation branch or proprietary Cloud component. The specialist appendix explains additional subsystem concepts without making them prerequisites for certification.

For hands-on execution you need a ClickHouse server/service, clickhouse-client, and appropriate sandbox privileges. Learning the explanations does not require provisioning a cluster. The distributed/Keeper sections include worked conceptual scenarios and a one-server aggregation simulation; actual multi-node failure drills are optional. Service hostnames, users, allowed server paths and cluster names are environment-specific values, not missing lessons.

The SQL is organized as one pass through fresh objects. The shared six-row events table stays unchanged. Each changing-data exercise uses a copy. Run each CREATE and one-time backfill once; use a new database for a new attempt. A name-collision error is a signal to inspect what already exists, not a reason to drop an unknown table.

## Vocabulary you will use throughout

| Term | Meaning | Easy confusion to avoid |
|---|---|---|
| Row | One logical record at the query's current grain | ARRAY JOIN or joins can change the grain |
| Column | Values of one attribute with a logical type | Type and physical representation differ |
| Block/chunk | An in-memory batch passed through processing | It is not automatically a transaction |
| Granule | A range of nearby rows used as a read/indexing unit | It is not a single matching row |
| Mark | Location metadata used to seek into stored streams | It is not a uniqueness constraint |
| Part | An immutable published storage unit for MergeTree data | A table generally has many parts |
| Partition | A logical lifecycle grouping of parts by an expression | It is not a shard |
| Sorting key | Lexicographic order of rows within parts | It does not enforce unique rows |
| Primary index | Sparse index over the primary-key expressions | It is not an OLTP unique B-tree |
| Shard | A distinct portion of the dataset | A replica is a copy, not another portion |
| Replica | A copy/serving participant for a shard's data | Replication is not point-in-time backup |
| Aggregate state | Mergeable intermediate representation | A finalized average loses its count |
| Mutation | Scheduled transformation of existing stored data | Accepted work may not be completed work |
| FINAL | Query-time engine consolidation semantics | It is not a permanent merge command |
| TTL | A policy making data eligible for lifecycle actions | It is not an exact physical-removal clock |
| Dictionary | Key-to-attributes lookup structure/source | Refresh and missing keys need policies |
| Projection | Alternative representation attached to base parts | An MV target is a separately addressable table |
| Keeper | Consensus-backed coordination service | It does not store the full event dataset |

## The recurring reasoning pattern

For every feature, answer five questions: What logical result is required? What representation stores it? What work happens on insert/read/background maintenance? What does acknowledgment guarantee? What observation proves the result? For example, a replacing table stores multiple physical versions, a logical read chooses the latest, merges may consolidate later, insert success is not proof that every replica is fresh, and a raw physical row count is not the logical entity count.

# Chapter 1 Exam workflow and diagnostic

**Goal:** complete simple tasks correctly using the client and documentation, without relying on a GUI.

A performance exam checks the state you leave behind. A successful SQL command is only one step: a table may have the wrong column type, a view may point to the wrong target, or a load may silently represent an unintended population. Your basic loop is inspect, implement, and verify. Read the requested database, object names, types, and output requirements before writing.

Use `SHOW CREATE TABLE` to inspect semantics and `DESCRIBE TABLE` to inspect the schema. Use explicit column lists when inserting into an existing table. A client-side local file and a server-side `file()` path are different locations; that distinction becomes important in Chapter 6. [Client documentation](https://clickhouse.com/docs/concepts/features/interfaces/client)

**Diagnostic, 45 minutes:** from the six-row fixture, write one query for hourly revenue, one for distinct users by tenant, create an aggregate-state target and view, describe an upsert strategy, and explain how you would prove a skipping index is used. Give yourself two points per task: one for a correct implementation and one for an independent verification. A score below 7/10 means you should complete all core lessons; a higher score lets you skim familiar explanations.

**Worked check:**

```sql
SELECT version();
SHOW CREATE TABLE ch_cert.events;
DESCRIBE TABLE ch_cert.events;

SELECT count(), uniqExact(event_id), sum(amount)
FROM ch_cert.events;
```

Expected values are 6, 6, and 95.00. This checks population and a monetary invariant, not just command success.

**Optional source navigation (the mechanism is explained in this chapter):** open [executeQuery.cpp](https://github.com/ClickHouse/ClickHouse/blob/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Interpreters/executeQuery.cpp) and locate `executeQuery`. Follow how query execution connects parsing, context, errors, and result handling. Read the public entry point before following implementation helpers.

**Recall:** why can a valid query still fail an exam task? Because syntactic validity does not prove the requested schema, population, or persisted result.

## Complete explanation and diagnostic answers

A ClickHouse service has a running server, one or more databases, tables with engines, and a client that sends requests. A database is a namespace and metadata container. A table's engine determines how it stores, reads, merges, or routes data. A SELECT result is not a stored table unless you explicitly create or populate one.

For remote practice, connect with your own service host and username. This command prompts for the password without putting it in the command text. Replace only the nonsecret placeholders with your service's values.

```bash
clickhouse-client --host YOUR_SERVICE_HOST --port 9440 --secure --user YOUR_USER --password
```

The server must be reachable and the certificate valid. A connection refusal concerns transport or the server; an authentication failure concerns identity; a permission error concerns authorization; a syntax error concerns the SQL. Do not solve a permission problem by changing unrelated query logic.

Inside the client, each statement ends with a semicolon. USE changes the default database for that session; fully qualified names such as ch_cert.events make exercises unambiguous. SHOW TABLES FROM ch_cert lists objects. SHOW CREATE TABLE exposes the actual engine, keys, and settings. DESCRIBE TABLE shows column names and types. SELECT version() records the server version. These commands are the minimum inspection toolkit.

**Diagnostic answer 1:** the hourly purchase query is in Chapter 7; the output amounts are 20, 30, and 50. Grouping without the purchase filter answers a different question.

**Answer 2:** SELECT tenant_id, uniqExact(user_id) FROM ch_cert.events GROUP BY tenant_id returns two users for each tenant. Summing these counts happens to equal global distinct users in this fixture because the two tenants' user IDs do not overlap; that equality is not universal.

**Answer 3:** Chapter 11 gives the complete state-table, view, backfill, and read sequence. Matching avgState input type with AggregateFunction(avg, UInt32) is part of correctness.

**Answer 4:** preserve a stable identity in ORDER BY, supply a monotonically meaningful version, and use FINAL or a correct latest-version aggregation when immediate logical correctness is required. The Chapter 13 worked sequence returns version 3 even when version 2 arrives later.

**Answer 5:** show the index definition, verify old parts were materialized, inspect selected granules in EXPLAIN, and compare the same query's read metrics. A faster second run alone could be a cache effect.

The source entry point named earlier is responsible for orchestrating a query's lifetime: obtain query context, parse/dispatch the statement, prepare execution, apply resource/cancellation/error handling, and return data/status. The important ownership distinction is that this orchestration calls other components; it does not itself implement every storage read or aggregate function. You do not need to open the code link to understand this division.

# Chapter 2 Columnar execution and memory representation

**Goal:** explain the units of data that ClickHouse processes.

Imagine calculating average latency from a billion event records. A row-oriented representation brings unrelated event fields into the read path; a columnar representation can focus on the latency column and predicate columns. Repeated values and regular numeric sequences also give compression algorithms useful structure.

There are several distinct layers. A data type defines meaning and serialization rules. An in-memory column implements operations over values. A block associates named, typed columns. Processors exchange chunks of data through ports. A storage part is a persistent unit on disk. A block is not a part, and neither is the same as an index granule. [Architecture overview](https://clickhouse.com/docs/development/architecture)

The inspected [IColumn interface](https://github.com/ClickHouse/ClickHouse/blob/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Columns/IColumn.h#L82) separates column operations from scalar SQL syntax and uses copy-on-write ownership. Read the methods for filtering, comparison, permutation, and serialization-related access. A filter can act on a vector of rows; it need not dispatch a full relational operation independently for each row.

**Lab:** compare selecting only `sum(latency_ms)` from the performance table with an expression that also consumes `event_type` and `amount`. Keep the predicate and returned row count controlled, and inspect read bytes. Do not use `SELECT *` alone as a timing comparison: network output changes the experiment.

**Acceptance:** identify which columns each query needs and explain the difference between compressed storage bytes, read bytes, and resident execution memory. The metrics need not move in the same proportion.

**Optional source navigation (the mechanism is explained in this chapter):** compare `IColumn` with the [data type implementation directory](https://github.com/ClickHouse/ClickHouse/tree/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/DataTypes). Then read the source/sink/transform examples in [IProcessor](https://github.com/ClickHouse/ClickHouse/blob/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Processors/IProcessor.h#L35).

**Recall:** vectorized execution helps amortize overhead and exploit CPU locality. It does not mean every expression is SIMD, every operation is fused, or all queries avoid intermediate memory.

## A concrete model of columns and chunks

Consider three rows: (user=11, latency=10), (user=11, latency=20), (user=12, latency=30). Logically they form two aligned columns: users [11,11,12] and latency [10,20,30]. Alignment matters: the third value of each column belongs to the same row.

Filtering latency > 15 creates a selection equivalent to [false,true,true]. Applying the selection consistently yields users [11,12] and latency [20,30]. The engine can process many values in one operation rather than repeatedly interpreting SQL per row. This reduces dispatch overhead and improves locality, but the actual implementation may use different specialized loops for different column types.

An integer column can use a contiguous numeric array. A variable-length String column needs bytes plus boundaries/offsets. An Array column needs a nested values representation and offsets describing where each row's array ends. Nullable pairs nested values with a null map. LowCardinality pairs a dictionary with indexes into it. A constant column can represent one value repeated across many logical rows. These layouts explain why “all columns are arrays of the same kind” is too simplistic.

Copy-on-write means several pipeline objects can share a column representation while nobody modifies it. A writer requests mutable ownership and copies when required. This reduces unnecessary copying; it does not guarantee every operation is zero-copy.

**Worked experiment:**

```sql
SELECT sum(latency_ms)
FROM ch_cert.events_perf
WHERE tenant_id = 42;

SELECT sum(latency_ms), sum(amount), uniqExact(event_type)
FROM ch_cert.events_perf
WHERE tenant_id = 42;
```

Both queries inspect the same tenant population. The second needs additional columns and aggregate state. Compare read_bytes and memory_usage for the exact query IDs. Do not expect a fixed ratio: compression, optimized reads, caches, and internal representation affect the metrics.

A **block/chunk** is a transient batch used in execution. A **granule** is a storage indexing unit. A **part** is a persistent set of stored data and metadata. Batch size settings and index granularity address different layers. Increasing an execution block size does not retroactively rewrite the on-disk primary index.

**Processor lifecycle:** a source makes data available at an output port; a transform requests input, processes it, and makes output available; a sink consumes output. If a consumer cannot accept more, the producer should not keep growing an unbounded queue. Readiness and port state provide this backpressure. A limiting consumer may stop requesting input after enough rows arrive, although upstream operations such as a full aggregation may need substantial work before they can return a result.

# Chapter 3 Schema design and data types

**Goal:** choose a schema from the data's meaning and access pattern.

Start with domain constraints. An identifier that preserves leading zeros may be a String, even when it contains only digits. Money usually needs Decimal semantics, while latency measurements may fit a bounded integer. Select DateTime64 when subsecond precision is part of the requirement; explicitly consider the timezone used for grouping and presentation.

Nullable records missingness and adds a null representation. An empty string, zero, and NULL are different values; replacing one with another changes the question. LowCardinality adds dictionary encoding and is useful for repeated categories, but it is not a universal improvement for every identifier. Arrays, tuples, maps, nested fields, and JSON have different access and evolution costs. [Data types](https://clickhouse.com/docs/sql-reference/data-types)

**Worked design:** the fixture uses Decimal for amount, UInt32 for latency, and LowCardinality(String) for event type. It keeps a numeric tenant ID because it is genuinely a bounded identifier. A real monetary model also needs an explicit currency rule; our fixture assumes one currency.

**Lab:** create `ch_cert.events_typed` with the same logical data and a `DateTime64(3, 'UTC')` timestamp. Add a nullable campaign ID with some missing values. Show `count()`, `count(campaign_id)`, and an explicit missing-value count. Inspect types using `toTypeName`.

**Acceptance:** row count stays six; `count(campaign_id)` excludes NULLs. Explain whether a cast could overflow, lose fractional precision, or change timezone interpretation before using it in ingestion.

**Optional source navigation (the mechanism is explained in this chapter):** inspect `IDataType`, individual type implementations, and serialization classes under [src/DataTypes](https://github.com/ClickHouse/ClickHouse/tree/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/DataTypes). Pair them with [IColumn](https://github.com/ClickHouse/ClickHouse/blob/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Columns/IColumn.h): logical SQL types and in-memory layouts have different responsibilities.

**Recall:** a smaller type is useful only if it represents the complete valid domain. Compression does not repair a lossy cast.

## Type decisions and complete exercise

Decimal stores scaled decimal values: with scale 2, 12.34 corresponds conceptually to an integer scaled by 100. Decimal avoids the binary representation issue of floating-point money, but precision is still finite and arithmetic has type-specific rules. It does not encode a currency. UInt32 represents nonnegative integers in a fixed range; signed values require an Int type. A UUID is a specific 128-bit identifier representation, not an arbitrary human-readable code.

A Date stores a date, while DateTime and DateTime64 represent instants at different resolutions. Timezone controls interpretation and calendar operations; two textual clock times without their zones are not necessarily the same instant. Store the intended instant, then choose the reporting timezone explicitly.

Here is the complete type exercise:

```sql
CREATE TABLE ch_cert.events_typed
(
    tenant_id UInt32,
    event_id UInt64,
    event_time DateTime64(3, 'UTC'),
    user_id UInt64,
    event_type LowCardinality(String),
    amount Decimal(12, 2),
    latency_ms UInt32,
    campaign_id Nullable(UInt32)
)
ENGINE = MergeTree
ORDER BY (tenant_id, event_time, event_id);

INSERT INTO ch_cert.events_typed
SELECT tenant_id, event_id,
       toDateTime64(event_time, 3, 'UTC'),
       user_id, event_type, amount, latency_ms,
       if(event_id % 2 = 0, toNullable(toUInt32(7)), NULL)
FROM ch_cert.events;

SELECT count() AS all_rows,
       count(campaign_id) AS present_campaigns,
       countIf(isNull(campaign_id)) AS missing_campaigns
FROM ch_cert.events_typed;
```

The answer is (6,3,3). Converting the existing seconds-resolution times to DateTime64 adds representational capacity; it cannot recover milliseconds already discarded earlier.

**Selecting composite types:** use Tuple for a fixed grouping of differently typed fields, Array for repeated values of one element type, and Map for key-value collections. A Map is not a B-tree index on its keys. Nested represents related arrays/fields with structural relationships. Use native JSON when variable paths and heterogeneous types are actually part of the requirement; Chapter 23 explains its storage.

**Worked boundary case:** an optional campaign and campaign 0 are different: NULL means no known value, while 0 is a value. count(campaign_id) counts non-NULL values; count() counts rows. If you replace NULL with 0, preserve a separate missingness rule or accept that the original distinction is lost.

**Implementation explanation:** IDataType describes what values mean and how they are serialized. IColumn holds and operates on a particular in-memory representation. A type-specific serializer turns that representation into stored streams and reconstructs it. That separation permits one SQL type to have several useful execution representations, including constant and low-cardinality variants.

# Chapter 4 MergeTree parts marks and compression

**Goal:** follow a row from an insert into persistent storage.

MergeTree writes sorted parts. A part contains column data, indexing and mark information, checksums, and metadata. Wide and Compact parts organize column streams differently. A granule is an indexed group of rows; a mark provides positions into stored streams. Compression operates on its own blocks, so a granule boundary should not be treated as a one-to-one compression-block boundary. Adaptive granularity can vary row counts. [MergeTree storage](https://clickhouse.com/docs/engines/table-engines/mergetree-family/mergetree)

The inspected writer constructs temporary part names, computes key expressions, and sorts data before writing. The path explains why small inserts produce recurring setup and merge work. Parts are later merged into replacement parts; active readers can still hold references to older parts while lifecycle cleanup proceeds. [MergeTreeDataWriter](https://github.com/ClickHouse/ClickHouse/blob/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Storages/MergeTree/MergeTreeDataWriter.cpp#L518)

**Lab:** create two practice tables with identical schemas. Load the same 100,000 rows as one batch into one table and as ten bounded batches into the other. Query `system.parts` for active rows, marks, bytes, and part types. Background merges may change the number of parts while you observe it: record timestamps.

```sql
SELECT name, part_type, rows, marks, bytes_on_disk
FROM system.parts
WHERE database = 'ch_cert'
  AND table = 'events_perf' AND active
ORDER BY name
LIMIT 100;
```

**Acceptance:** active row totals agree. Explain why the part counts may differ or converge. Compare compressed and uncompressed column sizes when evaluating codecs, and include decompression CPU in the decision.

**Optional source navigation (the mechanism is explained in this chapter):** read [MergeTreeDataPartWide](https://github.com/ClickHouse/ClickHouse/blob/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Storages/MergeTree/MergeTreeDataPartWide.h), the writer, and part reader/writer classes in [MergeTree](https://github.com/ClickHouse/ClickHouse/tree/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Storages/MergeTree). Follow [compression implementations](https://github.com/ClickHouse/ClickHouse/tree/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Compression) only after understanding the part layout.

**Recall:** merging is background maintenance, not a promise that all parts immediately become one.

## The complete write path and merge lifecycle

Trace one bounded INSERT SELECT:

1. Read the input and convert it to the target's typed columns.

2. Evaluate defaults, computed expressions, and relevant constraints.

3. Split data by partition as needed.

4. Evaluate the sorting expressions and sort the rows within a new part.

5. Write encoded column streams, marks, indexes, checksums, and metadata into temporary part storage.

6. Publish the completed part into the table's visible part set.

7. Later, choose compatible parts for a merge and publish their replacement.

This is a conceptual route through the writer and part lifecycle, not a claim that every engine or optimization executes identical steps. Failure before publication should not expose an incomplete normal part. A query takes references to the parts it reads; background publication of a replacement need not invalidate a reader already using an older part. Physical cleanup follows its own eligibility rules.

**Merge example:** part A contains keys [1,3,5] and part B contains [2,4,6]. A sorted merge compares the leading candidates and emits [1,2,3,4,5,6]. It does not need to treat the union as unsorted data and start from an arbitrary general sort. Specialized engines add logic while combining equal keys: replacement, summation, state merging, or sign collapse.

Part names commonly encode partition identity, block-number range, merge level, and possibly mutation information. They describe storage work, not event-time chronology. Never interpret a larger part name as proof of a later business event.

**Complete bounded experiment:** create two fresh copies of events_perf's schema, named batch_one and batch_ten. Insert all rows into batch_one once. For batch_ten, execute ten INSERT SELECT statements with nonoverlapping event_id ranges [0,10000), [10000,20000), through [90000,100000). All have total count 100000.

```sql
SELECT table, count() AS active_parts,
       sum(rows) AS rows, sum(marks) AS marks,
       sum(bytes_on_disk) AS bytes
FROM system.parts
WHERE database = 'ch_cert'
  AND table IN ('batch_one', 'batch_ten')
  AND active
GROUP BY table
ORDER BY table;
```

You must create and load the two tables as described before this query. Repeated runs may show fewer parts as merges finish. The correct invariant is the row population, not a guaranteed ten-part result.

**Compression reasoning:** Delta encodes changes between neighboring values; a regular increasing timestamp can yield small deltas. A general compressor such as ZSTD can then compress regular encoded bytes. Gorilla-style techniques target floating-point bit patterns. Sorting affects these patterns, so key choice influences compression as well as filtering. Measure compressed size, insertion cost, and read/decompression cost together; the smallest file is not always the fastest table.

### Exact batching commands

```sql
CREATE TABLE ch_cert.batch_one AS ch_cert.events_perf;
CREATE TABLE ch_cert.batch_ten AS ch_cert.events_perf;
INSERT INTO ch_cert.batch_one SELECT * FROM ch_cert.events_perf;

INSERT INTO ch_cert.batch_ten SELECT * FROM ch_cert.events_perf WHERE event_id >= 0 AND event_id < 10000;
INSERT INTO ch_cert.batch_ten SELECT * FROM ch_cert.events_perf WHERE event_id >= 10000 AND event_id < 20000;
INSERT INTO ch_cert.batch_ten SELECT * FROM ch_cert.events_perf WHERE event_id >= 20000 AND event_id < 30000;
INSERT INTO ch_cert.batch_ten SELECT * FROM ch_cert.events_perf WHERE event_id >= 30000 AND event_id < 40000;
INSERT INTO ch_cert.batch_ten SELECT * FROM ch_cert.events_perf WHERE event_id >= 40000 AND event_id < 50000;
INSERT INTO ch_cert.batch_ten SELECT * FROM ch_cert.events_perf WHERE event_id >= 50000 AND event_id < 60000;
INSERT INTO ch_cert.batch_ten SELECT * FROM ch_cert.events_perf WHERE event_id >= 60000 AND event_id < 70000;
INSERT INTO ch_cert.batch_ten SELECT * FROM ch_cert.events_perf WHERE event_id >= 70000 AND event_id < 80000;
INSERT INTO ch_cert.batch_ten SELECT * FROM ch_cert.events_perf WHERE event_id >= 80000 AND event_id < 90000;
INSERT INTO ch_cert.batch_ten SELECT * FROM ch_cert.events_perf WHERE event_id >= 90000 AND event_id < 100000;

SELECT count(), uniqExact(event_id) FROM ch_cert.batch_one;
SELECT count(), uniqExact(event_id) FROM ch_cert.batch_ten;
-- Both: 100000, 100000.
```

These statements generate different insert batches, not a guaranteed final part count. Each insert can be split by partition/block rules, and background merges can consolidate parts while you observe.

## Physical storage from table identity to column bytes

A MergeTree table is not one large file. Think of three layers: the catalog identifies the table and its schema; the table owns a set of parts; each part stores sorted rows through typed streams plus the metadata needed to read them. A part belongs to one partition. Two parts in that partition can contain overlapping key ranges. The table's sorting order does not make the entire directory one globally sorted file.

For an Atomic database on a local disk, a common physical layout is:

```text
configured data directory/
  metadata/...                    table and database definitions
  store/
    first-three-UUID-characters/
      table-UUID/
        format_version.txt
        detached/
        202601_1_1_0/              one part
        202601_2_2_0/              another part
        202601_1_2_1/              a possible merged replacement
```

The UUID identifies the table independently of its display name. The exact metadata links and paths depend on database engine and configuration. Additional disks/storage policies can place parts on other disks. Cloud object storage can map logical part files onto objects through an abstraction; a local directory diagram is not a promise about object-key names.

Obtain the actual paths from the running engine:

```sql
SELECT database,name,uuid,engine,data_paths,metadata_path
FROM system.tables
WHERE database = 'ch_cert'
ORDER BY name;

SELECT table,name,partition,partition_id,part_type,
       active,rows,marks,disk_name,path
FROM system.parts
WHERE database = 'ch_cert'
ORDER BY table,name;
```

Read these as a sandbox owner with the necessary diagnostic privileges. A path reported by the server is on the server's filesystem, not the machine running a remote client. Observe files through a read-only inspection; SQL and the engine own their lifecycle.

### Decode a part name

For this lesson's monthly partition, 202601_1_2_1 means partition ID 202601, minimum block number 1, maximum block number 2, and merge level 1. The two initial parts 202601_1_1_0 and 202601_2_2_0 cover separate insertion block numbers; their merged replacement covers the combined interval. A mutation can append a data-version component, as in 202601_1_1_0_2.

A block number is storage/coordination ordering information, not event_id and not event time. A merge level records compaction lineage; it is not a row count. Partition IDs are derived from partition expressions and are not always readable dates. An unpartitioned table commonly uses all; other partition types can produce encoded or hashed identifiers.

### Build a tiny part whose contents we can explain completely

This lab creates fresh objects and leaves the original events fixture unchanged. It deliberately uses two-row granules to make the indexes readable. That is a teaching setting, not a production recommendation. NONE on id keeps its payload easy to inspect; the stream still has compression framing.

```sql
CREATE DATABASE IF NOT EXISTS ch_cert;
CREATE TABLE ch_cert.part_wide
(
 tenant UInt32,
 id UInt64 CODEC(NONE),
 ts DateTime('UTC'),
 label Nullable(String),
 tags Array(UInt16),
 kind LowCardinality(String),
 amount Decimal(12,2)
)
ENGINE = MergeTree
PARTITION BY toYYYYMM(ts)
ORDER BY (tenant,id)
SETTINGS index_granularity = 2,
 index_granularity_bytes = 0,
 min_rows_for_wide_part = 0,
 min_bytes_for_wide_part = 0,
 compress_marks = 0,
 compress_primary_key = 0;

INSERT INTO ch_cert.part_wide VALUES
(2,8,'2026-01-01 00:08:00','B',[80],'view',8),
(1,3,'2026-01-01 00:03:00','A',[30],'purchase',3),
(1,1,'2026-01-01 00:01:00','A',[10,20],'view',1),
(2,6,'2026-01-01 00:06:00',NULL,[],'purchase',6),
(1,2,'2026-01-01 00:02:00',NULL,[],'view',2),
(2,5,'2026-01-01 00:05:00','B',[50],'view',5),
(1,4,'2026-01-01 00:04:00','A',[40],'view',4),
(2,7,'2026-01-01 00:07:00','B',[70],'view',7);

CREATE TABLE ch_cert.part_compact AS ch_cert.part_wide
ENGINE = MergeTree
PARTITION BY toYYYYMM(ts)
ORDER BY (tenant,id)
SETTINGS index_granularity = 2,
 index_granularity_bytes = 1024,
 min_rows_for_wide_part = 1000000,
 min_bytes_for_wide_part = 1073741824,
 compress_marks = 0,
 compress_primary_key = 0;
INSERT INTO ch_cert.part_compact SELECT * FROM ch_cert.part_wide;

SELECT table,name,part_type,rows,marks,data_compressed_bytes,
       data_uncompressed_bytes,marks_bytes,path
FROM system.parts WHERE database='ch_cert'
AND table IN ('part_wide','part_compact') AND active
ORDER BY table;

SELECT count(),sum(id),sum(amount),count(label),
       sum(length(tags)) FROM ch_cert.part_wide;
SELECT count(),sum(id),sum(amount),count(label),
       sum(length(tags)) FROM ch_cert.part_compact;
```

Both result checks are **8 rows, ID sum 36, amount sum 36.00, 6 non-NULL labels, and 7 array elements**. The rows were inserted out of order; both parts store them in (tenant,id) order. In the observed 26.10.10.3 run:

| Table | Part type | Stored rows | Marks | Data stream bytes on disk | Decoded stream bytes |
|---|---|---:|---:|---:|---:|
| part_wide | Wide | 8 | 4 | 573 | 451 |
| part_compact | Compact | 8 | 5 | 1153 | 526 |

These byte counts describe this exact schema, version and settings, not expected compression ratios for a real dataset. Small parts contain proportionally large framing and metadata overhead. data_compressed_bytes concerns data streams; bytes_on_disk additionally accounts for other part files. The Compact terminal mark explains the extra mark below.

### The actual Wide part directory

The seven logical columns generated eleven data streams in the observed Wide part. Each stream has its own .bin data file and .mrk mark file under the chosen fixed, uncompressed-mark settings:

```text
202601_1_1_0/
  tenant.bin                 tenant.mrk
  id.bin                     id.mrk
  ts.bin                     ts.mrk
  label.null.bin             label.null.mrk
  label.size.bin             label.size.mrk
  label.bin                  label.mrk
  tags.size0.bin             tags.size0.mrk
  tags.bin                   tags.mrk
  kind.dict.bin              kind.dict.mrk
  kind.bin                   kind.mrk
  amount.bin                 amount.mrk
  primary.idx
  partition.dat
  minmax_ts.idx
  count.txt
  columns.txt
  columns_substreams.txt
  serialization.json
  checksums.txt
  default_compression_codec.txt
  metadata_version.txt
  statistics.packed
```

“Wide has one file per column” is only a first approximation. Nullable, arrays and dictionary-encoded values can require multiple substreams. Filenames are encoded from column/substream identities; punctuation and nested types can produce different names. Other tables can add skip-index files, projection directories, TTL metadata, delete masks or other version-dependent files. [Optional Wide-part implementation](https://github.com/ClickHouse/ClickHouse/blob/875446283b0f988d5e86a93e7927cd1cd6071733/src/Storages/MergeTree/MergeTreeDataPartWide.cpp)

| File or family | Its job | What it does not mean |
|---|---|---|
| Stream .bin | Framed, encoded payload for a particular stream | Not necessarily one SQL column and not plain text |
| Stream .mrk/.mrk2 or compressed variants | Seek positions, with granularity information where applicable | Not an exact row-by-row search index |
| primary.idx or compressed primary-index representation | Sparse primary-key values | No uniqueness enforcement |
| partition.dat | Serialized partition value for the part | Not all its rows or a list of shards |
| minmax_ts.idx in this lab | Part-level min/max information for the partition-related column | Not the user-created latency_mm skip index |
| count.txt | Physical row count recorded for the part | May exceed visible rows after masking |
| columns.txt | Column names and types for the stored part | Not a substitute for the table's full CREATE statement |
| columns_substreams.txt | The mapping from columns to stored substreams | A logical column need not map to one stream |
| serialization.json | Serialization choices/version information and relevant column metadata | Not the event data in JSON format |
| checksums.txt | Sizes/checksums used for file integrity bookkeeping | A checksum is not encryption or a backup |
| default_compression_codec.txt | Part codec metadata | Individual columns may have explicit codecs |
| metadata_version.txt | Schema/metadata-version information | Not an application event version |
| statistics.packed | Stored statistics metadata in this revision | Not another copy of the table rows |

A .txt suffix is not a universal promise of a fully readable text body; checksum metadata can use a compressed representation. The reader uses metadata and format versions to interpret files. It does not assume every part was written with today's defaults. [Optional part-metadata implementation](https://github.com/ClickHouse/ClickHouse/blob/875446283b0f988d5e86a93e7927cd1cd6071733/src/Storages/MergeTree/IMergeTreeDataPart.cpp)

### How each type becomes streams

**Fixed-width integers and timestamps.** After decoding the stream, UInt64 values occupy eight bytes each in little-endian order. The observed id payload is [1,2,3,4,5,6,7,8], occupying 64 bytes. UInt32 uses four bytes. DateTime stores an integer timestamp; its timezone annotation controls interpretation/formatting rather than adding a timezone string beside every value. DateTime64 uses a scaled integer, with scale supplied by the type.

**Decimal.** Decimal(12,2) uses a 64-bit scaled integer representation. The observed amount stream contains [100,200,300,400,500,600,700,800]. Applying scale 2 yields [1.00,2.00,...,8.00]. The decimal point is part of the type's interpretation, not a character stored in each numeric value.

**Nullable.** A null map distinguishes an absent value from a present default. Our label null-map bytes are [0,1,0,0,0,1,0,0]: IDs 2 and 6 are NULL. The nested String stream still has a position for each row under this representation; a placeholder empty value under a null flag does not make NULL equal to an empty string. Nullable storage can add work because readers must carry and combine that null information.

**String.** In the observed 26.10 part, label.size stores lengths [1,0,1,1,1,0,1,1], and label stores the concatenated nonempty bytes AAABBB. Lengths reconstruct boundaries; the null map determines which zero-length positions are NULL. The historical 25.8 implementation used the single-stream path: a variable-length integer length followed by the string bytes. Modern code supports both the single-stream and separate-size representations, so “every String file interleaves length and bytes” is not a safe current rule. The part's serialization metadata selects the interpretation. [Optional String serialization implementation](https://github.com/ClickHouse/ClickHouse/blob/875446283b0f988d5e86a93e7927cd1cd6071733/src/DataTypes/Serializations/SerializationString.cpp)

**Array.** Our rows have tags [10,20], [], [30], [40], [50], [], [70], [80]. The observed tags.size0 stream stores lengths [2,0,1,1,1,0,1,1]; the element stream stores [10,20,30,40,50,70,80]. In memory, a column can use cumulative offsets [2,2,3,4,5,5,6,7] into its nested element column. Distinguish that memory layout from position-independent lengths written to disk. Nested arrays require another level of sizes. [Optional Array serialization implementation](https://github.com/ClickHouse/ClickHouse/blob/875446283b0f988d5e86a93e7927cd1cd6071733/src/DataTypes/Serializations/SerializationArray.cpp)

**LowCardinality.** kind stores dictionary values and keys referring to them. Repetition can be represented cheaply, and execution can sometimes operate on the encoded representation. Dictionary key numbers are storage-local identities, not stable business IDs: two parts can assign different numbers to the same string, and merges can rebuild dictionary representations. The reader must preserve the string meaning while combining them.

**Tuple, Map and Nested.** A Tuple delegates storage to its elements. A Map conceptually has key/value entries and can use array/tuple-like substreams; it is not automatically a per-row hash index. Nested structures can share offsets under applicable representations. The lesson is recursive decomposition: one SQL field can expand into several streams, each with its own seek and decoding needs.

**JSON, Dynamic and Variant.** The typed-path/shared-data representation described in Chapter 23 introduces additional metadata and substreams. A flat directory model for UInt64 cannot predict every JSON file. Read the selected paths and their type representations, rather than assuming all JSON is one String blob.

### Wide versus Compact at the file level

The Compact part packs column/substream payloads into data.bin and stores positions in data.mrk4 for this observed configuration. It still contains column-oriented encoded data; it does not become a row-store with one independent row record. Fewer files reduce overhead for small parts, while shared files can make some rewrites/read paths less independent.

Our Compact columns_substreams.txt describes twelve substreams. The LowCardinality representation includes an additional dictionary-prefix substream. Each mark record has two UInt64 offsets for each of those twelve substreams, then a UInt64 row count: (12 × 2 + 1) × 8 = 200 bytes. Five records occupy 1000 bytes, matching data.mrk4.

The four data records describe two rows each. The fifth is a zero-row terminal record pointing to the end of data.bin. Its final primary-index entry is (2,8), while the four starting entries are (1,1), (1,3), (2,5), (2,7). That is why the physical row count is eight even though marks is five.

Mark naming is version/setting dependent:

| Extension family | Interpretation in the inspected implementation |
|---|---|
| .mrk | Fixed-granularity Wide marks |
| .mrk2 | Adaptive-granularity Wide marks |
| .mrk3 | Adaptive Compact marks without the newer substream layout |
| .mrk4 | Adaptive Compact marks with substream positions |
| .cmrk, .cmrk2, .cmrk3, .cmrk4 | Compressed forms of the respective mark layout |

The .mrk4 capability already exists in the historical 25.8 source; its presence here is not claimed as a 26.10 invention. Compressed mark files must be decoded before interpreting records. A hardcoded “every mark is 16 bytes” decoder works only for the specific fixed Wide layout selected in this lab. [Optional mark-format implementation](https://github.com/ClickHouse/ClickHouse/blob/875446283b0f988d5e86a93e7927cd1cd6071733/src/Storages/MergeTree/MergeTreeIndexGranularityInfo.cpp)

### A compression frame and a real mark decoded

The lab's id.bin is 89 bytes:

```text
16 bytes  checksum of the codec frame
 1 byte   codec method
 4 bytes  codec-frame size, including its 9-byte header
 4 bytes  decoded payload size
64 bytes  eight UInt64 IDs, because this stream uses CODEC(NONE)
---------
89 bytes total
```

The observed codec method byte is 2 for NONE; the codec-frame size is 73 and decoded size is 64. A general compressor replaces the payload with compressed bytes, while the framing carries the information required to decode it. Codec chains can apply a transform such as Delta before a general compressor. They must be decoded using their declared codec representation. Integrity checks detect corruption; they do not provide confidentiality. [Optional compression writer](https://github.com/ClickHouse/ClickHouse/blob/875446283b0f988d5e86a93e7927cd1cd6071733/src/Compression/CompressedWriteBuffer.cpp) · [Optional codec framing](https://github.com/ClickHouse/ClickHouse/blob/875446283b0f988d5e86a93e7927cd1cd6071733/src/Compression/ICompressionCodec.cpp)

The four id.mrk records, decoded as pairs of little-endian UInt64 values, are:

| Granule | Offset of frame in id.bin | Offset inside decoded frame | IDs |
|---|---:|---:|---|
| 0 | 0 | 0 | 1,2 |
| 1 | 0 | 16 | 3,4 |
| 2 | 0 | 32 | 5,6 |
| 3 | 0 | 48 | 7,8 |

All four granules share one frame. To begin granule 2, the reader seeks to frame offset 0, decodes that frame, and starts at decoded offset 32. It does **not** seek to byte 32 in the compressed file. For another stream, widths, codecs and compression boundaries can produce different offsets. The same logical row range must be reconstructed consistently across those streams.

A large dataset usually spans many frames; multiple marks can refer to one frame, and a requested read range can span frames. Granules control index/read ranges; compression frames control byte decoding. Neither is identical to a pipeline chunk or an INSERT transaction. [Optional writer of the two offsets](https://github.com/ClickHouse/ClickHouse/blob/875446283b0f988d5e86a93e7927cd1cd6071733/src/Storages/MergeTree/MergeTreeDataPartWriterWide.cpp)

### From temporary output to a visible part

The writer computes partition and key expressions, sorts rows for the part, creates the required streams, and produces data plus reading metadata. The completed output is then installed into the table's part set under the engine's synchronization and transaction rules. The local path commonly involves temporary naming and rename/publication, but visibility is also a metadata/in-memory state transition; directory existence alone is not the SQL visibility contract.

Immutability means normal updates do not overwrite arbitrary values in an already published part as if editing rows in place. New parts, mutations or patches express changed data. It does not mean no metadata maintenance can ever touch a part directory.

```mermaid
flowchart LR
    Input[Typed insert rows] --> Partition[Split by partition]
    Partition --> Sort[Sort by sorting key]
    Sort --> Temp[Write temporary streams and metadata]
    Temp --> Publish[Publish completed part]
    Publish --> Active[Active part set]
    Active --> Merge[Selected merge or mutation]
    Merge --> Replacement[Publish replacement]
    Active --> Old[Old readers retain references]
    Replacement --> Cleanup[Retire and eventually remove old parts]
    Old --> Cleanup
```

### How a merge is selected and executed

A background merge normally combines compatible parts in the same partition. The selector considers candidate ranges, part sizes/ages, configured limits, running work and available resource/disk reservations. Merging four tiny parts can remove several units of recurring overhead cheaply; repeatedly rewriting an enormous part for one tiny arrival can create excessive write amplification.

The inspected SimpleMergeSelector scores candidate ranges using their size and part-count reduction, with age and other heuristics/constraints. It is not a timer that merges every table into exactly one part. Other selectors and TTL/mutation work can use different policies. Do not treat one simplified score as the whole scheduling algorithm. [Optional merge selector](https://github.com/ClickHouse/ClickHouse/blob/875446283b0f988d5e86a93e7927cd1cd6071733/src/Storages/MergeTree/Compaction/MergeSelectors/SimpleMergeSelector.cpp)

A horizontal merge advances through sorted inputs and emits output columns together. A vertical strategy can first establish the merged row order from key-related columns, then gather other columns using that row-source mapping. It can reduce working memory for wide tables, with additional bookkeeping and eligibility constraints. The resulting rows must have the same logical meaning. Replacing, Summing, Aggregating and Collapsing add their own equal-key reduction rules. [Optional horizontal and vertical merge implementation](https://github.com/ClickHouse/ClickHouse/blob/875446283b0f988d5e86a93e7927cd1cd6071733/src/Storages/MergeTree/MergeTask.cpp)

After replacement publication, new reads use the new active set. An already running reader can retain references to old parts. Those old parts can remain on disk until references and retention/cleanup conditions allow removal. Consequently, summing rows across both active and inactive parts double-counts the same logical population. Inactive bytes can temporarily raise disk usage even after successful compaction.

### Observe a complete merge without guessing from a timer

```sql
CREATE TABLE ch_cert.merge_demo AS ch_cert.part_wide;
INSERT INTO ch_cert.merge_demo
SELECT * FROM ch_cert.part_wide WHERE id <= 4;
INSERT INTO ch_cert.merge_demo
SELECT * FROM ch_cert.part_wide WHERE id > 4;

SELECT name,active,rows,level FROM system.parts
WHERE database='ch_cert' AND table='merge_demo' ORDER BY name;

-- A single forced merge of this disposable eight-row teaching table.
OPTIMIZE TABLE ch_cert.merge_demo FINAL;

SELECT name,active,rows,level FROM system.parts
WHERE database='ch_cert' AND table='merge_demo' ORDER BY name;
SELECT count(),sum(id) FROM ch_cert.merge_demo;
```

The observed transition was two active four-row level-0 parts to one active eight-row level-1 part. The two input parts became inactive. The final query remained 8 and 36. Names were 202601_1_1_0, 202601_2_2_0 and replacement 202601_1_2_1. Another run can merge sooner in the background. OPTIMIZE FINAL here makes a bounded demonstration reproducible; it is not a recommended recurring production maintenance job.

### Recovery and durability explained through failure points

| Failure point | What the engine must distinguish on recovery | What you may conclude |
|---|---|---|
| While writing temporary output | Incomplete work versus a completed published part | Temporary bytes alone are not a successful visible insert |
| After publication but before client acknowledgment | Committed work versus a lost response | The client outcome is uncertain; retry must be idempotent |
| During a merge before replacement publication | Original inputs and unfinished replacement | A partial output must not replace valid inputs |
| After publishing a merged part, before deleting inputs | Covering replacement and older covered parts | Recovery must not count both as active data |
| With an unreadable/corrupt part | Valid metadata/data, recoverable replicas, and configured failure thresholds | Startup success is not proof of complete recovery |
| Host power loss | Which data and directory operations reached durable storage | Rename/visibility alone does not prove power-loss durability |

Startup loads part metadata, resolves their identities/ranges and states, handles temporary or broken parts through engine-specific paths, and reconstructs the active part set. Replicated tables can additionally reconcile with coordination state and obtain valid parts from replicas. An ordinary nonreplicated table cannot invent data that has no surviving copy. Broken-part thresholds can stop unsafe startup; manually deleting files is not a generic recovery procedure.

Settings such as fsync_after_insert and fsync_part_directory affect explicit synchronization costs/boundaries. Filesystem, storage device and deployment guarantees matter too. A successful insert, a replicated quorum acknowledgment and a restorable backup prove different things. The lab demonstrates persistent reopening and part transitions; it does not simulate power failure or claim a crash-durability test. [Optional startup and part-state implementation](https://github.com/ClickHouse/ClickHouse/blob/875446283b0f988d5e86a93e7927cd1cd6071733/src/Storages/MergeTree/MergeTreeData.cpp)

### Storage questions with worked answers

**Why can reading two rows decode more than two rows' bytes?** Both requested rows share a frame with other rows. Marks narrow logical ranges, but decoding occurs at the frame boundary.

**Why can seven SQL columns create eleven Wide streams?** The Nullable label, Array tags and LowCardinality kind decompose into multiple streams; a simple scalar-to-file count ignores that structure.

**Why does a newer part contain label.size.bin while an older tutorial omits it?** The String serialization representation evolved. The part metadata and reader select the applicable format.

**Why does deleting one row leave system.parts.rows at eight?** A row-existence mask can hide a stored row while physical data is retained. Chapter 15 below demonstrates exactly this.

**Why are two inactive parts not two duplicate batches still visible to a normal SELECT?** The active set determines new reads; the inactive inputs remain for lifecycle reasons after replacement.

**Why can writes slow down when every individual INSERT is small?** Each new part adds files/metadata, scheduling and eventual merge work. Small client requests can create more recurring work than the same rows batched appropriately.

**Why might a merge not happen despite several parts?** Candidate eligibility, cost, age thresholds, running work, resource/disk reservations and size limits can prevent selection. Multiple parts are a normal steady-state condition, not automatically an error.

**Why does this local directory not describe Cloud object keys?** Logical part structure and physical storage mapping are different layers. Shared storage and caches preserve the reader's contracts through different byte-location mechanisms.

# Chapter 5 Sorting partitioning and the sparse primary index

**Goal:** design keys from specific queries.

For queries such as “tenant 42 over the last hour,” ordering by `(tenant_id, event_time, event_id)` groups relevant data into contiguous ranges. A primary index samples key values at granule boundaries; it narrows candidate ranges, after which filters still evaluate actual rows. It does not impose uniqueness.

ORDER BY determines stored ordering. PRIMARY KEY determines the sparse index and can be a prefix of the sorting key. PARTITION BY creates independent part groups and supports lifecycle operations and pruning. It is not the same as a sharding key. Excessively many partition values multiply part-management overhead, so a per-user partition is usually a poor default. [Keys and partitions](https://clickhouse.com/docs/engines/table-engines/mergetree-family/mergetree)

**Lab:** copy the performance dataset into a second table ordered by `(event_time, tenant_id, event_id)`. Compare a tenant-and-time predicate with a global time-range predicate.

```sql
EXPLAIN indexes = 1
SELECT sum(amount)
FROM ch_cert.events_perf
WHERE tenant_id = 42
  AND event_time >= toDateTime('2026-01-01 12:00:00', 'UTC')
  AND event_time < toDateTime('2026-01-01 13:00:00', 'UTC');
```

**Acceptance:** results match across both layouts; explain selected parts and granules, not just elapsed time. The best layout depends on the actual mix of queries. A later key column is not categorically useless, but preceding columns and data distribution affect pruning.

**Optional source navigation (the mechanism is explained in this chapter):** inspect [MergeTreeDataSelectExecutor](https://github.com/ClickHouse/ClickHouse/blob/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Storages/MergeTree/MergeTreeDataSelectExecutor.cpp), especially `readFromParts`, then follow key-condition and mark-range selection in the [MergeTree directory](https://github.com/ClickHouse/ClickHouse/tree/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Storages/MergeTree).

**Recall:** “high cardinality first” and “low cardinality first” are incomplete rules. Start with frequent selective predicates, ordering requirements, and measured pruning.

## Work through sparse indexing by hand

Suppose a part ordered by (tenant,time) has toy granules of four rows:

| Granule | First key in the granule | Example coverage |
|---|---|---|
| G0 | (1,00:00) | Tenant 1 at 00:00–00:30 |
| G1 | (1,01:00) | Tenant 1 at 01:00–01:30 |
| G2 | (2,00:00) | Tenant 2 at 00:00–00:30 |
| G3 | (2,01:00) | Tenant 2 at 01:00–01:30 |

For tenant=2 and time in [01:00,02:00), the sparse keys narrow the interesting range toward G3. The reader still evaluates the row predicate. Boundary ranges can include extra candidates; the index is a safe pruning structure, not a list of exact matching row locations.

For time in [01:00,02:00) without a tenant predicate, matching data appears in both tenant groups. A time-first ordering can be better for that global query. A tenant-first key is a design choice based on workload, not a universal rule.

**Complete comparison table:**

```sql
CREATE TABLE ch_cert.events_time_first
AS ch_cert.events_perf
ENGINE = MergeTree
PARTITION BY toYYYYMM(event_time)
ORDER BY (event_time, tenant_id, event_id);

INSERT INTO ch_cert.events_time_first
SELECT * FROM ch_cert.events_perf;
```

Run the same aggregate and predicates from the original lesson against both tables. Results must agree. Explain each selected-parts and selected-granules fraction in EXPLAIN: the numerator is candidate work after a particular pruning stage, and the denominator is the corresponding available work at that stage. Do not interpret every fraction as the same denominator or as measured disk I/O.

**Partition solution:** monthly partitions suit this fixture's retention examples. A partition per event creates huge metadata/part overhead and prevents useful consolidation across those partitions. A partition per tenant can also become costly at high tenant counts. Choose partitions for lifecycle boundaries and useful coarse pruning, then use sorting for query access.

**Three separate keys:** the sorting key arranges stored rows; the primary key supplies sparse index values; the sharding key routes rows among servers. ReplacingMergeTree's logical duplicate identity follows the sorting key. These concepts sometimes use similar expressions, but they are not interchangeable.

**Read-path mechanism:** first obtain candidate parts, eliminate impossible partition/part ranges, use key conditions and available secondary information to select mark ranges, construct readers, and apply remaining row predicates. Modern optimizations can interleave stages differently; the correctness requirement is stable: pruning must never discard a true match.

### Queries for the two sorting layouts

Run each query against events_perf and then substitute events_time_first; compare the result before comparing its plan.

```sql
EXPLAIN indexes = 1
SELECT count() FROM ch_cert.events_perf
WHERE tenant_id = 7
  AND event_time >= toDateTime('2026-01-01 00:00:00','UTC')
  AND event_time < toDateTime('2026-01-01 01:00:00','UTC');

EXPLAIN indexes = 1
SELECT count() FROM ch_cert.events_perf
WHERE event_time >= toDateTime('2026-01-01 00:00:00','UTC')
  AND event_time < toDateTime('2026-01-01 01:00:00','UTC');
```

Without EXPLAIN, expected counts are 36 and 3600 on either layout. Tenant-first ordering is useful for the first population; time-first ordering groups the second population into more contiguous ranges. Exact granule savings depend on parts and granularity.

## A complete read from SQL predicate to returned values

Use the part_wide table created in Chapter 4:

```sql
EXPLAIN indexes = 1
SELECT id,amount FROM ch_cert.part_wide
WHERE tenant=2 AND id BETWEEN 5 AND 6
ORDER BY id;

SELECT id,amount FROM ch_cert.part_wide
WHERE tenant=2 AND id BETWEEN 5 AND 6
ORDER BY id;
-- (5,5.00), (6,6.00)
```

Follow the work in layers:

1. **Take a consistent part view for the read.** Choose the relevant active parts; another query can later see a newly published replacement.

2. **Prune whole parts where possible.** Partition predicates and part-level metadata can rule out incompatible parts. This table has one January part, so there is little to eliminate at that layer.

3. **Analyze the sparse key.** The four primary-index starting keys are (1,1), (1,3), (2,5), (2,7). The predicate points toward the third data granule. Boundary handling can retain extra candidates; the index must be conservative.

4. **Choose ranges and schedule readers.** Candidate granules become mark ranges. Scheduling can coalesce ranges or split work across streams according to available data and settings.

5. **Resolve each needed stream's mark.** For the id stream's third granule, the observed mark is (0,32). The amount stream has its own mark; do not reuse id's byte offset for a different type/codec stream.

6. **Read and decode the relevant frames.** A filesystem/object cache may provide compressed bytes; an uncompressed cache may avoid decoding; a columns cache may supply already-deserialized values when supported. A cache miss proceeds to the underlying storage.

7. **Deserialize typed columns and evaluate row predicates.** Candidate ranges can contain nonmatching rows. The remaining predicates establish the actual result population.

8. **Run the remaining pipeline and format output.** Expressions, aggregation, sorting or joins consume surviving columns/chunks; output formatting sends the requested result to the client.

This route explains why EXPLAIN index fractions are candidate-work evidence, not a byte-by-byte trace. A single requested granule can require a shared frame; read-ahead can fetch beyond the exact range; concurrent work and caching affect physical I/O.

### PREWHERE and late column reads

```sql
SELECT id,amount,label
FROM ch_cert.part_wide
PREWHERE tenant=2 AND id BETWEEN 5 AND 6
WHERE isNotNull(label)
ORDER BY id;
-- Only id 5, amount 5.00, label B.
```

PREWHERE allows the reader to evaluate chosen filter columns before loading all other required columns. If no rows survive a range, later column reads for that range may be unnecessary. If some survive, the reader still respects the stream/granule/frame representation when reading later columns. It is not a promise to fetch a single arbitrary compressed cell without surrounding work.

The optimizer can move suitable predicates into PREWHERE automatically. Manual PREWHERE is useful for learning the staging, but an expensive or poorly selective early predicate can be a bad choice. Different settings, storage engines and query shapes affect eligibility.

**Lazy materialization** is the broader idea of delaying columns until they are needed. For a query ordering by a narrow key and returning a large text field, identifying the winning rows before loading their text can save work. An aggregate that needs the text for every group's computation cannot simply defer that computation until after choosing a result row.

### Separate the numbers you measure

| Number | Question it answers |
|---|---|
| Parts/granules selected by the plan | Which storage ranges survived planned pruning? |
| Logical read rows/bytes | How much data did execution account as read under those counters? |
| Compressed bytes fetched | How many encoded bytes did a particular storage layer retrieve? |
| Cache hits/misses | Which specific cache served or lacked requests? |
| Result rows | How many rows were returned after all transformations? |
| Wall time and CPU time | How long did the query take, and how much processing did it consume? |

These counts have different units and scopes. A faster cached query can return identical rows and report similar logical read_rows while issuing fewer remote requests. A selective filter can return one row after scanning thousands. A LIMIT changes output size; it only reduces upstream work when the plan can safely exploit it.

**Worked answer:** for the tiny id stream, selecting IDs 5 and 6 requires 16 bytes of decoded values but its shared decoded frame holds 64 bytes. The compression frame occupies 89 bytes under CODEC(NONE). Those three sizes describe different layers of the same read, and none alone is the complete query's I/O total. [Optional reader implementation](https://github.com/ClickHouse/ClickHouse/blob/875446283b0f988d5e86a93e7927cd1cd6071733/src/Storages/MergeTree/MergeTreeReaderWide.cpp) · [Optional staged range reader](https://github.com/ClickHouse/ClickHouse/blob/875446283b0f988d5e86a93e7927cd1cd6071733/src/Storages/MergeTree/MergeTreeRangeReader.cpp)

# Chapter 6 Ingestion formats and acknowledgment

**Goal:** load files correctly and explain when a write becomes observable.

Separate transport, format, schema conversion, and storage. CSV/TSV are text encodings; Parquet is columnar and carries schema metadata. A format reader produces typed data that can then pass through expressions before storage. Schema inference is a useful first inspection, but explicit target types protect the contract you intend to maintain.

An insert may produce several parts, particularly when it crosses partitions. Async inserts collect compatible requests into buffers and flush them later. Waiting for the flush makes acknowledgment meaningful for persistence and error reporting; it is a separate question from replication quorum. The queue header exposes both pending entries and a future used to wait for flushing. [Async insert queue](https://github.com/ClickHouse/ClickHouse/blob/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Interpreters/AsynchronousInsertQueue.h) · [Async insert explanation](https://clickhouse.com/blog/asynchronous-data-inserts-in-clickhouse)

**Lab A:** export the six-row fixture with your client into CSVWithNames, TSV, and Parquet files. Create three fresh tables with the fixture schema and load each file through `clickhouse-client`. The local-file form is:

```sql
-- Run inside clickhouse-client; this path is on the client machine.
INSERT INTO ch_cert.events_csv
FROM INFILE 'events.csv'
FORMAT CSVWithNames;
```

Create `events_csv` before running the command. Use `FORMAT TSV` and `FORMAT Parquet` with their corresponding files and target tables. Consult the [client's file import/export syntax](https://clickhouse.com/docs/concepts/features/interfaces/client).

**Lab B:** use the tiny public CSV objects in the [official S3 example](https://clickhouse.com/docs/sql-reference/table-functions/s3). This exercises cloud loading separately from the local Parquet drill:

```sql
CREATE TABLE ch_cert.cloud_rows
(
    column1 UInt32, column2 UInt32, column3 UInt32,
    row_total UInt64
)
ENGINE = MergeTree
ORDER BY (column1, column2, column3);

INSERT INTO ch_cert.cloud_rows
SELECT column1, column2, column3,
       toUInt64(column1) + column2 + column3
FROM s3(
 'https://datasets-documentation.s3.eu-west-3.amazonaws.com/my-test-bucket-768/{some,another}_prefix/some_file_{1..3}.csv',
 NOSIGN, 'CSV',
 'column1 UInt32, column2 UInt32, column3 UInt32'
);

SELECT count(), sum(row_total) FROM ch_cert.cloud_rows;
```

The official example documents 18 rows across these six objects. Independently compare the transformed source sum with the target sum, since public fixtures can change. NOSIGN is for these public objects; private storage needs an approved credential source. Then copy the loaded rows into a second fresh table with INSERT SELECT and verify equality.

**Acceptance:** each round trip retains six rows and amount 95.00. Compare every column in both directions for the tiny fixture. A row count alone misses corrupted timestamps or Decimal values. For cloud data, define equivalent source/target invariants.

**Optional source navigation (the mechanism is explained in this chapter):** follow [format implementations](https://github.com/ClickHouse/ClickHouse/tree/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Formats), the async queue, and `writeTempPart` from Chapter 4.

**Recall:** a timeout after an insert does not prove the write failed. Retry correctness depends on the engine, deduplication settings/window, and stable batch identity; it is not automatic global exactly-once processing.

## File preparation transformations and retry solutions

Generate all three files from the same six-row source while inside clickhouse-client. Files are written on the client machine; choose a fresh working directory so you do not overwrite unrelated files.

```sql
SELECT * FROM ch_cert.events ORDER BY event_id
INTO OUTFILE 'events.csv' FORMAT CSVWithNames;

SELECT * FROM ch_cert.events ORDER BY event_id
INTO OUTFILE 'events.tsv' FORMAT TabSeparated;

SELECT * FROM ch_cert.events ORDER BY event_id
INTO OUTFILE 'events.parquet' FORMAT Parquet;

CREATE TABLE ch_cert.events_csv AS ch_cert.events;
CREATE TABLE ch_cert.events_tsv AS ch_cert.events;
CREATE TABLE ch_cert.events_parquet AS ch_cert.events;

INSERT INTO ch_cert.events_csv
FROM INFILE 'events.csv' FORMAT CSVWithNames;
INSERT INTO ch_cert.events_tsv
FROM INFILE 'events.tsv' FORMAT TabSeparated;
INSERT INTO ch_cert.events_parquet
FROM INFILE 'events.parquet' FORMAT Parquet;
```

CSVWithNames means the first record contains names. Plain CSV does not make that same assertion. TSV/TabSeparated uses tab-separated fields with its escaping conventions. Parquet carries typed column metadata and organizes column data into row groups. It is not “CSV with a different extension.”

The CSV header is tenant_id,event_id,event_time,user_id,event_type,amount,latency_ms. Its first data row is 1,1,2026-01-01 00:05:00,11,view,0.00,10. This is enough to recognize whether you have included or omitted a header incorrectly.

**Transformation and table-to-table solution:**

```sql
CREATE TABLE ch_cert.event_hours
(
    event_id UInt64,
    hour DateTime('UTC'),
    event_type String
)
ENGINE = MergeTree ORDER BY event_id;

INSERT INTO ch_cert.event_hours
SELECT event_id, toStartOfHour(event_time), toString(event_type)
FROM ch_cert.events_csv;
```

Expected hours by event ID: Jan 1 00:00, 00:00, 01:00, 00:00, 01:00, then Jan 2 00:00. The input conversion and the output schema both matter.

**Strong equality check:** compare grouped counts over all columns on both sides. EXCEPT DISTINCT in both directions can catch differing row values, but by itself does not catch different duplicate multiplicities. For this unique-ID fixture, separately checking count=6 and uniqExact(event_id)=6 makes the simple set comparison sufficient.

**Async insert worked reasoning:** requests arrive at an in-memory queue; a flush batches compatible data into the storage write path. With async_insert=1 and wait_for_async_insert=1, the client waits for flush outcome. With a response lost after a successful flush, the client has an ambiguous outcome. Retrying a stable batch can be protected by configured deduplication, but deduplication has scope and history limits. Business event identity may need a separate design such as versioned state or upstream idempotency. There is no magic “network timeout means zero rows written” rule.

The cloud example already contains its exact URL, format, schema, transformation, and checks. Network access to that fixture is a data dependency for the exercise, not an additional learning resource.

# Chapter 7 SQL time functions arrays and query correctness

**Goal:** translate a business question into an exact population and grouping.

Write the population first. “Purchase revenue per tenant per hour” means filtering purchase events, choosing a time zone and interval boundary, then grouping. A half-open range, start inclusive and end exclusive, prevents adjacent windows from double counting a boundary event.

Regular functions transform values; aggregate functions combine rows. Window functions calculate across a window while retaining row-level output. ARRAY JOIN expands rows, which can multiply later sums. A join can do the same. Always ask whether an operation changes the number of logical events. [SQL SELECT reference](https://clickhouse.com/docs/sql-reference/statements/select)

**Worked example:**

```sql
SELECT
    tenant_id,
    toStartOfHour(event_time) AS hour,
    sum(amount) AS revenue
FROM ch_cert.events
WHERE event_type = 'purchase'
GROUP BY tenant_id, hour
ORDER BY tenant_id, hour;
```

Expected rows: tenant 1 at 00:00 has 20.00; tenant 1 at 01:00 has 30.00; tenant 2 at 01:00 has 50.00, all on 1 January 2026 UTC.

**Lab:** write queries for case-sensitive substring matching, case-insensitive matching, fifteen-minute buckets, top users per tenant, and a cumulative amount using an explicit window frame. Add an array column in a separate table and show how ARRAY JOIN changes counts. Use deterministic tie-breakers when “top one” must mean exactly one row.

**Acceptance:** the purchase-only amount is 100.00; the all-event amount is 95.00. Explain the difference without changing the fixture. Check a timestamp exactly on an interval boundary.

**Optional source navigation (the mechanism is explained in this chapter):** follow function registration and implementations through [src/Functions](https://github.com/ClickHouse/ClickHouse/tree/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Functions), then trace expression execution from [executeQuery](https://github.com/ClickHouse/ClickHouse/blob/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Interpreters/executeQuery.cpp). This directory is an extension reading route; the inspected core entry point is executeQuery.

**Recall:** approximate string search, timezone conversion, NULL handling, and nondeterministic ordering can all change answers even when SQL executes successfully.

## Complete query practice and answers

The logical order to reason about a query is source/join, row filtering, grouping/aggregation, group filtering, window computation where applicable, ordering, and limiting. The optimizer may implement a different physical arrangement while preserving the required semantics. A SELECT alias does not imply an intermediate table exists.

**Substring and time examples:**

```sql
SELECT event_id FROM ch_cert.events
WHERE position(event_type, 'pur') > 0 ORDER BY event_id;
-- 2, 3, 5

SELECT event_id FROM ch_cert.events
WHERE positionCaseInsensitive(event_type, 'PUR') > 0
ORDER BY event_id;
-- 2, 3, 5

SELECT event_id,
       toStartOfInterval(event_time, INTERVAL 15 MINUTE) AS bucket
FROM ch_cert.events ORDER BY event_id;
```

The buckets are Jan 1 00:00, 00:15, 01:00, 00:00, 01:00, and Jan 2 00:00 UTC. The 00:15 event belongs to the interval starting 00:15, not the previous interval.

**Top user per tenant, with an explicit tie-breaker:**

```sql
SELECT tenant_id, user_id, total
FROM
(
    SELECT tenant_id, user_id, sum(amount) AS total,
           row_number() OVER
           (PARTITION BY tenant_id
            ORDER BY sum(amount) DESC, user_id ASC) AS rn
    FROM ch_cert.events
    GROUP BY tenant_id, user_id
)
WHERE rn = 1
ORDER BY tenant_id;
```

Expected: (1,12,30.00), (2,22,50.00). A row_number tie-breaker guarantees one chosen row. rank may assign the same rank to ties; that is correct only when the question wants all tied winners.

```sql
SELECT tenant_id, event_id,
       sum(amount) OVER
       (PARTITION BY tenant_id ORDER BY event_time, event_id
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running
FROM ch_cert.events
ORDER BY tenant_id, event_time, event_id;
```

Running totals are tenant 1: 0,20,50; tenant 2: 0,50,45. Explicit ROWS semantics and a deterministic order avoid ambiguity around peers.

**Array exercise and answer:**

```sql
SELECT event_id, tag
FROM
(
    SELECT toUInt64(1) AS event_id, ['a', 'b'] AS tags
)
ARRAY JOIN tags AS tag
ORDER BY tag;
```

One event becomes two result rows. Counting those rows gives two tag occurrences, not two events. If amount 10 accompanies both expanded rows, summing it produces 20. Aggregate at the correct grain or avoid expansion when only membership testing is required.

**Ten-task completion list:** purchase revenue/hour; users/tenant; all-event net amount; min/max latency; case-sensitive search; case-insensitive search; fifteen-minute buckets; top user; running amount; array expansion. Answers are supplied here or in Chapter 8. For the fixture, min latency=10, max=60, total net amount=95, purchase amount=100, and global users=4.

**Function implementation explanation:** SQL function names map to registered implementations. Type analysis establishes compatible inputs and a return type; execution works on column representations, with special handling for constants and NULLs where defined. This is why a function may reject an argument before any table rows are scanned.

# Chapter 8 Aggregation states and memory

**Goal:** understand both the mathematical state and the implementation cost of aggregation.

An aggregate has an intermediate state. For average, the sufficient state is sum plus count; averaging per-batch averages loses the batch weights. Distinct counts need a set or a sketch. Quantiles need their own representation; a scalar p99 from each batch cannot generally be merged into a correct overall p99.

ClickHouse aggregate combinators expose useful variations. `-If` adds a condition, `-State` returns a state, `-Merge` combines states and finalizes, and `-MergeState` preserves a combined state. State signatures, including argument types and parameters, must match the destination type. [Aggregate combinators](https://clickhouse.com/docs/sql-reference/aggregate-functions/combinators)

**Worked check:**

```sql
SELECT tenant_id,
       count() AS events,
       uniqExact(user_id) AS users,
       sum(amount) AS net_amount,
       avg(latency_ms) AS avg_latency
FROM ch_cert.events
GROUP BY tenant_id
ORDER BY tenant_id;
```

Expected rows: `(1,3,2,50.00,20)` and `(2,3,2,45.00,50)`.

**Lab:** aggregate latency values 10, 20, and 30 into one batch, and 100 into another. The mean of the batch means is 60, but the correct overall average is 40. Preserve states and show that merging them yields 40. Compare `uniqExact` with a documented approximate distinct function on the performance dataset.

**Internals:** hash aggregation maps grouping keys to state storage. Key representation, number of groups, aggregate state size, and parallel workers affect memory. Two-level aggregation, in-order aggregation, and external aggregation solve different resource problems; spilling is not free.

**Optional source navigation (the mechanism is explained in this chapter):** read [Aggregator](https://github.com/ClickHouse/ClickHouse/blob/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Interpreters/Aggregator.h) and [AggregatedDataVariants](https://github.com/ClickHouse/ClickHouse/blob/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Interpreters/AggregatedDataVariants.h), whose path was verified in the source directory. Follow state creation, addition, merging, finalization, and destruction.

**Acceptance:** explain why exact distinct memory can grow with distinct values, why fewer output rows can still require substantial memory, and why the average-state example is correct.

## State mathematics and a reproducible average demonstration

An aggregation over grouping key k maintains state S[k]. For each input row, the engine finds the key, creates state if needed, and adds the row's value. Parallel workers can build independent states; a merge operation combines them; finalization converts the combined state into the returned scalar.

For average, use S=(sum,count). Adding x gives (sum+x,count+1). Merging states adds their two components. Finalization divides total sum by total count. For values [10,20,30] and [100], states are (60,3) and (100,1), so the combined average is 160/4=40.

```sql
CREATE TABLE ch_cert.avg_demo
(
    batch UInt8,
    s AggregateFunction(avg, UInt32)
)
ENGINE = AggregatingMergeTree ORDER BY batch;

INSERT INTO ch_cert.avg_demo
SELECT toUInt8(1), avgState(x)
FROM
(
    SELECT arrayJoin([toUInt32(10),toUInt32(20),toUInt32(30)]) AS x
);

INSERT INTO ch_cert.avg_demo
SELECT toUInt8(2), avgState(toUInt32(100));

SELECT avgMerge(s) FROM ch_cert.avg_demo;
-- 40
```

An ordinary average of the two finalized batch averages is (20+100)/2=60 and is mathematically wrong for the original four observations.

**Useful combinations:**

```sql
SELECT countIf(event_type = 'purchase') AS purchases,
       sumIf(amount, event_type = 'purchase') AS purchase_amount,
       min(latency_ms) AS fastest,
       max(latency_ms) AS slowest,
       quantileExact(0.5)(latency_ms) AS exact_median
FROM ch_cert.events;
```

The first four results are 3,100.00,10,60. quantileExact uses an order-statistic convention; for this even-sized fixture its 0.5 result is 40, not the interpolated statistical median 35. Select an explicitly interpolating quantile function when that definition is required. “Exact” means exact under the function's definition, not identical to every other median convention.

**Distinct semantics:** uniqExact keeps exact distinct information. Approximate distinct functions trade memory/CPU against error and have different algorithms; test their accuracy on the intended population. Never add per-shard distinct counts unless the sets are known disjoint. The two sets {11,12} and {12,13} have a combined distinct count of 3, not 4.

**Memory model:** memory grows with number of groups, key representation, states per group, and worker-local copies. A query returning one row can still need a huge exact distinct set. Two-level aggregation partitions key space into buckets that can be merged more independently. In-order aggregation can finish groups as ordered input advances when its applicability conditions hold. External aggregation writes intermediate state to temporary storage under configured thresholds and merges it later. Spilling exchanges RAM pressure for disk I/O and additional passes; it cannot make disk capacity unlimited.

**State versus scalar:** SimpleAggregateFunction is appropriate only when the function's scalar representation supports the required repeated combination. A sum can be summed again. An average generally needs more than its finalized scalar.

### Exact versus approximate distinct, with a known truth

```sql
SELECT uniqExact(user_id) AS exact_users,
       uniqCombined64(user_id) AS estimated_users
FROM ch_cert.events_perf;
-- exact_users = 10000; the estimate is algorithm-dependent.
```

Report absolute error = abs(estimated_users - 10000) and relative error = absolute error / 10000. Do not require the approximate answer to differ: an estimate can equal the truth on a particular input. Compare state size and execution cost only after recording correctness requirements.

The exact median above is 40 because quantileExact selects the element at zero-based floor(level × n), capped at n−1 for level 1. For sorted [10,20,30,40,50,60], level 0.5 selects index 3. It is not the interpolated average 35. [Optional inspected quantile implementation](https://github.com/ClickHouse/ClickHouse/blob/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/AggregateFunctions/QuantileExact.h)

# Chapter 9 Dictionaries and joins

**Goal:** build a dictionary and choose join semantics deliberately.

A dictionary is a key-to-attribute lookup structure with a source, layout, and refresh policy. Choose layout from key shape, density, size, and freshness needs. A hashed layout stores a lookup structure; a flat layout can be attractive for suitable dense numeric keys. Cache and direct layouts have different source-access behavior. Missing-key behavior needs an explicit business decision. [Dictionary creation](https://clickhouse.com/docs/sql-reference/statements/create/dictionary)

Joins are also semantic decisions. ALL can preserve multiple matches; ANY changes that multiplicity. ASOF addresses nearest-key matching under ordering constraints. A dictionary lookup is not a replacement for an arbitrary many-to-many join. Hash, parallel hash, grace hash, sorting merge, and direct joins have different memory and ordering tradeoffs. Defaults and supported combinations are version-sensitive. [Join algorithm guide](https://clickhouse.com/blog/clickhouse-fully-supports-joins-how-to-choose-the-right-algorithm-part5)

**Lab:** create users_dim and users_dict, then verify country lookups, unknown keys and join multiplicity. The complete local-file DDL and source-path explanation appear below in this chapter; no external dictionary tutorial is required.

```sql
SELECT user_id,
       dictGet('ch_cert.users_dict', 'country', user_id) AS country
FROM ch_cert.events
ORDER BY event_id;
```

Expected countries: IN, IN, IN, US, GB, US. Query a missing user with an explicit default using `dictGetOrDefault`. Modify the source and observe refresh before assuming immediate visibility.

**Acceptance:** dictionary lookups preserve six event rows. Add a duplicate dimension key to a separate join fixture and explain ALL versus ANY output counts.

**Optional source navigation (the mechanism is explained in this chapter):** the inspected [HashedDictionary](https://github.com/ClickHouse/ClickHouse/blob/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Dictionaries/HashedDictionary.h) exposes `loadData` and attribute storage. Compare it with other [dictionary layouts](https://github.com/ClickHouse/ClickHouse/tree/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Dictionaries) and the verified [join implementation directory](https://github.com/ClickHouse/ClickHouse/tree/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Interpreters).

**Recall:** source freshness and query-time speed are different properties. Test both.

## A complete dictionary exercise without embedded credentials

The following self-managed sandbox route uses a synthetic local file. It avoids a second database credential. It requires permission to use file sources in the lab; Cloud services may not expose local file sources.

```sql
CREATE TABLE ch_cert.users_dim
(
    user_id UInt64,
    country String
)
ENGINE = MergeTree ORDER BY user_id;

INSERT INTO ch_cert.users_dim VALUES
(11,'IN'), (12,'IN'), (21,'US'), (22,'GB');

-- Writes a fresh file under the server's configured user_files_path.
INSERT INTO FUNCTION file('cert_users.tsv', 'TabSeparated',
                          'user_id UInt64, country String')
SELECT user_id, country FROM ch_cert.users_dim ORDER BY user_id;

CREATE DICTIONARY ch_cert.users_dict
(
    user_id UInt64,
    country String DEFAULT 'UNKNOWN'
)
PRIMARY KEY user_id
SOURCE(FILE(PATH '/var/lib/clickhouse/user_files/cert_users.tsv' FORMAT 'TabSeparated'))
LAYOUT(HASHED())
LIFETIME(0);

SELECT dictGet('ch_cert.users_dict', 'country', toUInt64(11));
-- IN
SELECT dictGetOrDefault('ch_cert.users_dict', 'country',
                        toUInt64(999), 'UNKNOWN');
-- UNKNOWN
```

The file() call uses a path relative to the server's permitted user-files directory. The dictionary uses an absolute path: this example assumes user_files_path is /var/lib/clickhouse/user_files/. Substitute your server's configured directory if different; it is not your client working directory. Use a fresh filename for the exercise. LIFETIME(0) disables periodic refresh; it does not prevent an explicit reload. A file-source dictionary sees changes to that file, not subsequent changes to users_dim.

For a service with a securely configured ClickHouse named collection called cert_dictionary_source, the corresponding source clause is SOURCE(CLICKHOUSE(NAME cert_dictionary_source TABLE users_dim)). That collection supplies host, port, database ch_cert, a source reader's identity, and credentials through the service's protected configuration. Its reader needs SELECT on the source table. On services without named collections, the same source fields must be supplied through the approved credential configuration. This is a deployment prerequisite, not an unexplained dictionary concept. [Optional source/configuration evidence](https://clickhouse.com/docs/operations/named-collections)

**How layouts work:** FLAT can use the numeric key as an array position, which is wasteful for sparse enormous IDs. HASHED hashes keys into an in-memory lookup structure. CACHE retains selected keys and may fetch misses. DIRECT asks the backing source for lookups. A layout that is fast in RAM may require a substantial full load; a source-backed lookup depends on source latency and availability.

**Refresh solution:** with a refreshable source, change the source, request SYSTEM RELOAD DICTIONARY ch_cert.users_dict if permitted, then query the same key again. Inspect system.dictionaries status, element count, and last exception. Failed reload handling and stale values are observable outcomes; do not assume a source edit immediately changes every query.

**Join multiplicity solution:** if one event for user 11 matches two dimension rows, INNER ALL JOIN emits two rows for that event. ANY chooses one match, changing semantics. Use a unique authoritative dimension or explicitly define which version wins. For the original unique dimension, a LEFT JOIN retains all six events.

**Algorithms:** hash join builds a lookup over one input and probes it with the other. Parallel hash splits build work. Grace hash partitions data so buckets can be processed with bounded memory and disk spill. Sorting merge aligns ordered inputs; direct join uses an existing key lookup. Choose semantics first, then an algorithm that supports them.

# Chapter 10 Incremental materialized views without aggregation

**Goal:** understand what triggers a materialized view and what it does not maintain.

An incremental materialized view processes newly inserted blocks and writes the query output to a target. It moves work to insertion time. It does not continuously rerun its SELECT over the complete source table.

Existing rows need a backfill. Later source mutations and background replacing merges do not automatically retract earlier target rows. In a joined incremental view, changes on a non-triggering side do not independently refresh old output. A refreshable materialized view has a different execution model. [Incremental materialized views](https://clickhouse.com/docs/materialized-view/incremental-materialized-view)

**Worked example:** create the target and view before a new test insert.

```sql
CREATE TABLE ch_cert.purchases AS ch_cert.events;

CREATE MATERIALIZED VIEW ch_cert.purchases_mv
TO ch_cert.purchases AS
SELECT tenant_id, event_id, event_time, user_id,
       event_type, amount, latency_ms
FROM ch_cert.events
WHERE event_type = 'purchase';
```

At creation, the target is empty even though three purchases already exist. With writes paused in this isolated sandbox, backfill those existing rows:

```sql
INSERT INTO ch_cert.purchases
SELECT tenant_id, event_id, event_time, user_id,
       event_type, amount, latency_ms
FROM ch_cert.events
WHERE event_type = 'purchase';
```

**Acceptance:** three target rows, purchase amount 100.00. This backfill is a one-time operation; running it twice duplicates rows. For additional tests, use a separate source copy so the shared fixture remains unchanged.

**Lab:** design a live backfill with an immutable ingestion sequence or an explicit write pause. Explain how a cutoff prevents overlap and gaps; event time alone may be unsuitable when events arrive late.

**Optional source navigation (the mechanism is explained in this chapter):** read [StorageMaterializedView](https://github.com/ClickHouse/ClickHouse/blob/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Storages/StorageMaterializedView.cpp#L339). Its read/write methods delegate to target storage. Trace the insertion dependency path from the interpreter and pipeline code; the storage wrapper alone is not the entire trigger implementation.

**Recall:** inserting corrected rows into a ReplacingMergeTree source does not make a downstream additive MV automatically correct.

## Why the view sees a block and how to backfill safely

Imagine inserting block B1 with amounts [10,20], followed by B2 with [30]. An incremental view receives the newly inserted block on each trigger. A SELECT sum(amount) in the view emits 30 for B1 and 30 for B2. It does not emit 30 then 60 by re-reading all historical source rows. The target engine and read query must combine the contributions appropriately.

The insertion pipeline recognizes dependent views, runs their transformations over inserted data, and writes to their targets. The storage wrapper redirects reads to target storage. This explains the important distinction between trigger execution and ordinary querying of the target.

**Complete nonaggregate-view verification:**

```sql
SELECT count(), sum(amount) FROM ch_cert.purchases;
-- After the one-time backfill: 3, 100.00

SELECT event_id FROM ch_cert.purchases ORDER BY event_id;
-- 2, 3, 5
```

To test new inserts without changing the shared fixture, create a separate source events_mv_trial and a target purchases_trial with the events schema. Create a purchases_trial_mv on events_mv_trial using the same WHERE event_type='purchase' logic. Insert one view event and one purchase event with amount 7. The target must contain only the purchase, with count=1 and sum=7.

**Backfill solution with a write pause:** pause the test producer, establish the view on the source, insert the existing matching source rows directly into the target once, verify counts and totals, then resume the producer. The pause closes the race between the backfill snapshot and the trigger.

**Backfill solution without a write pause:** define a trustworthy monotonically increasing ingestion sequence and a handover value H. Arrange live processing to cover rows with sequence > H and backfill to cover sequence <= H. The sequence must describe ingestion ownership, and the cutoff must be established so no row falls into neither route. A late event can have an old event_time but a new ingestion sequence; using event_time as the boundary without a lateness plan can create gaps or duplicates.

**Correction exercise answer:** changing a source row's amount from 10 to 15 does not automatically subtract 10 from an existing additive target and add 15. Options are to rebuild the affected target range from authoritative source state, ingest signed corrections when the aggregate supports them, or use periodic recomputation with a refreshable view. Choose based on correctness and cost.

**Refreshable view mental model:** rerun a SELECT on a schedule and publish a new result according to the configured replacement/append behavior. It can recompute joins and corrections because it evaluates the current query input, but pays repeated computation and has a freshness interval. Incremental and refreshable views are different maintenance strategies, not simply “fast” and “slow” versions of one mechanism.

### New-insert trigger lab, complete SQL

```sql
CREATE TABLE ch_cert.events_mv_trial AS ch_cert.events;
CREATE TABLE ch_cert.purchases_trial AS ch_cert.events;
CREATE MATERIALIZED VIEW ch_cert.purchases_trial_mv
TO ch_cert.purchases_trial AS
SELECT * FROM ch_cert.events_mv_trial WHERE event_type = 'purchase';

INSERT INTO ch_cert.events_mv_trial VALUES
(1,101,'2026-01-03 00:00:00',11,'view',0,10),
(1,102,'2026-01-03 00:01:00',11,'purchase',7,20);

SELECT count(),sum(amount) FROM ch_cert.purchases_trial;
-- 1, 7.00
```

# Chapter 11 Aggregate materialized views

**Goal:** preserve mergeable information and query it correctly before background merges.

SummingMergeTree merges numeric contributions for equal sorting keys. AggregatingMergeTree merges aggregate states. In either case, background work may be incomplete, so the read query must combine all contributions that belong to the requested group. For AggregatingMergeTree, use the matching Merge combinator; for summed numeric rows, use SUM with GROUP BY. [AggregatingMergeTree](https://clickhouse.com/docs/engines/table-engines/mergetree-family/aggregatingmergetree) · [SummingMergeTree](https://clickhouse.com/docs/engines/table-engines/mergetree-family/summingmergetree)

**Worked example:**

```sql
CREATE TABLE ch_cert.hourly_state
(
    tenant_id UInt32,
    hour DateTime('UTC'),
    n AggregateFunction(count),
    latency AggregateFunction(avg, UInt32)
)
ENGINE = AggregatingMergeTree
ORDER BY (tenant_id, hour);

CREATE MATERIALIZED VIEW ch_cert.hourly_state_mv
TO ch_cert.hourly_state AS
SELECT tenant_id, toStartOfHour(event_time) AS hour,
       countState() AS n,
       avgState(latency_ms) AS latency
FROM ch_cert.events
GROUP BY tenant_id, hour;

-- One-time backfill with sandbox writes paused.
INSERT INTO ch_cert.hourly_state
SELECT tenant_id, toStartOfHour(event_time),
       countState(), avgState(latency_ms)
FROM ch_cert.events
GROUP BY tenant_id, toStartOfHour(event_time);

SELECT tenant_id, hour,
       countMerge(n) AS events,
       avgMerge(latency) AS avg_latency
FROM ch_cert.hourly_state
GROUP BY tenant_id, hour
ORDER BY tenant_id, hour;
```

Expected groups: tenant 1 at Jan 1 00:00 → (2,15), at 01:00 → (1,30); tenant 2 at Jan 1 00:00 → (1,40), at 01:00 → (1,50), at Jan 2 00:00 → (1,60).

**Lab:** build an analogous SummingMergeTree target for event count and Decimal amount. Then split one logical bucket across two inserts into a separate source. Verify results before relying on merges.

**Optional source navigation (the mechanism is explained in this chapter):** inspect [AggregatingSortedAlgorithm](https://github.com/ClickHouse/ClickHouse/blob/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Processors/Merges/Algorithms/AggregatingSortedAlgorithm.cpp) and [Aggregator](https://github.com/ClickHouse/ClickHouse/blob/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Interpreters/Aggregator.h). One combines persisted sorted states; the other implements query aggregation.

**Acceptance:** demonstrate that splitting a batch does not change the final answer. Explain why grouping dimensions must be represented in the target's sorting key and why plain `avg` values are insufficient.

## Complete SummingMergeTree solution

This target explicitly lists the columns to sum and includes every grouping dimension in its sorting key.

```sql
CREATE TABLE ch_cert.hourly_sums
(
    tenant_id UInt32,
    hour DateTime('UTC'),
    events UInt64,
    amount Decimal(12,2)
)
ENGINE = SummingMergeTree((events, amount))
ORDER BY (tenant_id, hour);

CREATE MATERIALIZED VIEW ch_cert.hourly_sums_mv
TO ch_cert.hourly_sums AS
SELECT tenant_id, toStartOfHour(event_time) AS hour,
       count() AS events, sum(amount) AS amount
FROM ch_cert.events
GROUP BY tenant_id, hour;

-- Exactly once, with the practice producer paused.
INSERT INTO ch_cert.hourly_sums
SELECT tenant_id, toStartOfHour(event_time),
       count(), sum(amount)
FROM ch_cert.events
GROUP BY tenant_id, toStartOfHour(event_time);

SELECT tenant_id, hour,
       sum(events) AS events, sum(amount) AS amount
FROM ch_cert.hourly_sums
GROUP BY tenant_id, hour
ORDER BY tenant_id, hour;
```

Expected groups: tenant 1 Jan 1 00:00=(2,20), 01:00=(1,30); tenant 2 Jan 1 00:00=(1,0), 01:00=(1,50), Jan 2 00:00=(1,-5). Summing all groups returns six events and amount 95.00.

The GROUP BY and sum calls at read time are necessary because contributions may remain in different parts. Background merging can reduce physical rows; it must not be a prerequisite for correct business output.

**Split-batch exercise answer:** two inserted blocks each contribute one event to the same tenant/hour. A Summing target may temporarily contain rows (events=1,amount=10) and (events=1,amount=20). The correct read returns (2,30) both before and after a merge. An Aggregating target may contain two serialized avg states; avgMerge combines them using their weights.

**Distinct-user extension:**

```sql
SELECT tenant_id, uniqExactMerge(s) AS users
FROM
(
    SELECT tenant_id, toStartOfHour(event_time) AS hour,
           uniqExactState(user_id) AS s
    FROM ch_cert.events
    GROUP BY tenant_id, hour
)
GROUP BY tenant_id ORDER BY tenant_id;
```

Expected: two users per tenant. Adding hourly finalized distinct counts would count tenant 1's repeated user 11 twice if that user occurred in several hours. State merging respects set overlap.

**Merge mechanism:** AggregatingSortedAlgorithm combines equal sorting keys and merges compatible aggregate states. The state type includes the function, parameters, and input types. An avg state of UInt32 is not interchangeable with a differently typed state just because both finalize to a floating result.

**Common failure answers:** missing a grouping column from ORDER BY can combine distinct groups; using avg instead of avgState loses weights; using sum on a serialized aggregate state is the wrong operation; reading one stored state without grouping across parts can miss contributions; retrying a backfill into an additive target doubles its contribution. Validate the raw population and the aggregation grain separately.

### Split-batch state verification, without changing shared data

```sql
CREATE TABLE ch_cert.rollup_input
(
    tenant_id UInt32, hour DateTime('UTC'), latency_ms UInt32
)
ENGINE = MergeTree ORDER BY (tenant_id,hour);

CREATE TABLE ch_cert.rollup_states
(
    tenant_id UInt32, hour DateTime('UTC'),
    n AggregateFunction(count),
    latency AggregateFunction(avg,UInt32)
)
ENGINE = AggregatingMergeTree ORDER BY (tenant_id,hour);

CREATE MATERIALIZED VIEW ch_cert.rollup_states_mv
TO ch_cert.rollup_states AS
SELECT tenant_id, hour, countState() AS n, avgState(latency_ms) AS latency
FROM ch_cert.rollup_input GROUP BY tenant_id,hour;

INSERT INTO ch_cert.rollup_input VALUES
(1,'2026-01-01 00:00:00',10), (1,'2026-01-01 00:00:00',20),
(1,'2026-01-01 00:00:00',30);
INSERT INTO ch_cert.rollup_input VALUES (1,'2026-01-01 00:00:00',100);

SELECT tenant_id,hour,countMerge(n),avgMerge(latency)
FROM ch_cert.rollup_states GROUP BY tenant_id,hour;
-- One group: count 4, average 40.
```

The read is correct whether the target still contains two states or a background merge has combined them.

# Chapter 12 Projections and skipping indexes

**Goal:** choose an acceleration mechanism and prove it helps.

A projection gives a table an alternative persisted representation, such as another ordering or an aggregate. A skipping index stores summaries that can rule out groups of rows. Neither is useful merely because its DDL succeeds.

Minmax is effective when value ranges within indexed groups can exclude the predicate. A set index stores distinct values up to its configured capacity; a high local distinct count can eliminate its benefit. The relevant property is distribution within indexed blocks, not just global cardinality. [Skipping-index best practices](https://clickhouse.com/docs/best-practices/use-data-skipping-indices-where-appropriate)

**Worked DDL on the performance table:**

```sql
ALTER TABLE ch_cert.events_perf
ADD INDEX latency_mm latency_ms TYPE minmax GRANULARITY 1;

ALTER TABLE ch_cert.events_perf
ADD INDEX type_set event_type TYPE set(10) GRANULARITY 1;

ALTER TABLE ch_cert.events_perf
ADD PROJECTION by_user
(
    SELECT tenant_id, event_id, event_time, user_id,
           event_type, amount, latency_ms
    ORDER BY (user_id, event_time, tenant_id, event_id)
);

ALTER TABLE ch_cert.events_perf MATERIALIZE INDEX latency_mm SETTINGS mutations_sync=1;
ALTER TABLE ch_cert.events_perf MATERIALIZE INDEX type_set SETTINGS mutations_sync=1;
ALTER TABLE ch_cert.events_perf MATERIALIZE PROJECTION by_user SETTINGS mutations_sync=1;
```

Materialization processes existing data and can require background work. Check completion and then inspect EXPLAIN and observed read metrics. The fixture's event categories appear throughout the data, so the set index may legitimately skip little. That is a useful negative result.

**Lab:** compare a user filter, a latency range, and an event-type filter. Keep result sets identical before and after each change. Add one mechanism at a time when attributing an improvement.

**Optional source navigation (the mechanism is explained in this chapter):** the inspected [minmax condition](https://github.com/ClickHouse/ClickHouse/blob/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Storages/MergeTree/MergeTreeIndexMinMax.cpp#L194) and [set condition](https://github.com/ClickHouse/ClickHouse/blob/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Storages/MergeTree/MergeTreeIndexSet.cpp#L389) implement `mayBeTrueOnGranule`. Follow projection selection through [ReadFromMergeTree](https://github.com/ClickHouse/ClickHouse/blob/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Processors/QueryPlan/ReadFromMergeTree.cpp).

**Version note:** lightweight `_part_offset` projections and later granule-level pruning change the storage/performance tradeoff. See Chapter 23; do not assume every projection duplicates complete rows. [Projection evolution](https://clickhouse.com/blog/projections-secondary-indices)

**Acceptance:** distinguish “defined,” “materialized,” “chosen by the plan,” and “measurably beneficial.”

## Decide whether a summary can rule out a match

Take an indexed block with latencies [10,12,14,16]. Its minmax summary is [10,16]. Predicate latency>100 is impossible, so the block can be skipped. Predicate latency=13 intersects the summary and cannot be ruled out, even though 13 is absent. The block must be read and filtered.

A set summary {view,purchase} rules out event_type='refund'. If every indexed block contains both view and purchase, a purchase predicate cannot skip blocks. Global rarity is insufficient if rare values are spread across all blocks. A capped set index that exceeds its distinct-value limit loses useful exclusion for that block rather than dropping real matches.

A Bloom filter represents approximate membership. “Definitely absent” permits skipping; “possibly present” requires a check. False positives cost extra work; false negatives would break correctness and are not an acceptable Bloom-filter outcome under its intended use.

**Projection mechanism:** the base sorting order is fixed per table. A projection stores another order or aggregation in association with the base parts. The optimizer checks whether a query can use it and whether it is beneficial. A full projection carries selected column values; a lightweight offset projection can retain keys plus locations into base parts. An ordinary materialized view writes a separately queried target, whereas a projection is considered through a query on the base table.

**Complete plan checks:**

```sql
EXPLAIN indexes = 1
SELECT sum(amount)
FROM ch_cert.events_perf WHERE user_id = 42;

EXPLAIN indexes = 1
SELECT count()
FROM ch_cert.events_perf WHERE latency_ms > 990;

SELECT mutation_id, is_done, latest_fail_reason
FROM system.mutations
WHERE database = 'ch_cert' AND table = 'events_perf'
ORDER BY create_time DESC LIMIT 10;
```

Use DESCRIBE TABLE system.mutations to inspect the fields on your version. is_done and latest_fail_reason distinguish completed work from a failed or pending operation. A completed operation and an eligible plan are different checks.

**Interpretation exercise answer:** on a very small table, the optimizer may prefer the base read because extra machinery saves no meaningful work. On the larger synthetic table, a user-first projection should make candidate ranges more localized for user_id equality. The actual selection is version/data/settings dependent; a valid experiment reports the observed plan, not a promised millisecond result.

**Cost accounting:** add build time, extra insertion work, storage, merge/mutation maintenance, and query savings. An index used by one weekly query may not justify the daily write overhead. Remove experimental objects only from disposable practice tables after recording results.

**Source-level idea:** mayBeTrueOnGranule asks whether a summary can still contain a match. This is deliberately weaker than “does a row match?” The surrounding reader must evaluate actual rows for candidates. That distinction prevents the common error of treating secondary summaries as exact row-level indexes.

# Chapter 13 ReplacingMergeTree and versioned upserts

**Goal:** return the latest logical state even before deduplication merges.

ReplacingMergeTree identifies duplicates by the complete ORDER BY key. With a version column, replacement selects a highest-version candidate within the merged set. Background merges are eventual, so raw reads can expose multiple versions. Query-time FINAL applies the engine's consolidation logic; it does not rewrite the stored table. [ReplacingMergeTree](https://clickhouse.com/docs/engines/table-engines/mergetree-family/replacingmergetree)

Keep the identity key stable. Putting a changing attribute in ORDER BY turns different versions into different identities. Avoid equal-version ambiguity by defining deterministic upstream sequencing. Keep versions of a logical row in the same partition for background consolidation; do not assume background merges cross partition boundaries.

**Worked example:**

```sql
CREATE TABLE ch_cert.account_state
(
    tenant_id UInt32,
    account_id UInt64,
    version UInt64,
    balance Decimal(12, 2)
)
ENGINE = ReplacingMergeTree(version)
ORDER BY (tenant_id, account_id);

INSERT INTO ch_cert.account_state VALUES (1, 100, 1, 10.00);
INSERT INTO ch_cert.account_state VALUES (1, 100, 3, 25.00);
INSERT INTO ch_cert.account_state VALUES (1, 100, 2, 15.00);

SELECT account_id, version, balance
FROM ch_cert.account_state FINAL
ORDER BY account_id;
```

Expected logical result: account 100, version 3, balance 25.00. An ordinary read may show one or several physical versions depending on merges; do not make its row count a test invariant.

**Lab:** implement the same logical read with `argMax` and a deterministic version ordering. Add a tombstone design in another table and reason through filtering the latest tombstone versus filtering rows too early.

**Optional source navigation (the mechanism is explained in this chapter):** inspect [ReplacingSortedAlgorithm](https://github.com/ClickHouse/ClickHouse/blob/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Processors/Merges/Algorithms/ReplacingSortedAlgorithm.cpp#L202). The comparison uses non-strict version ordering to select a candidate on ties. Explain why arrival order is a weak business-level tie-breaker.

**Acceptance:** out-of-order arrival still returns version 3. Explain why replacing a source row does not undo contributions previously emitted to an additive materialized view.

## Latest-row selection, worked all the way through

The three physical candidates are (version 1, balance 10), (version 3, balance 25), and (version 2, balance 15). Sorting identity is (tenant_id, account_id). Replacing does not interpret arrival order as business time when a version is supplied: maximum version wins. The merge algorithm visits candidates in key order, retains a selected candidate, and emits it when the key changes. On equal versions the implementation can replace a selected candidate with a later encountered one. Therefore a unique monotonic version is part of the producer contract.

Here is the argMax solution. A tuple keeps the returned attributes from one selected row together.

```sql
SELECT tenant_id, account_id,
       tupleElement(latest, 1) AS version,
       tupleElement(latest, 2) AS balance
FROM
(
    SELECT tenant_id, account_id,
           argMax(tuple(version, balance), version) AS latest
    FROM ch_cert.account_state
    GROUP BY tenant_id, account_id
)
ORDER BY tenant_id, account_id;
-- 1, 100, 3, 25.00
```

If your source permits equal versions, introduce a meaningful unique event sequence and use tuple(version, sequence) as argMax's ordering expression. If using ReplacingMergeTree itself, ensure its version column expresses the required total ordering; an argMax tie-breaker does not change the engine's own replacement rules.

### Tombstones: select first, filter second

A tombstone says that the latest state is deleted. Removing tombstones before finding the latest version resurrects older data.

```sql
CREATE TABLE ch_cert.account_history
(
    tenant_id UInt32, account_id UInt64,
    version UInt64, balance Decimal(12,2), is_deleted UInt8
)
ENGINE = MergeTree ORDER BY (tenant_id, account_id, version);

INSERT INTO ch_cert.account_history VALUES
(1,100,1,10,0), (1,100,2,25,0), (1,100,3,0,1),
(1,200,1,40,0);

SELECT tenant_id, account_id, tupleElement(latest,1) AS balance
FROM
(
    SELECT tenant_id, account_id,
           argMax(tuple(balance,is_deleted), version) AS latest
    FROM ch_cert.account_history
    GROUP BY tenant_id, account_id
)
WHERE tupleElement(latest,2) = 0
ORDER BY tenant_id, account_id;
-- Only account 200, balance 40.00.
```

This deliberately uses an explicit history table so the tombstone logic is visible. A ReplacingMergeTree(version, is_deleted) design has additional cleanup rules: retaining a tombstone prevents an old late-arriving version from becoming live again. Permanent cleanup needs a contract that older versions can no longer arrive.

**Bad-key counterexample:** ORDER BY (account_id, balance) gives the 10 and 25 balances different identities. Replacing cannot deduplicate them. Keep mutable descriptive attributes out of the identity key.

**Materialized-view consequence:** inserting balance 10 and later balance 25 into a replacing source sends two inserts to an additive MV. The target may contain 35. A later source merge does not send “subtract 10” to the MV. Compute current state first at query time, use a valid signed-change design for additive metrics, or rebuild/recompute the derived result. FINAL on the source does not retroactively fix its target.

# Chapter 14 CollapsingMergeTree and signed changes

**Goal:** model updates as a valid sequence of positive and negative contributions.

CollapsingMergeTree uses a sign column. A positive row describes a state; a negative row cancels a previous state with the same sorting identity. The producer must preserve the old values needed for cancellation. It is not enough to insert the newest positive row repeatedly.

For additive measures, a signed query can remain correct before physical collapsing. Use signed counts and signed sums; a plain row count measures physical events, not active logical entities. CollapsingMergeTree has ordering requirements, while VersionedCollapsingMergeTree introduces a version into its pairing model. [CollapsingMergeTree](https://clickhouse.com/docs/engines/table-engines/mergetree-family/collapsingmergetree)

**Worked example:**

```sql
CREATE TABLE ch_cert.account_changes
(
    account_id UInt64,
    balance Int64,
    sign Int8
)
ENGINE = CollapsingMergeTree(sign)
ORDER BY account_id;

INSERT INTO ch_cert.account_changes VALUES (100, 10, 1);
INSERT INTO ch_cert.account_changes VALUES (100, 10, -1);
INSERT INTO ch_cert.account_changes VALUES (100, 25, 1);

SELECT account_id,
       sum(sign) AS active_states,
       sum(sign * balance) AS current_balance
FROM ch_cert.account_changes
GROUP BY account_id
HAVING sum(sign) > 0;
```

Expected result: `(100, 1, 25)`, independent of whether compatible rows have already collapsed.

**Lab:** repeat the same valid sequence in different insert batch sizes. Then, in a separate scratch table, omit the cancellation row and explain the resulting wrong balance. Compare the producer obligations with ReplacingMergeTree.

**Optional source navigation (the mechanism is explained in this chapter):** [CollapsingSortedAlgorithm](https://github.com/ClickHouse/ClickHouse/blob/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Processors/Merges/Algorithms/CollapsingSortedAlgorithm.cpp) tracks positive and negative rows and checks inconsistent signs/counts. Study `insertRows`, then the merge loop.

**Acceptance:** explain why the cancellation contains balance 10, not 25, and why signed sums work only when the event stream follows the model. Negative events are not a general solution for retracting approximate quantiles or distinct sketches.

**Recall:** FINAL can apply consolidation rules; it cannot invent a missing cancellation event or repair an invalid upstream history.

## Cancellation algebra and producer obligations

Write down the contribution before reasoning about storage: +10 −10 +25 = 25 and +1 −1 +1 = 1. The negative event carries the old balance 10 because it reverses the old contribution. A negative balance 25 would produce 10 −25 +25 = 10, which is wrong.

These two inserts are equivalent to the original three inserts:

```sql
CREATE TABLE ch_cert.account_changes_batched
AS ch_cert.account_changes;
INSERT INTO ch_cert.account_changes_batched VALUES
(100,10,1), (100,10,-1);
INSERT INTO ch_cert.account_changes_batched VALUES (100,25,1);

SELECT account_id, sum(sign), sum(sign * balance)
FROM ch_cert.account_changes_batched
GROUP BY account_id;
-- 100, 1, 25
```

The broken history can be demonstrated without depending on background merges:

```sql
SELECT sum(sign) AS states, sum(sign * balance) AS balance
FROM values('balance Int64, sign Int8', (10,1), (25,1));
-- 2, 35: missing the cancellation of 10.
```

The correct signed count is not always one physical row. Background consolidation can reduce physical rows, and signed aggregation computes the intended additive result across valid surviving histories.

### Reordering and versions

Plain CollapsingMergeTree expects the state/cancel history to follow its ordering contract. In an asynchronous multi-producer pipeline, a cancellation can arrive before its corresponding state. VersionedCollapsingMergeTree adds a version used to pair state and cancellation rows independently of insertion order.

```sql
CREATE TABLE ch_cert.account_versioned_changes
(
    account_id UInt64, balance Int64, sign Int8, version UInt64
)
ENGINE = VersionedCollapsingMergeTree(sign, version)
ORDER BY account_id;

INSERT INTO ch_cert.account_versioned_changes VALUES
(100,10,-1,1), (100,25,1,2), (100,10,1,1);

SELECT account_id, sum(sign), sum(sign * balance)
FROM ch_cert.account_versioned_changes
GROUP BY account_id HAVING sum(sign) > 0;
-- 100, 1, 25
```

Version 1 identifies the pair being canceled; version 2 identifies the new positive state. Versioning does not make arbitrary duplicates harmless. Retrying a positive event without deduplication can still add an extra contribution.

**Choosing the model:** Replacing is natural for “latest complete row”; collapsing is useful when the producer can provide exact reverse events and you need additive queries. Neither is an unrestricted SQL transaction log. A distinct sketch or quantile state generally has no inverse operation corresponding to a negative row.

**Implementation interpretation:** the collapsing merge algorithm tracks sign counts and selected rows for a key group, decides which rows must survive, and reports inconsistent histories. It does not look up your business record and invent missing events. [Optional pairing specification](https://clickhouse.com/docs/engines/table-engines/mergetree-family/versionedcollapsingmergetree)

# Chapter 15 Deletes mutations and TTL

**Goal:** distinguish logical visibility, background completion, and physical reclamation.

A lightweight DELETE uses a row-existence mask; readers exclude masked rows, while later work removes physical data. A classic mutation such as ALTER UPDATE rewrites affected stored data through the mutation machinery. The acknowledgment/completion behavior depends on synchronization settings and engine/version. Inspect status rather than assuming that “accepted” means all replicas are finished. [DELETE](https://clickhouse.com/docs/sql-reference/statements/delete)

TTL can expire rows or columns, move data, or roll it up. Its work is tied to background processing, so an expiration timestamp is not an exact physical-erasure deadline. Retention design must account for replicas, backups, and other derived copies. [TTL](https://clickhouse.com/docs/guides/developer/ttl)

**Worked sandbox exercise:**

```sql
CREATE TABLE ch_cert.events_delete AS ch_cert.events;
INSERT INTO ch_cert.events_delete SELECT * FROM ch_cert.events;

DELETE FROM ch_cert.events_delete
WHERE tenant_id = 2 AND event_id = 6
SETTINGS mutations_sync=1;

SELECT count(), sum(amount)
FROM ch_cert.events_delete;
```

After the delete is applied, the expected values are 5 and 100.00. Keep the shared fixture unchanged.

**Lab:** inspect `system.mutations`, including completion and failure reason fields available on your version. On another fresh table, change an existing amount using the supported mutation syntax and verify old/new sums. Add a short TTL to separate expendable rows and observe eventual processing.

**Optional source navigation (the mechanism is explained in this chapter):** inspect [MutationsInterpreter](https://github.com/ClickHouse/ClickHouse/blob/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Interpreters/MutationsInterpreter.cpp) and [MergeTreeDataMergerMutator](https://github.com/ClickHouse/ClickHouse/blob/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Storages/MergeTree/MergeTreeDataMergerMutator.cpp), both verified in the pinned tree. Find the distinction between selecting work and executing it.

**Acceptance:** articulate three different claims: the predicate's rows are no longer visible, mutation work has completed in the inspected scope, and bytes have been reclaimed. They need different evidence.

**Version note:** newer lightweight UPDATE paths use patch parts. Do not generalize classic ALTER UPDATE's cost model to all modern updates; see Chapter 23.

## Complete mutation and retention exercises

Use a fresh copy so the shared fixture and its views keep their original meaning.

```sql
CREATE TABLE ch_cert.events_update AS ch_cert.events;
INSERT INTO ch_cert.events_update SELECT * FROM ch_cert.events;

ALTER TABLE ch_cert.events_update
UPDATE amount = toDecimal64(35, 2)
WHERE tenant_id = 1 AND event_id = 3
SETTINGS mutations_sync = 1;

SELECT count(), sum(amount) FROM ch_cert.events_update;
-- 6, 100.00: the original 30 became 35.

SELECT mutation_id, command, is_done, parts_to_do,
       latest_fail_reason
FROM system.mutations
WHERE database = 'ch_cert'
  AND table IN ('events_update','events_delete')
ORDER BY create_time;
```

mutations_sync = 1 waits for this server's mutation execution; do not reinterpret it as proof about every replica. A mutation queue entry records background work and failures. The data read after completion proves the logical result for the queried scope. Neither alone proves all deleted bytes have disappeared from backups or other copies.

For the lightweight-delete example above, use SETTINGS mutations_sync = 1 on the DELETE when supported by your version, or wait for its completion before checking the five-row invariant. A client response governed by asynchronous settings can arrive earlier.

### TTL model and a bounded lab

```sql
CREATE TABLE ch_cert.ttl_demo
(
    id UInt64,
    event_time DateTime('UTC')
)
ENGINE = MergeTree
ORDER BY (event_time,id)
TTL event_time + INTERVAL 1 MINUTE DELETE;

INSERT INTO ch_cert.ttl_demo VALUES (1, now());
SELECT id, event_time,
       event_time + INTERVAL 1 MINUTE AS eligible_after
FROM ch_cert.ttl_demo;
```

The row becomes eligible one minute after event_time. It can remain physically present after that timestamp until TTL work runs; processing cadence and settings matter. Poll count() and system.parts over time in this disposable table. Do not expect deletion at exactly 60 seconds. If the row has already expired and the sandbox permits it, ALTER TABLE ch_cert.ttl_demo MATERIALIZE TTL requests application to existing parts; then inspect its mutation status. Never use repeated forced full-table merges as a production retention scheduler.

A column TTL replaces an expired column value with its default; a row TTL removes a row. A MOVE TTL changes the storage destination; a GROUP BY TTL can roll up old rows under engine constraints. The expiry expression, action, and execution timing are separate choices.

### What happens internally

Classic mutation work identifies eligible parts, reads their relevant data, evaluates the mutation expression, writes replacement part data, and publishes the replacement. Unaffected streams can sometimes be reused, so “rewrites the table” is too crude. Lightweight deletion stores row-existence information; reads apply it, and later part processing can physically remove rows. Wide versus compact layouts affect what can be rewritten independently.

Three answers to the lab are therefore: **visible result** = query count/sum after application; **work completion** = relevant mutation state on the required replicas; **physical reclamation** = part/file lifecycle and all retained-copy policies. An expired TTL or successful DELETE alone establishes none of the broader claims.

## Inspect what deletion and mutation change on disk

The following two exercises use fresh copies of the eight-row part fixture from Chapter 4.

```sql
CREATE TABLE ch_cert.part_delete AS ch_cert.part_wide;
INSERT INTO ch_cert.part_delete SELECT * FROM ch_cert.part_wide;

DELETE FROM ch_cert.part_delete WHERE id=2
SETTINGS mutations_sync=1;

SELECT count(),sum(id) FROM ch_cert.part_delete;
-- 7,34

SELECT name,active,rows,path FROM system.parts
WHERE database='ch_cert' AND table='part_delete'
ORDER BY name;
```

In the observed run, the original part became inactive and the active mutation-version part was named 202601_1_1_0_2. The active part still recorded eight physical rows, while the SELECT returned seven. The Wide part added _row_exists.bin and _row_exists.mrk. The row mask tells readers which physical positions are visible. A later merge can physically omit deleted rows; the mask's existence does not establish deletion from backups or replicas.

```sql
CREATE TABLE ch_cert.part_mutation AS ch_cert.part_wide;
INSERT INTO ch_cert.part_mutation SELECT * FROM ch_cert.part_wide;

ALTER TABLE ch_cert.part_mutation
UPDATE amount=toDecimal64(99,2) WHERE id=2
SETTINGS mutations_sync=1;

SELECT count(),sum(amount) FROM ch_cert.part_mutation;
-- 8,133.00: 36 - 2 + 99

SELECT mutation_id,is_done,parts_to_do,latest_fail_reason
FROM system.mutations
WHERE database='ch_cert' AND table='part_mutation';
```

The classic mutation produced a new part version. Local filesystem inspection showed the unchanged id.bin shared its inode with the old part through a hard link, while amount.bin had a different inode. This demonstrates why “every mutation rewrites every byte of the table” is inaccurate. Reuse depends on the operation, streams, part format and storage backend; a remote storage implementation need not expose POSIX inodes.

### How patch updates change the cost model

A patch-based update stores changed values plus information that associates them with the affected base rows/parts. Reads resolve applicable patches against base data, and subsequent maintenance can incorporate changes into replacement data. This can reduce immediate rewrite work while adding patch lookup/merge work to reads and background processing.

A patch cannot be treated as an unrelated row appended to an ordinary MergeTree table: the engine must preserve row identity across compatible part evolution. An update's predicate is evaluated over a defined data view; concurrent updates, version support and synchronization settings still matter. The exact patch metadata/layout is version-specific, so the general mechanism is taught here separately from the verified classic-mutation and delete-mask directory examples.

**Answer the three checks separately:** logical values are confirmed by count/sum and row queries; task completion by mutation/operation state in the inspected scope; physical retention by part/object lifecycle and retained copies. Neither a completed job nor a mask alone proves that every historical byte is gone.

# Chapter 16 Parser analyzer planner and processor execution

**Goal:** trace a SELECT through the engine.

The parser produces syntax structure. Semantic analysis resolves names, types, functions, and scopes. Planning and optimization produce operations such as reading, filtering, aggregation, sorting, and joining. Building the execution pipeline turns plan steps into connected processors. Different EXPLAIN modes expose different layers; a plan is not a measurement of completed runtime work. [Analyzer walkthrough](https://clickhouse.com/docs/guides/developer/understanding-query-execution-with-the-analyzer) · [EXPLAIN](https://clickhouse.com/docs/sql-reference/statements/explain)

The processor interface has input/output ports and a readiness protocol. Its `prepare` method determines the next state; `work` performs available processing. Sources, transforms, sinks, resize stages, and ordered merges form a graph. Backpressure allows downstream demand to affect upstream progress. [IProcessor source](https://github.com/ClickHouse/ClickHouse/blob/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Processors/IProcessor.h)

```mermaid
flowchart LR
    SQL[SQL text] --> Parse[Parser and AST]
    Parse --> Analyze[Semantic analysis]
    Analyze --> Plan[Query plan and optimization]
    Plan --> Pipe[Processor pipeline]
    Parts[Selected part ranges] --> Read[Read and decompress]
    Read --> Pipe
    Pipe --> Result[Result formatting and client]
```

**Lab:**

```sql
EXPLAIN PIPELINE
SELECT tenant_id, sum(amount)
FROM ch_cert.events_perf
WHERE latency_ms > 500
GROUP BY tenant_id
ORDER BY tenant_id
SETTINGS max_threads = 2;
```

Inspect AST, QUERY TREE, plan with indexes, and PIPELINE for the same query where supported. Change max_threads from 2 to 4 and observe the plan; available read work, thresholds, and resource scheduling may limit actual parallelism.

**Optional source navigation (the mechanism is explained in this chapter):** start in [executeQuery](https://github.com/ClickHouse/ClickHouse/blob/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Interpreters/executeQuery.cpp), visit [Analyzer](https://github.com/ClickHouse/ClickHouse/tree/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Analyzer) and [Planner](https://github.com/ClickHouse/ClickHouse/tree/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Planner), then read [QueryPlan](https://github.com/ClickHouse/ClickHouse/blob/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Processors/QueryPlan/QueryPlan.h) and IProcessor. This is a conceptual route; an exact call chain varies by statement and version.

**Acceptance:** identify at least one source, filter/expression transform, aggregate stage, and merge or resize stage. Explain why pipeline width is not proof that every lane was continuously busy.

## Trace one query from characters to results

Take SELECT tenant_id, sum(amount) FROM events WHERE latency_ms > 500 GROUP BY tenant_id ORDER BY tenant_id.

1. **Parse:** recognize SELECT, a function call, a table reference, a comparison, and grouping/sorting clauses. A syntactically valid column name can still be nonexistent; parsing cannot settle that.

2. **Analyze:** resolve events in the database, resolve each column, infer numeric types, resolve sum, and check grouping rules. A misspelled column fails here before a storage scan.

3. **Plan:** represent a read, expression/filter work, aggregation, result expression, and sorting. Push work closer to reads when valid. Partition/index analysis determines which data ranges are candidates.

4. **Build processors:** instantiate one or more sources and transforms connected through ports. Multiple streams may aggregate independently before their states are combined.

5. **Execute:** fetch compressed data, decompress and deserialize needed columns, evaluate filters, add surviving rows into per-group states, merge states, finalize sums, sort output, and format it.

6. **Finish:** send result/end status; release resources; emit configured logs. A client disconnect or cancellation can terminate execution before a normal finish.

This is a conceptual trace of the inspected executeQuery, QueryPlan, Aggregator and IProcessor responsibilities. An optimizer can fuse, reorder, or eliminate stages; it need not produce exactly six named runtime nodes.

### Processor readiness without magic

A processor with no available input reports that it needs data. One whose output cannot accept more reports a full output port. One with work ready is scheduled; one that has finished stops producing. The scheduler runs ready work instead of giving every graph node a permanently blocked thread. Backpressure means a slow output consumer can eventually prevent upstream sources from reading more. Cancellation must propagate through this graph and through I/O work.

A chunk is a batch passed between stages; it is not a part on disk and not an SQL transaction. Increasing max_threads permits more execution parallelism but cannot create extra useful ranges or remove a serial final stage.

### The lab, with complete commands and interpretation

```sql
EXPLAIN AST
SELECT tenant_id, sum(amount) FROM ch_cert.events_perf
WHERE latency_ms > 500 GROUP BY tenant_id ORDER BY tenant_id;

EXPLAIN QUERY TREE
SELECT tenant_id, sum(amount) FROM ch_cert.events_perf
WHERE latency_ms > 500 GROUP BY tenant_id ORDER BY tenant_id;

EXPLAIN indexes = 1
SELECT tenant_id, sum(amount) FROM ch_cert.events_perf
WHERE latency_ms > 500 GROUP BY tenant_id ORDER BY tenant_id;

EXPLAIN PIPELINE
SELECT tenant_id, sum(amount) FROM ch_cert.events_perf
WHERE latency_ms > 500 GROUP BY tenant_id ORDER BY tenant_id
SETTINGS max_threads = 4;
```

AST answers “what was parsed?” QUERY TREE helps explain resolved expressions. The indexed plan answers “which candidate ranges and operators are planned?” PIPELINE answers “how are processors connected and parallelized?” Query log and profile evidence answer “what actually happened?” Exact labels and lane counts vary by version, table size and settings; there is no universal expected screenshot.

**Worked prediction:** the fixture generator gives each tenant a fixed latency remainder modulo 100, repeated across ten hundreds. Filtering latency_ms > 500 therefore selects different counts for tenant 0 versus other tenants. Do not assume exactly half of each tenant's rows survive. Preserve the predicate and compare results when changing threads; changed parallelism must not change integer/decimal sums.

# Chapter 17 Query diagnosis caches and resource control

**Goal:** distinguish too much work from inefficient execution of necessary work.

Start with a correct result and a baseline. If the query reads too many rows, investigate keys, partition pruning, filters, projections, or indexes. If the scan is reasonable but memory is high, inspect group cardinality, join build size, sorts, and parallel state. If elapsed time is high without corresponding CPU work, investigate I/O, remote requests, queues, or contention.

Use `system.query_log` for finished-query evidence such as duration, read rows/bytes, memory, and ProfileEvents. Logs may be disabled, sampled, delayed, or local to one replica; missing rows do not prove a query never ran. [Query log](https://clickhouse.com/docs/operations/system-tables/query_log)

**Worked query:**

```sql
SELECT query_id, query_duration_ms, read_rows,
       read_bytes, memory_usage
FROM system.query_log
WHERE type = 'QueryFinish'
  AND event_time >= now() - INTERVAL 1 HOUR
  AND has(databases, 'ch_cert')
ORDER BY event_time DESC
LIMIT 20;
```

Use this only with an account authorized to view the log. For controlled experiments, assign a query ID and retrieve that exact run.

Caches store different things: marks, uncompressed blocks, filesystem/object data, query results, and newer predicate-related information. A query-result cache can return a result within its TTL without reflecting every underlying change; that is different from reusing a cached data block while executing the query. [Query cache](https://clickhouse.com/docs/operations/query-cache)

**Lab:** select one slow query, change exactly one factor, and repeat enough runs to report a median plus variation. Record cache state and background work. Do not clear caches on a shared service. Inspect spill counters and temporary-disk use when testing external aggregation or sorting.

**Optional source navigation (the mechanism is explained in this chapter):** inspect the verified [cache implementations](https://github.com/ClickHouse/ClickHouse/tree/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Interpreters/Cache), read-path code in Chapter 5, and [Aggregator](https://github.com/ClickHouse/ClickHouse/blob/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Interpreters/Aggregator.h).

**Acceptance:** produce a brief explanation containing result equivalence, changed plan, changed work metrics, and observed latency. Explain why a larger max_threads or memory limit is not automatically a fix.

## A repeatable diagnosis and its answer key

Suppose query A takes 3 seconds and reads 100 million rows; query B takes 0.2 seconds and reads 1 million. If their results match, the main demonstrated improvement is reduced work. Now suppose both read 1 million rows, but A takes 3 seconds and B 0.2 seconds. Investigate cache state, CPU, remote I/O, concurrency and scheduling before attributing the difference to indexing.

| Observation | Leading hypothesis | Evidence that separates alternatives |
|---|---|---|
| Many read rows for a selective predicate | Weak pruning | Selected granules/parts in EXPLAIN; actual read_rows |
| High memory with many groups | Large aggregation state | Group count, key widths, state types, parallelism |
| High memory before join output | Large build side or multiplicity | Build-side size; ALL/ANY semantics; chosen algorithm |
| Large sort for a small result | Expensive ranking or late filtering | Plan order; sort spill; useful LIMIT/top-N optimization |
| Slow first run, faster repeats | Cached data or result | Cache settings, I/O counters, result-cache use |
| Low CPU and high latency | Waiting or I/O | Queue, filesystem/remote timing, concurrent workload |
| Frequent tiny parts and merge load | Small inserts | Active part counts, insert sizes, merge backlog |

### Memory accounting example

A rough aggregation budget is number of groups × (key bytes + state bytes + hash-table/allocator overhead), plus input buffers and parallel partial states. For one million groups, a raw 8-byte key plus 16-byte state already needs 24 MB before overhead. A real hash table needs spare capacity, metadata, alignment and allocations; parallel workers can each hold entries for overlapping keys. This estimate is a lower-bound illustration, not a measured capacity guarantee.

Exact distinct tracks unique values and can grow with cardinality. A bounded approximate sketch exchanges precision for memory. External aggregation/sorting can spill intermediate work to disk under suitable thresholds; spilling reduces peak pressure but adds I/O and does not make every operation spillable.

### Controlled measurement recipe

Use one known result, a fixed dataset and an exact query ID. From a configured client:

```bash
clickhouse-client --query_id cert_baseline_01 --query \
"SELECT tenant_id, sum(amount)
 FROM ch_cert.events_perf
 WHERE tenant_id = 7
 GROUP BY tenant_id"
```

The command assumes the secure connection configuration from Chapter 1. Choose a new ID per run. In the log, filter query_id = 'cert_baseline_01' and type = 'QueryFinish'; log flushing can lag. On a permitted sandbox, SYSTEM FLUSH LOGS requests log flushing, not cache flushing.

Record five runs of the baseline and five of one alternative, with result, duration, read_rows, read_bytes, memory_usage, settings and cache conditions. Sort the five durations; the third is the median. Report the fastest and slowest too. Alternate baseline/alternative when practical to reduce time-dependent bias.

**Cache answer:** the mark cache avoids reloading index-location metadata; an uncompressed cache avoids repeat decompression; a filesystem cache can avoid remote-byte retrieval; a result cache can avoid executing the query. These are distinct explanations for a fast second run. A result cache's freshness contract must fit the application.

**Resource answer:** raising a limit may allow the same wasteful query to consume more resources. First reduce unnecessary rows, columns, cardinality or join expansion. Then set deliberate memory, execution-time, concurrency and spill limits for the workload.

# Chapter 18 Distributed queries sharding and network flow

**Goal:** reason about where a row lives and where work executes.

Shards partition a dataset. Replicas maintain copies of a shard. A Distributed table routes queries to underlying tables and combines results; it is not itself the same kind of persistent data store as the local MergeTree tables. Background distributed inserts may use a local delivery queue, so their acknowledgment boundary needs separate attention.

For an aggregate, workers can compute partial states and the initiator can combine them. That is why merging average states is correct while averaging shard averages is not. Join and IN semantics depend on which data is available on each worker; GLOBAL variants can distribute a prepared right-hand result, with network and memory costs. [Distributed engine](https://clickhouse.com/docs/engines/table-engines/special/distributed)

**Optional provisioned-cluster lab:** on an explicitly provisioned disposable cluster, create two shards and place half the fixture on each. Create the Distributed routing table. Verify global row count 6 and amount 95.00. Compare a local-table query with the distributed query. Add replicas only after distinguishing sharding from replication. The single-server solution and full network walkthrough below teach the same placement and aggregation concepts without requiring a cluster.

**Failure thought experiment:** a write is acknowledged by an initiator, but a shard is unavailable. Which queue contains pending work? Which setting changes foreground versus background delivery? What would prove delivery to the destination? Answer from your cluster's actual configuration; do not infer from the client success line alone.

**Optional source navigation (the mechanism is explained in this chapter):** read [StorageDistributed](https://github.com/ClickHouse/ClickHouse/blob/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Storages/StorageDistributed.cpp). Locate cluster selection, query rewriting, and the call into ClusterProxy. Follow the destination write and remote execution paths from there.

**Acceptance:** draw the route for one INSERT and one GROUP BY, labeling the node that owns persistent parts, the node that coordinates the request, and where partial results merge. Explain a sharding-key choice and the skew it could create.

**Recall:** ON CLUSTER distributes DDL execution; it is not a global multi-statement transaction. A replicated database and replicated table data also address different responsibilities.

## Two shards explained without requiring a cluster

You can learn the distributed aggregation rule on one server:

```sql
SELECT avg(shard_average) AS wrong_unweighted_average
FROM
(
    SELECT avg(x) AS shard_average
    FROM values('shard UInt8, x UInt32',
                (1,10), (1,20), (1,30), (2,100))
    GROUP BY shard
);
-- 60: average of 20 and 100.

SELECT sum(partial_sum) / sum(partial_count) AS correct_average
FROM
(
    SELECT sum(x) AS partial_sum, count() AS partial_count
    FROM values('shard UInt8, x UInt32',
                (1,10), (1,20), (1,30), (2,100))
    GROUP BY shard
);
-- 40: 160 / 4.
```

A distributed average normally communicates mergeable state rather than forgetting the counts. Distinct counts have a similar trap: shard A users {11,12}, shard B users {12,13} means 3 global users, not 2 + 2 = 4. Merge a union-capable distinct state or ensure truly disjoint identities.

### Concrete network walkthrough

For a tenant-sharded table, the sharding expression chooses a destination shard. An INSERT into a Distributed routing table either sends to that destination in the foreground or records work for background delivery, depending on settings. The destination local MergeTree owns persistent parts. Replication of that destination is a separate layer.

On SELECT, the initiating node selects remote participants, sends subqueries, receives partial results and finishes required merging/sorting. Ordinary distributed reads generally choose a replica per shard; parallel-replica execution is a separate optimization. Two replicas of each of two shards do not mean four disjoint quarters of the dataset.

If your lab already has a configured cluster named cert_cluster and matching local tables, the routing definition is:

```sql
CREATE TABLE ch_cert.events_all AS ch_cert.events
ENGINE = Distributed(cert_cluster, ch_cert, events, cityHash64(tenant_id));
```

This statement does not create servers, Keeper, credentials or local tables. The cluster topology is a server/service prerequisite. All reasoning exercises in this chapter can be completed with the single-server simulation above; operating a real cluster is an optional deployment extension.

### Distributed joins and failure answers

If an event on shard A needs a user row that exists only on shard B, a purely local join on A misses it. Co-shard both tables by the relevant join key, replicate a small dimension where appropriate, use a dictionary with defined semantics, or broadcast a prepared small right side using GLOBAL JOIN. Broadcast costs scale with recipient count and result size. It is not a free global lookup.

For background delivery, system.distribution_queue on the initiator exposes queued files/bytes and errors. distributed_foreground_insert = 1 changes the delivery acknowledgment path; it does not create one atomic transaction across all shards. A connection lost after a destination commit leaves the client uncertain: retry using a defined identity/deduplication contract.

**Shard-key solution:** tenant_id keeps a tenant's work together but a very large tenant can overload one shard. Hashing event_id spreads load more evenly but scatters tenant queries. Choose based on measured tenant skew, common filters, joins and the acceptable fan-out. ON CLUSTER distributes metadata commands; it cannot make an unavailable node execute instantly or guarantee global transaction semantics.

# Chapter 19 Replication Keeper and consistency

**Goal:** separate coordination consensus from table-data replication.

In a conventional self-managed replicated MergeTree deployment, replicas store table parts and coordinate replication work through Keeper or ZooKeeper-compatible coordination. Keeper stores coordination metadata, not the full event dataset. Replication is normally asynchronous; availability of a row on one replica does not prove immediate availability on another. Quorum-related write settings and read-consistency choices answer specific questions, not a blanket “strong consistency” guarantee. [Replicated engines](https://clickhouse.com/docs/engines/table-engines/mergetree-family/replication)

Keeper implements a replicated state machine using Raft through NuRaft and exposes ZooKeeper-compatible operations. Sessions, ephemeral nodes, watches, log entries, snapshots, and quorum are the concepts to study. A Keeper quorum and a data-replica write quorum are distinct sets of participants. [Keeper overview](https://clickhouse.com/blog/clickhouse-keeper-a-zookeeper-alternative-written-in-cpp)

**Optional provisioned-cluster lab:** in a disposable cluster, insert into one replica, inspect the other, and observe `system.replicas` and `system.replication_queue`. Explain queue size, delay, task age, and failure messages together. For a planned failure experiment, stop only your own disposable replica, then restore it and observe catch-up. The worked failure scenarios and health-query interpretation below can be studied without operating multiple nodes.

**Retry exercise:** create an application batch with a stable identity. Explain how the engine's bounded block-deduplication history helps retries, and why it does not enforce a permanent row-level uniqueness constraint.

**Optional source navigation (the mechanism is explained in this chapter):** read the inspected [KeeperStateMachine interface](https://github.com/ClickHouse/ClickHouse/blob/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Coordination/KeeperStateMachine.h), which derives from `nuraft::state_machine`. Find preprocessing, commit/rollback-related handling, snapshots, and session response flow. Pair it with [StorageReplicatedMergeTree](https://github.com/ClickHouse/ClickHouse/blob/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Storages/StorageReplicatedMergeTree.cpp) and [ReplicatedMergeTreeQueue](https://github.com/ClickHouse/ClickHouse/blob/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Storages/MergeTree/ReplicatedMergeTreeQueue.cpp); these two paths were verified as implementation entry points.

**Acceptance:** give separate evidence for server liveness, Keeper session health, replica freshness, and acknowledged-write durability. Explain what remains uncertain if a client loses the response after a successful write.

**Recall:** replication can propagate an accidental deletion. It is not a backup.

## Replication as a sequence of observable events

Imagine replicas R1 and R2 of one shard and a three-node Keeper ensemble K1–K3.

1. A client sends a batch to R1.

2. R1 creates part data and participates in the replicated-table coordination protocol. Coordination records describe work and identities; they do not contain the full table's column files.

3. R2 learns about replication work and obtains the required part or performs coordinated work.

4. Until R2 catches up, its ordinary read may differ from R1's.

5. A client that lost its response cannot tell from that timeout alone whether R1 committed. The retry contract matters.

This is a teaching sequence, not a promise that every engine version executes every low-level operation in precisely that order.

### Raft and sessions in plain terms

Keeper nodes maintain a replicated log of coordination changes. An elected leader proposes entries; consensus requires a majority of the voting ensemble. With three voting Keeper nodes, two form a majority. An isolated minority cannot safely keep committing conflicting metadata. Terms and log-order rules prevent two partitioned leaders from independently defining one committed history. Snapshots compact already-applied state so recovery need not replay the entire lifetime log.

A client session has a timeout. Ephemeral nodes live with that session, so a lost/expired session affects replica coordination. Watches notify clients about changes; clients must still inspect state and handle reconnects. These mechanisms coordinate ownership and work, not instantaneous replication of all event rows.

The pinned KeeperStateMachine interface separates preprocessing from committed state application and exposes snapshot and response handling. The state-machine abstraction is the link between the replicated log and the metadata users observe.

### Health queries and their interpretation

```sql
SELECT database, table, is_leader, is_readonly,
       is_session_expired, queue_size, absolute_delay,
       total_replicas, active_replicas
FROM system.replicas
WHERE database = 'ch_cert';

SELECT database, table, type, create_time,
       num_tries, last_exception
FROM system.replication_queue
WHERE database = 'ch_cert'
ORDER BY create_time;
```

A plain MergeTree sandbox returns no replicated-table rows; that is expected. A healthy process can have an expired Keeper session. A live replica can still have queued work. queue_size = 0 is useful but not a universal proof that a specific write reached every required destination; verify the write's logical identity in the required read scope.

### Failure and retry answers

If K3 fails, K1 and K2 can still form a majority. If only K1 is reachable, coordination writes requiring quorum cannot safely proceed. This is a Keeper quorum. An insert_quorum requirement of two data replicas is a different condition, involving R1 and R2, not K1 and K2.

A stable batch and deduplication token can suppress qualifying retries within the engine's configured deduplication history. The history is bounded; it is not a permanent UNIQUE(event_id) constraint. Changing batch boundaries/content/settings can change deduplication identity. If duplicates must remain impossible beyond that window, design an explicit business-level identity and reconciliation strategy.

**Lost-response answer:** “timed out” means the client lacks confirmation. It does not establish rollback. Check the batch's durable/logical outcome and retry idempotently. **Backup answer:** if a DELETE is replicated correctly, both replicas can lose the same unwanted data; another replica is not an earlier recoverable version.

# Chapter 20 Shared storage Cloud and I O

**Goal:** understand why self-managed and Cloud diagrams differ.

A shared-nothing replicated layout keeps part copies on separate replicas. ClickHouse Cloud's SharedMergeTree separates compute from shared object storage and coordinates table metadata through Keeper. Local caches can make repeated reads cheaper, but a warm compute node and a newly started node may have very different latency. [Cloud stateless compute architecture](https://clickhouse.com/blog/clickhouse-cloud-stateless-compute)

Object storage changes the cost model: requests, transferred bytes, cache hit rate, concurrency, and metadata operations matter. Reading fewer compressed bytes is useful, but a workload issuing many tiny remote requests can still be slow. Prefetching and parallel reads can hide latency while consuming resources.

Public Cloud architecture articles explain supported behavior and design. The public source snapshot used here is not proof of every proprietary or managed-service implementation detail. Study its disk/cache interfaces as implementation foundations, and use Cloud documentation for Cloud-specific guarantees.

**Lab:** on a practice service where the necessary metrics are exposed, compare the first and subsequent runs of the same bounded query. Record read volume, latency, and remote/cache counters. State what you could observe; do not label a run “cold” merely because it was your first manual run.

**Optional source navigation (the mechanism is explained in this chapter):** explore [src/Disks](https://github.com/ClickHouse/ClickHouse/tree/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Disks), then the object-storage and filesystem-cache classes referenced by that layer. The read path in Chapter 5 supplies the consumer side of the I/O boundary. Compare the responsibilities of storage metadata, remote bytes, and execution buffers.

**Acceptance:** draw three separate layers: compute, shared durable data, and coordination metadata. Explain which layer scaling compute changes and why scale-out does not guarantee a linear speedup for a small query.

**Recall:** a cache hit improves access cost; it does not prove replication, backup, or a stronger consistency model.

## Read-path cost with shared object storage

In a conventional replicated deployment, each replica owns its local part copies. With shared storage, durable object bytes can be accessed by different compute nodes. Metadata coordination and caches determine how that access is managed. Adding compute does not mean copying the entire durable dataset onto each node before it can serve queries.

A useful read-path model is: determine candidate parts and ranges → obtain metadata/marks → locate compressed ranges → check local caches → fetch missing remote bytes → decompress/deserialize → evaluate the query. Cache placement and exact implementations differ by deployment; the sequence explains the costs without claiming access to private Cloud code.

### Worked latency model

Suppose a query needs 100 independent remote requests, each with 20 ms latency, plus 40 MB of transfer. If performed strictly serially, latency alone contributes roughly 2 seconds. At a hypothetical sustained 200 MB/s, transfer adds 0.2 seconds. With concurrency 10, the ideal latency component could approach 0.2 seconds, but bandwidth contention, service limits, dependencies and CPU prevent treating that as a guaranteed speedup.

Now reduce the query to 10 requests and 4 MB using pruning. That saves both latency and bytes. This is why compressed-byte count alone cannot explain performance: two plans reading the same bytes can issue different numbers of requests.

### Complete conceptual lab and answer

Use one fixed query over a fixed dataset. Observe a first run and later runs on the same compute. Record elapsed time, read rows, read bytes and the available filesystem/remote-I/O counters in ProfileEvents. Repeat the comparison on an independently provisioned fresh compute only if you already have such a sandbox; do not restart a shared service to manufacture a cold cache.

Expected invariant: the logical result remains equal. Expected possibility: warm runs are faster with fewer remote fetches even though logical read_rows stays similar. No fixed speedup is promised. If warm runs stay slow and CPU is saturated, decompression, expression evaluation, aggregation or sorting may dominate instead.

### Storage and consistency distinctions

Durable object bytes, table metadata, a local filesystem cache and a query-result cache have different lifetimes. Evicting a data cache should not delete the authoritative table. Deleting a table/part through the storage engine affects authoritative metadata and eventually object lifecycle. Manually deleting objects underneath the engine violates its ownership model.

A new compute node can be healthy but cold. An old compute can be warm but overloaded. Separating compute from storage changes provisioning and failure recovery; it does not erase network bandwidth, metadata coordination or correctness requirements.

**Source-boundary answer:** the public MergeTree reader explains common storage concepts. Public SharedMergeTree architecture material explains Cloud design. Neither alone proves the exact binary, settings, private implementation or cache state of a particular live Cloud service.

# Chapter 21 Security transactions backup and upgrades

**Goal:** explain the boundaries that make a database service reliable.

Users and roles grant capabilities; row policies constrain locally read rows; settings profiles and quotas constrain resource usage. A shared application credential does not automatically provide tenant isolation. Define which principal executes a query on each node and how that principal's privileges apply. Application-supplied values should use typed query parameters rather than SQL string interpolation. [Access control](https://clickhouse.com/docs/operations/access-rights) · [Client parameters](https://clickhouse.com/docs/concepts/features/interfaces/client)

For transactions, distinguish the visibility/atomicity of a particular insert path from a general multi-statement or cross-shard transaction. Engine, format, block formation, and deployment mode matter. A single-block insert into one MergeTree partition has a documented atomicity scope; insertion into several partitions or shards should not be treated as one global transaction. [Transaction boundaries](https://clickhouse.com/docs/guides/developer/transactional)

Backups protect against failure classes that replicas cannot. A backup is useful only when you can restore its data and dependencies into an isolated destination and verify them. Include table definitions, relevant access/configuration state, dictionary sources, materialized-view targets, and object-store access in the recovery design. [Backup and restore](https://clickhouse.com/docs/operations/backup)

**Lab:** with a practice administrator, create separate read and ingestion roles scoped to the lab. Verify both an allowed query and a denied operation. If demonstrating row policies, test through every intended read route using distinct practice principals.

Back up a small table to an approved destination, restore to a fresh name, and compare schema, row count, and amount sum. Record recovery time. For upgrades, compare release notes, settings/default changes, format compatibility, and a restore/rollback strategy; run representative queries on the target version first. [Upgrade procedure](https://clickhouse.com/docs/operations/update)

**Optional source navigation (the mechanism is explained in this chapter):** follow [Access](https://github.com/ClickHouse/ClickHouse/tree/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Access), [Backups](https://github.com/ClickHouse/ClickHouse/tree/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Backups), and transaction-related control in [executeQuery](https://github.com/ClickHouse/ClickHouse/blob/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Interpreters/executeQuery.cpp). Inspect implementation conditions; the presence of a transaction class alone does not establish universal transaction support.

**Acceptance:** explain the difference between authentication, authorization, row filtering, resource limits, replication, backup, and transaction semantics. Each has a different proof.

## Complete access-control and recovery examples

Authentication proves which principal connected. Authorization decides what that principal may do. A role groups privileges. A row policy filters rows visible through its applicable table-read path. A quota or settings profile constrains resource use. None substitutes for the others.

With a lab administrator, create roles scoped to this synthetic database:

```sql
CREATE ROLE cert_reader;
CREATE ROLE cert_ingester;
GRANT SELECT ON ch_cert.* TO cert_reader;
GRANT INSERT ON ch_cert.events TO cert_ingester;
SHOW GRANTS FOR cert_reader;
SHOW GRANTS FOR cert_ingester;
```

Assign these roles to your existing dedicated practice principals using GRANT cert_reader TO your_reader_user and SET DEFAULT ROLE cert_reader TO your_reader_user; substitute the actual practice user name. Do the equivalent for the ingester. User creation/authentication belongs to your service's configured identity system; no shared default password is assumed here.

**Test matrix:** the reader can SELECT from events but cannot INSERT or ALTER it. The ingester can INSERT into events but does not gain SELECT merely from INSERT. Run these through the corresponding principals; testing as an administrator proves nothing about their restrictions.

For a separate tenant-reader role:

```sql
CREATE ROLE cert_tenant1_reader;
GRANT SELECT ON ch_cert.events TO cert_tenant1_reader;
CREATE ROW POLICY cert_only_tenant1 ON ch_cert.events
FOR SELECT USING tenant_id = 1 TO cert_tenant1_reader;
```

Grant this role to a dedicated test user with no other broad roles. Its count over events should be 3. Row policies are sensitive to other applicable policies and privileges; test actual effective identities and every intended read route. Granting SELECT on an independently populated MV target also exposes that target according to its own access controls.

### Backup and restore drill

A backup destination must already be configured and permitted by your server or managed service. On a self-managed lab with an allowed backup disk named backups, the complete SQL is:

```sql
BACKUP TABLE ch_cert.events
TO Disk('backups', 'cert_events_backup_01.zip');

RESTORE TABLE ch_cert.events AS ch_cert.events_restored
FROM Disk('backups', 'cert_events_backup_01.zip');

SHOW CREATE TABLE ch_cert.events_restored;
SELECT count(), uniqExact(event_id), sum(amount)
FROM ch_cert.events_restored;
-- 6, 6, 95.00
```

Use a fresh archive path and fresh destination table. Disk('backups',...) refers to a server-configured backup disk, not your laptop. For a lab administrator, the configuration concept is a local disk path dedicated to backups plus an allowed_disk entry under backups. The path must exist, be writable by the ClickHouse service account, and have suitable capacity/access controls. Cloud backup mechanisms and destinations differ; the recovery principle is the same.

Count and sum are quick checks, not complete equality proofs. Also compare schema, all small-fixture rows, access dependencies, and an application query. Record elapsed recovery time and the latest recoverable data point. A backup that has never been restored is an untested recovery assumption.

### Transaction and upgrade answers

An atomic insert scope does not imply arbitrary BEGIN/COMMIT support across all engines, partitions and shards. Do not base business correctness on an imagined global transaction. Design retry and reconciliation around the actual operation's documented boundary.

Before an upgrade, capture version/settings, baseline queries and representative data; restore a copy into the candidate environment; run correctness and performance checks; review format/default compatibility; and define a recovery destination that can read the backup. A rollback is not simply restarting an older binary after newer on-disk changes. The acceptance criterion is a demonstrated recovery route and application behavior, not merely a healthy process.

# Chapter 22 Extending ClickHouse and reading its tests

**Goal:** navigate the repository without trying to read it linearly.

Follow one behavior from SQL to its implementation and then to a test. A scalar function needs registration, type inference, argument validation, and execution over columns. An aggregate additionally needs state initialization, accumulation, merge, serialization, finalization, and cleanup. A storage engine implements its own storage contract; a format handles serialization boundaries. These interfaces are distinct extension points. [Architecture and interfaces](https://clickhouse.com/docs/development/architecture)

C++ details worth studying include ownership and copy-on-write, arenas, hash-table specialization, exception-safe cleanup, vectorized loops, allocation behavior, and limited runtime compilation. Investigate a concrete performance question before reading every template or SIMD branch.

**Repository map:**

| Responsibility | Pinned source route |
|---|---|
| SQL syntax | [Parsers](https://github.com/ClickHouse/ClickHouse/tree/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Parsers) |
| Name and type resolution | [Analyzer](https://github.com/ClickHouse/ClickHouse/tree/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Analyzer) |
| Planning | [Planner](https://github.com/ClickHouse/ClickHouse/tree/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Planner) and [QueryPlan](https://github.com/ClickHouse/ClickHouse/tree/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Processors/QueryPlan) |
| Runtime graph | [Processors](https://github.com/ClickHouse/ClickHouse/tree/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Processors) |
| Values and serialization | [Columns](https://github.com/ClickHouse/ClickHouse/tree/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Columns) and [DataTypes](https://github.com/ClickHouse/ClickHouse/tree/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/DataTypes) |
| Persistent storage | [Storages](https://github.com/ClickHouse/ClickHouse/tree/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Storages) and [Disks](https://github.com/ClickHouse/ClickHouse/tree/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Disks) |
| Function behavior | [Functions](https://github.com/ClickHouse/ClickHouse/tree/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Functions) and aggregate implementations |
| Coordination | [Coordination](https://github.com/ClickHouse/ClickHouse/tree/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Coordination) |
| Behavior tests | [Queries](https://github.com/ClickHouse/ClickHouse/tree/4f2b50b8c9293522f2e9b593de8f709290fa8312/tests/queries), [integration](https://github.com/ClickHouse/ClickHouse/tree/4f2b50b8c9293522f2e9b593de8f709290fa8312/tests/integration), [performance](https://github.com/ClickHouse/ClickHouse/tree/4f2b50b8c9293522f2e9b593de8f709290fa8312/tests/performance) |

**Lab:** predict the normal, absent, empty and NULL function results and the aggregate results in the complete SQL tests below. The implementation walkthrough explains the source interfaces in place. Finding registration symbols and regression tests in a checkout is an optional contributor exercise.

**Acceptance:** explain the scalar-function versus aggregate-state lifecycle, trace SQL through the named source responsibilities, and correctly predict the supplied behavior tests. For optional source contribution work, record the exact commit/symbols/test and run the relevant repository checks; this is not required for the certification course.

**Recall:** a passing unit test proves its tested behavior, not end-to-end cluster durability. A benchmark also needs a stated dataset, settings, hardware, and comparison baseline.

## A source-reading lesson you can understand on this page

You do not need to read C++ fluently to follow the ownership boundaries. The source map above is optional navigation. This lesson translates the interfaces into behavior.

**Columns and types:** IDataType describes what a value means and how it is serialized. IColumn provides operations over a column's stored values, such as filtering, permutation and replication. A vector of integer values and a string column with offsets have different storage layouts but can expose a common column-operation interface. Copy-on-write lets stages share data until a modification requires an independent mutable copy.

**Scalar functions:** a function implementation validates argument count/types, determines its return type, and executes over input columns. Constant columns and nullable wrappers may be handled by shared machinery or specialized logic. Vectorized means processing batches of values; it does not mean every function is one hardware SIMD instruction.

**Aggregates:** an aggregate is a state machine with operations corresponding to create, add, merge, serialize, deserialize, return-result and destroy. Aggregator organizes many instances by grouping key. An arena provides bulk allocation for state/key data; hash tables associate a key with its state. Cleanup matters on normal completion, cancellation and exceptions.

### Worked aggregate implementation in language-neutral pseudocode

```text
state = {sum: 0, count: 0}
add(state, x): state.sum += x; state.count += 1
merge(a, b): a.sum += b.sum; a.count += b.count
serialize(state): write sum and count in a defined representation
deserialize(bytes): restore the same state representation
result(state): sum / count, with a defined empty-input policy
destroy(state): release any owned resources
```

This is explanatory pseudocode, not a verbatim ClickHouse implementation. It is sufficient to derive the 40 versus 60 average example in Chapter 8. It also shows why a stored final average is not enough to merge later: count has been discarded. Real implementations must define overflow, floating-point behavior, nullable inputs, state alignment, version compatibility and empty-state results.

### Complete SQL behavior tests and expected answers

```sql
SELECT position('ClickHouse', 'House');
-- 6: positions are one-based.
SELECT position('ClickHouse', 'missing');
-- 0: no match.
SELECT position('', 'x');
-- 0.
SELECT position(CAST(NULL AS Nullable(String)), 'x');
-- NULL for the nullable function application.

SELECT count(), sum(x), avg(x)
FROM values('x UInt32', (10), (20), (30), (100));
-- 4, 160, 40.

SELECT count(), sum(x), avg(x)
FROM values('x UInt32', (10)) WHERE 0;
-- 0, 0, NaN for ordinary avg on empty input.
```

Function-specific empty and NULL policies matter: do not infer every aggregate's result from avg. Use the explicit nullable/default variants when the business result requires them.

### What a repository test proves

A stateless SQL regression test supplies deterministic queries and expected output. An integration test can run multiple servers and exercise replication, networking or recovery. A performance test compares cost on specified inputs/settings; it must first preserve required correctness. A change to a parser needs rejection/acceptance cases; a change to aggregation needs merge and empty-state cases; a replication change needs the relevant multi-node failure scenario.

**Completed conceptual trace:** SQL aggregate call → analyzed function and argument types → aggregation plan step → Aggregator keyed state → aggregate add/merge → finalized column → output formatter. The concrete entry points already inspected are executeQuery.cpp, QueryPlan.h, Aggregator.h and IProcessor.h at the pinned commit. Exact helper call chains depend on the query and version.

Building and modifying the full server is an optional contributor project, not a prerequisite for this course or the developer exam. The scalar-function, NULL/empty-input and aggregate SQL tests immediately above were executed on the 26.10.10.3 teaching baseline; the source-interface explanation remains distinct from a full server build or integration test.

## Historical source and the modern teaching baseline

The earlier lectures retain their historical 25.8.1.5101 LTS links so their inspected symbols remain reproducible. The storage deep dive and new execution labs use ClickHouse **26.10.10.3**, pinned to commit **875446283b0f988d5e86a93e7927cd1cd6071733**. These are identified teaching revisions, not a statement that every release between them has identical behavior or that the certification environment runs either one.

| Mechanism | Historical reference | Modern interpretation taught here |
|---|---|---|
| String serialization | The inspected 25.8 source uses the single-stream length/value path | The 26.10 source also supports a separate size stream; our actual part contains label.size.bin |
| Mark extensions | The 25.8 source already recognizes Compact .mrk4 | The modern lab observes it with twelve substreams and a terminal mark; it is not a newly invented 26.10 format |
| Columns cache | Earlier cache lessons explain marks, compressed/uncompressed data and query results | The modern cache adds already-deserialized column data, with its own identity and counters |
| IN-subquery sets | The core model is an in-memory membership set | Modern spill support adds disk-backed set work under a threshold, while preserving exact membership |
| LowCardinality grouping | Encoded values still need correct semantic grouping | Modern serialized methods can use eligible dictionaries directly, reducing materialization and repeated lookup work |
| Part lifecycle | Immutable-part publication and replacement remain central | Exact loading, cleanup, serialization and scheduling helpers are revision-specific |

### Read the implementation through its contracts

The Wide writer records two positions for a mark: compressed-file offset and decoded-buffer offset. The mark loader restores these positions; the reader uses them to start a range. String/Array/Nullable serializers determine which streams exist and how their bytes become typed values. The part object owns metadata and state; MergeTreeData loads and manages parts; the merge selector chooses work; merge execution produces a replacement.

For the modern cache, a cached column is identified using table/part/column and schema identity. The inspected implementation groups consecutive granules into reusable stripes, rather than assuming every query creates the same read-task boundaries. For modern external sets, Set's spill lifecycle coordinates the in-memory structure, temporary disk representation and lookup state. Aggregator selects eligible key representations, including LowCardinality-aware paths.

These explanations are the learning material. The following links are optional exact-source evidence: [Wide writer](https://github.com/ClickHouse/ClickHouse/blob/875446283b0f988d5e86a93e7927cd1cd6071733/src/Storages/MergeTree/MergeTreeDataPartWriterWide.cpp), [marks loader](https://github.com/ClickHouse/ClickHouse/blob/875446283b0f988d5e86a93e7927cd1cd6071733/src/Storages/MergeTree/MergeTreeMarksLoader.cpp), [String serialization](https://github.com/ClickHouse/ClickHouse/blob/875446283b0f988d5e86a93e7927cd1cd6071733/src/DataTypes/Serializations/SerializationString.cpp), [column-cache contract](https://github.com/ClickHouse/ClickHouse/blob/875446283b0f988d5e86a93e7927cd1cd6071733/src/Storages/MergeTree/ColumnsCache.h), [membership-set implementation](https://github.com/ClickHouse/ClickHouse/blob/875446283b0f988d5e86a93e7927cd1cd6071733/src/Interpreters/Set.cpp), and [aggregation implementation](https://github.com/ClickHouse/ClickHouse/blob/875446283b0f988d5e86a93e7927cd1cd6071733/src/Interpreters/Aggregator.cpp).

When moving a lab to another version, first record SELECT version(), the CREATE TABLE settings, serialization/part types and the relevant query settings. Compare the actual behavior and its matching source. A method with the same name may have changed implementation; a moved source path does not by itself mean the underlying concept disappeared.

# Chapter 23 Newer features and advanced internal paths

**Goal:** keep your mental model current without assuming the exam uses the newest release.

Use the pinned snapshot for stable source navigation, then compare newer releases deliberately. Record the introduction version, maturity, settings, Cloud/self-managed support, and changed execution path for each feature. Never copy a release-era experimental flag into a current setup without checking its status.

**Lecture A — JSON and subcolumns.** Native JSON can store frequently represented paths as typed/dynamic subcolumns, while other data can use shared representations. Variant and Dynamic handle heterogeneous values. Path/type limits, hints, and skipped fields affect file counts, ingestion cost, and reads. JSON text in String, JSONEachRow input format, and the JSON data type are three separate concepts. [JSON type documentation](https://clickhouse.com/docs/sql-reference/data-types/newjson) · [JSON implementation explanation](https://clickhouse.com/blog/a-new-powerful-json-data-type-for-clickhouse)

**Lecture B — lightweight changes and projections.** Patch parts store changed values with row-addressing information rather than requiring the same rewrite pattern as classic mutations. Reads and later merges must account for those patches. This SQL UPDATE approach was introduced in 25.7, so it already exists in the pinned 25.8-era source; later releases refine it. [UPDATE reference](https://clickhouse.com/docs/sql-reference/statements/update) · [25.7 release](https://clickhouse.com/blog/clickhouse-release-25-07) Lightweight projections use `_part_offset` to reference base rows; newer versions add finer pruning and syntax. [Projection changes](https://clickhouse.com/blog/projections-secondary-indices)

**Lecture C — specialized search.** Bloom filters can rule out candidates probabilistically; text inverted indexes and vector similarity indexes solve different retrieval problems. Learn tokenization and posting-list access for text, and exact versus approximate nearest-neighbor search, candidate recall, filters, and distance functions for vectors. A faster approximate answer requires an explicit quality target.

**Lecture D — execution refinements.** Study streaming skip-index evaluation, lazy column materialization, PREWHERE, top-N pruning, query-condition caching, join reordering, parallel replicas, external sorting/aggregation, workload scheduling, and memory tracking. These optimize different stages; verify each with its own plan and runtime evidence.

**Lab:** use the complete JSON path and vector-distance examples below. Predict both results and explain the representation/cost tradeoffs. If your sandbox supports the optional newer indexing paths, compare them with the exact baseline and record the version/settings; inspecting another source release is optional.

**Optional source navigation (the mechanism is explained in this chapter):** inspect the verified MergeTree index classes, patch-related sink paths, and parallel-replica coordinator in [MergeTree](https://github.com/ClickHouse/ClickHouse/tree/4f2b50b8c9293522f2e9b593de8f709290fa8312/src/Storages/MergeTree). Use the source tag corresponding to the new feature for its actual implementation.

**Acceptance:** explain why a tutorial that was accurate for 25.8 may describe different pruning or mutation behavior on a newer release. These topics deepen engine knowledge; they are not additional published exam objectives.

## The newer mechanisms, explained rather than assigned

### JSON: input format, stored type and path access

JSONEachRow is a wire/file format: each input row is a JSON object. A String column can store JSON text but remains a string. A JSON column lets the engine represent paths and types within the value, so reading a path need not always parse every original byte.

On a version supporting the native JSON type:

```sql
CREATE TABLE ch_cert.json_demo
(
    id UInt64,
    payload JSON
)
ENGINE = MergeTree ORDER BY id;

INSERT INTO ch_cert.json_demo FORMAT JSONEachRow
{"id":1,"payload":{"country":"IN","latency":10}}
{"id":2,"payload":{"country":"US","latency":20}}

SELECT id, payload.country FROM ch_cert.json_demo ORDER BY id;
-- 1 IN; 2 US.
```

Stable typed paths can be efficient; heterogeneous paths require dynamic representation. A path that is sometimes a number and sometimes a string cannot be treated as a single fixed numeric column without a conversion policy. Dynamic/Variant describe values with possible alternative types; they do not make incompatible comparisons or casts automatically meaningful. Frequently used paths and remaining shared data can have different physical treatment. Limits and hints prevent unbounded path proliferation from becoming unbounded tiny-file/subcolumn overhead.

**Baseline exercise:** store the same objects in a separate String column and use JSONExtractString(text, 'country'). The result should match the native path query on this fixture. A two-row fixture proves semantics, not a performance advantage.

### Patch parts and lightweight projections

Classic UPDATE mutation work rewrites affected stored data. A patch-based UPDATE can record changed values and row-addressing metadata separately. A reader must reconcile base data with relevant patches; later merges can incorporate them. This shifts work between writes, reads and merging. It does not mean updates have zero cost or that every engine/version supports identical syntax.

A full projection stores selected/derived data in its own layout. A lightweight projection with _part_offset stores an alternate access path pointing to rows in the base part. It saves duplicated column bytes but may require base-row fetches. A projection containing all requested columns can answer differently from one that only locates candidate rows. Materialization and part lifecycle still matter.

### Text retrieval: dictionary and posting lists

For documents “fast red car” and “red bike,” tokenization might produce terms fast, red, car, bike. A posting list maps red to document IDs {1,2} and car to {1}. Intersecting those lists answers a conjunction without scanning every document. Tokenization determines case, punctuation and word boundaries; substring search is a different predicate. A Bloom filter instead summarizes possible membership and admits false positives; it does not give an exact posting list.

The query's predicate must match what the index represents. “car” as a token and “car” as a substring of “scarlet” are different requirements. Define the required matches before evaluating an index.

### Vector retrieval: an exact baseline and an approximation target

```sql
SELECT id, L2Distance(v, [toFloat32(1),toFloat32(0)]) AS distance
FROM values('id UInt64, v Array(Float32)',
            (1,[1,0]), (2,[0,1]), (3,[2,0]))
ORDER BY distance, id;
-- id 1 distance 0; id 3 distance 1; id 2 distance sqrt(2).
```

Exact search computes the metric for every eligible candidate. Approximate nearest-neighbor search uses a search structure to avoid much of that work, potentially missing true neighbors. If exact top-10 and approximate top-10 share 8 IDs, recall@10 is 0.8. Apply the same eligible population and tie policy when comparing. A tenant filter changes the candidate set; filtering after approximate candidate selection can leave too few or different neighbors.

### Execution refinements and what each saves

| Mechanism | Simplified mechanism | What to verify |
|---|---|---|
| PREWHERE | Read selective filter columns before other required columns | Fewer later column bytes; same rows |
| Lazy materialization | Delay expensive/wide columns until survivors are known | Timing of reads in plan and reduced I/O |
| Top-N processing | Maintain/order only useful candidates when valid | Less sort work; exact order/tie contract |
| Query-condition cache | Reuse information about ranges failing a predicate | Fewer repeated reads for compatible conditions |
| Streaming skip indexes | Evaluate index pruning as read work progresses | Scheduling/pruning benefit on the actual query |
| Join reordering | Choose an equivalent order of supported joins | Intermediate sizes and unchanged semantics |
| Parallel replicas | Divide eligible read work across replicas | Useful task distribution versus coordination cost |
| External aggregation/sort | Spill eligible intermediates to disk | Lower peak memory plus extra disk work |
| Workload scheduling | Allocate limited resources across competing work | Queue time, throughput and fairness |

**Completed comparison exercise:** use JSON path extraction versus String extraction for an exact semantic comparison, and the three-vector exact-distance query as the reference for any approximate experiment. Record running version and feature availability before an optional index test. The source snapshot is 25.8-era; current documentation and later release behavior may differ. No newer feature is assumed to be an extra official exam objective. [Optional distance-function specification](https://clickhouse.com/docs/sql-reference/functions/distance-functions)

## Modern execution lessons for the 26.10 teaching baseline

The official exam objectives still emphasize the core modeling, ingestion, SQL and optimization tasks already covered above. The following lessons deepen the performance model and identify newer behavior; they are not additional published exam requirements. The relevant release additions are external IN-set spilling, grouping improvements for multiple LowCardinality keys, broader Top-K filtering, and an experimental columns cache. [Optional release overview](https://clickhouse.com/blog/clickhouse-release-26-10)

### A single synthetic dataset for the comparisons

Run this once in a fresh practice namespace. It creates 100,000 rows across 1,000 synthetic dates; dates extending beyond today are intentional generated data, not live events.

```sql
CREATE DATABASE ch_modern;
CREATE TABLE ch_modern.events
(
    day Date,
    region LowCardinality(String),
    channel LowCardinality(String),
    body String,
    value UInt64
)
ENGINE=MergeTree ORDER BY day
SETTINGS min_rows_for_wide_part=0,min_bytes_for_wide_part=0;

INSERT INTO ch_modern.events
SELECT toDate('2026-01-01') + toIntervalDay(intDiv(number,100)),
       if(number%2=0,'IN','US'),
       if(number%3=0,'web','app'),
       if(number%10=0,'red car','blue bike'),
       number%10
FROM numbers(100000);
```

The table is forced to Wide parts because the columns-cache experiment in this version uses that format. Each day has 100 rows and value sum 450. Exactly 10,000 rows contain car.

### Columns cache and why it differs from other caches

Imagine the repeated work for a String filter: fetch encoded bytes, decompress them, deserialize lengths/characters into a column, then evaluate the predicate. A filesystem cache can save the fetch. An uncompressed cache can save decompression. A columns cache can supply the deserialized representation, saving the preceding reconstruction work while the predicate still runs.

The inspected cache identifies data using table UUID, part, column and schema identity. Its internal stripes cover consecutive granules so different query task boundaries can reuse compatible cached data. This explains two properties: queries with different filters can benefit from the same cached column, and a newly published part is not blindly confused with an older part's values. Cache identity is essential for correctness, not just an implementation detail.

```sql
SELECT count() FROM ch_modern.events WHERE body LIKE '%car%'
SETTINGS use_columns_cache=0,
         use_query_cache=0,use_query_condition_cache=0;

SELECT count() FROM ch_modern.events WHERE body LIKE '%car%'
SETTINGS use_columns_cache=1,
         use_query_cache=0,use_query_condition_cache=0;

-- Repeat to reuse the data populated by the preceding query.
SELECT count() FROM ch_modern.events WHERE body LIKE '%car%'
SETTINGS use_columns_cache=1,
         use_query_cache=0,use_query_condition_cache=0;
```

All three results must be 10,000. The tested same-process run recorded 13 ColumnsCacheMisses and then 13 ColumnsCacheHits. This demonstrates population and reuse, not a universal hit count or guaranteed latency improvement. Decoded columns consume memory; a cold fill can cost more than an uncached read, and eviction can prevent reuse. The feature is experimental in this teaching baseline.

On a server with query logging enabled, give each run a unique query ID or log_comment and inspect ProfileEvents['ColumnsCacheHits'] and ProfileEvents['ColumnsCacheMisses'] for that exact run. system.events contains process-wide cumulative counters; another query can change them, so do not attribute its totals to one query on a busy service. [Optional cache implementation](https://github.com/ClickHouse/ClickHouse/blob/875446283b0f988d5e86a93e7927cd1cd6071733/src/Storages/MergeTree/ColumnsCache.h)

### IN membership sets that spill to disk

For x IN (subquery), the engine must represent the subquery's eligible values and test x against them. Large sets consume memory. Spill support can write an external representation to temporary storage, retaining enough structure to resolve exact membership. Disk-side indexing and filters can reduce expensive lookups; a probabilistic filter can reject impossible candidates, while possible candidates still require exact resolution.

This remains an exact IN predicate. It does not approximate away values to fit a memory cap. A spill threshold triggers a change in processing; it is not the whole query's maximum memory. Input buffers, lookup metadata and other operators still require headroom. Temporary storage capacity and I/O become part of the cost.

```sql
SELECT count()
FROM numbers(200000)
WHERE number IN (SELECT number*2 FROM numbers(100000))
SETTINGS max_bytes_before_external_set=0,
         max_threads=2,max_memory_usage=536870912;

SELECT count()
FROM numbers(200000)
WHERE number IN (SELECT number*2 FROM numbers(100000))
SETTINGS max_bytes_before_external_set=65536,
         max_threads=2,max_memory_usage=536870912;
```

Both answers are 100,000: the even integers from 0 through 199,998. The second query deliberately uses a tiny 64 KiB threshold to expose spilling on a bounded dataset. It is a lab value, not a production recommendation.

The observed run recorded SetsSpilledToDisk=1, ExternalSetWritePart=3 and ExternalSetCompressedBytes=402653. These are implementation/run-dependent diagnostic values; equality of results is the correctness invariant. Increasing spill I/O can slow a query even when it prevents memory exhaustion. Choose a threshold below the query memory cap, then measure actual memory and disk work. [Optional Set spill implementation](https://github.com/ClickHouse/ClickHouse/blob/875446283b0f988d5e86a93e7927cd1cd6071733/src/Interpreters/Set.cpp)

### Multiple LowCardinality grouping keys

Dictionary encoding turns repeated strings into dictionary references. A naive aggregation path can expand those references to full values before building group keys. Eligible modern serialized-key paths can use dictionary-backed values directly and reuse aggregate-state lookups for repeated key combinations. That can save expansion, hashing/serialization and repeated lookup work.

Correct grouping is by the logical values, not by unqualified dictionary numbers from unrelated parts. For example, code 0 might mean IN in one dictionary and US in another. The implementation must retain the appropriate dictionary identity/value semantics. Nullable wrappers and other plan requirements can force different representations.

```sql
SELECT region,channel,count(),sum(value)
FROM ch_modern.events
GROUP BY region,channel
ORDER BY region,channel;
```

The tested results are:

| Region | Channel | Rows | Value sum |
|---|---|---:|---:|
| IN | app | 33333 | 133334 |
| IN | web | 16667 | 66666 |
| US | app | 33333 | 166663 |
| US | web | 16667 | 83337 |

The rows total 100,000 and values total 450,000. To measure an implementation improvement across versions, load the same data with the same layout and settings into both versions and compare results, memory and timings. This one-version lab verifies behavior; it does not claim a measured cross-version speedup. [Optional Aggregator key-representation path](https://github.com/ClickHouse/ClickHouse/blob/875446283b0f988d5e86a93e7927cd1cd6071733/src/Interpreters/Aggregator.cpp)

### Top-K filtering for grouped results

Suppose the task is “the three most recent days, with a complete count and sum for each.” Once three qualifying date keys establish a boundary, an older date key cannot enter that final top three. Eligible dynamic filtering can avoid work for older ranges while still computing complete aggregates for the winning days.

This argument does **not** justify discarding rows for “the three days with the largest total revenue” merely because a partial sum is currently small. Unseen rows can change that ranking. Optimization must respect the ordering expression and aggregation semantics.

```sql
SELECT day,count(),sum(value)
FROM ch_modern.events
GROUP BY day ORDER BY day DESC LIMIT 3
SETTINGS enable_group_by_top_k_dynamic_filtering=0,
         use_query_cache=0,use_query_condition_cache=0;

SELECT day,count(),sum(value)
FROM ch_modern.events
GROUP BY day ORDER BY day DESC LIMIT 3
SETTINGS enable_group_by_top_k_dynamic_filtering=1,
         use_query_cache=0,use_query_condition_cache=0;
```

Both tested queries returned 2028-09-26, 2028-09-25 and 2028-09-24, each with count 100 and sum 450. Inspect the plan and the TopKGranulesSkippedByPrimaryKey profile event when evaluating actual pruning. The small lab did not establish a granule-skipping or latency benefit; another ordered-read optimization may already make the query cheap, and eligibility/scheduling/data size affect the observed path.

The important distinction is between **returning fewer groups** and **proving that upstream ranges can be excluded without affecting those groups**. LIMIT alone only states the former.

### Filtering strings while deserializing

A String filter can traditionally construct column values and then test them. A compatible scan path can test some predicates during deserialization and avoid copying values that fail. This saves work at a different stage from primary-index pruning or a query-result cache.

```sql
SELECT count() FROM ch_modern.events WHERE body LIKE '%car%'
SETTINGS apply_string_filters_during_scan=0,
         use_columns_cache=0,use_query_cache=0,use_query_condition_cache=0;

SELECT count() FROM ch_modern.events WHERE body LIKE '%car%'
SETTINGS apply_string_filters_during_scan=1,
         use_columns_cache=0,use_query_cache=0,use_query_condition_cache=0;
```

Both tested answers are 10,000. This demonstrates matching semantics under the two settings, not a measured speedup. A cached decoded column and a scan-time filter can change which stage does useful work; compare them deliberately rather than assuming their savings add independently. [Optional modern String serialization paths](https://github.com/ClickHouse/ClickHouse/blob/875446283b0f988d5e86a93e7927cd1cd6071733/src/DataTypes/Serializations/SerializationString.cpp)

### A setting that can change an answer

```sql
SELECT 7/2 SETTINGS sql_compatible_division_for_integers=0;
-- 3.5
SELECT 7/2 SETTINGS sql_compatible_division_for_integers=1;
-- 3
```

These results were both observed. The compatibility setting changes integer division semantics, so version/settings belong in a reproducible SQL lesson. When computing a required fractional ratio, choose explicit types appropriate to the result, such as toFloat64(numerator)/denominator for a floating ratio, or a deliberate Decimal operation for financial arithmetic. Decide zero-denominator behavior explicitly.

Use statement-local settings while learning so one experiment does not silently change every later query in the session. Inspect settings on the running service before enabling a feature. The source baseline is reproducible; future releases can alter maturity, defaults, cache layout or eligibility.

### Worked answers for the new mechanisms

**Can a columns-cache hit return an old query's final count?** The columns cache stores input column data; the query still evaluates its predicate/aggregation. A result cache has a different contract.

**Does external IN spilling permit approximate membership?** No. Filters can prune impossible disk candidates, but the final membership decision must remain exact.

**Why can faster LowCardinality grouping leave the result unchanged?** It changes key representation and lookup cost while preserving logical group identity.

**When is Top-K pruning valid for the example?** When the excluded date ranges cannot enter the ordered top three and all contributions needed for the selected groups are preserved.

**Why not promise a particular speedup?** Dataset layout, cache state, available parallelism, optimization eligibility and competing work determine the cost. The small lab checks results and selected mechanisms; workload-specific timing needs its own controlled measurement.

# Chapter 24 Capstone and two timed practice exams

**Goal:** solve unfamiliar tasks and verify the final persisted state within the time limit.

These are original practice tasks, not official exam questions or recalled exam content. Use a fresh database for each attempt, the clickhouse-client, and the solutions on this page after each attempt. For a strict exam rehearsal, follow the official permitted-resource rules above. Hide the solution checks until you finish. Allow 120 minutes: five to inspect, ninety to implement, twenty to verify, and five to review object names and submission requirements.

## Mock A Build an event analytics service

Use the six-row fixture, supplied as local CSV/TSV/Parquet files, plus the public CSV objects linked in Chapter 6. Use the shared fixture's schema and invariants as the task specification.

| Task | Required result | Points |
|---|---|---|
| 1 | Create a fresh database and typed events table with a tenant/time key | 8 |
| 2 | Import local CSV and prove the six-row invariants | 6 |
| 3 | Import the same data into separate TSV and Parquet targets | 8 |
| 4 | Import the cloud CSV objects into a separate target with an explicit transformation | 8 |
| 5 | Query purchase revenue per tenant/hour and exact users per tenant | 8 |
| 6 | Build and query the user-country dictionary from Chapter 9 | 8 |
| 7 | Create a nonaggregate purchase MV and correctly backfill it | 8 |
| 8 | Create an aggregate-state MV and read final averages correctly | 12 |
| 9 | Create a SummingMergeTree rollup of amount and event count | 8 |
| 10 | Define and materialize a user projection and set/minmax indexes | 10 |
| 11 | Implement the out-of-order replacing-upsert fixture | 8 |
| 12 | Implement the signed collapsing fixture and delete the refund from a copy | 8 |

Total: 100. Give full points only when the required object/result and its verification are correct. For a partially completed task, award half only if the core behavior is correct and the remaining gap is explicit. This scoring is for preparation, not a prediction of official weighting.

## Mock B Repair a flawed analytics design

Create fresh practice copies. For each problem, implement a corrected design and show a counterexample that the old reasoning would mishandle.

| Task | Problem to solve | Points |
|---|---|---|
| 1 | A changing attribute was placed in a replacing identity key | 8 |
| 2 | An ingestion cast loses subsecond timestamp precision | 8 |
| 3 | A CSV was loaded with the wrong header/format assumptions | 6 |
| 4 | Local and server-side file paths were confused | 6 |
| 5 | A report averages partial averages from unequal batches | 12 |
| 6 | An MV was created after data arrived and has no backfill | 10 |
| 7 | Two backfill runs doubled an additive target | 10 |
| 8 | A dictionary's missing-key behavior changes a report population | 6 |
| 9 | A set index's local cardinality makes it ineffective | 8 |
| 10 | A projection exists but old parts have not been materialized | 8 |
| 11 | A state update omits the old-state cancellation event | 10 |
| 12 | A delete job reports acceptance as proof of physical erasure | 8 |

Total: 100. Solutions must preserve the intended business meaning. Changing ALL to ANY solely to hide duplicates, or changing exact distinct to approximate without a requirement change, is not a correct repair.

## Solution checks and reasoning

For Mock A: local copies have count 6, exact event IDs 6, and amount 95.00. Purchase-only output totals 100.00. Dictionary lookup preserves six rows. The five hourly groups and their averages are listed in Chapter 11. Summing rollups must reconcile to six events and 95.00 across all groups even before merges. Projection/index work is checked through definitions, materialization status, and plan evidence; a tiny dataset is not required to show a speedup. Replacing returns balance 25 at version 3. Collapsing returns active count 1 and balance 25. The deleted-copy result is count 5 and amount 100.00. The cloud fixture has a documented count of 18; compare its current source total with the transformed target total.

For Mock B: stabilize the identity key; retain required timestamp precision; fix file format/header interpretation and file location; merge sum/count or avg states; perform a controlled nonoverlapping backfill; rebuild the duplicate additive target from authoritative rows; define missing-key behavior explicitly; choose an index from within-block distribution; materialize existing data; produce the matching negative old state; and report visibility, completion, and physical reclamation separately.

## Capstone architecture defense

After both mocks, design a multi-tenant event service with a raw source, a current-state table, an hourly aggregate, a dictionary, and a retention policy. State the grain and identity of every table. Explain retries, late data, corrected data, backfill, shard choice, replica freshness, and recovery. Trace one write and one read through the source routes.

You are ready to book when you meet the target on two fresh attempts, can locate syntax quickly in the permitted documentation, and can explain every failed assumption without relying on memorized query text. If you miss the target, repeat the failed topic with a new dataset before retaking a full mock.

## Worked mock solutions, entirely within this page

These solution routes refer to chapters in this same page. Copy the complete SQL there into a fresh practice database; replace every ch_cert qualifier consistently with your attempt database. Do not rerun an additive backfill over a target already populated by that backfill. SQL object names and exact output are part of the task.

### Mock A answer route

| Task | Complete implementation location | Final verification |
|---|---|---|
| 1 | Shared sandbox DDL and Chapter 3 type lesson | SHOW CREATE TABLE; tenant/time identity and Decimal amount |
| 2 | Chapter 6 CSV export/import commands | count 6, distinct IDs 6, amount 95 |
| 3 | Chapter 6 TSV/Parquet commands | Both targets equal all six source rows |
| 4 | Chapter 6 public-object INSERT SELECT | 18 documented source rows; transformed total equals current source |
| 5 | SQL immediately below | Purchases 20,30,50 in the three tenant/hour groups; users 2 per tenant |
| 6 | Chapter 9 users_dim, file, dictionary DDL and lookups | 11→IN; missing key→UNKNOWN; six event lookups |
| 7 | Chapter 10 purchases target, MV and one-time paused backfill | IDs 2,3,5; amount 100 |
| 8 | Chapter 11 hourly_state example and split-batch solution | Five groups; countMerge/avgMerge results match raw aggregation |
| 9 | Chapter 11 full hourly_sums solution | Sum of counts 6; sum of amounts 95 |
| 10 | Chapter 12 ALTER definitions/materialization and EXPLAIN | Definitions exist; materialization completed; plan inspected |
| 11 | Chapter 13 replacing fixture and argMax solution | Version 3, balance 25 |
| 12 | Chapters 14–15 signed fixture and copy deletion | Signed count 1/balance 25; deleted copy count 5/amount 100 |

```sql
SELECT tenant_id,toStartOfHour(event_time) AS hour,
       sum(amount) AS revenue
FROM ch_cert.events WHERE event_type = 'purchase'
GROUP BY tenant_id,hour ORDER BY tenant_id,hour;
-- tenant 1, Jan 1 00:00, 20
-- tenant 1, Jan 1 01:00, 30
-- tenant 2, Jan 1 01:00, 50

SELECT tenant_id,uniqExact(user_id)
FROM ch_cert.events GROUP BY tenant_id ORDER BY tenant_id;
-- 1,2 and 2,2

SELECT event_id,
       dictGetOrDefault('ch_cert.users_dict','country',
                        user_id,'UNKNOWN') AS country
FROM ch_cert.events ORDER BY event_id;
-- 1 IN; 2 IN; 3 IN; 4 US; 5 GB; 6 US.
```

For full small-fixture equality, compare the ordered rows or GROUP BY all seven columns and compare each multiplicity. Count and sum alone can match even when two wrong rows cancel each other's numerical differences.

### Mock B counterexamples and repairs

1. **Mutable replacing key:** ORDER BY (account_id,balance) retains both 10 and 25 because they are distinct keys. Create a fresh table with stable account identity, reload authoritative versions, and query FINAL or the Chapter 13 argMax solution. The expected latest result is 25, not two balances.

2. **Lost milliseconds:** toDateTime('2026-01-01 00:00:00') cannot preserve .123. Define DateTime64(3,'UTC') and parse the original string directly with toDateTime64('2026-01-01 00:00:00.123',3,'UTC'). Once a prior cast discarded the fraction, casting that reduced value back cannot recover it.

3. **CSV headers:** a first row tenant_id,event_id,... is metadata in CSVWithNames, not an event. Export/import with matching format as in Chapter 6. A wrong header interpretation can reject numeric parsing or import names as String data; verify rows and types, not only command success.

4. **Wrong file machine:** FROM INFILE and INTO OUTFILE in clickhouse-client refer to client files. file() and FILE dictionary sources refer to server-accessible files. Use the exact Chapter 6 client path flow or Chapter 9 server path flow.

5. **Average of averages:** batches [10,20,30] and [100] produce means 20 and 100. Their unweighted average is 60; their combined average is 40. Run the Chapter 8 avgState/avgMerge solution or Chapter 18 sum/count solution.

6. **Missing historical MV data:** creating an incremental MV does not replay earlier source rows. Pause the practice producer, create the target and MV, backfill historical rows exactly once, verify and resume. Chapter 10 supplies the complete statements.

7. **Repeated additive backfill:** two runs turn six contributions into twelve and amount 95 into 190. Build a fresh target from authoritative rows with one controlled backfill and a correct future-write boundary. Do not try to repair arbitrary duplicated aggregates by dividing by two; some rows may not have been duplicated.

8. **Missing dictionary key:** user 999 is absent. An INNER JOIN can drop its event; an unexamined default can misclassify it. Use dictGetOrDefault with an explicit UNKNOWN value, or preserve unmatched rows through a deliberate LEFT JOIN policy. Report unknowns separately if required.

9. **Unhelpful set index:** set(2) cannot retain a complete set for a summarized block with three or more distinct values and becomes nonselective for that block. Choose the bound and indexed expression from local block distribution, not whole-table distinct count alone. Compare actual selected granules.

10. **Old projection parts missing:** ADD PROJECTION defines future behavior; MATERIALIZE PROJECTION requests existing-part work. Check mutation state, then EXPLAIN. A completed projection still need not be chosen if the optimizer estimates another path is preferable.

11. **Missing cancellation:** +10,+25 gives count 2 and sum 35. Add the valid −10 event for the old state to obtain count 1 and sum 25. Repeating +25 or using FINAL cannot invent that missing history.

12. **Deletion overclaim:** separate successful submission, reader visibility, mutation completion on the required replicas, and removal from active/inactive parts/backups. Chapter 15 gives the status queries and expected copy result. Report only the boundary actually checked.

### Capstone model answer

**Raw events:** one immutable event per tenant/event identity, with event time for analysis and a separate ingestion sequence for backfill boundaries. Store raw inputs needed to replay derived data. Choose partitioning for lifecycle management and sorting for common tenant/time reads.

**Current state:** one logical row per stable entity identity, versioned with a deterministic source ordering and explicit deletion representation. Use ReplacingMergeTree plus correct logical reads or a history table with argMax. Avoid deriving additive totals from unfiltered physical versions.

**Hourly metrics:** keep count/sum and mergeable avg/distinct states at the explicitly documented tenant/hour grain. A correction to a past source row requires a valid compensating design or rebuilding affected derived ranges. Incremental MVs do not automatically retract old contributions.

**Dimensions:** dictionary lookup with an explicit unknown-key policy, refresh contract and source availability expectation. Historical reports may need event-time dimension snapshots rather than today's country value.

**Operations:** batch ingestion, stable retry identities, bounded deduplication assumptions, queue/replica monitoring, retention covering derived copies, and demonstrated backup restoration. A tenant sharding key is a starting choice only after measuring skew. Read-after-write requirements determine routing and consistency settings.

**Trace:** client batch → parse/type conversion → MV insert processing and local storage write → published parts → replication/delivery work where configured. Read → semantic analysis → plan/pruning → local/remote part ranges → column reads → filters/aggregate states → global merge/finalization → client formatting. Each arrow has a different failure and acknowledgment boundary.

For each mock, maintain an error log with task, wrong assumption, corrected SQL, observed result and the invariant that would have caught the error. Reattempt weak tasks with changed data so success demonstrates understanding rather than memorization.

# Chapter 25 Choosing a MergeTree engine

**Study in Week 4, alongside Chapters 11, 13 and 14.** By the end, you should be able to turn a workload into a sorting key, a merge rule and a query that returns the intended result even when several parts are still active.

## Start with what one row means

| Engine | What equal sorting keys mean | Pick it for |
|---|---|---|
| MergeTree | Keep every row during an ordinary merge | Raw events and audit history |
| ReplacingMergeTree | Keep one row, using the largest version when configured | Latest complete snapshot per entity |
| CoalescingMergeTree | Keep the most recent non-NULL value per participating column | Sparse updates where NULL means no new value |
| SummingMergeTree | Add designated numeric measures | Additive counters with a defined grain |
| AggregatingMergeTree | Combine intermediate aggregate states | Averages, distinct counts and other rollups that need more than one scalar |
| CollapsingMergeTree | Apply the ordered state and cancellation rule using a sign column | Changes from a producer that can retract old states in order |
| VersionedCollapsingMergeTree | Pair opposite signs for the same key and version | Retractions whose state and cancellation can arrive out of order |
| GraphiteMergeTree | Apply configured metric rollup and precision rules during merges | Graphite retention and downsampling |

Choose replication separately. Replicated variants coordinate copies of parts through Keeper. ClickHouse Cloud's shared variants use shared storage and coordinated metadata. These choices address where bytes live and how replicas discover parts, while the base engine determines how rows consolidate.

## How this works inside a part merge

An insert writes a sorted part. A background merge reads sorted streams from selected parts in the same partition, applies the variant's rule, and writes a successor part. For replacing, coalescing, summing and aggregating, the full `ORDER BY` tuple defines which rows can combine. The sparse `PRIMARY KEY` can be a shorter prefix and serves pruning. For example, `PRIMARY KEY tenant ORDER BY (tenant, order_id)` does not combine two different orders for one tenant.

Think through these inputs: one part holds `(id=7, version=1, value=10)` and another holds `(7,2,25)`. Ordinary MergeTree writes both rows into the new part. ReplacingMergeTree with `ORDER BY id` writes the winning version. With `ORDER BY (id, version)`, the versions have different sorting keys and both survive. Partitioning by a changing field can also strand versions in separate partitions because background merges stay within a partition.

`SELECT ... FINAL` applies supported merge rules to the query's input without rewriting parts. It can have query cost, and partition-related settings affect its scope. Use explicit aggregation where the answer naturally combines contributions across parts. Use `system.parts` to inspect physical state and `SHOW CREATE TABLE` to inspect the engine and keys.

In the pinned implementation, `MergePartsStep` adds a transform selected by the table's merge mode. Ordinary mode adds `MergingSortedTransform` to interleave the sorted streams. Replacing mode adds `ReplacingSortedTransform` and passes the version and deletion columns from the engine definition. Graphite mode passes the rollup configuration and merge time to `GraphiteRollupSortedTransform`, which explains why the age used for downsampling is evaluated during the merge. [MergeTask implementation](https://github.com/ClickHouse/ClickHouse/blob/875446283b0f988d5e86a93e7927cd1cd6071733/src/Storages/MergeTree/MergeTask.cpp#L2981-L3041) · [MergeTree family reference](https://clickhouse.com/docs/engines/table-engines/mergetree-family)

## Seven small runnable comparisons

Run these blocks in order in a fresh, isolated ClickHouse 26.10.10.3 sandbox. The first block creates the lab database, and the others use fully qualified names. Each example inserts separate batches so the query can be correct whether or not background merging has occurred. Results below are in the same column order as each query.

### MergeTree retains raw history

Use an event identifier as the sorting key here to show that two rows with the same key still survive.

```sql
CREATE DATABASE ch_engine_lab;
CREATE TABLE ch_engine_lab.raw (id UInt64, amount Int64)
ENGINE = MergeTree ORDER BY id;
INSERT INTO ch_engine_lab.raw VALUES (7, 10);
INSERT INTO ch_engine_lab.raw VALUES (7, 25);
SELECT id, amount FROM ch_engine_lab.raw ORDER BY id, amount;
```

Expected rows are `(7,10)` and `(7,25)`. If an application retries a logical event, it needs a separate idempotency strategy. The sorting key does not enforce uniqueness.

### ReplacingMergeTree keeps a complete version

```sql
CREATE TABLE ch_engine_lab.snapshot (id UInt64, version UInt64, balance Int64)
ENGINE = ReplacingMergeTree(version) ORDER BY id;
INSERT INTO ch_engine_lab.snapshot VALUES (7, 2, 25);
INSERT INTO ch_engine_lab.snapshot VALUES (7, 1, 10);
SELECT id, version, balance FROM ch_engine_lab.snapshot FINAL;
```

Expected row is `(7,2,25)`. Version 1 arrives later and still loses. Supply increasing, unambiguous versions per entity. Chapter 13 covers tombstones and the effect of filtering them before choosing the current row.

### CoalescingMergeTree combines sparse attributes

```sql
CREATE TABLE ch_engine_lab.device (
    id UInt64,
    battery Nullable(UInt8),
    firmware Nullable(String)
)
ENGINE = CoalescingMergeTree ORDER BY id;
INSERT INTO ch_engine_lab.device VALUES (7, 90, NULL);
INSERT INTO ch_engine_lab.device VALUES (7, NULL, 'v2');
INSERT INTO ch_engine_lab.device VALUES (7, 85, NULL);
SELECT id, battery, firmware FROM ch_engine_lab.device FINAL;
```

Expected row is `(7,85,'v2')`. Each nullable attribute retains its newest supplied value according to the engine's part and row ordering. This DDL provides no business timestamp for resolving late arrivals. In this model NULL means “leave the previous value in place.” If the producer needs to explicitly clear a value, use a data model that represents clearing separately, such as a versioned full snapshot. [CoalescingMergeTree reference](https://clickhouse.com/docs/engines/table-engines/mergetree-family/coalescingmergetree)

### SummingMergeTree folds additive deltas

```sql
CREATE TABLE ch_engine_lab.counter (id UInt64, hits Int64)
ENGINE = SummingMergeTree(hits) ORDER BY id;
INSERT INTO ch_engine_lab.counter VALUES (7, 3);
INSERT INTO ch_engine_lab.counter VALUES (7, 5);
SELECT id, sum(hits) FROM ch_engine_lab.counter GROUP BY id;
```

Expected row is `(7,8)`. The same total can be stored as two rows or one. Declare which measures to sum and keep grouping in the query because multiple parts can still contain contributions for the same key. Retries can double-count a delta.

### AggregatingMergeTree keeps enough information to merge an average

```sql
CREATE TABLE ch_engine_lab.latency (
    id UInt64,
    mean_state AggregateFunction(avg, UInt64)
)
ENGINE = AggregatingMergeTree ORDER BY id;
INSERT INTO ch_engine_lab.latency
SELECT toUInt64(7), avgState(number * 20 + 10) FROM numbers(2);
INSERT INTO ch_engine_lab.latency
SELECT toUInt64(7), avgState(toUInt64(80));
SELECT id, avgMerge(mean_state) FROM ch_engine_lab.latency GROUP BY id;
```

Expected row is `(7,40)`. The first batch has values 10 and 30, giving sum 40 and count 2. The second has sum 80 and count 1. Combining states gives 120 divided by 3. Averaging the batch averages would give 50. Chapter 11 also shows how a materialized view can write the states from inserted blocks.

### CollapsingMergeTree retracts an old state

```sql
CREATE TABLE ch_engine_lab.signed_order (id UInt64, balance Int64, sign Int8)
ENGINE = CollapsingMergeTree(sign) ORDER BY id;
INSERT INTO ch_engine_lab.signed_order VALUES (7, 10, 1);
INSERT INTO ch_engine_lab.signed_order VALUES (7, 10, -1), (7, 25, 1);
SELECT id, sum(sign) AS active, sum(balance * sign) AS total
FROM ch_engine_lab.signed_order GROUP BY id HAVING active > 0;
```

Expected row is `(7,1,25)`. The producer copies the old amount into the cancellation, so the arithmetic is `10 - 10 + 25`. This pattern assumes a valid, ordered history of states and cancellations. An incorrect cancellation payload can make signed sums wrong even if the physical rows eventually collapse.

### VersionedCollapsingMergeTree allows reordered pairs

```sql
CREATE TABLE ch_engine_lab.versioned_order (
    id UInt64, version UInt64, balance Int64, sign Int8
)
ENGINE = VersionedCollapsingMergeTree(sign, version) ORDER BY id;
INSERT INTO ch_engine_lab.versioned_order VALUES (7, 1, 10, -1);
INSERT INTO ch_engine_lab.versioned_order VALUES (7, 2, 25, 1);
INSERT INTO ch_engine_lab.versioned_order VALUES (7, 1, 10, 1);
SELECT id, version, balance, sign FROM ch_engine_lab.versioned_order FINAL;
```

Expected row is `(7,2,25,1)`. The opposite signs at version 1 pair even though the cancellation arrived first. Version 2 has no matching cancellation. Each old version still needs its own retraction, and an incomplete history can give intermediate results. [VersionedCollapsingMergeTree reference](https://clickhouse.com/docs/engines/table-engines/mergetree-family/versionedcollapsingmergetree)

## GraphiteMergeTree and deployment examples

**GraphiteMergeTree.** In a disposable ClickHouse server, install the following fragment in its server `config.d` and load it before creating the table. Both rules use UTC-aligned bucket widths in the example. Points at least one hour old are eligible for one-minute precision, and younger points use one-second precision.

```xml
<clickhouse>
    <engine_lab_graphite>
        <version_column_name>Version</version_column_name>
        <default>
            <function>max</function>
            <retention><age>3600</age><precision>60</precision></retention>
            <retention><age>0</age><precision>1</precision></retention>
        </default>
    </engine_lab_graphite>
</clickhouse>
```

```sql
CREATE TABLE ch_engine_lab.graphite (
    Path String, Time DateTime('UTC'), Value Float64, Version UInt64
)
ENGINE = GraphiteMergeTree('engine_lab_graphite') ORDER BY (Path, Time);
INSERT INTO ch_engine_lab.graphite VALUES ('app.queue', '2020-01-01 00:00:05', 2, 1);
INSERT INTO ch_engine_lab.graphite VALUES ('app.queue', '2020-01-01 00:00:45', 8, 1);
OPTIMIZE TABLE ch_engine_lab.graphite FINAL;
SELECT Path, Time, Value FROM ch_engine_lab.graphite ORDER BY Path, Time;
```

After a merge applies the policy, expect one point for `app.queue` at `2020-01-01 00:00:00` with value 8. For duplicate samples of the same metric and exact timestamp, the version chooses the winning point before rollup. The rollup loses the original five-second and forty-five-second details. The forced merge is for this tiny lab. [GraphiteMergeTree reference](https://clickhouse.com/docs/engines/table-engines/mergetree-family/graphitemergetree)

**Replicated variant.** Use two self-managed sandbox replicas in one shard with Keeper configured and the lab database present on both. Create the table on the first replica. Repeat the same DDL on the second using `'replica_b'` in place of `'replica_a'`. The Keeper path identifies the shared replication group, while the replica name identifies the server's membership within that group.

```sql
CREATE TABLE ch_engine_lab.rep_snapshot (id UInt64, version UInt64, balance Int64)
ENGINE = ReplicatedReplacingMergeTree(
    '/clickhouse/tables/engine_lab/rep_snapshot', 'replica_a', version
) ORDER BY id;
```

On the first replica, insert both versions.

```sql
INSERT INTO ch_engine_lab.rep_snapshot VALUES (7, 1, 10);
INSERT INTO ch_engine_lab.rep_snapshot VALUES (7, 2, 25);
```

On the second replica, wait for replication before checking the result. The expected row is `(7,2,25)`. Chapter 19 explains queue inspection and consistency.

```sql
SYSTEM SYNC REPLICA ch_engine_lab.rep_snapshot;
SELECT id, version, balance FROM ch_engine_lab.rep_snapshot FINAL;
```

[Replicated MergeTree reference](https://clickhouse.com/docs/engines/table-engines/mergetree-family/replication)

**Shared variant.** In a ClickHouse Cloud service that supports SharedMergeTree, run the snapshot lab and inspect `SHOW CREATE TABLE ch_engine_lab.snapshot`. Expect the corresponding shared engine, SharedReplacingMergeTree, and the same version-2 result. Compute replicas use shared part storage and coordinate visibility through Keeper. Chapter 20 explains the shared storage read path. [SharedMergeTree reference](https://clickhouse.com/docs/cloud/reference/shared-merge-tree)

## Exam-style design check

An order stream sends complete snapshots with upstream version numbers, and a device stream sends sparse fields where NULL means absent. A dashboard needs hourly hit totals and true mean latency. Choose four engines and explain how the dashboard reads them before background merges finish.

**Worked answer.** Use ReplacingMergeTree with order ID as the sorting key and the upstream version as the engine parameter. Read the current order with `FINAL`. For devices, use CoalescingMergeTree with device ID as the key and nullable attributes, then read with `FINAL`. Use SummingMergeTree for hit deltas and query with `GROUP BY hour` and `sum(hits)`. Use AggregatingMergeTree for latency states and query with `GROUP BY hour` and `avgMerge(mean_state)`. Preserve raw events separately when the original history must remain queryable.

# Specialist internals explained in place

These topics extend the certification core. The purpose is to understand the mechanism, failure boundary and design tradeoff, rather than memorize every connector setting.

## Streaming ingestion, queues and CDC

A Kafka-like source tracks a position in an ordered partition. Reading a message, writing a ClickHouse part and committing a source offset are distinct events. If the destination write succeeds but offset commit is lost, replay can duplicate data unless the ingestion design handles it. Committing the offset too early can instead lose data after a failed destination write. An end-to-end exactly-once claim needs a concrete protocol spanning these boundaries, not merely a consumer setting.

An S3Queue-like source enumerates eligible objects and tracks processing state. Object identity, ordering mode, retries and coordination determine whether a restarted consumer reprocesses an object. A filename convention alone is not a durable transaction.

CDC captures source inserts/updates/deletes, often beginning with a snapshot and then continuing from a log position. The difficult handover is ensuring snapshot and log coverage have neither gaps nor unintended duplicates. Preserve a stable source key, source ordering/version and deletion representation. ReplacingMergeTree can represent latest state, but the Chapter 13 rules still apply: raw versions and downstream additive views require care.

**Exercise answer:** a source update from balance 10 to 25 can become a new versioned full row, or a valid −10/+25 signed pair. Choose one contract deliberately. A retry must not silently turn one logical update into two additive contributions.

## External engines, table functions and data lakes

A table function creates a query-time relation; an external table engine supplies a persistent ClickHouse table definition backed by another system. Both must translate schema, query operations and failures across a boundary. Predicate/column pushdown can reduce transferred data when supported. If pushdown is absent, a query that returns ten rows can still fetch millions remotely.

Parquet is a columnar file format with its own metadata and row groups. It is not a complete multi-file transaction/catalog system. A lake table format can additionally describe snapshots, manifests, schemas, partition evolution and deletes over many objects. A catalog resolves table names and metadata locations. Correct reads require the reader to interpret the relevant snapshot and deletion semantics; globbing arbitrary Parquet files is not equivalent.

**Exercise answer:** when a lake snapshot stops referencing a file, an engine reading through snapshot metadata can exclude it while a raw wildcard file query may still read it. Identify whether you queried the logical table or a collection of files before comparing totals.

## More storage engines and MergeTree variants

For a side-by-side comparison with complete examples, see [Chapter 25](#chapter-25-choosing-a-mergetree-engine).

MergeTree supplies sorted-part storage and background merging. Replacing chooses surviving row versions; Summing combines designated additive columns; Aggregating merges aggregate states; Collapsing cancels signed histories. Each changes merge semantics while retaining much of the common storage framework.

GraphiteMergeTree supports configured retention/rollup patterns for Graphite-style time series. Specialized variants must be selected from the required logical consolidation rule, not merely because their name sounds faster. Memory-style engines serve different durability needs from MergeTree. A Distributed engine routes work; it is not a substitute for choosing the underlying storage engine.

**Exercise answer:** a latest account balance, an hourly sum, a distinct-user state and a raw event history have different grains and consolidation rules. One table engine cannot be assumed to make all four meanings correct automatically.

## UDFs, formats and extension boundaries

A SQL UDF composes SQL expressions under a named function. It is different from adding a built-in C++ function or executing an external process. Executable UDFs introduce process startup, input/output serialization, timeout and deployment boundaries. Their available binaries, permissions and resource limits must be managed as part of the service.

A format implementation translates between byte representation and typed columns. It must handle malformed input, schema mismatch, escaping, missing values and resource bounds. An error-tolerant setting can change which rows are accepted; record rejected-row behavior when proving ingestion completeness.

**Exercise answer:** if a format skips malformed rows, successful INSERT does not prove every input record was stored. Reconcile source count, accepted count and rejected count under the actual settings.

## Network protocol and result flow

The native client protocol sends typed data and control information over a connection. A request may be followed by progress, result blocks, exceptions and completion information. HTTP uses an HTTP request/response boundary and selected data formats. TCP connection success proves transport reachability, not SQL authorization or query completion.

Compression reduces transferred bytes at a CPU cost. A client that reads results slowly can create output backpressure. A disconnected client does not by itself prove that a previously submitted insert was rolled back. Parameter binding, transport encryption and correct endpoint configuration are independent concerns.

**Exercise answer:** diagnose “client timed out” by separating connection/authentication, request submission, server execution, write commitment and response delivery. The last observed message identifies a boundary, not the complete outcome.

## CPU, allocators, SIMD and compilation

Column batches improve spatial locality: a loop can consume adjacent values without loading unrelated row attributes. SIMD executes suitable operations over several lanes per instruction, but branches, variable-length strings and unsupported types can require other paths. A vectorized engine can still have scalar inner loops.

Hash-table specialization can exploit known key widths or layouts. Arenas amortize many small allocations and simplify bulk cleanup, but memory remains live until the relevant arena/state is released. Copy-on-write avoids unnecessary copies when data is shared, at the cost of copying when mutation is needed. Runtime compilation can specialize some expressions, but compilation cost must be justified by repeated work.

**Exercise answer:** a faster arithmetic loop will not materially fix a query dominated by remote I/O or a huge join result. Measure the bottleneck and state size before choosing a low-level optimization.

## Geospatial calculations

Coordinates need a declared meaning: longitude/latitude, projected coordinates, units and coordinate reference system. Euclidean distance in raw degrees is not a globally meaningful distance in meters. Spherical-distance functions and planar geometry predicates solve different problems. Polygon boundary conventions and invalid geometries can change answers.

**Exercise answer:** test a known same-point distance of zero, a simple nearby pair with expected scale, and boundary cases before using a geospatial predicate for a business decision. Indexing or prefiltering can reduce candidates, but the final geometric predicate defines correctness.

The same five-question reasoning pattern applies to every specialist subsystem. A broad architecture model helps locate future details; it does not justify claiming uninspected code paths or untested deployment guarantees.

Optional provenance: [ClickHouse Kafka ingestion and delivery semantics](https://github.com/ClickHouse/clickhouse-docs/blob/main/docs/integrations/data-ingestion/kafka/kafka-table-engine.md), [Apache Iceberg snapshot/table specification](https://iceberg.apache.org/spec/), and [ClickHouse executable UDF architecture](https://clickhouse.com/blog/executable-udfs-clickhouse-cloud-beta).

# Validation results and how to reproduce the checks

**Validated on 23 November 2026 using ClickHouse 26.10.10.3 on Linux aarch64.** The SQL engine ran through clickhouse-local in an isolated container with no external network access, one CPU and a 2 GiB memory limit. Persistent paths inside that temporary container allowed table reopening across engine invocations. This validates real parsing, storage, reads and the exercised background work; it is not a multi-node server or Cloud deployment test.

| Area | Executed check | Observed result |
|---|---|---|
| Existing course SQL | 49 core SQL blocks, with 24 exact expected-result checks | All selected blocks executed successfully; all 24 checks passed |
| Fixture and local file formats | CSVWithNames, TSV and Parquet export/import and reconciliation | Each copy: 6 rows, 6 distinct event IDs, amount 95.00 |
| Dictionary | Local FILE source, existing and missing key | IN and UNKNOWN; the absolute source path was adapted to the container |
| Materialized views | Purchase filter, hourly states, sums and unequal-batch average | Purchase amount 100; five hourly groups; merged mean 40 |
| Versioned/signed changes | Replacing, argMax tombstones, Collapsing and VersionedCollapsing | Latest balance 25; canceled history gives signed balance 25 |
| Delete and mutation | Lightweight delete and synchronous classic update | Original copy checks 5/100 and 6/100; storage fixture checks 7/34 and 8/133 |
| Indexes and projection | Explicit materialization completion plus projection-part inspection | Materialization tasks done; by_user projection contains 100000 rows |
| Storage bytes | Decode primary keys, mark positions, sizes/null maps, Decimal data and frame header | Nine explicit layout assertions passed |
| Merge lifecycle | Two small parts merged into one; old parts inspected | Two inactive inputs and one active replacement; 8 rows/ID sum 36 |
| Modern cache | Off, first-on, repeated-on with equal answers | Result 10000; observed 13 misses followed by 13 hits |
| External membership set | In-memory and forced-spill queries | Both 100000; spill event and three written parts observed |
| Newer query behavior | LowCardinality grouping, grouped Top-K comparison, scan-time String filtering, integer-division settings | Listed results reproduced; no cross-version speedup claimed |

The storage part's raw files were inspected read-only. The byte diagrams and decoded values in Chapter 4 come from that run, not an imagined directory. File names and byte sizes remain conditional on the shown version/schema/settings.

**Chapter 25 validation, 9 December 2026.** The seven standalone engine comparisons returned the stated rows on ClickHouse 26.10.10.3 using clickhouse-local on Linux ARM64. A disposable server on the same version loaded the Graphite XML and returned one minute bucket with value 8 after the merge. The ReplicatedReplacingMergeTree and SharedReplacingMergeTree deployment examples were checked against official documentation. Their multi-replica and Cloud behavior was not exercised in this run.

## Checks that still require the corresponding deployment

Cloud-object ingestion needs reachable source objects and service/network permissions. Replication, Keeper quorum and failure drills need a provisioned multi-node cluster. Effective RBAC/row-policy enforcement needs separate authenticated principals. Backup restoration needs an approved configured backup destination. Power-loss and corruption recovery require controlled fault-injection tests. These were not runtime-tested in this isolated local-engine run.

The page provides the explanations and SQL/scenarios for learning those boundaries. It does not label conceptual exercises as executed operational tests. The public S3 object count must be reconciled against its live source at execution time.

## Repeat the validation without leaving the page

1. Record SELECT version() and create the shared sandbox in a fresh database. Keep the original six-row table unchanged.

2. Follow the chapter setup before its dependent SELECTs. The first dictionary lookup is an illustration; run it after that chapter's complete dictionary-creation block.

3. Run the local-format exports before imports and use the same client/server path distinction taught in Chapter 6. A server FILE dictionary uses the actual absolute file path for that deployment.

4. Execute each additive backfill once. On a rerun, use a fresh database; do not append the same history twice to an existing additive target.

5. After ADD INDEX/PROJECTION, wait for materialization to complete before evaluating the populated representation. For a disposable local lab, a statement-local mutations_sync=1 on the materialization request makes this boundary explicit.

6. Compare the expected outputs on this page. For small tables, compare complete ordered rows or grouped row multiplicities in addition to totals.

7. Run the Chapter 4 physical-storage fixture, then the Chapter 15 copy mutations and Chapter 23 modern fixture. Those sections include their complete data, commands, answers and explanations.

8. Record a failed invariant with the actual version, settings, query and output. A missing privilege, unavailable experimental setting or pending background operation is a different diagnosis from wrong SQL semantics.

The retained historical source is 25.8.1.5101 LTS; the modern source is [26.10.10.3 at commit 875446283b0f988d5e86a93e7927cd1cd6071733](https://github.com/ClickHouse/ClickHouse/tree/875446283b0f988d5e86a93e7927cd1cd6071733). The tested container image was pinned to digest sha256:b0784219f1821b8a9918732b8e6728dbed9246e13949c46e40d7c2a084d9ef9d. Reproducing this lesson uses that identified baseline; choosing a deployment version is a separate operational decision.

# Internals coverage map and study checklist

This map makes the curriculum's scope visible. “Covered” means a lecture plus an exercise or source route, not a claim that every implementation branch has been audited.

| Subsystem | Chapters | Explain without notes |
|---|---|---|
| Client, protocols, serialization boundaries | 1, 6, 16 | Client vs server files; typed input and output |
| Column layout, vectors, copy-on-write, types | 2, 3, 22 | Type meaning vs physical representation |
| Part files, serialization, marks, granules, codecs, merges and recovery | 4, 5, 15 | Decode the observed files and trace a read to its frame offsets |
| Insert batching, async queues and retries | 6, 19 | Acknowledgment and deduplication boundaries |
| Expressions, arrays, time, windows | 7, 16 | Population and row-count changes |
| Hash tables, arenas, aggregate states and spilling | 8, 11, 17, 22 | State lifecycle and memory growth |
| Dictionaries and join algorithms | 9, 17 | Freshness, multiplicity and memory |
| Incremental/refreshable views and backfill | 10, 11 | Insert triggers vs recomputation |
| Projections and skipping indexes | 5, 12, 23 | Summary pruning vs alternate storage |
| Replacing and collapsing algorithms | 13, 14 | Correct reads before background merges |
| Mutations, masks, TTL and patch parts | 15, 23 | Visibility vs physical data removal |
| Parser, analyzer, planner, optimization | 16, 22 | SQL-to-plan responsibility boundaries |
| Processor ports, scheduling and parallelism | 2, 16, 23 | Readiness, backpressure and work |
| Caches, resource limits and diagnostics | 17, 20, 23 | What is cached and what a metric proves |
| Sharding, remote execution and distributed DDL | 18 | Data placement vs query routing |
| Replication, Keeper, sessions, Raft and quorum | 19 | Data-plane vs coordination guarantees |
| Disks, object storage and Cloud separation | 20 | Compute, durable bytes and metadata |
| Access control and transaction boundaries | 21 | Which principal and which atomicity scope |
| Backup, restore and upgrades | 21 | Recovery proof and version compatibility |
| JSON, text/vector search and new optimizations | 23 | Data layout, recall and version gates |
| Extensibility, regression and performance tests | 22 | Behavior evidence vs performance evidence |

The Specialist internals section above supplies in-page lessons on streaming ingestion and CDC, external engines and data lakes, storage variants, UDFs and formats, protocols, CPU/allocator behavior and geospatial reasoning. These extend the exam core; exhaustive connector configuration and every hardware-specific implementation branch remain outside this course's scope.

- [ ] I can implement every row in the official-objective mapping.

- [ ] I can explain all six fixture invariants and the derived results.

- [ ] I can distinguish a row, column, block/chunk, granule, mark, part, partition, shard, and replica.

- [ ] I can verify results before measuring speed.

- [ ] I can trace one query and one insert into the pinned source.

- [ ] I can explain the newer-feature differences on my running version.

- [ ] I have completed two timed mocks and revisited every error.

# Reference shelf

Optional provenance and further investigation. You do not need these links to understand the lessons or their worked answers; the page contains the teaching material. Official rules can change, so verify them when booking.

| Purpose | Reference |
|---|---|
| Current scope and rules | [ClickHouse Certified Developer](https://clickhouse.com/learn/certification) |
| Official course route | [ClickHouse training](https://clickhouse.com/learn) |
| Client operation | [ClickHouse Client](https://clickhouse.com/docs/concepts/features/interfaces/client) |
| Architecture | [Architecture overview](https://clickhouse.com/docs/development/architecture) |
| SQL-to-runtime walkthrough | [Understanding query execution](https://clickhouse.com/docs/guides/developer/understanding-query-execution-with-the-analyzer) |
| MergeTree behavior | [MergeTree family](https://clickhouse.com/docs/engines/table-engines/mergetree-family/mergetree) |
| Aggregation | [Aggregate combinators](https://clickhouse.com/docs/sql-reference/aggregate-functions/combinators) |
| Materialized views | [Incremental views](https://clickhouse.com/docs/materialized-view/incremental-materialized-view) |
| Query evidence | [EXPLAIN](https://clickhouse.com/docs/sql-reference/statements/explain) and [query log](https://clickhouse.com/docs/operations/system-tables/query_log) |
| Join internals | [Hash, parallel hash and grace hash](https://clickhouse.com/blog/clickhouse-fully-supports-joins-hash-joins-part2) |
| Coordination | [Keeper architecture](https://clickhouse.com/blog/clickhouse-keeper-a-zookeeper-alternative-written-in-cpp) |
| Cloud internals | [Stateless compute](https://clickhouse.com/blog/clickhouse-cloud-stateless-compute) |
| Reproducible implementation | [Pinned ClickHouse source](https://github.com/ClickHouse/ClickHouse/tree/4f2b50b8c9293522f2e9b593de8f709290fa8312) |

When a source disagrees with observed behavior, record the running version and settings, check the matching release documentation and tests, and reduce the case to a small reproducible query. Treat the official exam page as the authority for exam scope, current docs as the starting point for supported behavior, and a pinned source/test pair as implementation evidence for that revision.
