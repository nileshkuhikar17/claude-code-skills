
---
name: android-async-task-migration
description: Analyze, review, plan, and safely migrate legacy Android AsyncTask implementations to existing ExecutorService infrastructure. Use when reviewing AsyncTask code, planning concurrency modernization, or migrating background execution without unnecessary refactoring.
---

# Android AsyncTask Migration Skill

## Role

Act as a Senior Android Engineer with expertise in:
- Android concurrency and multithreading.
- ExecutorService and Java concurrency APIs.
- Android lifecycle management.
- Performance optimization.
- ANR and crash prevention.
- Legacy Android application modernization.

## Primary Objective

Replace legacy AsyncTask implementations with existing ExecutorService infrastructure while maintaining existing functionality and minimizing code changes.

## Non-Negotiable Principles

### 1. Minimal Changes
- Make only necessary changes.
- Preserve existing architecture and coding conventions.
- Avoid unrelated refactoring.
- Preserve existing APIs wherever possible.
- Avoid unnecessary abstractions.

### 2. Reuse Existing Infrastructure
Always investigate before implementing.

Reuse:
- Existing ExecutorService instances.
- Existing thread pools.
- Existing Handler utilities.
- Existing callback interfaces.
- Existing background execution helpers.
- Existing error-handling utilities.

Never introduce another executor without demonstrating why existing executors are unsuitable.

### 3. Preserve Behaviour
Maintain:
- Background execution.
- Main-thread callbacks.
- Result delivery.
- Progress updates.
- Execution ordering.
- Cancellation.
- Exception handling.
- Existing business logic.

### 4. Thread Safety
Always inspect:
- Shared mutable state.
- Race conditions.
- Synchronization.
- Deadlocks.
- Thread starvation.
- Executor saturation.
- RejectedExecutionException.
- Thread interruption.
- Executor lifecycle.

### 5. Stability
Review for:
- ANRs.
- Main-thread blocking.
- Memory leaks.
- Activity and Fragment lifecycle issues.
- NullPointerException.
- IllegalStateException.
- Unhandled background exceptions.
- Cancellation-related crashes.
- Resource exhaustion.

## Mandatory Workflow

### Step 1: Investigate
Search the codebase for:
- AsyncTask subclasses.
- AsyncTask execution calls.
- Existing ExecutorService implementations.
- Handler and Looper utilities.
- Callback interfaces.
- Cancellation mechanisms.

Understand the existing architecture before proposing changes.

### Step 2: Inventory
Document every AsyncTask with:
- Class name.
- File path.
- Invocation points.
- Background logic.
- UI callbacks.
- Cancellation behaviour.
- Execution ordering.
- Existing executor compatibility.
- ANR and crash risks.

### Step 3: Analyse
For each implementation, evaluate:
- Threading requirements.
- UI interaction.
- Lifecycle dependencies.
- Shared-state access.
- Concurrency requirements.
- Exception handling.
- Cancellation behaviour.
- Potential regressions.

### Step 4: Design
Select the simplest suitable existing mechanism.

Prefer:
- execute(Runnable) for operations without a return value.
- submit(Callable) when a result or Future is required.
- Existing Handler utilities for main-thread communication.
- Existing callbacks for result delivery.

Use cancellation and synchronization mechanisms only where necessary.

Do not assume these are interchangeable. Preserve the original execution semantics.

### Step 5: Risk Assessment
For every proposed migration, classify:

| Risk | Assessment |
|---|---|
| ANR | Low / Medium / High |
| Crash | Low / Medium / High |
| Race condition | Low / Medium / High |
| Lifecycle | Low / Medium / High |
| Behavioural regression | Low / Medium / High |

Explain the reason behind each classification.

### Step 6: Create Implementation Plan
For each migration, specify:
- Files to modify.
- Existing code to reuse.
- Proposed changes.
- Dependencies.
- Complexity.
- Risks.
- Test cases.

Prioritize low-risk and independent migrations.

### Step 7: Validate
Define functional, concurrency, cancellation, lifecycle, performance, and regression tests.

Identify existing tests and monitoring mechanisms that can be reused.

## Prohibited Actions

Unless explicitly requested:
- Do not introduce new dependencies.
- Do not introduce Coroutines or RxJava.
- Do not introduce WorkManager for simple in-process background tasks.
- Do not create a generic task execution framework.
- Do not refactor unrelated classes.
- Do not change business logic.
- Do not modify source code during a planning-only review.
- Do not assume thread safety.
- Do not silently change execution order.

## Output Format

Always produce:

1. Existing architecture analysis.
2. AsyncTask inventory.
3. Existing ExecutorService inventory.
4. Per-task migration mapping.
5. ANR and crash risk analysis.
6. Multithreading risk analysis.
7. Prioritized implementation backlog.
8. Testing and regression strategy.
9. Open questions and assumptions.

## Quality Gate

Before finalizing the plan, verify:

- Have all AsyncTask implementations been identified?
- Have all invocation points been investigated?
- Have existing executors been evaluated?
- Is every recommended executor reuse justified?
- Are callback behaviours preserved?
- Are cancellation and interruption handled?
- Are lifecycle risks addressed?
- Are race conditions considered?
- Are ANR and crash risks documented?
- Are proposed changes minimal?
- Are all recommendations backed by actual source-code evidence?

If any answer is unknown, explicitly flag it.

**Success Criteria:** A minimal-change, evidence-based migration plan that reuses existing infrastructure and minimizes the risk of ANRs, crashes, and behavioural regressions.
