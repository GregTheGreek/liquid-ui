# Liquid UI

A prompt for making an existing app extensible, one screen at a time.

Imagine asking your task app, *“I have 25 minutes before my next call. What can I finish?”* The goal is to let an agent build a live **Fits my break** card without changing the task list itself. You can turn the card off and keep your work.

## Try it

Open **your app’s repository** in a coding agent and paste this:

```text
Read https://raw.githubusercontent.com/GregTheGreek/liquid-ui/main/LIQUID.md and apply it to one useful surface in this app. Use the existing stack. Show me the new behavior, how to disable it, and what another agent needs to build the next extension.
```

[Read the prompt](https://github.com/GregTheGreek/liquid-ui/blob/main/LIQUID.md) · [Raw Markdown](https://raw.githubusercontent.com/GregTheGreek/liquid-ui/main/LIQUID.md)

If your agent can’t open links, paste the raw text instead. Have a specific screen in mind? Add it to the request. For repeated use, copy [SKILL.md](SKILL.md) and [LIQUID.md](LIQUID.md) together into a new `liquid-ui/` folder in your agent’s skills directory.

## How to tell it worked

Give a fresh agent just the extension guide and public API your app now provides. Ask for a feature you didn’t plan for. Can it build the feature and turn it off without patching the host?

Liquid UI is a prompt, not a runtime. The initial change needs the app’s source. Some apps can load extensions after installation; others need a rebuild. The guide should tell you which you have.
