# Add Liquid UI to this app

Make **one part of this existing app** extensible. Implement the change in this repository, using its language, framework, conventions and tests. Keep the app useful with every extension turned off.

**The test:** A fresh coding agent, given only the public extension contract, its guide and a place to put an extension, can add a behavior we didn’t plan for and disable it again. It shouldn’t need to read or patch host internals.

## 1. Pick the first surface

Read the repository instructions. Follow one real interaction from the view to its state owner, actions and persistence. Look for existing plugin APIs, contribution slots, commands, view models, settings and test fixtures. Reuse them. If the app already has a suitable extension point, build on it rather than wrapping it in a second system.

Use the screen or workflow I named. Otherwise pick a small, frequently used area where a new behavior would save real work. State the user request, the concrete files involved, and what must stay unchanged. Then implement the smallest end-to-end change. If you lack the app source or need a new privilege, stop and ask for what’s missing.

## 2. Decide what can run

Choose the least powerful mechanism that supports the request. State who authors a change, who approves it and when it loads.

- **Data:** For layout, options and combinations of existing parts, accept only validated, bounded values and known IDs. Treat model replies and imported files as untrusted data. Preview a complete change before saving; reject an invalid batch without applying any of it. Don’t interpret strings as code, commands or arbitrary paths into app state.
- **New behavior:** Prefer the app’s existing extension mechanism. If it has none, start with a reviewed module built with the app, in a documented extension directory. Make registration automatic or use a public registration file. Don’t make authors edit a private switch statement. A rebuild is fine; say so.
- **Independently loaded code:** Use it only where the platform and the app’s trust model allow it. In-process plugins are trusted code, even with typed APIs. For untrusted generated code, require real isolation, explicit grants, bounded execution and a validated message boundary. If those don’t exist, stay with reviewed, built-in modules. Don’t weaken platform protections, add an evaluator or give generated code the host’s privileges.

A profile can select installed capabilities. It cannot invent an implementation. A coding agent can author that implementation without becoming part of the running app.

## 3. Make a small public contract

Use the host’s native types or schemas. Give the surface a stable name and a contract version. Expose only what a useful extension needs:

- **Data:** a read-only snapshot or subscription scoped to what the user can see. Specify identity, ordering, units, missing values and when updates arrive. Don’t pass the entire store, database, editor or credentials.
- **Actions:** named, typed requests to existing host operations. The host rechecks permissions and current IDs at the time of use. Preserve the app’s confirmation and undo rules. Rendering should never trigger a write.
- **Views:** separate the model from its default view. Let a replacement render the same model or wrap the built-in view. Keep an accessible default and a deterministic rule for conflicting replacements.
- **Contributions:** provide a named place for multiple additions, such as cards after a summary or commands in an existing menu. Define stable extension IDs, ordering, duplicate handling and cleanup. Have a built-in part use the same public path so the example can’t rely on special access.

Keep the extension’s logic in the extension. The host owns domain state, navigation and permissions. Don’t add a branch to the host for each feature. Prefer a small change to the current screen over a new app shell, service, dependency or chat interface.

If the app already accepts natural-language customization, derive its list of available changes from the same declarations. Give the model only the request and the minimum approved context. Bind live data locally. Show what actually changed; if a request needs a missing capability, name it rather than pretending a layout change delivers it.

## 4. Let the user take it back

Use the app’s settings to enable, disable and reset the change. Persist only the intended preferences, scoped to the right user or workspace and keyed by extension ID and schema version. Validate on load. Migrate known older settings or fall back safely without overwriting unreadable data.

Keep the main view’s identity stable. Switching views or disabling an addition must preserve selection, drafts, focus and domain undo history. Dispose of subscriptions, timers and pending work; ignore late results. If an extension is missing, fails or targets an unsupported version, keep the default usable and explain how to recover. Keep the off switch outside the replaceable area. Disabling a view must not undo the user’s actual work.

## 5. Build something the app didn’t do before

Implement one useful extension through the public contract. It must react to real app data or provide a new interaction. Changing a color or moving an existing control is not enough.

**Worked example — a task list.** Adapt the pattern, not the domain.

> I have 25 minutes before my next call. Show me what I can finish, in priority order.

The host exposes visible open tasks in priority order, each with an ID, title and optional estimate in minutes, plus `openTask(id)`. The existing summary is the default view. An ordered slot below it accepts cards. The host knows nothing about fitting a break.

A **Fits my break** card owns a configurable time budget. Walk the tasks in order. Include a task if its positive estimate fits the remaining minutes, then subtract it. Skip tasks that don’t fit and flag missing estimates separately. With estimates of 15, 20 and 10 minutes, a 25-minute break selects the first and third. Clicking a result asks the host to open it. Completing a task updates the card. Turning the card off leaves the completed task completed.

Notice what didn’t go into the host API: a `fitsMyBreak` flag or a method that computes the answer. The next author gets the underlying facts and actions, not a list of features we anticipated.

## 6. Hand it to the next agent

Write a short extension guide in the app repository and link it from the project’s existing developer or agent instructions. Include the public types and imports, supported versions, a minimal working example, sample data, permissions, lifecycle, failure modes, and exact steps to register, run, test, disable and remove an extension. Say whether an installed copy is enough or which build and signing steps are required. Keep the guide usable without a tour of the source tree.

Run the relevant project checks. Exercise the default, two contributions together, a replacement and its fallback, live updates, invalid or incompatible input, and disabling during active work. Verify preferences survive reopening and reset restores the default. Check keyboard access and focus. Fix failures caused by the change.

Then freeze the contract. Ask a fresh agent, if available, to try a **different** feature chosen after the contract was written. Give it only the guide, public API, fixtures and documented extension workspace. Allow changes only there and in documented registration or settings. If you claim post-install loading, test against an unchanged installed build with no host checkout. Otherwise rebuild through the documented path. A private import, host patch or new one-off flag means the contract needs work.

Include a ready-to-paste handoff like this, filled in for the app:

> Using only [guide] and [public API], build [new behavior] in [extension workspace]. Show it reacting to a change, then disable it without losing my work. If you need to change the host, stop and describe the missing contract.

If a fresh agent or target build isn’t available, mark the test unverified. Don’t present your own walkthrough as an independent test.

Return the feature and how to try it, the files changed, the contract and guide paths, how to turn it off, what trust or rebuild it requires, and which checks actually passed. Do not publish or deploy the app as part of this task.
