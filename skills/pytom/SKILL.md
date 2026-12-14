---
name: pytom
description: >-
  Apply Tom's Python style when writing, editing, or refactoring Python code,
  including tests, CLIs, and marimo notebooks. Covers typing, data modeling,
  API design, resource lifetimes, and code organization.
---
# PyTom

Follow the repository's conventions where they exist. Apply these rules where
the repository leaves a choice, or when the user explicitly asks to adopt this
style. Treat preferences as defaults and use judgment in context.

## Typing and data modeling

- **Annotate function signatures.** Annotate parameters and return types,
  including `-> None`, on public, private, and nested functions. Let the type
  checker infer local variables.
- **Keep explicit annotations free of `Any`.** Prefer `object` for genuinely unknown
  values and narrow it when needed. Use available type stubs for dependencies.
  Inferred `Any` from a dependency can flow through the code. If a checker rejects
  a valid operation, keep the ignore local and give the diagnostic code and a
  short reason.
- **Prefer checkable narrowing.** Let annotations and ordinary control flow
  establish types. When an internal invariant needs an explicit check, prefer
  `assert isinstance(value, ExpectedType)` or `assert value is not None`. Reserve
  `cast()` for a type already guaranteed by an invariant the checker cannot see.
- **Validate at application boundaries.** Fail fast on invalid incoming data from
  databases, CLI arguments, and other external inputs. Inside the application,
  trust the resulting types and their annotations.
- **Parse, don’t validate.** When a value must satisfy a stronger invariant than
  its raw type expresses, turn it into a type that guarantees the invariant.
  For example, have internal functions accept a validated `Email`.
- **Model distinct cases as unions.** Prefer a type for each valid case. Look for
  models whose optional fields implicitly identify which case they represent.
  A result with optional data and error fields can usually be expressed as
  `FetchSucceeded | FetchFailed`, with the required fields on each variant.
- **Check exhaustiveness.** When branching over a union, `Literal`, or enum is
  meant to cover every case, prefer an exhaustive `match` with
  `case _: assert_never(value)` as the final branch.
- **Use literals and enums for closed sets.** Use `Literal` when the literal
  values are the interface. Use an enum when callers should work with named
  domain members.
- **Distinguish domain values.** Use `NewType` for values that share a base type
  and are easy to mix up, such as `SongId` and `PlaylistId`. Use a wrapper when
  the value needs validation or a distinct runtime type.
- **Use read-only collection interfaces.** For parameters, fields, and return
  types, prefer the interface that provides the operations the code needs. Use
  `Collection` for iteration, membership, and length, `Sequence` for positional
  access, and `Mapping` for key-to-value lookup. Use an immutable value such as
  a tuple or frozenset when the collection itself should resist mutation.
- **Use `pathlib.Path` for filesystem paths.** Prefer `Path` over strings for
  its filesystem operations and clearer type. Many Python packages accept
  `Path` directly, so string conversion is rarely needed.

## Functions and APIs

- **Prefer explicit, early errors over silent fallbacks.** Silent fallbacks can
  hide failures and leave their causes unaddressed. Give callers enough context
  to understand what went wrong. Reserve fallbacks for expected conditions
  covered by the operation's contract.
- **Prefer required parameters and fields internally.** At public boundaries
  such as CLIs, configuration, and APIs, use a default when omission has a
  clear meaning or preserves existing behavior. Keep the value required when
  the caller should make the decision.
- **Prefer keyword-only parameters when they help callers.** Use `*` when a
  function takes many parameters or when names clarify the call or prevent
  callers from swapping similar values.
- **Keep construction lightweight.** Have constructors establish valid state
  and move heavy work to a named operation. Prefer invariants the model can
  enforce by construction. For inexpensive runtime checks, start with the
  model library's field validators or constraints. Use a model-level validator
  or post-init hook when field-level validation is insufficient.
- **Name distinct construction paths.** Use named factories when callers can
  construct an object from different representations, such as
  `Rectangle.from_corners(...)` and `Rectangle.from_origin_and_size(...)`.

## State, lifetimes, and iteration

- **Prefer immutability over mutable state.**
- **Prefer frozen classes.** When state can stay fixed after construction,
  prefer a frozen class. For data models, prefer `@attrs.frozen`.
- **Derive values from stored state.** Store the inputs and expose the derived
  value as a property. Use `@cached_property` when the calculation warrants
  caching and its inputs stay stable.
- **Guarantee cleanup by construction.** When an operation requires a matching
  cleanup step, prefer an API that exposes it through a context manager.
  The caller declares the lifetime with `with`, and cleanup runs when the
  block exits. Prefer `@contextlib.contextmanager` when implementing one.
  Put setup before `yield` and any explicit cleanup in a `finally` block around it.
- **Prefer one-way ownership.** When modeling object lifetimes, a cycle of
  strong references relies on the garbage collector for cleanup.
- **Prefer lazy iteration.** For values consumed in a single pass, prefer a
  generator expression or `yield` to building an intermediate collection.
  Use `map`, `filter`, and `reduce` sparingly. Build a collection when callers
  need indexing or repeated traversal. When allocation cost is negligible,
  choose whichever form reads more clearly.

## Code organization

- **Give shared rules a single source of truth.** When multiple parts of the
  system must agree on how a value is derived or interpreted, define the rule
  once and have each part use that definition. For example, let both the
  writer and the reader call `transactions_path(user_id, date)`.
- **Keep generic operations separate from application logic.** When a generic
  operation would obscure the workflow, keep it in a separate function or
  perhaps even a separate module.
- **Align package boundaries with deployment boundaries.** For independently
  shipped components in one repo, prefer separate packages in a `uv` workspace.

## Avoid boilerplate

For generic tasks, look for standard-library features or well-tested packages.
Reuse keeps the application code focused and gives it tested handling of edge
cases.

- **Serialization and conversion to standard types.** Use the APIs that go
  with the model library for JSON, dictionaries, and other standard values,
  including validation and field aliases. For `attrs`, use an explicit
  `cattrs.Converter` and register tagged unions with `configure_tagged_union`.
  For Pydantic, use its validation and dump methods and declare discriminated
  unions with `Field(discriminator=...)`.
- **Iterator helpers.** Prefer helpers from `itertools` or `more-itertools`
  (e.g., `pairwise`, `cycle`, `batched`, `windowed`) when they express the
  iteration pattern directly and handle the bookkeeping for you.

## On-demand guides

- **CLIs.** Prefer `jsonargparse` for typed, config-driven entry points.
  Read [cli.md](references/cli.md) when writing a CLI.
- **Notebooks.** Prefer marimo for research, experiments, dashboards, demos,
  and graphical interfaces. Read [marimo.md](references/marimo.md) when
  writing a notebook.
- **Logging.** Prefer `structlog` with stable `snake_case` event names.
  Read [logging.md](references/logging.md) when adding or changing logs.
- **Testing.** Test observable behavior with focused, distinct tests.
  Read [testing.md](references/testing.md) when writing tests.
- **Package layout.** Read [project-structure.md](references/project-structure.md)
  when creating or reorganizing packages.
- **Rationale.** Read the relevant section of [rationale.md](references/rationale.md)
  when a rule is hard to apply or you need to explain the tradeoff.
