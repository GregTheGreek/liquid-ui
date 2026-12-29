---
name: liquid-ui
description: Helps a coding agent retrofit an existing app with an extensible UI surface. Use when a developer asks to add Liquid UI, make a screen pluggable, or let future agents add and disable new views or behavior without patching the host. Not for visual restyling, glass effects, or editing Liquid templates.
---

# Liquid UI

Work in the target app’s repository. Read [LIQUID.md](LIQUID.md) **beside this skill**, not a same-named file in the target app. Follow that prompt with the user’s requested surface and constraints. If the file is missing, ask for the companion prompt rather than fetching a different version.

For example, “make my dashboard accept new cards” targets a contribution slot; “let teams replace the order summary” targets a view over the existing model. In both cases, demonstrate a new behavior through the documented contract.

Before finishing, check that the default still works, the change can be disabled, and the handoff test is either verified or explicitly pending. Report any rebuild or trust requirement.
