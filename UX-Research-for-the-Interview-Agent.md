# VS Code Chat API — UX Research for the bigUML Interview Agent

> **Research question:** Which VS Code Chat API features could make a UML-focused chat participant feel more natural, safe, and efficient inside VS Code?
>
> Topics covered: response stream patterns, prompt references, tool references, follow-ups, participant detection, inline vs panel chat, and tool confirmation / approval workflows.

---

## 1. Rich Response Patterns in Chat

The VS Code Chat API is designed so a participant can respond with more than plain text. A chat response can include Markdown, code blocks, progress messages, buttons, anchors, references, and file trees. This means the agent can explain its reasoning, preview intended changes, and provide direct actions in one response instead of forcing the user to do everything manually.

---

### 1.1 Code Blocks as UML Previews

One useful UX pattern is to show generated `.uml` content in a fenced code block before applying it. This allows the user to inspect the result first rather than immediately mutating the file.

```typescript
stream.markdown(
  '```uml\n' +
  'class Customer {\n' +
  '  name: String\n' +
  '  email: String\n' +
  '}\n' +
  '\n' +
  'class Order {\n' +
  '  id: String\n' +
  '  total: Double\n' +
  '}\n' +
  '```'
);
```

**Relevance for `@biguml`:** A preview-first workflow is better for diagram generation than directly writing to disk after the first successful model response. It lets the user validate the modeling intent first.

---

### 1.2 Buttons for High-Value Actions

The chat API supports explicit buttons in responses. These are better than asking the user to type follow-up instructions manually when the next step is obvious.

Examples:
- Preview diff
- Apply changes
- Open diagram file
- Cancel

**Relevance for `@biguml`:** UML generation often involves a decision point after previewing the proposed model. Buttons make the flow clearer and more IDE-like.

---

### 1.3 Progress Messages During Multi-Step Actions

Longer actions can stream progress to keep the user informed. This is useful when the participant must:
- analyze the prompt,
- resolve references,
- call tools,
- and write changes.

```typescript
stream.progress('Reading current UML context…');
// ...
stream.progress('Generating class candidates…');
// ...
stream.progress('Preparing preview…');
```

**Relevance for `@biguml`:** Since diagram generation is multi-step, progress updates reduce the feeling that the extension is stuck or frozen.

---

### 1.4 References, Anchors, and File Trees

The response stream can also point the user back to relevant files or locations, and can show a file tree when multiple files are affected.

**Relevance for `@biguml`:**
- references can point to the `.uml` file used or modified,
- anchors can link to a specific class or region,
- file trees can preview a multi-file output plan such as:
  - `diagram.uml`
  - `README.md`
  - `docs/model-summary.md`

---

## 2. Prompt References and Context Handling

One of the most important UX features for this project is how the participant receives context.

The Chat API distinguishes between:
- **`request.references`** → attached prompt context such as files or selections
- **`request.toolReferences`** → attached tools that can be invoked as part of the request flow

This distinction is important and should influence the architecture of `@biguml`.

---

### 2.1 `request.references` Should Be Treated as Structured Context

The API describes prompt references as resolved context attached to the request. These are not just metadata; the participant is expected to process them when building the model request.

Typical cases:
- a whole `.uml` file,
- a selected range,
- a requirements snippet,
- textual context attached from the editor.

**Relevance for `@biguml`:** A referenced diagram should not just be passed raw to the model every time. It is better to turn it into a semantic summary first.

---

### 2.2 Context Compaction Is Better Than Raw File Dumping

A practical design improvement is to extract structure from a referenced diagram before sending it to the LLM.

For example, instead of passing the entire file, the participant can summarize:
- diagram type,
- existing classes/interfaces,
- current relationships,
- multiplicities,
- unclear or incomplete areas.

**Relevance for `@biguml`:** This reduces token use and usually gives the model cleaner, more relevant context than raw source text.

---

### 2.3 Prompt References and Tool References Should Not Be Mixed

A file reference gives the participant something to read. A tool reference gives it something to invoke. The API separates these concepts explicitly.

That means the participant should have two different handling paths:

- **Prompt reference path**
  - read file / selection / text
  - summarize or inline it into the model prompt

- **Tool reference path**
  - invoke the tool deliberately in the current chat session
  - incorporate the returned result into the ongoing reasoning flow

**Relevance for `@biguml`:** This makes it possible to combine:
- explicit diagram context,
- plus specialized computed context such as a summary tool or validation tool.

---

### 2.4 Reference Values Should Be Handled Defensively

The API reference indicates that reference values are not limited forever to one fixed shape. In practice, currently used values include things like `Uri`, `Location`, and strings, but extension code should still be written defensively.

A safe handling strategy is:
- `Uri` → treat as whole resource
- `Location` → treat as selected range
- `string` → treat as textual context
- anything else → ignore gracefully or log for diagnostics

**Relevance for `@biguml`:** This avoids coupling the implementation too tightly to unstable assumptions.

---

### 2.5 Explicit References Are Safer Than Only Using the Active Editor

Using the active editor is convenient, but explicit references are safer when several `.uml` files are open at once.

A better priority order for the participant is:
1. explicit prompt references,
2. explicit tool references,
3. active editor fallback,
4. otherwise ask the user what file to use.

**Relevance for `@biguml`:** This reduces accidental edits and makes the interaction more transparent.

---

### 2.6 Referenceable Tools Are a Strong Extension Point

The Language Model Tool API supports tools that can be referenced directly in prompts if they are contributed with:
- `canBeReferencedInPrompt`
- `toolReferenceName`

This opens a useful design direction for `@biguml`. Instead of depending on unstable custom variable mechanisms, the team could expose referenceable tools such as:
- `#currentDiagramSummary`
- `#diagramStructure`
- `#selectedModelFragment`

**Relevance for `@biguml`:** These would provide structured UML-aware context in a way that fits the stable tool model.

---

## 3. Follow-up Suggestions

The chat participant API supports follow-up suggestions after a response. For an interview-driven UML assistant, this is especially useful because the conversation has natural phases.

Possible phases:
- scope,
- entities,
- relationships,
- attributes,
- confirmation,
- generation,
- refinement.

**Relevance for `@biguml`:** Follow-ups can guide the user through the modeling process instead of forcing them to invent the next question themselves.

Examples:
- Add another entity
- Define relationships
- Set multiplicities
- Preview generated diagram
- Explain current model

This makes the participant feel more like a structured modeling assistant than a general chatbot.

---

## 4. Participant Detection and Discoverability

VS Code supports participant routing through disambiguation metadata. This helps relevant prompts reach the participant even when the user does not type `@biguml`.

Example prompts:
- “Create a class diagram for a library system”
- “Explain this UML model”
- “Modify this class diagram”

**Relevance for `@biguml`:** This improves discoverability, especially for first-time users. However, it should be treated as a secondary improvement rather than the main UX mechanism.

---

## 5. Tool Confirmation and Approval Flow

Tool confirmation is one of the most important UX and safety mechanisms for a participant that edits files.

The Language Model Tool API uses `prepareInvocation()` to let a tool provide contextual confirmation and progress information before execution. A generic confirmation exists for extension tools, but custom confirmation is recommended for better UX.

---

### 5.1 `prepareInvocation()` Is a UX Hook and a Safety Hook

`prepareInvocation()` is not only for “Do you want to continue?” It is also the place to communicate clearly:
- what tool is about to do,
- what file will change,
- which UML element is affected,
- and whether the action is destructive or additive.

**Relevance for `@biguml`:** This is important because adding a class, deleting a relationship, and overwriting a file are very different kinds of operations from the user’s perspective.

---

### 5.2 `prepareInvocation()` Must Be Side-Effect Free

The API documentation makes an important constraint clear: `prepareInvocation()` must not have side effects, and it may run even if `invoke()` never happens.

That means the tool should **not**:
- edit files,
- reserve identifiers,
- mutate long-lived state,
- or assume approval is guaranteed.

All actual modification work must stay in `invoke()`.

**Relevance for `@biguml`:** This matters because tool confirmation is a preview/approval stage, not an execution stage.

---

### 5.3 Generic Confirmation Exists, but It Is Too Weak for UML Editing

The tool guide states that extension tools always get confirmation UI, even if the extension does not customize it. But the generic version is often too vague for modeling operations.

For `@biguml`, a useful custom confirmation should mention:
- file path,
- operation type,
- target UML element,
- expected effect.

Example cases:
- Add class `Customer` to `ecommerce.uml`
- Remove association `Customer_Order`
- Create new file `hospital.uml`

This makes the approval step more trustworthy.

---

### 5.4 Approval Persistence Changes the UX Design

VS Code has added approval persistence options, allowing users to remember approvals at broader scopes for tools, and later versions also improved tool approval handling and trust management.

**Design implication:** tool confirmation cannot be your only safeguard, because users may eventually stop seeing repeated prompts for trusted tools.

For `@biguml`, the better pattern is:
1. propose the changes,
2. preview them,
3. confirm execution,
4. run the tools.

That remains safe even if the platform remembers some approvals.

---

### 5.5 Tool References and Tool Invocation Context Matter for UX

When a tool is invoked in the context of the current chat session, the experience is more integrated: confirmations and progress can appear inside the conversation flow rather than as disconnected extension behavior. The API reference ties this to chat-session-aware invocation.

**Relevance for `@biguml`:** This helps the participant feel like one coherent assistant rather than a chat frontend glued onto separate background commands.

---

### 5.6 Risk-Based Confirmation Is Better Than Uniform Confirmation

Not all tools deserve the same confirmation style.

A better classification for `@biguml` would be:

**Low risk**
- read UML file
- inspect selection
- summarize diagram

**Medium risk**
- add class
- add association
- add attribute

**High risk**
- remove node
- overwrite file
- bulk rename or refactor

**Relevance for `@biguml`:** High-risk actions should ideally include stronger confirmation text and possibly a preview or diff before execution.

---

## 6. Inline Chat vs Chat Panel

The chat system supports different usage contexts, but not all are equally suitable for UML workflows. The Chat panel is better for long, structured interviews, while inline editor chat is better for small, focused modifications.

A practical split for `@biguml` is:
- **Inline chat** → quick edits in the current `.uml` file
- **Chat panel** → full interview, generation, explanation, and multi-step refinement

This makes the participant easier to use because each chat surface supports the kind of task it is best at.

---

## 7. Main Takeaways

The strongest UX improvements for the bigUML interview agent are not just visual extras. The biggest gains come from making the participant careful and structured in how it works.

The most valuable improvements are:
- rich response streaming,
- structured handling of references,
- clear separation between prompt references and tool references,
- domain-specific follow-ups,
- preview-first interaction,
- and risk-aware confirmation flow.

In other words, the best version of `@biguml` is not simply a chat participant that can generate a diagram. It is a participant that:
- understands the right context,
- guides the user through the modeling process,
- previews its intent clearly,
- and applies changes in a safe, explainable way.
