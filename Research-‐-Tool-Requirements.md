> **Research Question:** What is the right set of tools? Are create/read/add/remove sufficient, or do you need more fine-grained operations (add attribute, add operation, add relationship)?

## 1. Baseline Analysis: Four-Tool Subset

The initial proposal (from the topic document, Feature 3) defines four coarse-grained tools registered as `languageModelTools` via `vscode.lm.registerTool()`:
- `biguml-create-uml-file` — Create a new `.uml` file with an empty diagram skeleton
- `biguml-read-uml-file` — Read and return `.uml` file content for LM comprehension
- `biguml-add-node` — Insert a diagram element (Class, Interface, Enumeration, Package)
- `biguml-remove-node` — Remove a diagram element by name

These tools operate in the **VS Code extension host** (Node.js/TypeScript), not on the GLSP server. They interact with the model via either **direct `.uml` text manipulation** (Langium grammar) or **JSON-RPC patches via a `ModelServerClient`** when the diagram is open.

### 1.1 What Can These Tools Actually Do?

We analyzed whether this minimal set can handle building a realistic class diagram (two classes + an association + attributes):

| Operation | Feasible | Remarks |
|-----------|----------|---------|
| Create file | Yes | Write a valid Langium template string to a `.uml` file |
| Add top-level Class | Yes | Insert class text block into the `.uml` file or patch via model server |
| Add attribute to Class | Partial | Requires the LM to understand Langium grammar nesting and correct text insertion position |
| Add relationship between Classes | No | Relationships (edges) require source/target references — fundamentally different from node insertion |

### 1.2 Problem 1: No Support for Relationships

The `.uml` grammar represents relationships (associations, generalizations, compositions, etc.) differently from nodes. On the server side, edge creation is handled by `BGEMFEdgeOperationHandler` subclasses (e.g., `AbstractionOperationHandler`, `AssociationOperationHandler`) which require source and target element references. On the client side (where our tools live), inserting a relationship into the `.uml` text requires:
- Two named element references (source, target)
- Relationship type specification (`Association`, `Generalization`, `Composition`, etc.)
- A fundamentally different text structure than node insertion

**The issue:** You can't add a relationship using `biguml-add-node`. Edges are structurally different from nodes. A separate tool is needed.

### 1.3 Problem 2: Nested Elements

Adding an attribute *technically* could work via `biguml-add-node` (since a `Property` is another element type). But it's error-prone:
- The LM needs to know that `Property` is a *child element*, not a top-level thing
- The LM needs to figure out the correct insertion point *inside* the parent class's text block in the `.uml` file
- The LM has to understand Langium grammar nesting: `Class { properties: Property[] }`, `Class { operations: Operation[] }`

This means forcing the LM to reason about Langium grammar structure just to add an attribute — an unnecessary burden when a dedicated `add-attribute` tool could handle the nesting automatically.

**The real problem:** This violates abstraction. The LM should think in UML terms ("add attribute `name: String` to class `Patient`"), not in Langium grammar positions.

## 2. Proposed Tool Specification

We propose a three-tier tool architecture:

### Tier 1: Core Structural Operations (MVP)
Essential tools for constructing diagrams:
- `create-uml-file` (filePath, diagramType)
- `read-uml-file` (filePath)
- `add-node` (filePath, elementType, name, properties)
- `add-relationship` (filePath, sourceElementName, targetElementName, relationshipType)
- `remove-node` (filePath, elementName)
- `remove-relationship` (filePath, sourceElementName, targetElementName)
- `update-property` (filePath, elementName, property, value)

### Tier 2: Fine-Grained Element Operations (Phase 2)
Clarity-focused tools that eliminate container path reasoning:
- `add-attribute` (filePath, className, name, type, visibility)
- `add-operation` (filePath, className, name, parameters, returnType, visibility)
- `update-attribute` (filePath, className, attributeName, ...)
- `remove-attribute` (filePath, className, attributeName)
- (and corresponding operation variants)

### Tier 3: Utility Tools (Optional)
Type discovery and introspection:
- `list-element-types` (filePath) — Return available node/edge types
- `query-model` (filePath, xpath-like query) — Retrieve structured diagram info
- `rename-element` (filePath, oldName, newName) — Refactor names with cross-reference updates

## 3. Trade-Off Analysis

### 3.1 Option A: Just Tier 1 (Fast & Cheap)

| Advantage | Disadvantage |
|-----------|--------------|
| Simple to implement; fewer tools to maintain | LM has to understand container semantics — lots of errors |
| Wraps existing GLSP handlers directly | The LM gets confused when it needs to reason about internal paths |
| Less prompt engineering needed | LM struggles to add nested elements correctly |
| | Only works reliably for simple "generate from scratch" scenarios |

**What happens with the LM:**
- Guesses the right `containerId` and internal path (often wrong)
- Asks clarifying questions or gives up
- Generates verbose, uncertain responses because it's unsure of the model structure

**Who this is for:** Proof-of-concept demo, or when you don't care if the LM fails often.

### 3.2 Option B: Tier 1 + Tier 2 (Sweet Spot)

| Advantage | Disadvantage |
|-----------|--------------|
| Tool names map directly to UML concepts | More tools for the LM to choose from |
| LM thinks in UML terms, not internal paths | Needs consistent schema across all tools |
| LM is more confident and makes fewer mistakes | Slightly more complex prompt engineering |
| Works for both generation and editing workflows | |

**What happens with the LM:**
- Understands exactly what each tool does (`add-attribute` = add an attribute)
- Makes confident, correct choices without reasoning about internal structure
- Can handle iterative workflows (read → modify → read → modify)
- Recovers gracefully when something goes wrong

**Who this is for:** Actually want the LM to work reliably for real tasks.

### 3.3 Option C: All Three Tiers (Overkill?)

| Advantage | Disadvantage |
|-----------|--------------|
| LM can discover types dynamically | More tools = harder for LM to decide which one to use |
| Full introspection without hardcoding | Requires designing a query language or DSL |
| Enables advanced workflows (validation, refactoring) | Unclear which tools the LM will actually use |
| | Risk of decision paralysis |

**What happens with the LM:**
- Has many options and might not pick the best one
- Spends cycles deciding between `query-model` and other approaches
- May end up using tools in unexpected ways
- Could be more robust, but at the cost of complexity

**Who this is for:** Unclear if this is actually useful until users ask for it.

## 4. Existing Codebase Support

Investigation of the existing codebase (`biguml-interview-agent/`) shows:

### 4.1 Client Side (TypeScript — Extension Host)

**No chat or AI infrastructure exists yet:**
- No `chatParticipants` or `languageModelTools` in any `package.json`
- No `vscode.chat.createChatParticipant()` or `vscode.lm.registerTool()` calls
- No `big-ai` package
- The client is a traditional UML diagram editor extension (GLSP-based)

The `application/vscode/package.json` contributes commands, custom editors, views (Properties, Minimap, Outline, etc.), but nothing AI-related. **All chat participant and tool code needs to be built from scratch.**

### 4.2 Server Side (Java — GLSP Server)

The server contains mature UML mutation infrastructure, but it runs in a **separate JVM process** and cannot be directly imported into TypeScript chat tools:

| Infrastructure | Actual Class / Location | Notes |
|---|---|---|
| File creation | `UMLSourceModelStorage.doCreateSourceModel()` | Creates UML + UNotation resources via `BGRequestNewFileAction` |
| Model reading | `RequestModelAction` handler in `UMLSourceModelStorage` | Standard GLSP model loading |
| Node creation | `BGEMFNodeOperationHandler<TElement, TParent>` subclasses (53 handlers) | e.g., `ClassOperationHandler extends BGEMFNodeOperationHandler<Class, Package>` |
| Edge creation | `BGEMFEdgeOperationHandler<TElement, TSource, TTarget>` subclasses | e.g., `AbstractionOperationHandler`, `AssociationOperationHandler` |
| Node/edge deletion | Inherited from parent framework (`BGEMFSourceModelStorage`) | Implicit via framework |
| Property update | `UMLUpdateElementCommand<T,A>` | Typed update commands per element |
| Type system | `UMLTypes` enum (107+ entries) | All UML element types: `CLASS`, `INTERFACE`, `ASSOCIATION`, `GENERALIZATION`, etc. |

### 4.3 What This Means for Tool Implementation

The chat tools **cannot simply wrap** the server-side handlers. Instead, they must:
1. **For closed files:** Manipulate `.uml` file text directly (Langium grammar text insertion/removal)
2. **For open files:** Use a `ModelServerClient` (JSON-RPC) to send patches to the running model server, which integrates with undo/redo

The server-side code is useful as a **reference** for understanding UML element structure, valid types, and containment rules — but the tool implementations are new TypeScript code in the extension host. The `UMLTypes` enum is particularly useful as a reference for which element types exist and how they relate.

## 5. Conclusion

**Option B** (Tier 1 + Tier 2) is the recommended approach.

**Phase 1 (MVP):** Get Tier 1 Working
- `biguml-create-uml-file`, `biguml-read-uml-file`
- `biguml-add-node`, `biguml-add-relationship`, `biguml-remove-node`, `biguml-remove-relationship`
- `biguml-update-property`
- Implementation: Start with direct `.uml` text manipulation (Langium grammar). Upgrade to model server patches for open files once the `ModelServerClient` is working.

**Phase 2 (Enhancement):** Add Tier 2 for Usability
- `add-attribute`, `add-operation`, `update-attribute`, `remove-attribute`, etc.
- These tools hide Langium grammar nesting from the LM
- Fixes the reliability issues with LM reasoning about text insertion positions

**Phase 3 (Optional – Later):** Evaluate Tier 3 based on what users actually need.
