---
name: effect-ts-guide
description: Comprehensive guide for Effect-TS 4.0 - use this skill when writing Effect-based code, encountering Effect type errors, implementing async operations with Effect, or migrating from v2/v3 to v4.0. Essential for understanding Effect-TS 4.0 API changes and writing type-safe functional code with proper error handling.
---

# Effect-TS 4.0 Guide

Effect-TS 4.0 introduces significant API changes from v2.0/v3.0. This guide helps you write correct, type-safe code with proper error handling.

## Quick Quick-Reference: Common Tasks

**I'm creating an Effect that might fail** → `references/core/creating effects.md`
**I need to run an Effect** → `references/core/running effects.md`
**I have an error in my Effect** → `references/error-management/expected errors.md`
**I need to handle errors gracefully** → `references/error-management/matching.md` or `references/error-management/retrying.md`
**I want to chain multiple Effects** → `references/core/building pipelines.md`
**I need to loop or do conditional logic** → `references/core/control flow operators.md`
**I'm working with optional values** → `references/data-types/option.md`
**I need to validate data** → `references/schema/basic usage.md`
**I'm dealing with async operations** → `references/concurrency/fibers.md`
**I need to manage database connections/sockets** → `references/resource-management/scope.md`
**I want to add logging/tracing** → `references/observability/logging.md` or `references/observability/tracing.md`
**I'm migrating from v2/v3** → See "Important API Changes from v2/v3" below

---

## Core Concepts

### Effect is a Lazy Computation

Effect is just a description of what to do. Nothing runs until you execute it. You must always use `Effect.runSync()` or `Effect.runPromise()` to execute effects.

### Type Signature

Effect<Success, Error, Requirements>

- Success: The value returned on success
- Error: The error that can fail
- Requirements: Resources needed (Context, etc.)

---

## Finding Help for Your Specific Problem

Use this section to identify which reference documentation to read based on your task.

### Creating Effects

Read `references/core/creating effects.md` when you need to:
- Create sync or async effects
- Wrap existing functions in Effect
- Handle errors in async operations
- Convert Promises to Effects
- Create effects that always succeed or fail

### Running Effects

Read `references/core/running effects.md` when you need to:
- Execute effects synchronously or asynchronously
- Provide runtime/context to effects
- Handle execution results
- Understand the runtime system

### Chaining and Composing Effects

Read `references/core/building pipelines.md` when you need to:
- Chain multiple operations together
- Handle sequential vs parallel execution
- Use Effect.gen for generator syntax
- Compose effects with pipe
- Control flow patterns

### Control Flow

Read `references/core/control flow operators.md` when you need to:
- Conditional execution (if/else logic)
- Looping and iteration
- Error handling and recovery
- Parallel operations
- Racing effects

### Generators

Read `references/core/using generators.md` when you need to:
- Use Effect.gen syntax
- Work with async generators
- Handle errors in generators

### Error Handling

**Read `references/error-management/expected errors.md` when you need to:**
- Handle errors that are part of the normal operation
- Define custom error types with Data.TaggedError
- Use Effect.fail to signal errors
- Understand the error channel

**Read `references/error-management/unexpected errors.md` when you need to:**
- Handle defects and unexpected failures
- Use Effect.die for critical errors
- Distinguish between expected and unexpected errors

**Read `references/error-management/error accumulation.md` when you need to:**
- Collect multiple errors
- Handle all errors in parallel operations
- Validate with multiple constraints

**Read `references/error-management/retrying.md` when you need to:**
- Implement retry logic
- Define retry policies
- Handle transient failures

**Read `references/error-management/timing out.md` when you need to:**
- Add timeout to operations
- Handle deadline exceeded errors

**Read `references/error-management/matching.md` when you need to:**
- Pattern match on errors
- Handle different error types
- Extract error information

### Data Types

**Read `references/data-types/option.md` for handling optional values (Some/None)**
**Read `references/data-types/either.md` for Left/Right error handling**
**Read `references/data-types/data.md` for immutable data and tagged errors**
**Read `references/data-types/equal.md` for equality comparisons**
**Read `references/data-types/hash.md` for hashing**
**Read `references/data-types/chunk.md` for efficient arrays**
**Read `references/data-types/hashset.md` for set operations**
**Read `references/data-types/bigdecimal.md` for precise decimal math**
**Read `references/data-types/cause.md` for error tracking**
**Read `references/data-types/exit.md` for execution results**
**Read `references/data-types/datetime.md` for date/time utilities**
**Read `references/data-types/duration.md` for time span utilities**

### Concurrency

**Read `references/concurrency/fibers.md` for lightweight concurrent execution**
**Read `references/concurrency/queue.md` for async queues with back-pressure**
**Read `references/concurrency/deferred.md` for one-time synchronization**
**Read `references/concurrency/latch.md` for coordination**
**Read `references/concurrency/semaphore.md` for concurrency control**
**Read `references/concurrency/pubsub.md` for message broadcasting**

### Resource Management

**Read `references/resource-management/scope.md` when you need to:**
- Manage lifecycle of resources (connections, handles)
- Ensure cleanup on success or failure
- Scope resources to specific operations

### Services and Dependency Injection

**Read `references/requirements-management/managing services.md` when you need to:**
- Define services with Context.GenericTag
- Implement dependency injection
- Provide services to effects

**Read `references/requirements-management/managing layers.md` when you need to:**
- Build service layers
- Compose multiple services
- Layer composition patterns

### Observability

**Read `references/observability/logging.md` for structured logging**
**Read `references/observability/metrics.md` for OpenTelemetry metrics**
**Read `references/observability/tracing.md` for distributed tracing**
**Read `references/observability/supervisor.md` for fiber supervision**

### Schema and Validation

**Read `references/schema/basic usage.md` for schema fundamentals**
**Read `references/schema/advanced usage.md` for complex schemas**
**Read `references/schema/effect data types.md` for Effect-specific schemas**
**Read `references/schema/schema to arbitrary.md` for test data generation**

### Streams

**Read `references/streams/introduction to streams.md` for stream concepts**
**Read `references/streams/creating streams.md` for stream creation**
**Read `references/streams/operations.md` for stream operations**
**Read `references/streams/consuming streams.md` for stream consumption**
**Read `references/streams/error handling in streams.md` for stream error handling**

### Platform Integration

**Read `references/platform/filesystem.md` for file operations**
**Read `references/platform/command.md` for command execution**
**Read `references/platform/path.md` for path manipulation**
**Read `references/platform/keyvaluestore.md` for key-value storage**
**Read `references/platform/terminal.md` for terminal I/O**

### Scheduling

**Read `references/scheduling/introduction.md` for scheduling concepts**
**Read `references/scheduling/built-in schedules.md` for predefined schedules**
**Read `references/scheduling/cron.md` for cron expressions**

### Performance

**Read `references/performance/batching.md` for request batching**
**Read `references/performance/cache.md` for memoization**
**Read `references/performance/caching effects.md` for Effect caching**

### AI Integration

**Read `references/ai-integration/getting started.md` for AI basics**
**Read `references/ai-integration/tool use.md` for tool calling**
**Read `references/ai-integration/execution planning.md` for AI planning**

### Code Style and Best Practices

**Read `references/code-style/guidelines.md` for best practices**
**Read `references/code-style/pattern matching.md` for pattern matching**
**Read `references/code-style/simplifying excessive nesting.md` for reducing nesting**
**Read `references/code-style/branded types.md` for type branding**

### Migration and Comparison

**Read `references/comparisons/coming from zio.md` if migrating from ZIO**
**Read `references/comparisons/effect vs fp-ts.md` for fp-ts comparison**
**Read `references/comparisons/effect vs promise.md` for Promise comparison**

---

## Common Patterns

- Use `Effect.tryPromise()` for async operations with error handling
- Use `Effect.map()` to transform values
- Use `Effect.tap()` for side effects
- Use `Effect.flatMap()` or `pipe()` to chain operations
- Use `Effect.either` to convert to Either type
- Use `Effect.catchAll()` to handle errors
- Use `Context.GenericTag()` to define services
- Use `Context.make()` to provide context to effects

## Important API Changes from v2/v3

### Old v2/v3 (DO NOT USE)

- Effect.try() - replaced by Effect.sync()
- Effect.async() - replaced by Effect.tryPromise()
- Effect.service() - use Context instead

### New v4.0 (USE THESE)

- Effect.sync() - for synchronous operations
- Effect.tryPromise({ try, catch }) - for async with error handling
- Context.GenericTag() - for defining services
- Effect.pipe() - import pipe separately

## Common Mistakes

### Mistake 1: Using `any` type

Never use `any` in Effect. Use `unknown` instead when the type is truly unknown. Always properly type your Effects: Effect<Success, Error, Requirements>.

### Mistake 2: Not executing Effect

Effect is lazy. Creating an Effect does nothing until you execute it. Always use `Effect.runSync()` or `Effect.runPromise()`.

### Mistake 3: Wrong pipe usage

In v4.0, pipe is imported separately. Import it from "effect" alongside Effect.

## Quick Reference

Sync computation: Effect.sync(() => value)
Async computation: Effect.tryPromise({ try, catch })
Error: Effect.fail(error)
Success: Effect.succeed(value)
From promise: Effect.promise(promise)
Map value: Effect.map(fn)
Side effect: Effect.tap(fn)
Chain: Effect.flatMap(fn) or pipe()
Parallel: Effect.all([e1, e2])
Try/catch: Effect.catchAll(handler)
To Either: Effect.either
Run sync: Effect.runSync(effect)
Run async: Effect.runPromise(effect)

## When in Doubt

1. Check the "Finding Help" section above to identify relevant reference docs
2. Prefer Effect.sync() for simple operations
3. Use Effect.tryPromise() for async with error handling
4. Always type your Effects: Effect<Success, Error, Requirements>
5. Never forget to execute with Effect.runSync() or Effect.runPromise()
6. NEVER use any type - use unknown instead

Remember: Effect is just a description. It's lazy. Nothing happens until you run it.
