# From first visit to uninstall

Someone sends you a link to a release. You want to try the tool on a
machine you already use. Six months later, a colleague has to undo an
update on that machine. **Can both of you find the right instructions
and tell when you're done?**

## Give each reader a way in

Lead the repository with what the software does, who it's for and one
useful result. From the README and a release page, help people find the
instructions for the version and platform they have.

**For users**, show what to have ready, which account to use and what
will change. Help them choose between a fresh install and an existing
setup. Keep troubleshooting, recovery and removal within reach of the
first steps.

**For contributors**, map the code to the tasks it supports. Show how to
build locally, test safely and submit a change for review. Give maintainers
a separate place for publishing instructions so someone installing the
software can follow the guide without sorting through release procedures.

[Buzz Server's README](https://github.com/j2-ms/buzz-server/blob/main/README.md)
gives each reader a starting point. Users can follow the
[installation and upgrade guide](https://github.com/j2-ms/buzz-server/blob/main/docs/releases.md).
Contributors can start with the
[code and test map](https://github.com/j2-ms/buzz-server/blob/main/CONTRIBUTING.md#code-map).

## Take someone to a useful result

Explain the source of the software, how to verify it and why a step needs
extra access. Make the checks easy to follow and keep them intact. If
something is missing, say what the person can fix and when to ask an
administrator.

After installation, show what was installed, where it went and how to
check which copy is running. Then offer a safe first task and explain what
success looks like. For an inspection tool, can the operator identify which
machine answered and what the tool could verify?

## Make the way back clear before an update

Tell people what changes, what keeps running and what to finish or save
first. Explain what rollback restores, what it leaves in place and whether
the older version can read newer data. Give people recovery instructions
they can use even if the new program won't start.

After the change, check the active version and repeat a meaningful task.
If the connection drops, help people establish which step completed before
they act again. [Stacksmith's rollback guide](https://github.com/j2-ms/stacksmith/blob/main/docs/release.md#interruption-and-rollback)
shows how to check the active executable and the operation journal before
restoring a saved copy.

## Try a release candidate through the usual updater

Keep ordinary updates on stable releases. When a project offers an early
trial, let someone opt in to one verified candidate on one installation.
They shouldn't need a separate install, a custom build or a second host.
Show the exact version, the effects on running services and stored data,
and how the next ordinary update will work.

Test the way back before offering the trial. It must work even if the new
program won't start. If the old version can't read the new data, restoring
just the executable won't help. Don't offer an in-place trial without a
safe recovery path.

Decide separately whether to promote the candidate to stable. Publish the
same files you tested. If they change, give the new candidate its own
version and test it again.

## Make it easy to leave

Before removal, show what depends on this installation, what will stop and
what will remain. A scheduled job might need the program long after the
last interactive session. If removal would strand a dependent service,
explain the obstacle and how to hand off responsibility safely.

Treat erasing private data as a separate decision. Explain how to verify
removal, find retained data and reinstall without losing prior work. Keep
those instructions available after the software is gone. For example,
[Buzz Server's uninstall guide](https://github.com/j2-ms/buzz-server/blob/main/docs/releases.md#uninstall-the-cli)
explains which agents block removal and which keys and settings remain.

On reinstall, look for existing work before offering a fresh start. Show
what the program recognizes, what it can reuse and what it couldn't check.
Ask before replacing anything. For example, a reinstalled management tool
should find the running service without creating a second copy. Ask
whether to resume managing it.

## Try both paths

Give one person a release page and a disposable environment. Ask them to
get a useful result, update, recover and remove the tool. Give another
person the repository and a small change to test. Watch where each person
ends up reading instructions meant for the other. Fix the first wrong turn
and try again.

A returning user can tell you whether an update preserved their work.
To find out whether a newcomer can get started without help, watch a
newcomer try. Say which experience you observed and which remains untested.

[Engineering principles](../PRINCIPLES.md) · [Command-line experiences](cli.md)
