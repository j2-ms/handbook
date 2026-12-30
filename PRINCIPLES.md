# Engineering principles

Our software must be **secure, convenient and delightful for users**.
Apply all three to every engineering decision. If any one falls short,
the work isn't done.

As you plan, build and review a change, ask what it protects, what work
it saves people and what they'll be glad you thought of. When a safeguard
adds work, keep the protection and let the software handle the parts
that don't need human judgment.

Consider a background import that stops halfway. Before it resumes,
check that the person still has permission to import the data. Skip the
rows already imported. Take the person straight to any rows they need
to fix.

## Take responsibility for the whole experience

Follow the task from the user's starting point through to the result,
including steps you didn't change. Consider both first use and everyday
work. What does each prerequisite, interruption or detail help someone
decide or do? What could the software handle for them?

A test can confirm that an update shows recovery instructions. Try the
update from the version people already have. If the connection drops
and the new version won't start, can they still find and use those
instructions?

## Design the conversation before you code

Sketch what someone sees and does from the moment they start to the
first useful result. Include one mistake and a return after an
interruption. A few lines of dialogue or a rough screen can be enough.

- What did the person come here to do? How will they know they're done?
- What can the software find out, remember or do for them?
- Which decisions belong to them? Can they see the consequences and
  decline before anything changes?
- If they make a mistake, how can they put it right?
- If they stop here, what will they find when they come back?

For example, someone sharing a document chooses a colleague by name.
The software looks up the account. If two people share that name, show
what distinguishes them before granting access. If the sender picks the
wrong person, let them revoke access. After a lost connection, show who
has access now before offering to send another invitation.

Review the sketch while the design is easy to change. Then compare it
with the actual experience. Where did the person have to look something
up, repeat a decision or guess? What would they have done without the
product, and was the extra effort worth it?

## Use plain language

Our software products must follow
[ISO 24495-1:2023, *Plain language — Part 1: Governing principles and guidelines*](https://www.iso.org/standard/78907.html).
This applies to labels, prompts, error messages, command help and
documentation. Start with what matters to the reader. Check that they
can find what they need, understand it and use it to complete the task.

## Respect people's time

Start with the outcome someone came for. Give a newcomer a short path to a
useful result and a regular user a direct route back to it. Keep everyday
tasks fast. When work takes time, say what is happening and whether anyone
needs to act.

## Delight through thoughtfulness

Notice where people stop to copy a value, switch windows or repeat an
answer. Even with perfect instructions, would they still need to do it?
Let the software carry forward what it already knows. Someone fixing a
misspelled project name should keep the description they just wrote.
Give the same care to the experience with a keyboard, a screen reader or
a small display.

## Make the safe path easy

Ask for the least access the task needs. Protect private data by default,
including in diagnostics. Before a consequential change, make the target,
impact and recovery options clear. Say when a change is irreversible. If
the target or impact changes after review, ask for a fresh decision.

Enforce safeguards where the change happens. Test that the service
refuses a direct request from someone without permission and leaves
the protected data untouched.

## Apply all three to a confirmation

A writer can undo an edit to a heading, so let them keep writing.
In this editor, deleting a draft is permanent. Ask first.

> **Delete the draft of "Getting started"?**
>
> The published page will stay online. You can't recover this draft.
>
> **Keep editing** · **Delete draft**

- **Secure.** Give **Keep editing** initial focus. Closing the dialog
  keeps the draft. Even if a request skips the dialog, the service must
  check the writer's permission and delete only the exact draft and
  version they reviewed.
- **Convenient.** Let the writer decide right there. The editor can send
  the draft ID and version without asking the writer to copy them.
- **Delightful.** If the writer keeps editing, restore the cursor and
  selection exactly where they were. After deletion, offer a link to
  the published page.

Before the writer chooses, can they tell what they'll lose, what will
stay online and whether they can get the draft back?

While the dialog is open, save an edit in a second window. Choose
**Delete draft** in the first. The new version must survive. Show what
changed and let the writer decide again.

## Earn trust through honesty

Say what the software observed, what it changed and what remains unknown.
An unreadable inventory is different from an empty one. When a connection
drops during a change, help the operator establish what happened before
offering to try again. Design for that interruption from the start.

## Design for longevity

Give each rule one clear home in the code. Use names that match the
domain. Choose dependencies the next maintainer can understand, update
and replace. When a constraint is surprising, explain why it exists and
write a test that would catch a regression.

## Be consistently excellent

Let people carry what they learned in one product into the next. If
"preview" means they can look around without changing anything, honor
that expectation wherever the word appears. Leave room for each platform's
conventions and each project's existing commitments.

## Keep improving

Watch someone try a real task without coaching. Pay attention to the first
hesitation, even on a successful run. Fix the cause, try again and share
what worked. A lesson from one product can make the next one better.
