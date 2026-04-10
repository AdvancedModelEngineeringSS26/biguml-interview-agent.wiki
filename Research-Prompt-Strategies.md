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

---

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

---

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

---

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

---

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

---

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
