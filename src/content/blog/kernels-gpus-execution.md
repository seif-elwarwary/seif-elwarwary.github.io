---
title: "Kernels, GPUs, And Query Execution"
description: "A draft outline for studying execution kernels, data movement, and GPU-backed database operators."
pubDate: 2026-06-07
tags: ["kernels", "gpus", "databases", "rust"]
status: "draft-outline"
---

This is a launch outline for research notes around kernels and GPUs.

## Questions I Want To Explore

- What makes an operator worth moving onto parallel hardware.
- How data movement can dominate the execution story.
- Where CPU fallback should be part of the design rather than an afterthought.
- How Rust can express backend boundaries without making the execution path opaque.

## Draft Direction

The full post should use query operators as the concrete object of study: scan, filter, project, aggregate, and the hidden costs around getting data into the right shape.
