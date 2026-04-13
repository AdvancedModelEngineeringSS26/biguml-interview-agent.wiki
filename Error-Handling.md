#  Research on Agent Error Handling

## Research Question
How should the agent handle errors? If a tool call fails (e.g., invalid element type), how does the agent recover automatically without breaking the user experience or crashing the extension?

## 1. Baseline Analysis: Understanding Failure Modes
Before implementing recovery, we must identify how the agent fails. Based on testing and literature on tool-augmented language models, we identified the following primary failure modes. 

### JSON Syntax Fails
- This is when the agent generates invalid JSON, such as missing quotes, trailing commas, or incorrect brackets in tool calls.
- It happens because large language models are probabilistic text generators, not strict code parsers, causing their formatting to occasionally slip up.

### Domain Hallucinations
- This is when the model invents features outside of our specific UML toolset, like trying to create a Database element instead of a Class.
- It happens because the user asks for a specific concept, and the model attempts to fulfill it by hallucinating domain concepts that our system does not actually support.

### Missing Required Arguments
- This is when the agent decides to call a tool but completely forgets a mandatory parameter, such as the name of a node.
- It happens because the model loses track of the strict tool schema, which usually occurs when the user prompt is very long or complex.

### Ghost Operations
- This is when the agent tries to delete or modify a node that does not exist yet, or adds an element to an uncreated file.
- It happens because the model is stateless and does not have a real-time memory of the file system or abstract syntax tree unless we explicitly provide that context.

### Precondition and Type Violations
- This is when the agent uses the correct tool and format but passes the wrong data types, such as sending a string instead of a JSON object.
- It happens because the model misinterprets the tool documentation or fails to properly generalize the schema constraints provided to it.

### Abstraction Confusion
- This is when the agent struggles to figure out parent-child relationships, such as trying to add an attribute to a Class but failing to infer the correct container ID or internal path.
- It happens because the agent is forced to reason about the system's internal database structure instead of thinking in pure UML terms.

### The Chatty Fail
- This is when the agent completely ignores its available tools and tries to fulfill the user's request by just typing out a text description of the diagram.
- It happens because the model gets distracted by its conversational training and forgets to output the strict trigger tokens required to execute a tool.

### Missing Tool or Capability Gap
- This is when the agent attempts a valid UML action, but the toolset lacks the required tools for that specific operation.
- It happens because the agent tries to use the next best thing in its available toolset, which inevitably fails or produces a corrupted output.

## 2. Proposed Recovery Strategies
To handle these errors, we researched several architectural patterns for agent recovery.

### Strategy 1: Safe Catch (Crash Prevention)
Wrap all tool executions in try-catch blocks. Instead of throwing exceptions back to the VS Code API, the tool returns a plain-text error message. This prevents the extension from crashing and turns system errors into conversational feedback.

### Strategy 2: Autonomous Self-Correction (Post-Hoc Adaptation)
When a tool returns an error string, the language model reads it as the next system message. Because the model can reason, it analyzes the error, corrects its parameters, and triggers a new tool call automatically before ever replying to the user.

### Strategy 3: The Circuit Breaker
A state-tracking mechanism that counts consecutive tool failures. If the agent fails three times in a row trying to execute the same step, the system forces the loop to break. The agent then stops and asks the user for clarification, preventing infinite loops and token waste.

### Strategy 4: Pre-flight Context Validation
Instructing the model to always read the current diagram state using the read-uml-file tool before attempting destructive operations like remove-node or update-property.

### Strategy 5: Granular Tool Delegation
Providing fine-grained, usability-focused tools like add-attribute instead of forcing the model to use a generic add-node tool for everything. This hides complex internal container semantics from the language model.

## 3. Trade-Off Analysis
We evaluated different ways to handle errors to find the best balance between user experience and system complexity.

| Strategy | Advantage | Disadvantage | Best Use Case |
| :--- | :--- | :--- | :--- |
| Throw error to user | Simple to implement, zero token overhead | Terrible user experience, breaks the interview flow | Fatal system errors only |
| Silent retry loop | Seamless user experience, model fixes itself | Can burn tokens if it gets stuck in an infinite loop | Formatting errors and schema violations |
| Circuit Breaker | Prevents token waste, provides safe fallback | Requires maintaining state across tool calls | Mandatory safeguard for all autonomous retry loops |
| Pre-flight checks | Prevents state errors before they happen | Uses extra tokens to read the file state | Before deleting or modifying elements |
| Granular Tools | Reduces abstraction confusion and hallucinations | Requires developing and maintaining more tools | Complex nested elements like attributes and operations |

## 4. Advanced Findings and Edge Cases

During our research, we identified four critical edge cases that require handling beyond basic tool failures.

### Partial Success and Rollbacks
* **What it is:** This occurs when a multi-step operation fails halfway through, leaving a half-finished element in the diagram (e.g., adding a Class succeeds, but adding its Attributes fails).
* **Why it happens:** The agent executes tools sequentially. If we stop it midway, the Abstract Syntax Tree (AST) is left in a dirty state.
* **Proposed Solution:** Implement a transactional Rollback mechanism. If a multi-step task fails and the circuit breaker trips, the system must automatically call the model server's "undo" command to revert the diagram to its previous clean state.

### Semantic vs Syntactic Errors
* **What it is:** This is when the code is perfectly valid, but the UML logic is wrong, such as creating a generalization from a Class to an Attribute.
* **Why it happens:** The language model lacks deep domain knowledge, so the syntax passes the tools but the diagram becomes logically useless.
* **Proposed Solution:** Introduce a Human-in-the-Loop step. Before executing massive structural changes, the agent should generate a Markdown preview of its plan and ask the user for confirmation.

### Parallel Tool Collisions (Race Conditions)
* **What it is:** This happens when the agent streams multiple tool calls in rapid succession, causing the second tool to fail because the first tool's node has not been officially registered yet.
* **Why it happens:** The language model generates text much faster than the model server can parse and update the AST.
* **Proposed Solution:** Implement Async State Locks in the tool execution layer. Tools must be forced to execute strictly one by one, waiting for the server's confirmation before the next tool is allowed to fire.

### Context Window Overflow
* **What it is:** This is when the language model forgets the earlier parts of the conversation or the initial diagram structure.
* **Why it happens:** Because the diagram grows too large, it pushes early context out of the memory window, leading to duplicate nodes or broken relationships.
* **Proposed Solution:** Implement State Summarization. Instead of feeding the entire raw .uml file back to the agent on every turn, the system should generate and inject a compressed summary of the diagram's current state.


## 5. Proposal for the Interview Agent
Based on the analysis, we propose a three-phase error handling architecture for the interview agent.

### Phase 1: Safe Catch Implementation
All tools must be wrapped in try-catch logic. Errors must return highly descriptive strings. 

### Phase 2: Self-Correction Loop
Configure the language model prompt to explicitly instruct the agent to read error messages and try again. Combine this with the ReAct prompting strategy so the agent can reason about why it failed.

### Phase 3: Circuit Breaker and Fallback
Implement a failure counter in the tool handler. If failures exceed the threshold, the agent must output a message to the user explaining the limitation and asking for a different approach.

## 6. Conclusion
The most robust error handling strategy relies on a self-healing feedback loop. By catching errors at the tool level and feeding them back to the language model, the agent can autonomously fix formatting issues and hallucinations. Adding a circuit breaker ensures this process remains efficient and does not trap the system in endless loops. This approach guarantees a smooth interview experience while maintaining strict UML correctness.