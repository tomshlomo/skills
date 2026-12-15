# marimo notebooks

Prefer marimo notebooks for research code, experiments, demos, dashboards, and
other tools that need a graphical interface. Reactive execution keeps dependent
cells up to date as inputs change, and marimo stores notebooks as Python files
that are easy to review in Git.

**Keep project-wide logic in Python modules.** Put code that belongs to the
wider project in dedicated modules and import it into the notebook. For example,
import the project's data loader and use the notebook to select and clean the
data for a particular analysis and plot the results.
