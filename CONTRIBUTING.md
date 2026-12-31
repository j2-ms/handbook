# Contributing to the j2-ms engineering handbook

Start with the [engineering principles](PRINCIPLES.md) when planning,
writing or reviewing a change. Show a task someone tried, where they
hesitated and how a different design helped. Use fictional data.

## Choose where the lesson belongs

- A decision that applies across products belongs in [the principles](PRINCIPLES.md).
- A task in a terminal belongs in [command-line experiences](experiences/cli.md).
  Put reusable rendering behavior in [j2-ms/cli](https://github.com/j2-ms/cli).
- A first install, update, recovery or removal belongs in
  [installed software](experiences/installed-software.md).
- Keep specific guarantees, such as access restrictions and compatibility
  promises, with the project and the tests that protect them. Pin dependency
  versions in the project's build files. Put test commands in its contributor
  guide.

## Help a project adopt the guidance

Link the principles and relevant experience guides from the project's
`CONTRIBUTING.md`. Describe how to apply them to a real change and how to
verify the result. Use a short root `AGENTS.md` to direct coding agents
to that guide before planning, implementing or reviewing changes.
Keep personal settings and machine paths local.

## Check the change

Follow the links from the [handbook index](README.md). Check that each
example still works in its project and makes sense to someone returning
after an interruption. Run `git diff --check` and request independent
review in a pull request. Explain which observations came from users,
which came from tests or agent walkthroughs and what remains uncertain.
