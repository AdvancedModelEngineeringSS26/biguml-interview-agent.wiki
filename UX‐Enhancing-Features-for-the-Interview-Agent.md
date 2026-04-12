# VS Code Chat API — UX-Enhancing Features for the bigUML Interview Agent

> **Research question:** What VS Code Chat API features could improve the UX of a chat agent?
> Topics covered: chat variables / context references, progress indicators, code blocks, file trees, response stream types, follow-ups, tool confirmations, and more.

---

## 1. Response Stream Output Types

The `ChatResponseStream` (the `stream` parameter in the request handler) is the main surface for delivering a rich UX. It supports several distinct output types that can be freely combined in a single response.

---

### 1.1 Code Blocks (via Markdown)

Fenced code blocks rendered inside `stream.markdown()` get full VS Code treatment: syntax highlighting, IntelliSense-like formatting, and an interactive **"Apply to editor"** action button.

```typescript
stream.markdown(
  '```langium\n' +
  'ClassDiagram ecommerce {\n' +
  '  Class Customer {\n' +
  '    name : String\n' +
  '    email : String\n' +
  '  }\n' +
  '  Class Order {\n' +
  '    id : String\n' +
  '    total : Double\n' +
  '  }\n' +
  '  Association Customer_Order from Customer[1] to Order[0..*]\n' +
  '}\n' +
  '```'
);
```

**Relevance for `@biguml`:** Show the Langium `.uml` text representation of the diagram before committing it to a file, letting the user review it first.

---

### 1.2 Command Buttons

Render a standalone button that invokes a VS Code command. Useful for clear calls-to-action that stand out from the prose. Multiple buttons can be streamed in sequence to give the user distinct choices.
 
```typescript
// After streaming the plan markdown, present three action buttons:
 
// ✅ Apply all — execute every planned tool call
stream.button({
  command: 'biguml.applyProposal',
  title: vscode.l10n.t('✅ Apply all changes'),
  arguments: [{ planId, mode: 'all' }]
});
 
// ⏭️ Skip one — drop a specific change and apply the rest
stream.button({
  command: 'biguml.applyProposal',
  title: vscode.l10n.t('⏭️ Skip Customer class'),
  arguments: [{ planId, mode: 'skip', skipStep: 'Customer' }]
});
 
// ❌ Abort — discard the entire plan, nothing is written to disk
stream.button({
  command: 'biguml.abortProposal',
  title: vscode.l10n.t('❌ Abort'),
  arguments: [{ planId }]
});
```
 
**Relevance for `@biguml`:** Giving the user four buttons — apply all, apply this change, skip a specific element, abort — covers the most common review decisions without requiring a follow-up chat message for each one.

---

### 1.3 Progress Messages

Render an ephemeral in-line progress message during long-running operations. Multiple calls create a running log of steps.

```typescript
stream.progress('Analysing your requirements…');
// ... later ...
stream.progress('Generating class relationships…');
// ... later ...
stream.markdown('✅ Done! Here is your diagram.');
```

**Relevance for `@biguml`:** The interview agent involves several async steps (LLM call → tool invocations → file writes). Progress messages keep the user informed and prevent the UI from appearing frozen.

#### Step-counter pattern during multi-step validation

When the user must validate a series of proposed changes one by one, embed a step counter in the progress message so they always know how far along the process is.

```typescript
const changes = [addCustomer, addOrder, addProduct]; // list of planned tool calls
let step = 0;

for (const change of changes) {
  step++;
  stream.progress(`Applying change ${step} of ${changes.length}: ${change.description}…`);
  await applyChange(change);
}

stream.markdown(`✅ All ${changes.length} changes applied.`);
```

**Relevance for `@biguml`:** After the user approves the plan (see Section 11), each tool invocation (`biguml-add-node`, `biguml-add-edge`, …) increments the counter. The user can see "Applying change 3 of 7: Adding association Customer → Order…" and knows the agent is progressing rather than stuck.

---

### 1.4 References (Cited Sources)

Append a collapsible "References" list at the bottom of the response, linking to files, file ranges, or external URLs. This tells the user which resources were used as context.

```typescript
// Link to the entire .uml file that was modified
stream.reference(vscode.Uri.file('/workspace/ecommerce.uml'));

// Link to a specific line range inside a file
stream.reference(new vscode.Location(
  vscode.Uri.file('/workspace/ecommerce.uml'),
  new vscode.Range(10, 0, 25, 0)
));
```

**Relevance for `@biguml`:** After reading or modifying a `.uml` file via a tool, reference it in the response so users can navigate directly to the file.

---

### 1.5 Inline Anchors

Render an inline hyperlink to a workspace symbol or file location, shown as a "pill" inside the text (as opposed to the reference list at the bottom).

```typescript
stream.anchor(
  new vscode.Location(vscode.Uri.file('/workspace/ecommerce.uml'), new vscode.Position(12, 0)),
  'Customer class'
);
```

**Relevance for `@biguml`:** When the agent explains a UML element it just created, anchor it to the exact line in the `.uml` file so the user can jump there directly.

---

## 2. Chat Variables / Context References

When the user types `#`, VS Code shows a context picker. Attached references arrive via two separate properties:
 
- **`request.references`** — concrete attachments (`#file`, `#selection`, editor ranges)
- **`request.toolReferences`** — higher-level references (`#codebase`, `#folder`) that require invoking a tool to resolve
 
> ⚠️ **Do not hardcode `ref.id` strings.** These internal values are not part of the stable API and have already changed once. Instead, check the runtime type of `ref.value`:
 
```typescript
for (const ref of request.references) {
  if (ref.value instanceof vscode.Uri) {
    // #file — user attached a file
    const content = await vscode.workspace.fs.readFile(ref.value);
    const umlText = Buffer.from(content).toString('utf-8');
  } else if (ref.value instanceof vscode.Location) {
    // #selection — user attached a text range
    const doc = await vscode.workspace.openTextDocument(ref.value.uri);
    const selectedText = doc.getText(ref.value.range);
  }
}
```
 
As a zero-effort alternative, **auto-detect the active editor** without requiring the user to type `#file` at all:
 
```typescript
const activeEditor = vscode.window.activeTextEditor;
if (activeEditor?.document.fileName.endsWith('.uml')) {
  const umlText = activeEditor.document.getText();
}
```
 
> **Note:** A `chatVariableResolver` proposed API exists for registering custom `#` variables (e.g. `#diagram`), but it is unstable as of early 2026 and requires `"enabledApiProposals"` opt-in. Prefer the active-editor fallback until the API is stabilised.
 
**Relevance for `@biguml`:** Use active-editor detection as the default (zero friction), and accept `#file` overrides when the user explicitly wants a different diagram.

---

## 3. Follow-up Suggestions

After each response, the agent can provide suggested follow-up questions shown as clickable buttons below the response. This guides the interview flow and teaches users what the agent can do next.

```typescript
participant.followupProvider = {
  provideFollowups(
    result: vscode.ChatResult,
    context: vscode.ChatContext,
    token: vscode.CancellationToken
  ): vscode.ChatFollowup[] {
    if (result.metadata?.command === 'interview') {
      return [
        { prompt: 'Add a ShoppingCart class', label: 'Add ShoppingCart' },
        { prompt: '@biguml /explain Show me what was generated', label: 'Explain diagram' },
        { prompt: '@biguml /modify Add sequence diagram', label: 'Add sequence diagram' }
      ];
    }
    return [];
  }
};
```

Follow-ups should be phrased as questions or directions, not terse commands.

**Relevance for `@biguml`:** At the end of each interview turn, suggest logical next steps — "Add another class?", "Show me what was generated?" — so the conversation flows naturally without the user having to guess what to type.

---

## 4. Participant Detection (Auto-routing)

VS Code can automatically route a user's message to your participant even without an explicit `@biguml` mention, based on a `disambiguation` definition in `package.json`. You supply a `category`, a textual `description`, and representative `examples`.

```jsonc
"chatParticipants": [{
  "id": "biguml.interviewAgent",
  "name": "biguml",
  "disambiguation": [
    {
      "category": "uml_creation",
      "description": "The user wants to create or modify a UML diagram from a natural language description.",
      "examples": [
        "Create a class diagram for a library system",
        "I need a UML diagram for my e-commerce application",
        "Generate a class diagram with Customer, Order and Product"
      ]
    }
  ]
}]
```

**Relevance for `@biguml`:** Users who don't know about `@biguml` can still benefit from it when they type something like "create a class diagram for my project" — VS Code routes the request automatically.

---

## 5. Tool Confirmation Flow (`prepareInvocation`)

Every tool registered via `vscode.lm.registerTool()` can implement `prepareInvocation()` to show the user a confirmation dialog before the tool actually runs. A generic dialog is shown by default, but you can customise the title and message (supports `MarkdownString`, so you can include code blocks with the exact parameters).

```typescript
class AddNodeTool implements vscode.LanguageModelTool<IAddNodeInput> {
  async prepareInvocation(
    options: vscode.LanguageModelToolInvocationPrepareOptions<IAddNodeInput>,
    token: vscode.CancellationToken
  ): Promise<vscode.PreparedToolInvocation> {
    return {
      invocationMessage: `Adding ${options.input.elementType} "${options.input.name}"…`,
      confirmationMessages: {
        title: 'Add UML element',
        message: new vscode.MarkdownString(
          `Add **${options.input.elementType}** \`${options.input.name}\` to \`${options.input.filePath}\`?`
        )
      }
    };
  }

  async invoke(options, token) { /* ... */ }
}
```

The user can also permanently select **"Always Allow"** for a tool, which skips the confirmation on future invocations.

> **Known limitation:** If the user cancels a tool confirmation, the entire chat turn is currently cancelled (VS Code issue [#241039](https://github.com/microsoft/vscode/issues/241039)). This is a known bug, not intentional design.

**Relevance for `@biguml`:** For destructive or irreversible operations (e.g., `biguml-remove-node`, `biguml-create-uml-file` overwriting an existing file), confirmation dialogs protect users from unintended changes while keeping the agent ergonomic.

---

## 6. Chat Location Awareness & Inline Chat Integration

`request.location` tells you where the user sent the message from. Possible values: `ChatLocation.Panel`, `ChatLocation.Terminal`, `ChatLocation.Editor` (inline chat), `ChatLocation.Notebook`, `ChatLocation.EditingSession`.

### 6.1 Detecting the location

```typescript
if (request.location === vscode.ChatLocation.Editor) {
  // User invoked inline chat inside the .uml editor
  // Respond with a compact, focused edit rather than a full explanation
}
```

### 6.2 Inline Chat in the `.uml` Editor — What is possible

There is **no separate registration step** for inline chat. The same `createChatParticipant` handler automatically receives inline-chat requests — the only difference is `request.location === ChatLocation.Editor`. The user opens the `.uml` text editor, presses `Ctrl+I` (or `Cmd+I`), types `@biguml add a ShoppingCart class`, and the same handler fires.

The UX differences for inline chat responses:
- **Keep responses concise.** Inline chat overlays the editor — long markdown blocks are awkward.
- **Prefer code blocks over prose.** The inline chat widget renders a code diff that the user can accept/reject directly in the editor when the response contains a code block matching the file's language.
- **Do not use `stream.button()` or `stream.filetree()`.** These are only rendered in the Chat panel, not the inline overlay.

### 6.3 Limitations of inline chat

- The inline chat widget does **not** support `stream.button()`, `stream.filetree()`, or `stream.reference()` — only markdown and code blocks.
- There is no public API to programmatically trigger the inline chat widget or pre-fill it with a prompt; it is always user-initiated via the keyboard shortcut.
- Complex multi-turn interviews are not suitable for inline chat — the overlay disappears after a single response. For multi-turn work, guide the user back to the Chat panel.

**Relevance for `@biguml`:** Inline chat provides a frictionless "quick edit" entry point for users already looking at a `.uml` file. It is complementary to the panel-based interview: use inline for surgical single-element changes, use the panel for full interview sessions.

---

## 7. `isSticky` — Persistent Participant

Setting `"isSticky": true` in `package.json` makes VS Code automatically keep `@biguml` in the chat input field after the first interaction, so the user does not have to re-type it for every interview turn.

```jsonc
{
  "id": "biguml.interviewAgent",
  "name": "biguml",
  "isSticky": true
}
```

---

## 8. Diff View for Before/After Preview

Showing a **visual diff** of the `.uml` file before and after.

### 8.1 The `vscode.diff` built-in command

VS Code exposes a built-in `vscode.diff` command that opens the standard diff editor with two URIs side by side. This works from any extension command.

```typescript
await vscode.commands.executeCommand(
  'vscode.diff',
  beforeUri,   // left: original content
  afterUri,    // right: proposed content
  'UML Changes — ecommerce.uml (before ↔ after)',
  { preview: true }
);
```

### 8.2 Showing a diff without writing to disk

To show a "proposed" diff without touching the actual `.uml` file, register a **virtual document provider** for a custom URI scheme. This lets you serve the proposed content from memory as a read-only document.

### 8.3 Integration with the Propose → Confirm → Execute pattern

Give the user both a markdown plan and a visual diff before committing:

```typescript
// 1. Stream markdown plan (Section 11)
stream.markdown('Here is what I plan to change:\n- Add class `ShoppingCart`\n- …\n\n');

// 2. Open diff editor via button
stream.button({
  command: 'biguml.previewChanges',
  title: '🔍 Preview diff',
  arguments: [{ planId }]
});

// 3. Separate "Apply" button
stream.button({
  command: 'biguml.applyProposal',
  title: '✅ Apply changes',
  arguments: [{ planId }]
});
```

The `biguml.previewChanges` command calls `showDiff()`. The user can review line-by-line in the diff editor, close it, and then decide whether to click "Apply".

**Relevance for `@biguml`:** This is the highest-fidelity confirmation UX. The user sees the exact text change in the `.uml` file before anything is written, using VS Code's native diff editor which they already know from Git workflows.

---

## Summary Table

| Feature | API / Method | UX benefit for `@biguml` |
|---|---|---|
| Code blocks | `stream.markdown('```...')` | Show UML text preview before committing |
| Command buttons | `stream.button()` | Clear CTAs: "Apply changes", "Abort" |
| Progress messages | `stream.progress()` | Keep user informed during multi-step generation |
| Step-counter progress | `stream.progress('Step N of M…')` | Show validation progress during plan execution |
| References | `stream.reference()` | Cite the `.uml` files used or modified |
| Inline anchors | `stream.anchor()` | Link to specific elements inside a file |
| Context variables | `request.references` (`#file`, `#selection`) | User can attach existing `.uml` files as context |
| Custom chat variables | `chatVariableResolver` (proposed API) | `#diagram` variable — unstable, use active-editor fallback instead |
| Inline chat integration | `request.location === ChatLocation.Editor` | Quick surgical edits from within the `.uml` text editor |
| Diff view | `vscode.diff` command + virtual document provider | Show before/after `.uml` diff before applying |
| Follow-up suggestions | `participant.followupProvider` | Guide the interview with next-step buttons |
| Participant detection | `disambiguation` in `package.json` | Auto-route UML-related questions |
| Chat location | `request.location` | Adapt behaviour for inline vs. panel chat |
| Sticky participant | `"isSticky": true` | Avoid re-typing `@biguml` every turn |