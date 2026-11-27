---
name: show-me
description: Help the user understand the current topic visually with concise diagrams, code-shape sketches, and focused HTML artifacts.
---

Help the user understand the current topic of conversation visually. Skip the preamble and keep prose brief. Pick the smallest view that makes the key point clear.

- Show logic or an algorithm as pseudocode:

```text
on(save)
  if content is unchanged
    return cached result
  write new content
  return fresh result
```

- Show runtime control flow as a call tree:

```text
submitForm
  createSession
    persistPrompt
    launchAgent
  navigateToSession
```

- Show UI structure as a component tree, including state and module boundaries that matter:

```tsx
<SessionPage> (apps/example/src/routes/session.tsx)
  useSessionEvents()
  <SessionToolbar>
    <RunSkillButton> (packages/ui)
```

- Show file responsibility or a broad refactor as a shallow file tree:

```text
src/
├── commands/       # parses user actions
├── sessions/       # owns session state
└── transport/      # sends API requests
```

- Show component interaction, control flow, or data flow with Mermaid:

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant Daemon
    User->>UI: choose command
    UI->>Daemon: send expanded prompt
    Daemon-->>UI: stream result
```

- Use `diff` when the point is what changes and the surrounding shape already exists. Match the diff shape to the topic.

For a component change:

```diff
 <SessionPage>
   useSessionEvents()
   <SessionToolbar>
+    <RunSkillButton />
   <SessionTimeline>
+    <SkillResultCard />
```

For a file-layout change:

```diff
 src/
 ├── commands/
+│   └── show-me.ts       # expands the slash command
 ├── sessions/
-└── transport.ts
+└── transport/
+    ├── client.ts
+    └── stream.ts
```

For a call-tree or call-stack change:

```diff
 submitForm
   createSession
     persistPrompt
+    expandSkillMention
     launchAgent
-  navigateToSession
+  navigateToSession
+    subscribeToEvents
```

For a state or control-flow change:

```diff
 on(save)
-  write content
+  if content is unchanged
+    return cached result
+  write new content
+  invalidate cache
```

- Show the whole block when most of it is new, when omitted context would hide ownership or order, or when the user needs a copyable target shape:

```ts
function expandSkill(command: string): string {
  const skillName = command.slice(1)
  return `use the ${skillName} skill`
}
```

- For a visual UI, layout, state comparison, or concept too dense for Mermaid, write one focused HTML file — a diagram, an infographic, or a short slide deck, whichever fits the point. Match the product's colors, type, spacing, and components; use real labels and data; support desktop and mobile. Then open it for the user:

```
Bash(open path/to/show-me-{description}.html)
```

- For AI agent architecture (how an agent, its prompt, its tools, or its orchestration works), always draw the flow as an n8n-style workflow canvas in one HTML file. The user thinks in n8n and wants to see what happens behind the scenes this way:
  - One node per element, laid out left to right in execution order: trigger, deterministic nodes that run before the AI (signature check, dedupe, identification gate, IF/Switch), the AI Agent node, and the output nodes after it.
  - Under the AI Agent node, hang its attachments the way n8n does: chat model, memory, the main prompt, and each tool. Under each tool, hang its sub-tools and internal IF branches.
  - Label every branch with the condition that selects it, so the reader can tell which scenario goes where.
  - Make every node clickable. The detail panel shows what happens inside: what it checks, each branch and its outcome, the endpoints it calls (route, parameters, number of calls, cache), what it returns, what it does on error, and the `file:line` it comes from.
  - Mark deterministic nodes and AI-decided nodes with different visual styles, and show how many external calls each node makes.
  - Offer a scenario selector that highlights the path a typical case takes through the canvas.

### guidance

Place each visual next to the short text it supports. Keep only the calls, files, props, states, and boundaries needed to answer the user's current question or the options to resolve the current discussion point.

Explain behavior before code: whenever a diagram, call tree, diff, or short prose names a function, class, field, or file, pair it with a brief plain-language phrase explaining what it does in practice (e.g. inline comments in diffs/trees or a short sentence right before the visual). Avoid walls of unexplained code identifiers.

You may use one of these, you may use several, it is unlikely you will use all of them. Use your judgement and don't overwhelm the user.
