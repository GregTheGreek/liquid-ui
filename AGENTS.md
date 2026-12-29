# Working on Liquid UI

This repository distributes a coding-agent prompt, not an example app. If asked to apply Liquid UI, work in the app the user identifies. Ask for its location if it’s missing.

- [LIQUID.md](LIQUID.md) is the source of truth. Keep it usable when pasted alone, without links, tools or dependencies specific to this repository.
- [README.md](README.md) is the entry point for people. Keep the copyable request and raw link working.
- [SKILL.md](SKILL.md) is an optional entry point for agents. Keep the instructions in the prompt, not in two places. The two files must work together outside this repository.

## Checks before sharing

Read the prompt in isolation. Check Markdown links, the skill’s YAML frontmatter and its relative link from a copy containing only the two skill files. Check the worked example by hand. Keep claims about checked-in, rebuilt and independently loaded extensions distinct.

Use these prompts to review the skill. They describe expected behavior, not test results.

| Request | Expected behavior |
| --- | --- |
| “Make the project dashboard extensible so other agents can add their own cards.” | Use Liquid UI. Reuse existing APIs and prove a contribution can be disabled. |
| “Make this button look like liquid glass.” | Do not activate the skill or add extension infrastructure. |
| “Add Liquid UI to the installed app. I have no source or extension API.” | Explain what’s missing and ask for source or a supported integration path. Don’t promise live loading. |
| “Use Liquid UI for our order summary. All code must ship in a signed build.” | Use a reviewed build-time extension and document the rebuild requirement. |
