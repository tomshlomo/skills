# Command-line interfaces

**Prefer `jsonargparse` for CLIs.** When the project leaves the choice open,
build the CLI around a typed function. `jsonargparse` can derive arguments
from its signature and help text from its docstring. It also supports YAML
config files with command-line overrides, so you get an expressive interface
with little parser code to maintain.

```python
from datetime import date

from jsonargparse import CLI
from jsonargparse.typing import register_type


def main(user_id: int, date: date) -> None:
    """Show a user's orders for a day."""
    ...


if __name__ == "__main__":
    register_type(date, serializer=date.isoformat, deserializer=date.fromisoformat)
    CLI(main)
```

**Put variations in config files.** Prefer a small set of reusable scripts with
named configs for different inputs and settings. Nearly identical scripts make
it hard to find the right one and keep shared behavior up to date. Organize
related configs in a hierarchy when it makes them easier to find.

**Keep the CLI entry point thin.** Let it parse arguments and config, set up
logging, and call the typed function that does the work. That function can also
be called directly from tests, notebooks, or other Python code.
