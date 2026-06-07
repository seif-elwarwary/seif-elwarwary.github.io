---
title: "Rune: A Workflow Runtime, Not Just A Canvas"
description: "A concise architecture note on Rune's DSL, recursive worker, message bus, real-time execution service, and extension model."
pubDate: 2026-06-07T20:20:00+03:00
tags: ["rune", "workflow engines", "distributed systems", "rust", "go"]
status: "essay"
---

Rune looks like a visual workflow builder from the outside, but the codebase is more interesting if you read it as a distributed workflow runtime.

The canvas is only the authoring surface. The system underneath has a typed workflow DSL, a versioned API layer, a message-driven execution engine, a real-time execution stream, and small background services for scheduling and archival. That split is the right instinct: workflow products get messy when UI state, persistence, orchestration, and node execution all collapse into one process.

## The Shape Of The System

Rune is polyglot by design:

- **Next.js/React** owns the visual canvas, node inspectors, execution panels, and generated API client.
- **FastAPI** owns auth, users, workflows, credentials, permissions, templates, webhooks, and internal run endpoints.
- **Go** owns workflow execution in `services/rune-worker`.
- **Rust** owns real-time execution state and WebSocket streaming in `services/rtes`.
- **Python** background services handle scheduled workflow triggering and completion archival.
- **RabbitMQ, Redis, PostgreSQL, and MongoDB** separate durable domain state, queueing, transient execution access, and execution history.

That is a lot of moving parts, but the boundaries are mostly purposeful. The API can stay a product/domain service. The worker can be a tight execution engine. RTES can optimize for live state fan-out. The frontend can focus on editing and observing workflows.

## The DSL Is The Contract

The most important file is not a page or a router; it is the DSL definition.

Rune keeps workflow structure in `dsl/dsl-definition.json` and generates typed definitions for TypeScript, Python, and Go. That matters because the same workflow object crosses the browser, API, and worker. If every layer invented its own idea of a node, edge, credential, or error strategy, drift would be inevitable.

The generator creates:

- TypeScript types for the frontend.
- Pydantic models for Python services.
- Go structs for the worker.
- Sanitization/validation helpers.
- node-specific parameter types.
- credential type constants.

That gives Rune a single source of truth for node shape. Adding a node is therefore not just a UI task or worker task. It should update the DSL, regenerate types, implement worker behavior, update the canvas, and add tests. That sounds heavier than ad hoc JSON, but it is how a workflow system avoids becoming a bag of loosely typed blobs.

## Execution Is Recursive And Message-Driven

The Go worker has the cleanest core idea in the repo: execute one node, publish what happened, then publish the next node execution message.

The API starts a run by validating that a workflow has exactly one trigger node and at least one action node after it. It then publishes a `NodeExecutionMessage` with:

- workflow id and immutable version metadata.
- execution id.
- current node id.
- full workflow definition.
- accumulated context.
- lineage stack for split branches.

The worker consumes that message, loads the current node, builds an execution context, publishes a `running` status, executes the node through the registry, publishes success or failure, updates context, computes the next node or nodes, and either publishes more execution messages or a completion message.

That makes execution naturally distributed. A worker does not need to keep the whole run in memory. The queue is the continuation mechanism.

## Control Flow Lives In Nodes And Edges

Rune's routing logic is graph-based, but special node types shape the graph traversal:

- normal nodes continue to outgoing neighbors.
- conditional nodes choose between true and false edges.
- switch nodes select an output route by index.
- split nodes fan out into branches.
- merge nodes park or release branches depending on merge semantics.
- aggregator nodes implement a barrier-style collection point.
- wait nodes publish a waiting state and suspend a branch.

This is the part of the runtime where workflow engines become real systems software. Fan-out needs lineage. Merge needs branch accounting. Wait needs resumability. Error handling needs explicit strategy: halt, ignore, or branch. The code treats these as execution semantics, not UI conveniences.

## Nodes Are Plugins, But The Contract Is Narrow

The worker registers node implementations through package initialization. The registry imports node packages, each node registers itself, and the executor creates nodes by type.

Current worker nodes include HTTP, SMTP, log, conditional, switch, split, merge, aggregator, wait, edit, filter, sort, limit, datetime operations, integration nodes, and an agent node.

The good part is the narrow public shape: a node receives an execution context and returns a `map[string]any` output or an error. The risk is also obvious: once outputs are dynamic maps, the DSL and tests have to carry a lot of contract discipline. Rune partly answers this with generated types, node-specific tests, and context tracking.

## Real-Time State Is A Separate Service

RTES is the right kind of small Rust service. It listens to the same workflow exchange for execution, status, and completion messages. It persists execution definitions and node status, then broadcasts worker messages over WebSockets.

It also consumes execution-token payloads from the API and stores them in Redis-like token storage, so the frontend can authenticate to execution streams without handing RTES the whole API session model.

That separation keeps live monitoring from being bolted onto the API. It also means the execution UI can load historical state and then continue with live updates, which is exactly what debugging a running workflow needs.

## The Strongest Design Choice

The strongest idea in Rune is that workflow execution is treated as a durable protocol:

1. The DSL defines the shape.
2. The API publishes the first executable node.
3. The worker advances the graph by queue messages.
4. RTES observes and stores execution state.
5. Archivist records completion.
6. Scheduler re-enters through the API's internal run path.

That gives every component a crisp job. It also gives the system room to scale horizontally: add workers for throughput, scale RTES for observers, keep API concerns separate from execution concerns.

## What I Would Watch Closely

The architecture is promising, but a few areas deserve pressure:

- **Contract drift:** generated DSL types help, but every cross-service message should stay aggressively versioned and tested.
- **Dynamic context:** `map[string]any` is flexible, but downstream node references need strong validation and good runtime errors.
- **Fan-out and merge semantics:** split, merge, wait, and aggregator nodes are where subtle correctness bugs hide.
- **At-least-once delivery:** node implementations need idempotency expectations, especially around external HTTP/SMTP/integration effects.
- **Operational visibility:** the runtime is message-heavy, so trace ids, execution ids, lineage, and status metadata need to be boringly consistent.

## The Takeaway

Rune is not just a workflow canvas. It is a workflow runtime with a visual editor attached.

The codebase is strongest where it treats workflows as executable graphs, not as UI diagrams. The generated DSL gives the graph a contract. The worker gives it execution. RTES gives it visibility. The rest of the platform gives it users, credentials, schedules, permissions, and history.

That is the right direction for an automation system: make the easy thing visual, but keep the hard thing explicit.
