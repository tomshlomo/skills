---
name: pytom
description: >-
  Style guidelines and conventions for writing or editing Python code, with a
  focus on correctness, strict typing, minimal boilerplate, and maintainability.
---
# PyTom

Use PyTom when writing, editing, or refactoring Python code. It collects
conventions that prioritize correctness, immutability, strict typing,
maintainability, and minimal boilerplate.

Follow the repository's conventions where they exist. Apply these rules where
the repository leaves a choice or when the user explicitly asks. Open an
on-demand guide when it applies to your task.

## Typing and data modeling

- **Annotate function signatures.** Annotate parameters and return types,
  including `-> None`, on public, private, and nested functions. Let the type
  checker infer local variables.
- **Prefer `object` over `Any` for values of unknown type.** With `object`, the
  type checker requires you to narrow the value before using type-specific
  operations. Keep explicit function and field annotations free of `Any`.
  Inferred `Any` from dependencies is usually acceptable.
- **Use type stubs when available.** They let the type checker verify calls
  into dependencies.
- **Prefer fixing type issues over suppressing them.** If annotations and
  ordinary control flow don't narrow the type enough, prefer an assertion such
  as `assert isinstance(value, ExpectedType)` or `assert value is not None`.
  If the assumption is wrong, the assertion raises immediately. Use `cast()`
  sparingly, when the type is already guaranteed and the checker can't see why.
  Treat `# type: ignore` as a last resort. Keep it on the affected line, specify
  the diagnostic code, and include a short reason.
- **Prefer boundary validation over repeated type checks.** Check data from
  databases, CLI arguments, and APIs as it enters the application. Inside the
  application, trust the type annotations. This catches invalid data at its
  source and keeps validation consistent.
- **Parse, don’t validate.** When only some values of a raw type are valid,
  parse the input into a type that guarantees the invariant. For example,
  prefer a dedicated `Email` type over a plain `str` for email addresses. Have
  `Email` wrap the string and validate it during construction, so any function
  that accepts an `Email` can rely on that check.
- **Prefer a union of distinct types when optional fields imply which case
  you have.** A single model with case-specific optional fields can represent
  incomplete or contradictory states. Give each case its own type with the
  fields it requires. The type checker then catches missing constructor
  arguments and requires callers to narrow the union before reading fields
  specific to one case.

  For example, replace this single fulfillment model

  ```python
  @dataclass(frozen=True)
  class Fulfillment:
      order_id: str
      method: Literal["ship", "pickup"]
      shipping_address: str | None
      pickup_store_id: str | None
  ```

  with a union of the two fulfillment types.

  ```python
  @dataclass(frozen=True)
  class ShipToAddress:
      order_id: str
      shipping_address: str


  @dataclass(frozen=True)
  class StorePickup:
      order_id: str
      pickup_store_id: str


  Fulfillment = ShipToAddress | StorePickup
  ```

- **Make exhaustive handling checkable.** Handle each known variant explicitly
  and put `assert_never(value)` in the final branch. This tells the type checker
  to verify that no value can reach that branch. If you add a variant, the
  diagnostic identifies the unhandled variant at the handler that needs updating.

  For example, a fallback that prints blue silently treats a new color as blue.

  ```python
  class Color(Enum):
      RED = auto()
      GREEN = auto()
      BLUE = auto()
      # Uncomment to add a fourth color later.
      # YELLOW = auto()


  def print_rgb_with_fallback(color: Color) -> None:
      if color is Color.RED:
          print("255,0,0")
      elif color is Color.GREEN:
          print("0,255,0")
      else:
          # Implicitly assumes `color is Color.BLUE`.
          print("0,0,255")
  ```

  With explicit branches alone, a new color produces no output.

  ```python
  def print_rgb_with_conditions(color: Color) -> None:
      if color is Color.RED:
          print("255,0,0")
      elif color is Color.GREEN:
          print("0,255,0")
      elif color is Color.BLUE:
          print("0,0,255")
  ```

  Prefer handling each color explicitly and using `assert_never(color)` in the
  final `else` so the type checker flags any missing case.

  ```python
  def print_rgb(color: Color) -> None:
      if color is Color.RED:
          print("255,0,0")
      elif color is Color.GREEN:
          print("0,255,0")
      elif color is Color.BLUE:
          print("0,0,255")
      else:
          assert_never(color)
  ```

  The same check works in a `match` with a final `case _`, and for closed sets
  represented as `Literal` values or unions of types.

- **Distinguish domain values.** Use `NewType` for values that share a base type
  and are easy to mix up. For example, define `UserId` and `ProductId` over
  `str` for `count_orders(user_id: UserId, product_id: ProductId) -> int`.
  The type checker flags a swapped call like `count_orders(product_id, user_id)`.
  Use a wrapper when the value needs validation or a distinct runtime type.
- **Use read-only collection interfaces.** Use them for collection parameters,
  fields, and return types when consumers only need read access. This makes the
  mutability contract explicit and lets the type checker catch accidental mutations.
  For example, prefer `Sequence[T]` over `list[T]` for positional access, or
  `Collection[T]` when iteration, membership, and length suffice. Prefer
  `Mapping[K, V]` over `dict[K, V]` for key lookup.
- **Use `pathlib.Path` for filesystem paths.** A `Path` annotation distinguishes
  paths from ordinary strings, and the type checker can flag a string passed
  where a path is expected. `Path` also makes path operations concise, as in
  `directory.parent / filename`. Many Python packages accept `Path` directly,
  so string conversion is rarely needed.

## Functions and APIs

- **Prefer explicit, early errors over silent fallbacks.** Silent fallbacks can
  hide failures and leave their causes unaddressed. Give callers enough context
  to understand what went wrong. Reserve fallbacks for expected conditions
  covered by the operation's contract.
- **Avoid defaults for internal parameters and fields.** At public boundaries
  such as CLIs, configuration, and APIs, use a default when omission has a
  clear meaning or preserves existing behavior. Keep the value required when
  the caller should make the decision.
- **Prefer keyword-only parameters when they help callers.** Use `*` when a
  function has many parameters or when positional arguments are easy to mix
  up. Names make each argument's role clear at the call site. For example,
  `copy_report(source=old_path, destination=new_path)`.
- **Keep construction lightweight.** Use constructors to establish valid state.
  Put I/O and expensive setup in named operations so callers can see when they
  happen. Prefer representations that enforce their invariants by construction.
  For inexpensive checks, prefer `attrs.validators` on attrs fields and field
  constraints or `@field_validator` on Pydantic models. When field-level
  validation cannot express the check, use `__attrs_post_init__` for attrs or
  `@model_validator` for Pydantic.
- **Name distinct construction paths.** Give each input representation a named
  factory so callers can see what it expects. For example,
  `Rectangle.from_corners(...)` and `Rectangle.from_origin_and_size(...)`.

## State, lifetimes, and iteration

- **Prefer immutability over mutable state.**
- **Prefer frozen classes.** Prefer `@attrs.frozen` for classes whose state should
  stay fixed after construction. Freezing catches accidental reassignment, and
  stable inputs make derived values easier to cache. When the project's
  dependency constraints rule out attrs, prefer `@dataclass(frozen=True)`.
- **Derive values from stored state.** Expose derived values as properties. When
  the inputs stay fixed and the result is worth caching, prefer
  `@cached_property` over computing and storing it in a post-init hook.
  `@attrs.frozen` supports cached properties on slotted classes. Frozen
  dataclasses support them when the instance has a `__dict__`.

  ```python
  @attrs.frozen
  class Measurements:
      values: tuple[float, ...]

      @cached_property
      def total(self) -> float:
          return sum(self.values, start=0.0)
  ```

- **Guarantee cleanup by construction.** When an operation requires a matching
  cleanup step, prefer an API that exposes it through a context manager.
  The caller declares the lifetime with `with`, and cleanup runs when the
  block exits, including on an early return or exception. Prefer
  `@contextlib.contextmanager` when implementing one. Put setup before `yield`
  and any explicit cleanup in a `finally` block around it.
- **Prefer one-way ownership.** This avoids cycles of strong references that
  rely on the garbage collector for cleanup.
- **Prefer lazy iteration.** For values consumed in a single pass, use a
  generator expression or `yield` to avoid allocating an intermediate collection.
  Use `map`, `filter`, and `reduce` sparingly, when they make the operation easier
  to read. Build a collection when callers need indexing or repeated traversal.
  When allocation cost is negligible, choose whichever form reads more clearly.

## Code organization

- **Give shared rules a single source of truth.** When multiple parts of the
  system must agree on how to derive or interpret a value, define the rule in
  one place so their implementations stay in sync as it changes. For example,
  have both the writer and the reader call `transactions_path(user_id, date)`.
- **Keep generic operations separate from application logic.** Move a generic
  operation to a separate function or perhaps even its own module when it would
  obscure the workflow. This keeps domain decisions visible and makes the helper
  easier to test on its own.
- **Align package boundaries with deployment boundaries.** For independently
  shipped components in one repo, prefer separate packages in a `uv` workspace.
  Each package declares its own dependencies, so you can see what each
  deployment needs.

## Avoid boilerplate

When a task is generic, look for a standard-library feature or a well-tested
package that already handles it. Reuse gives you tested handling of edge cases
and can keep the application code shorter. Keeping general-purpose work in
libraries makes the logic specific to your application easier to follow.

- **Let class libraries supply routine methods.** Prefer `attrs` or `dataclasses` for
  classes defined by their fields, or Pydantic when you need its validation.
  Let the library supply `__init__`, `__repr__`, and `__eq__` so those methods
  follow the fields as they change. Use the default `__str__` when it fits.
  With `attrs` or dataclasses, enable `order=True` when comparing fields in
  declaration order suits the class.
- **Avoid handwritten serialization and deserialization.** Use library
  conversion APIs for JSON, dictionaries, and other standard Python values.
  Reuse validation and field aliases to keep the external format in sync with
  the model. For `attrs`, use an explicit `cattrs.Converter` with `structure`
  and `unstructure`, or use a preconfigured converter for a format such as
  JSON. Register tagged unions with `configure_tagged_union`. For Pydantic,
  use `model_validate` and `model_dump` for Python values, or
  `model_validate_json` and `model_dump_json` for JSON. Declare tagged unions
  with `Field(discriminator=...)`.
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
