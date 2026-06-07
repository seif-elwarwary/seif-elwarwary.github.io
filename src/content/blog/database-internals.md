---
title: "Database Internals As A Design Surface"
description: "A draft map for notes on storage engines, query execution, metadata, and the path from data model to machine behavior."
pubDate: 2026-06-07
tags: ["databases", "storage", "query execution"]
status: "draft-outline"
---

This is a launch outline for a database internals essay.

## Questions I Want To Explore

- How write paths, compaction, and recovery shape user-facing guarantees.
- Why query execution is a systems problem, not only a planner problem.
- Where metadata becomes a performance boundary.
- How small storage-engine experiments clarify larger database designs.

## Draft Direction

The full post should connect LSM experiments, distributed storage work, and GPU query execution research into one thread: databases are built out of hard systems choices that eventually become developer experience.
