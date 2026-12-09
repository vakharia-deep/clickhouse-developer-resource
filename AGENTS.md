# Repository context

This private repository belongs to `vakharia-deep`. It contains a self-contained ClickHouse Certified Developer study course for a developer with about two years of ClickHouse experience. The goal is both exam preparation and a detailed understanding of how ClickHouse works internally.

The user's central requirement is that the course itself must teach the material: readers should not need to visit external documentation, videos, or source files to understand a lesson. Links provide evidence and optional further reading. Do not replace explanations with reading lists.

## Files and ownership of content

- `COURSE.md`: the complete course, including the eight-week roadmap, 25 chapters, glossary, shared sandbox, worked SQL and answers, two mock exams, specialist internals, coverage checklist, source references, and validation record.
- `README.md`: entry point, chapter navigation, baseline summary, and instructions for maintaining this copy. Keep its anchors aligned with course headings.
- `EXPORT.json`: export provenance, source versions, chapter count, and SHA-256 checksum of the exact `COURSE.md` bytes.
- `AGENTS.md`: instructions and durable context for future work in this repository.

The companion Page is https://chatgpt.com/space/page_8c8f5c0cf3a0819189601b042a8d0b62. This repository began as a manual export of that Page. There is no automatic synchronization. For repository tasks, edit the Git copy; do not overwrite it with a Page export without comparing changes. Updating either destination does not establish that the other was updated.

## Teaching and editing conventions

1. Preserve the coherent learning order and the existing material when adding detail. Prefer improving the relevant chapter to creating disconnected supplements.
2. Explain the mechanism in plain language, then give a concrete example, observable evidence, expected results, and the limitations. Define new terms before relying on them.
3. Give complete exercises and worked answers in the course. Include setup, dependencies, execution environment, and expected outcomes; do not leave essential steps as external homework.
4. Distinguish official exam objectives from advanced internals and enrichment. Original mock questions are practice material, not official exam questions. Do not promise exam success or claim exhaustive coverage of every source-code path.
5. Preserve detailed physical storage coverage. In particular, retain the explanation of table identity and paths; partition and part naming; Wide and Compact layouts; type serialization and substreams; granules, marks, sparse primary indexes and compression frames; the write/read paths; merges; visibility and part lifecycle; delete masks, mutations and patch parts; and durability/recovery boundaries.
6. Explain the meaning of metrics rather than conflating rows selected, rows read, compressed bytes, decompressed bytes, or physical I/O. Distinguish a logical guarantee from an optimization and a setting from its observed effect.
7. Keep Markdown readable locally and on GitHub. Avoid Page-only embeds or dependencies on authenticated external resources for essential explanations.

## Evidence and version baselines

The recorded review date is **23 November 2026**. It is a historical review date, not a claim that the course stays current automatically.

| Role | ClickHouse version | Source commit |
| --- | --- | --- |
| Historical source baseline | 25.8.1.5101 LTS | `4f2b50b8c9293522f2e9b593de8f709290fa8312` |
| Modern teaching and runtime baseline | 26.10.10.3 | `875446283b0f988d5e86a93e7927cd1cd6071733` |

- Ground technical changes in official ClickHouse documentation and the ClickHouse source repository. Prefer commit-pinned implementation links for code-specific claims.
- Verify changing exam details, defaults, setting names, feature status, and behavior against current primary sources when updating them. Do not silently treat the teaching baseline as the latest release.
- Keep historical and modern behavior distinct. File layouts, interfaces, optimizations, and settings may depend on the version, part type, data types, and deployment.
- State when an explanation is a conceptual model or source-derived inference. Do not claim a source read, benchmark, or runtime check that was not performed.
- Preserve attribution and summarize source behavior in original explanations; do not bundle the upstream codebase or large copied documentation passages.

## Labs and validation

This is a documentation repository, not an application with a build or CI test suite. SQL blocks are lessons with dependencies, not one script to execute from top to bottom.

- Use a fresh, isolated practice database and synthetic data. Keep the shared fixture unchanged; run backfills once and use separate tables for experiments where needed.
- Never execute destructive examples against a real user or production database. Keep credentials out of examples, committed files, logs, and screenshots.
- For SQL changes, run the affected setup and exercise on the stated ClickHouse version when available, and check the actual result against the answer. Account for asynchronous merges and mutations with observable state and bounded waits.
- For storage lessons, distinguish observed files and decoded values from illustrative layouts. Record relevant engine settings and the version alongside observations.
- The existing validation record reports 49 core SQL blocks, 24 exact-result checks, and nine storage-layout assertions on 26.10.10.3. These are prior results, not tests automatically rerun by a commit.
- Cloud, multi-node, effective access-control, and crash-recovery scenarios require their corresponding deployments. Preserve the explicit boundary between executed checks and source/docs-based explanations.
- If a check cannot run, state the limitation and what was checked instead. Do not upgrade a conceptual exercise to a validated result.
- Update the course validation section when new runtime evidence changes its claims. Documentation-only edits need proportionate formatting and link checks, not a full rerun of unrelated labs.

## Metadata and completion checks

When changing `COURSE.md`, recompute its SHA-256 in `EXPORT.json`. Keep the chapter count and baseline metadata consistent with the course. Preserve the original Page timestamps and source block count as export provenance unless actually importing a new Page snapshot. For later Git-only revisions, add a clearly named repository revision date or note instead of pretending a fresh Page export occurred.

Before completing a change:

- Read the relevant course sections and inspect the Git working tree. Preserve unrelated user changes.
- Check Markdown fences, local links and README heading anchors, plus `git diff --check`.
- Confirm the export checksum matches the course when either file changes.
- Review staged files so only intended course material is included.
- Report what changed, what was verified, and any material unrun checks.

The remote is `https://github.com/vakharia-deep/clickhouse-developer-course`, with `main` as the default branch. Keep the repository private. Use `deep/` for any new working branches. Do not force-push, rewrite shared history, or change visibility as part of routine maintenance. When a push is requested, verify that the remote commit matches the local commit afterward.
