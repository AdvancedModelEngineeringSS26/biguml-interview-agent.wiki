> **Research Question:** What is the right set of tools? Are create/read/add/remove sufficient, or do you need more fine-grained operations (add attribute, add operation, add relationship)?

## 1. Baseline Analysis: Four-Tool Subset

The initial proposal comprises four coarse-grained operations:
- `create-uml-file` — Create a new diagram file
- `read-uml-file` — Retrieve diagram content  
- `add-node` — Insert a diagram element (Class, Interface, etc.)
- `remove-node` — Delete a diagram element

### 1.1 What Can These Tools Actually Do?

We tested whether this minimal set can handle building a realistic class diagram (two classes + an association + attributes). Here's what we found:

| Operation | Feasible | Remarks |
|-----------|----------|---------|
| Create file | Yes | Mapped to `CreateNewFileAction` handler |
| Add top-level Class | Yes | Mapped to `CreateNodeOperation` |
| Add attribute to Class | Partial | Requires LM to infer containerId and internal path semantics |
| Add relationship between Classes | No | No semantic support; requires edge-specific operation |

### 1.2 Problem 1: No Support for Relationships

Looking at the code, relationships (edges) are handled by `GenericCreateEdgeOperationHandler`, which needs:
- Two node references (source, target)
- Relationship type specification (`Association`, `Generalization`, `Composition`, etc.)
- A completely different JSON-Patch structure than node creation

**The issue:** You can't add a relationship using `add-node`. It just doesn't work for edges. You need a separate tool.

### 1.3 Problem 2: Nested Elements

Adding an attribute *technically* works via `add-node` (since `Property` is just another node type). But it's terrible UX:
- The LM needs to know that `Property` is a *child element*, not a top-level thing
- The LM needs to figure out the right `containerId` (the parent Class)
- The LM has to understand internal paths: `Class → properties[]`, `Class → operations[]`

This is like asking someone to reason about database schema instead of data. We'd be forcing the LM to know about our internal model structure just to add an attribute.

**The real problem:** This violates abstraction. The LM should think in UML terms, not in "container hierarchies."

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

**No chat LM tools exist yet** (no `languageModelTools` / `vscode.lm.registerTool`).

But good news: **the underlying mutation code is already there** and ready to reuse:

| Infrastructure | Location | Status |
|---|---|---|
| File creation | `CreateNewFileActionHandler` | ✅ Reusable |
| Model reading | `RequestSemanticModelAction` + handler | ✅ Reusable |
| Node creation | `GenericCreateNodeOperationHandler` | ✅ Reusable |
| Edge/relationship creation | `GenericCreateEdgeOperationHandler` | ✅ Reusable |
| Node/edge deletion | `GenericDeleteOperationHandler` | ✅ Reusable |
| Property update | `GenericUpdateOperationHandler` | ✅ Reusable |
| Type system | `ClassDiagramNodeTypes`, `ClassDiagramEdgeTypes` | ✅ Complete |
| Containment rules | `getCreationPath()` mapping | ✅ Complete |

**The good part:** Chat tools are just thin adapters on top of this existing layer. We're not inventing new mutation logic; we're just wrapping what's already there.

## 5. Conclusio

**Option B** (Tier 1 + Tier 2) seems to be the best way. 

**Phase 1 (MVP):** Get Tier 1 Working
- `create-uml-file`, `read-uml-file`
- `add-node`, `add-relationship`, `remove-node`, `remove-relationship`
- `update-property`

Just wrap the existing GLSP handlers directly. Fast, low risk.

**Phase 2 (Enhancement):** Add Tier 2 for Usability
- `add-attribute`, `add-operation`, `update-attribute`, `remove-attribute`, etc.
- These hide the container semantics from the LM
- Fixes the reliability issues we'd have with Phase 1 alone

**Phase 3 (Optional – Later):** Evaluate Tier 3 based on what users actually need.


Questions for Interim 1:
* What is the state of the MCP? Should we mock the MCP? CLI?
