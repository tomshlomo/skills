# Project structure

**Align package boundaries with deployment boundaries.** When a repository
contains independently deployed services or a separately distributed SDK,
prefer a `uv` workspace with a package for each component. Give each package
its own dependency declarations so it can be built and shipped independently.
Put code used by multiple components in shared workspace packages, and have
each consumer declare which shared packages it uses. This makes it easier to
see where code belongs and what each component needs.
