# PyTom rationale

Read the relevant section when a rule is hard to apply or you need to explain the tradeoff.

## Typing and data modeling

### Annotate function signatures

A complete signature gives the checker a contract to verify at every call and return. Private and nested helpers can pass a wrong value just as easily as public functions. Let the checker infer locals from assignments and annotate the points where values enter and leave functions.

### Prefer `object` over `Any` for values of unknown type

`Any` lets unchecked operations pass through a signature. `object` makes an unknown value explicit and lets the checker require narrowing before type-specific operations. Inferred `Any` from dependencies is usually acceptable.

### Use type stubs when available

Stubs let the type checker verify arguments and return types for calls into dependencies.

### Prefer fixing type issues over suppressing them

Use ordinary control flow to make the type clear to the checker. If it still needs help narrowing a value, `assert value is not None` or `assert isinstance(value, ExpectedType)` can surface a broken assumption close to its source. A cast changes what the checker accepts and leaves the runtime value untouched. Use it sparingly when an invariant already guarantees the type. If a valid operation still needs an ignore, scope it to the line and diagnostic and explain why. Use ordinary validation at a boundary where a check must run even with assertions disabled.

### Prefer boundary validation over repeated type checks

Databases, CLI arguments, files, and API payloads can supply values that violate the program’s type assumptions. Check them when they enter typed code so invalid input fails close to its source. Inside the application, rely on the types established at the boundary.

### Parse, don’t validate

A raw `str` can lose the fact that it passed an email check as soon as it leaves the function that checked it. Parse the input into an `Email` value whose construction checks the invariant. Every internal function that accepts `Email` can rely on that guarantee. Construction routes that accept raw input need to preserve it.

### Prefer a union of distinct types when optional fields imply which case you have

A fulfillment object with optional `shipping_address` and `pickup_store_id`
could be constructed with both fields or with neither. With separate variants,
constructing `ShipToAddress` requires a shipping address, and constructing
`StorePickup` requires a pickup store ID. Both carry the order ID. Once the
checker narrows a `Fulfillment` to one variant, the field specific to that
variant is available. A field can still be optional when it can genuinely be
absent within a valid case. [Fulfillment example](../SKILL.md#typing-and-data-modeling)

### Make exhaustive handling checkable

A new union variant can go unhandled in code that previously covered every case. For a closed set such as a union, a `Literal`, or an enum, `assert_never` asks the checker to verify that the final branch has no values left. Use it wherever the handler intends to cover the whole set. A narrowing `if`/`elif` chain can express the same check as a `match`.

```python
from typing import assert_never


def fulfillment_instructions(fulfillment: Fulfillment) -> str:
    order_id = fulfillment.order_id
    if isinstance(fulfillment, ShipToAddress):
        return f"Ship order {order_id} to {fulfillment.shipping_address}"
    if isinstance(fulfillment, StorePickup):
        return f"Hold order {order_id} at store {fulfillment.pickup_store_id}"
    assert_never(fulfillment)
```

### Distinguish domain values

`UserId = NewType("UserId", str)` and `ProductId = NewType("ProductId", str)`
give `count_orders` distinct parameter types. The checker flags a call that
passes the product ID as the user ID. At runtime, both IDs are still strings.
Use a wrapper when construction needs to validate an invariant or the runtime
type must be distinct.

### Use read-only collection interfaces

For parameters, fields, and returns, expose the collection operations the code needs. A dictionary’s keys view fits `Collection[str]` when iteration, membership, and length suffice. A `Sequence[T]` adds positional access, and a `Mapping[K, V]` adds key lookup. Returning `Sequence[T]` lets the implementation switch from a list to a tuple while preserving the declared API. An alias can still mutate the underlying list or dictionary. Use an immutable value such as a tuple or frozenset when the value itself needs to stay stable.

### Use `pathlib.Path` for filesystem paths

`Path` gives filesystem locations a dedicated type and provides operations for joining paths, inspecting suffixes, and reading or writing files. Many packages accept it directly, so paths can usually retain their type across calls.

## Functions and APIs

### Prefer explicit, early errors over silent fallbacks

If a caller supplies a config path and the file cannot be read or parsed, report
the failure and identify the file. Silently loading defaults can let the program
continue with settings that differ from the caller's instructions. Use defaults
when the caller omits an optional config and the API defines that behavior.

### Avoid defaults for internal parameters and fields

Suppose a function gains an `overwrite` parameter. Making it required lets the checker flag every affected caller so each can choose deliberately. A default of `False` can leave a caller silently skipping a write it meant to overwrite. At a public boundary, a documented default can preserve existing behavior when a caller omits a field. A convenience function can pass that choice explicitly to the internal function.

### Prefer keyword-only parameters when they help callers

A call with several positional values can be hard to read, and swapping two arguments of the same type can pass type checking. Names such as `source=...` and `target=...` make the roles visible at the call site.

### Keep construction lightweight

A constructor should establish valid state from the supplied values. Use the representation to enforce what it can, and use field validators or constraints for lightweight checks. A model-level validator or post-init hook works for invariants the field APIs cannot express. Named operations make I/O and expensive setup visible to the caller.

### Name distinct construction paths

`Rectangle.from_corners(top_left, bottom_right)` and `Rectangle.from_origin_and_size(origin, size)` name two representations at the call site. Both can create a valid `Rectangle` through the same constructor.

## State, lifetimes, and iteration

### Prefer immutability over mutable state

Changes through shared references can invalidate a decision that another part of the program already made. Stable values make data flow and object invariants easier to reason about.

### Prefer frozen classes

Freezing catches accidental field reassignment after construction. Prefer
`@attrs.frozen` for classes whose state should stay fixed, or
`@dataclass(frozen=True)` when the project's dependency constraints rule out
attrs. When a computation depends only on stable inputs, its cached result
remains valid. A frozen instance can still hold a mutable value. For example,
another reference to a list inside the instance can still append to it.

### Derive values from stored state

Store the inputs to a calculation and use a property for its result.
`cached_property` computes the result on first access and caches it on the
instance. This keeps the calculation out of the constructor and avoids adding
a derived field in a post-init hook. Use it when computation warrants caching
and its inputs stay stable.

An old pickle can carry a stale result if the class saved a derived field and its formula has since changed. The default slotted `@attrs.frozen` implementation excludes cached properties from the pickle state. After loading, the first access computes the value with the current formula. A frozen stdlib dataclass with an instance dictionary also supports `cached_property`, and its default pickle state includes a populated cache.

### Guarantee cleanup by construction

When an API pairs setup with closing, teardown, or restoring state, a context manager ties cleanup to block exit, including an early return or exception. For example, `with override_settings(debug=True):` restores the previous settings on exit. With `@contextlib.contextmanager`, put setup before `yield` and explicit cleanup in a `finally` block around it.

### Prefer one-way ownership

Cycles of strong references rely on the garbage collector for cleanup. One-way ownership avoids forming a cycle between an owner and its objects.

### Prefer lazy iteration

A generator can produce values as a downstream step consumes them, which avoids allocating a temporary collection for a single pass. Materializing can make sense when consumers need indexing or multiple passes. For small inputs with negligible allocation cost, choose the form that is easier to read. Use `map`, `filter`, and `reduce` when they keep the operation clear.

## Code organization

### Give shared rules a single source of truth

Both a writer and a reader can call `transactions_path(user_id, date)` to agree on where the data belongs. Separate implementations can drift when the path convention changes. A reader looking in the old location can mistake the missing file for a valid “no data” outcome.

### Keep generic operations separate from application logic

Extract an operation to a separate function or perhaps even a separate module when its mechanics would obscure the workflow. A report loader can decide which report to load and how to interpret it while generic helpers handle S3 object discovery and reads. Each function can be read and tested at the level of the work it owns.

### Align package boundaries with deployment boundaries

In a `uv` workspace, package-level dependencies expose what each independently shipped component needs. Explicit dependencies on shared packages show which deployments rely on that code. See [project structure](project-structure.md) for the workspace layout.

## Avoid boilerplate

### Let class libraries supply routine methods

Declaring the fields once keeps the constructor, representation, and equality
in sync as fields change. For `attrs` classes and dataclasses, the default
`__str__` uses `__repr__`. Pydantic models provide their own string
representation. With `attrs` or dataclasses, `order=True` generates comparisons
based on the fields in declaration order.

### Avoid handwritten serialization and deserialization

Handwritten field mappings can drift from the model or apply validation inconsistently. Use the conversion library for JSON, dictionaries, and other standard values, with its validation and field alias features at the boundary. For `attrs`, use an explicit `cattrs.Converter` and its `structure` and `unstructure` methods. Register a tagged union with `configure_tagged_union(Fulfillment, converter)`, which uses the variant’s class name in `_type` by default. With Pydantic, use its validation and dump methods and set a discriminator on tagged unions with `Field(discriminator=...)`.

### Iterator helpers

Common iteration patterns are easy to get subtly wrong at the edges. A helper from `itertools` or `more-itertools` (e.g., `pairwise`, `cycle`, `batched`, `windowed`) expresses the pattern directly and handles the indexing or bookkeeping.
