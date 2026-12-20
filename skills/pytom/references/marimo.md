# marimo notebooks

Prefer marimo notebooks for research code, experiments, demos, dashboards, and
other tools that need a graphical interface. Reactive execution keeps dependent
cells up to date as inputs change, and marimo stores notebooks as Python files
that are easy to review in Git.

**Use the marimo team's skills when they fit the task.** The team maintains
several skills for working with marimo. Check which ones are already available
and use the relevant ones. [marimo skills](https://github.com/marimo-team/skills)

**Use `marimo-pair` when live notebook interaction helps.** Start the notebook
or connect to an existing session. Run Python in the notebook's kernel to
explore loaded data, test hypotheses, and inspect plots and other visualizations.
Use this both when developing the notebook and when using it as a research tool.
[`marimo-pair` skill](https://github.com/marimo-team/marimo-pair)

**Keep project-wide logic in Python modules.** Put code that belongs to the
wider project in dedicated modules and import it into the notebook. For example,
import the project's data loader and use the notebook to select and clean the
data for a particular analysis and plot the results.
