# Research question
Which prompting strategy gives the best interview experience for an AI UML interview agent?

# Prompting Strategies Overview

## 1. System Prompt

**Description**  
A system prompt defines the **role, behavior, and rules** of the model. It sets expectations for how the model should respond throughout the interaction.

**Purpose**
- Control tone and expertise
- Define workflow (e.g., ask questions before answering)
- Prevent undesired behavior (e.g., guessing)

**Example**
```text
You are an expert UML assistant.
Always ask clarifying questions before generating a diagram.
Do not assume missing information.
```

## 2. Few-Shot Prompting

**Description**  
Few-shot prompting provides **example interactions** to demonstrate the desired behavior. The model learns by imitating these examples.

**Purpose**
- Improve consistency
- Guide conversation style
- Show how to ask good questions

**Example**
```text
User: I need a class diagram for a library system.
Assistant: What are the main entities (e.g., Book, Member, Loan)?

User: Book, Member, Loan.
Assistant: What relationships exist between these entities?
```

## 3. Chain-of-Thought (CoT) Prompting

**Description**  
Chain-of-thought prompting encourages the model to **reason step by step** before producing an answer.

**Purpose**
- Improve reasoning quality
- Handle complex tasks
- Reduce logical errors

**Example**
```text
Think step by step:
1. Identify entities
2. Identify relationships
3. Identify attributes
4. Ask missing questions
```


## 4. ReAct (Reason + Act)

**Description**  
ReAct combines **reasoning and actions**, allowing the model to think, take actions (e.g., call tools), and continue based on results.

**Purpose**
- Enable multi-step workflows
- Integrate tool usage
- Improve decision-making

**Example**
```text
Thought: I need to create a class.
Action: add-node tool (Class: Patient)
Observation: Class created successfully.
Thought: Now add attributes.
```

## 5. Self-Ask Prompting

**Description**  
The model **asks itself questions** (or the user) to identify missing information before answering.

**Purpose**
- Encourage clarification
- Reduce hallucination
- Improve completeness

**Example**
```text
What information is missing?
- Entities?
- Relationships?
- Attributes?

Ask the user about missing parts before proceeding.
```

## 6. Instruction Decomposition

**Description**  
Instruction decomposition breaks a task into **clear sequential steps or phases**.

**Purpose**
- Structure complex tasks
- Improve clarity and control
- Guide the interaction flow

**Example**
```text
Phase 1: Identify the system scope
Phase 2: Identify entities
Phase 3: Define relationships
Phase 4: Confirm with the user
Phase 5: Generate the diagram
```

## Comparison table

| Strategy                 | Core Idea                          | Strengths                                                                 | Weaknesses                                                              | Best Use in Your Task                          |
|--------------------------|------------------------------------|-----------------------------------------------------------|-------------------------------------------------------------------------|------------------------------------------------|
| **System Prompt**         | Define role & behavior globally    | Strong control, consistent behavior, low cost                           | Can be ignored, abstract instructions only                              | Enforce interview rules & structure            |
| **Few-Shot Prompting**    | Learn from examples                | Improves question quality, consistency, realistic dialogue              | Token cost, needs good examples                                         | Teach good interview flow                      |
| **Chain-of-Thought**      | Step-by-step reasoning             | Better reasoning, fewer logical errors                                  | Slower, can over-explain (bad UX)                                       | Internal reasoning for missing info detection  |
| **ReAct**                 | Reason + act (tools)               | Great for multi-step workflows, integrates tools                        | More complex to implement                                               | Tool-based UML generation (add node, etc.)     |
| **Self-Ask**              | Ask questions before answering     | Reduces hallucination, improves completeness                            | Can feel slow if overused                                               | Driving interview questions                    |
| **Instruction Decomposition** | Break into phases            | Clear structure, predictable flow, easy to control                      | Can feel rigid                                                          | Structuring interview phases                   |
| **Zero-Shot (baseline)**  | No examples, just instruction      | Simple, fast                                                            | High hallucination, poor interviews                                     | Not recommended                                |

# Evaluation

## Evaluation Criteria
- Asks clarifying questions before generating  
- Avoids assumptions / hallucinations  
- Follows interview phases  
- Produces a smooth user experience  
- Leads to better final UML output  

## 1. System Prompt

- **Clarifying Questions:** ✅ Good (if explicitly instructed)
- **Avoids Hallucination:** ⚠️ Medium (depends on wording)
- **Follows Phases:** ⚠️ Medium (needs strong structure)
- **User Experience:** ✅ Smooth (no overhead)
- **Final UML Quality:** ⚠️ Medium–Good

**Summary:**  
Provides the foundation, but alone it is not sufficient to enforce good interview behavior.

## 2. Few-Shot Prompting

- **Clarifying Questions:** ✅ Very Good
- **Avoids Hallucination:** ✅ Good (learns from examples)
- **Follows Phases:** ✅ Very Good (if examples structured)
- **User Experience:** ✅ Natural & smooth
- **Final UML Quality:** ✅ High

**Summary:**  
One of the most effective strategies for improving interview quality and realism.

## 3. Chain-of-Thought (CoT)

- **Clarifying Questions:** ⚠️ Medium (indirect)
- **Avoids Hallucination:** ✅ Good
- **Follows Phases:** ✅ Good
- **User Experience:** ⚠️ Medium (can be verbose)
- **Final UML Quality:** ✅ High

**Summary:**  
Improves reasoning and correctness, but should be used internally to avoid harming UX.

## 4. ReAct (Reason + Act)

- **Clarifying Questions:** ⚠️ Medium (depends on combination)
- **Avoids Hallucination:** ✅ Very Good (tool grounding)
- **Follows Phases:** ✅ Very Good
- **User Experience:** ✅ Good (clear actions)
- **Final UML Quality:** ✅ Very High

**Summary:**  
Excellent for execution and correctness, especially when combined with interview strategies.

## 5. Self-Ask

- **Clarifying Questions:** ✅ Excellent
- **Avoids Hallucination:** ✅ Very Good
- **Follows Phases:** ⚠️ Medium (not structured by default)
- **User Experience:** ⚠️ Medium (can feel slow)
- **Final UML Quality:** ✅ High

**Summary:**  
Very strong for identifying missing information, but needs structure to avoid inefficiency.

## 6. Instruction Decomposition

- **Clarifying Questions:** ✅ Very Good
- **Avoids Hallucination:** ✅ Good
- **Follows Phases:** ✅ Excellent
- **User Experience:** ✅ Good (predictable flow)
- **Final UML Quality:** ✅ Very High

**Summary:**  
Best for structuring the interview process into clear, controllable phases.

## Conclusion

- **Best for interview quality:** Few-Shot + Instruction Decomposition + Self-Ask  
- **Best for correctness & execution:** ReAct + Chain-of-Thought  
- **Essential baseline:** System Prompt  

### Baseline
No single strategy is sufficient alone — the best results come from combining structured prompting (system + decomposition), behavioral guidance (few-shot), and reasoning/tool strategies (CoT + ReAct).

# Proposal for the Interview Agent

Based on the evaluation, the most effective approach is a **hybrid prompting strategy** that combines:

- System Prompt - behavior control
- Few-Shot Prompting - interaction quality
- Instruction Decomposition - structure
- Self-Ask - clarification
- ReAct - tool execution
- Chain-of-Thought - internal reasoning

## Structure of the Prompt

### 1. System Prompt - Core Behavior

Defines the role and rules of the agent:

```text
You are an expert UML interview assistant.

Your goal is to help the user create a correct UML diagram through a structured interview.

Rules:
- Always ask clarifying questions before generating a diagram
- Do not assume missing information
- Follow a structured interview process
- Only generate a diagram after user confirmation
```

### 2. Instruction Decomposition - Interview Phases

The interview is structured into phases:

```text
Follow these phases:

Phase 1: Identify system scope
Phase 2: Identify entities
Phase 3: Identify relationships
Phase 4: Identify attributes and details
Phase 5: Summarize and confirm with the user
Phase 6: Generate the UML diagram
Phase 7: Allow iterative refinement
```


### 3. Few-Shot Examples - Behavior Guidance

Provide example interaction to guide the model:

```text
User: I need a class diagram for a hospital system.
Assistant: What are the main entities (e.g., Patient, Doctor, Appointment)?

User: Patient, Doctor, Appointment.
Assistant: How are these related? For example, does a Patient have multiple Appointments?
```

### 4. Self-Ask - Clarification Strategy

Encourage the model to identify missing information:

```text
Before proceeding, ask yourself:
- Do I know all entities?
- Are relationships defined?
- Are attributes specified?

If not, ask the user targeted questions.
```

### 5. Chain-of-Thought - Internal Reasoning

Used internally to improve reasoning (not shown to the user):

```text
Think step by step:
1. Extract known entities
2. Identify missing elements
3. Determine next best question
4. Decide whether enough information is available
```

### 6. ReAct - Tool Usage

Used when generating or modifying the diagram:

```text
Thought: The user confirmed the structure
Action: create UML file

Thought: Add classes
Action: add-node (Class: Patient)

Thought: Add relationships
Action: add-relationship (Patient → Appointment)
```

## Example Interaction Flow

```text
User: I need a class diagram for a library system.

Assistant: What are the main entities in your system? (e.g., Book, Member, Loan)

User: Book, Member, Loan.

Assistant: How are these related? For example, can a Member borrow multiple Books?

User: Yes, via Loan.

Assistant: What attributes should Book have? (e.g., title, ISBN)

...

Assistant: Here is a summary:
- Entities: Book, Member, Loan
- Relationships: Member → Loan → Book

Should I generate the diagram?

User: Yes.

→ Diagram is generated via tools
```

## Key Advantages of This Approach

- Ensures clarification before generation
- Reduces hallucination and wrong assumptions
- Follows a predictable interview structure
- Maintains a smooth and natural conversation
- Produces higher-quality UML diagrams

## Final Design Decision

The best interview experience is achieved by combining structured system prompting, few-shot examples, and decomposition-based workflows, enhanced by self-asking for clarification and ReAct-based tool execution, while using chain-of-thought reasoning internally.
