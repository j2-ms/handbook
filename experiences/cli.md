# Command-line experiences

A good CLI is easy to approach, quick to use repeatedly and calm when
something goes wrong. Imagine returning to a narrow SSH window after a
phone call. **Where am I? What happened? Is it waiting for me? What can I
safely do next?**

## Make the first useful result easy to find

Start with a task someone recognizes and a command they can safely try.
Give each command help that explains what it needs, what it changes and
how to use it in a realistic example. Let experienced users go straight
to the same task with explicit arguments.

When people return, give them their bearings. A named target, an unfinished
step or one urgent finding can be more useful than a complete command list.
Keep the rest of the evidence easy to reach.

## Put the important fact first

Imagine a [Stacksmith inspection](https://github.com/j2-ms/stacksmith/blob/main/docs/operators.md#first-look-before-installation)
that read the container list but left other questions open. Here's a
possible summary using fictional data.

```text
compute · Partial inspection
12 containers seen
Credentials and journals unchecked
Check journals directly on compute

Review remote findings
  stacksmith doctor operator@compute
```

The count tells the operator what the tool saw. The next command explains
the remote findings. Checking the journals still requires access on the
host. If the container list itself was unavailable, say so in place of
the count.

Use spacing and plain words to distinguish progress, results, warnings and
questions. Color and symbols can help people scan. Keep the meaning clear
in monochrome and with a screen reader. Let prose wrap. Give a command
its own line, free of decoration and inserted line breaks. Include the
chosen target when it's safe to do so. Treat remote data as untrusted
text, especially in copyable commands.

## Reuse terminal components

For human output in Go and Python CLIs, use the
[j2-ms CLI components](https://github.com/j2-ms/cli/blob/main/USAGE.md)
for grouped help, checks, confirmations and next steps. If the product
has its own renderer, keep routine fixes there. Follow the project's
migration plan and pin a reviewed revision when adopting the library.

If a reusable interaction is missing, consider extending the library
before writing a product-specific renderer. Keep decisions, private
input and the script interface in the application.

## Make each choice clear

Name the actual phase before a long wait. When it's time to answer, make
the choice and its default obvious. Explain a mistake next to the question,
keep unrelated answers and let the person back up or leave.

Before a consequential change, show who or what it affects and what will
stay untouched. Give the operator time to review or decline. Ctrl+C, a
disconnect and end of input never count as approval. Keep secrets out of
arguments, shell history, progress messages and error reports.

## Help people pick up where they left off

The right advice depends on the last confirmed step. In
[Buzz Server setup](https://github.com/j2-ms/buzz-server/blob/main/docs/setup.md#come-back-tomorrow),
leaving before approval discards the setup answers. After approval, the
operator can continue with the same agent ID. If the connection drops
during startup, the CLI can suggest a check like this one.

```text
I couldn't confirm that scout started.
Check its status before trying again.

  buzz-server status scout
```

When [Stacksmith applies a plan](https://github.com/j2-ms/stacksmith/blob/main/docs/operators.md#agent-contract),
a lost receipt can leave the outcome unknown. Point to the host and its
operation journal. Help the operator establish what changed before
deciding how to proceed. Never retry a change automatically just because
the connection dropped.

## Respect scripts as well as people

Keep machine-readable modes free of questions and decoration. Make sure
redirected output stays usable without a terminal. Honor the project's
documented stdout, stderr, data formats and exit codes on failure as well
as success. A script should be able to distinguish a partial result from a
complete one without parsing human prose.

Let menus, direct commands and automation share the same checks. Changing
how a result looks should leave the underlying decision intact.

## Try it with someone

Give someone a goal on a disposable setup. Watch what happens after a
typo, a wait or a disconnect. Can they tell what changed and what to do
next without your help? Notice where they scroll back, guess or open
another window.

Try a narrow terminal and an ordinary one, for example 44 and 80 columns.
Check plain output and a pipe. A terminal test can catch a line break in
the middle of a command. Watching someone use the tool tells you whether
they knew which command to copy.

[See a first-use trial](https://github.com/j2-ms/buzz-server/blob/main/docs/first-run-trial.md)
· [From first visit to uninstall](installed-software.md)
· [Engineering principles](../PRINCIPLES.md)
