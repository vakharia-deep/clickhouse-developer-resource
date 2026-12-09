# ClickHouse Developer Course

A self-contained learning roadmap and reference course for the ClickHouse Certified Developer exam, with detailed storage and execution internals. Designed for a developer with about two years of ClickHouse experience.

**Start with [the complete course](COURSE.md).** It contains the eight-week roadmap, all 25 chapters, SQL fixtures, worked exercises and answers, storage-file walkthroughs, two mock exams, source references, and the validation record. External links are optional provenance; the explanations are included in the course.

The exam scope and original course were reviewed on **23 November 2026**. The MergeTree engine comparison was added on **9 December 2026**. Its historical source baseline is ClickHouse 25.8.1.5101 LTS; the modern source and runtime checks use **26.10.10.3**, commit `875446283b0f988d5e86a93e7927cd1cd6071733`.

## Start here

- [Eight-week roadmap](COURSE.md#simple-eight-week-roadmap)
- [Sandbox and shared data](COURSE.md#shared-sandbox-and-data)
- [How to use the course and glossary](COURSE.md#how-to-use-this-as-a-self-contained-course)
- [Detailed physical storage walkthrough](COURSE.md#physical-storage-from-table-identity-to-column-bytes)
- [Validation results](COURSE.md#validation-results-and-how-to-reproduce-the-checks)

## Chapters

- [Chapter 1 Exam workflow and diagnostic](COURSE.md#chapter-1-exam-workflow-and-diagnostic)
- [Chapter 2 Columnar execution and memory representation](COURSE.md#chapter-2-columnar-execution-and-memory-representation)
- [Chapter 3 Schema design and data types](COURSE.md#chapter-3-schema-design-and-data-types)
- [Chapter 4 MergeTree parts marks and compression](COURSE.md#chapter-4-mergetree-parts-marks-and-compression)
- [Chapter 5 Sorting partitioning and the sparse primary index](COURSE.md#chapter-5-sorting-partitioning-and-the-sparse-primary-index)
- [Chapter 6 Ingestion formats and acknowledgment](COURSE.md#chapter-6-ingestion-formats-and-acknowledgment)
- [Chapter 7 SQL time functions arrays and query correctness](COURSE.md#chapter-7-sql-time-functions-arrays-and-query-correctness)
- [Chapter 8 Aggregation states and memory](COURSE.md#chapter-8-aggregation-states-and-memory)
- [Chapter 9 Dictionaries and joins](COURSE.md#chapter-9-dictionaries-and-joins)
- [Chapter 10 Incremental materialized views without aggregation](COURSE.md#chapter-10-incremental-materialized-views-without-aggregation)
- [Chapter 11 Aggregate materialized views](COURSE.md#chapter-11-aggregate-materialized-views)
- [Chapter 12 Projections and skipping indexes](COURSE.md#chapter-12-projections-and-skipping-indexes)
- [Chapter 13 ReplacingMergeTree and versioned upserts](COURSE.md#chapter-13-replacingmergetree-and-versioned-upserts)
- [Chapter 14 CollapsingMergeTree and signed changes](COURSE.md#chapter-14-collapsingmergetree-and-signed-changes)
- [Chapter 15 Deletes mutations and TTL](COURSE.md#chapter-15-deletes-mutations-and-ttl)
- [Chapter 16 Parser analyzer planner and processor execution](COURSE.md#chapter-16-parser-analyzer-planner-and-processor-execution)
- [Chapter 17 Query diagnosis caches and resource control](COURSE.md#chapter-17-query-diagnosis-caches-and-resource-control)
- [Chapter 18 Distributed queries sharding and network flow](COURSE.md#chapter-18-distributed-queries-sharding-and-network-flow)
- [Chapter 19 Replication Keeper and consistency](COURSE.md#chapter-19-replication-keeper-and-consistency)
- [Chapter 20 Shared storage Cloud and I O](COURSE.md#chapter-20-shared-storage-cloud-and-i-o)
- [Chapter 21 Security transactions backup and upgrades](COURSE.md#chapter-21-security-transactions-backup-and-upgrades)
- [Chapter 22 Extending ClickHouse and reading its tests](COURSE.md#chapter-22-extending-clickhouse-and-reading-its-tests)
- [Chapter 23 Newer features and advanced internal paths](COURSE.md#chapter-23-newer-features-and-advanced-internal-paths)
- [Chapter 24 Capstone and two timed practice exams](COURSE.md#chapter-24-capstone-and-two-timed-practice-exams)

- [Chapter 25 Choosing a MergeTree engine](COURSE.md#chapter-25-choosing-a-mergetree-engine)

## Additional material

- [Specialist internals](COURSE.md#specialist-internals-explained-in-place)
- [Internals coverage checklist](COURSE.md#internals-coverage-map-and-study-checklist)
- [Reference shelf](COURSE.md#reference-shelf)

## Practice and validation

Read the setup and expected result before running each exercise. Use a fresh practice database and keep the original fixture unchanged. SQL blocks have dependencies, and backfills must run once; the course is not a single script to execute from top to bottom.

On the 26.10.10.3 baseline, 49 core SQL blocks executed successfully, with 24 exact-result checks and nine storage-layout assertions. Additional labs inspected part files, merges, delete masks, mutation file reuse, cache reuse and set spilling. Cloud, multi-node, effective access-control and crash-recovery scenarios require their respective deployments and are clearly distinguished from executed checks.

## Maintaining this copy

This repository is a snapshot of the [companion Page](https://chatgpt.com/space/page_8c8f5c0cf3a0819189601b042a8d0b62). It is not automatically synchronized with the Page. Edit and commit this repository when maintaining the Git copy; export a fresh snapshot explicitly when Page changes should be incorporated. The complete Markdown is readable locally without Page access.

[EXPORT.json](EXPORT.json) records the snapshot metadata and the SHA-256 checksum of COURSE.md. References retain their original source attribution and pinned implementation links. No upstream ClickHouse repository or credentials are bundled.
