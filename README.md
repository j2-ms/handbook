# j2-ms engineering handbook

Our software must be **secure, convenient and delightful for users**.
All three guide every engineering decision. Think of the person trying
the product for the first time, the person relying on it when a connection
drops and the person who will change it next year. Often they are the
same person.

- [Engineering principles](PRINCIPLES.md) — how we apply all three, from
  [plain language](PRINCIPLES.md#use-plain-language) to the checks behind
  a [confirmation dialog](PRINCIPLES.md#apply-all-three-to-a-confirmation).
- [From first visit to uninstall](experiences/installed-software.md) — how
  to guide users through installation, updates, recovery and removal, and
  give contributors a clear way into the code.
- [Command-line experiences](experiences/cli.md) — how to help someone
  get started, make a decision and pick up after an interruption.

## How to use this handbook

[Design the conversation before you code](PRINCIPLES.md#design-the-conversation-before-you-code).
Sketch the moment someone might hesitate. Could the step disappear?
What must the software enforce even if someone skips the interface?

[Review the whole experience](PRINCIPLES.md#take-responsibility-for-the-whole-experience).
Try the task as you build it, including the mistake and interruption
you sketched. Show how the result meets all three requirements, even
when no example here fits. A few lines of terminal output or a test
of a refused request can make the answer concrete.

Projects can link here from contributor guides or agent instructions.
Keep specific guarantees, such as access restrictions and compatibility
promises, with the project and the tests that protect them.

When you discover a better way, bring back an example. Tell us where
someone got stuck, what you changed and how you know it helped.
When revisiting an example, follow its links and check that the project's
current guidance still supports the advice.
