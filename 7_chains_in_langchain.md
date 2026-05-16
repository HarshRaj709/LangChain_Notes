# LangChain Chains – Revision Notes

Source Transcript: fileciteturn0file0L1-L1

---

# 1. Recap of Previous LangChain Components

Before learning **Chains**, the video recaps these LangChain concepts:

## Components Already Covered

### 1. Models

Used to interact with AI/LLMs.

Examples:

* OpenAI GPT models
* Claude models
* Gemini models

### 2. Prompts

Used to structure input sent to LLMs.

Example:

```python
from langchain_core.prompts import PromptTemplate

prompt = PromptTemplate(
    template="Tell me 5 facts about {topic}",
    input_variables=["topic"]
)
```

### 3. Output Parsers

Used to structure or clean model output.

Example:

```python
from langchain_core.output_parsers import StrOutputParser

parser = StrOutputParser()
```

---

# 2. What are Chains?

## Definition

A **Chain** is a pipeline where:

* Output of one step becomes input of the next step.
* Multiple components are connected together.
* Entire workflow executes automatically.

---

## Why Chains are Needed

Without chains:

* You manually call prompt.
* Then manually send result to model.
* Then manually process output.
* Then manually show result.

This becomes difficult for large applications.

Chains automate the workflow.

---

## Example Workflow

Traditional Manual Flow:

```text
User Input -> Prompt -> LLM -> Output Processing -> Display
```

Chain-Based Flow:

```text
Input -> Prompt -> Model -> Parser -> Final Output
```

Each step automatically passes data to the next step.

---

# 3. Advantages of Chains

## 1. Automation

No need to manually handle every step.

## 2. Cleaner Code

Pipeline becomes easier to read.

## 3. Reusability

Small chains can be combined into larger chains.

## 4. Supports Complex Workflows

You can build:

* Sequential chains
* Parallel chains
* Conditional chains

---

# 4. Types of Chains

The video explains 3 major types:

| Chain Type        | Purpose                                  |
| ----------------- | ---------------------------------------- |
| Sequential Chain  | Steps run one after another              |
| Parallel Chain    | Multiple chains run simultaneously       |
| Conditional Chain | Different chains run based on conditions |

---

# 5. Simple Chain Example

## Goal

Generate 5 interesting facts about a topic.

---

## Step-by-Step Code

```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import PromptTemplate
from langchain_core.output_parsers import StrOutputParser
from dotenv import load_dotenv

load_dotenv()

# Prompt
prompt = PromptTemplate(
    template="Generate 5 interesting facts about {topic}",
    input_variables=["topic"]
)

# Model
model = ChatOpenAI()

# Parser
parser = StrOutputParser()

# Chain
chain = prompt | model | parser

# Execute
result = chain.invoke({"topic": "Cricket"})

print(result)
```

---

# 6. LCEL (LangChain Expression Language)

## Pipe Operator `|`

LangChain uses pipe operator to connect components.

```python
chain = prompt | model | parser
```

This syntax is called:

# LCEL (LangChain Expression Language)

It creates declarative pipelines.

---

# 7. Chain Execution Flow

When:

```python
chain.invoke({"topic": "Cricket"})
```

runs:

## Internally

### Step 1

PromptTemplate receives input.

### Step 2

Formatted prompt sent to model.

### Step 3

Model generates response.

### Step 4

Parser extracts clean string.

### Step 5

Final output returned.

---

# 8. Visualizing Chains

LangChain allows visualization of chains.

## Code

```python
chain.get_graph().print_ascii()
```

## Benefit

Helps understand:

* Pipeline flow
* Connected steps
* Execution structure

---

# 9. Sequential Chains

## Definition

A Sequential Chain executes steps one after another.

Output of previous step becomes input to next step.

---

# 10. Sequential Chain Example

## Goal

1. Generate detailed report.
2. Summarize report into 5 points.

---

## Workflow

```text
Topic
  ↓
Generate Report
  ↓
Detailed Report
  ↓
Generate Summary
  ↓
5-Point Summary
```

---

## Code Example

```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import PromptTemplate
from langchain_core.output_parsers import StrOutputParser

# Prompt 1
prompt1 = PromptTemplate(
    template="Generate a detailed report on {topic}",
    input_variables=["topic"]
)

# Prompt 2
prompt2 = PromptTemplate(
    template="Generate a 5 point summary from the following text:\n{text}",
    input_variables=["text"]
)

model = ChatOpenAI()
parser = StrOutputParser()

# Sequential Chain
chain = (
    prompt1
    | model
    | parser
    | prompt2
    | model
    | parser
)

result = chain.invoke({
    "topic": "Unemployment in India"
})

print(result)
```

---

# 11. Key Learning from Sequential Chains

## Important Concept

Chains can become longer and more powerful.

You can:

* Connect prompts
* Connect models
* Connect parsers
* Connect multiple chains together

---

# 12. Parallel Chains

## Definition

Multiple chains run simultaneously.

Useful when independent tasks can execute together.

---

# 13. Parallel Chain Example

## Goal

From one document:

* Generate notes
* Generate quiz

Both tasks happen in parallel.

---

## Architecture

```text
               -> Notes Chain ->
Input Document                    -> Merge -> Final Output
               -> Quiz Chain  ->
```

---

# 14. RunnableParallel

LangChain provides:

```python
RunnableParallel
```

Used to execute multiple chains simultaneously.

---

# 15. Parallel Chain Code Example

```python
from langchain_openai import ChatOpenAI
from langchain_anthropic import ChatAnthropic
from langchain_core.prompts import PromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain.schema.runnable import RunnableParallel

# Models
model1 = ChatOpenAI()
model2 = ChatAnthropic(model="claude-3")

parser = StrOutputParser()

# Prompt for notes
prompt1 = PromptTemplate(
    template="Generate short notes from the following text:\n{text}",
    input_variables=["text"]
)

# Prompt for quiz
prompt2 = PromptTemplate(
    template="Generate 5 question answers from the following text:\n{text}",
    input_variables=["text"]
)

# Merge Prompt
prompt3 = PromptTemplate(
    template="""
Merge the following notes and quiz into one document.

Notes:
{notes}

Quiz:
{quiz}
""",
    input_variables=["notes", "quiz"]
)

# Parallel execution
parallel_chain = RunnableParallel({
    "notes": prompt1 | model1 | parser,
    "quiz": prompt2 | model2 | parser
})

# Merge chain
merge_chain = prompt3 | model1 | parser

# Final chain
chain = parallel_chain | merge_chain

text = "Machine learning is a branch of AI..."

result = chain.invoke({"text": text})

print(result)
```

---

# 16. Benefits of Parallel Chains

## Faster Execution

Tasks run simultaneously.

## Better Architecture

Independent tasks separated cleanly.

## Multi-model Pipelines

Different models can handle different tasks.

---

# 17. Conditional Chains

## Definition

Execution path changes depending on conditions.

Works like:

```python
if condition:
    run_chain_1
else:
    run_chain_2
```

---

# 18. Conditional Chain Example

## Goal

Analyze customer feedback sentiment.

### If Positive

Return thank-you response.

### If Negative

Return apology/support response.

---

## Workflow

```text
Feedback
   ↓
Sentiment Classification
   ↓
Positive ?
   ├── Yes -> Positive Reply Chain
   └── No  -> Negative Reply Chain
```



# 21. Sentiment Classification Chain

```python
from langchain_core.prompts import PromptTemplate
from langchain_openai import ChatOpenAI

prompt = PromptTemplate(
    template="""
Classify sentiment into positive or negative.

{format_instructions}

Feedback:
{feedback}
""",
    input_variables=["feedback"],
    partial_variables={
        "format_instructions": parser.get_format_instructions()
    }
)

model = ChatOpenAI()

classification_chain = prompt | model | parser

result = classification_chain.invoke({
    "feedback": "This is a terrible phone"
})

print(result.sentiment)
```

---

# 22. RunnableBranch

LangChain provides:

```python
RunnableBranch
```

Used to create conditional chains.

---

# 23. Conditional Chain Code Example

```python
from langchain.schema.runnable import RunnableBranch

# Positive response prompt
positive_prompt = PromptTemplate(
    template="Write a thank you reply for this feedback:\n{feedback}",
    input_variables=["feedback"]
)

# Negative response prompt
negative_prompt = PromptTemplate(
    template="Write an apology reply for this feedback:\n{feedback}",
    input_variables=["feedback"]
)

# Branch chain
branch_chain = RunnableBranch(
    (lambda x:x.sentiment == 'positive', prompt2 | model | parser),
    (lambda x:x.sentiment == 'negative', prompt3 | model | parser),
    RunnableLambda(lambda x: "could not find sentiment")
)

# Final chain
chain = classification_chain | branch_chain

result = chain.invoke({
    "feedback": "This phone is amazing"
})

print(result)
```

---

# 24. RunnableLambda

## Purpose

Converts normal Python lambda into runnable object.

Useful inside LangChain pipelines.

Example:

```python
from langchain.schema.runnable import RunnableLambda

fallback = RunnableLambda(
    lambda x: "Could not detect sentiment"
)
```

---

# 25. Important Runnable Concepts Mentioned

The video repeatedly mentions:

* RunnableParallel
* RunnableBranch
* RunnableLambda

These are all based on the concept of:

# Runnable

Runnable is a core LangChain abstraction.

It powers:

* Chains
* Pipelines
* Branching
* Parallel execution

The transcript mentions this concept will be covered deeply in the next video.

---

# 26. Real-World Applications of Chains

## Sequential Chains

* Report generation
* Summarization
* Translation pipelines
* Multi-step reasoning

## Parallel Chains

* Notes + Quiz generation
* Multi-model processing
* Data enrichment
* Simultaneous analysis

## Conditional Chains

* Customer support bots
* Sentiment-aware agents
* Recommendation systems
* Smart workflows

---

# 27. Important Interview-Level Concepts

## Difference Between Sequential and Parallel Chains

| Sequential                      | Parallel                |
| ------------------------------- | ----------------------- |
| Steps depend on previous output | Steps run independently |
| One-by-one execution            | Simultaneous execution  |
| Slower                          | Faster                  |
| Linear workflow                 | Multi-branch workflow   |

---

# 28. Important Syntax to Remember

## Basic Chain

```python
chain = prompt | model | parser
```

## Execute Chain

```python
chain.invoke(input)
```

## Visualize Chain

```python
chain.get_graph().print_ascii()
```

## Parallel Chain

```python
RunnableParallel({...})
```

## Conditional Chain

```python
RunnableBranch(...)
```

# 30. Full Concept Summary

## Chains

Chains automate multi-step LLM workflows.

## LCEL

Pipe operator syntax used to connect components.

## Sequential Chains

Steps execute one after another.

## Parallel Chains

Multiple chains execute simultaneously.

## Conditional Chains

Different chains execute depending on conditions.

## Parsers

Used to clean and structure outputs.

## Runnable System

Core architecture behind LangChain chains.

---

# 31. Quick Revision Cheat Sheet

## Simple Chain

```python
prompt | model | parser
```

## Sequential Chain

```python
prompt1 | model | parser | prompt2 | model | parser
```

## Parallel Chain

```python
RunnableParallel({
    "task1": chain1,
    "task2": chain2
})
```

## Conditional Chain

```python
RunnableBranch(
    (condition1, chain1),
    (condition2, chain2),
    default,
)
```

---

# 32. New Terms and Meanings

| Term                 | Meaning                           | Use                         |   |
| -------------------- | --------------------------------- | --------------------------- | - |
| Chain                | Pipeline connecting components    | Automating workflows        |   |
| LCEL                 | LangChain Expression Language     | Building pipelines with `   | ` |
| PromptTemplate       | Template for prompts              | Dynamic prompt creation     |   |
| Output Parser        | Cleans model output               | Structured responses        |   |
| StrOutputParser      | Converts output to string         | Simple text extraction      |   |
| PydanticOutputParser | Creates structured outputs        | Reliable formatting         |   |
| Runnable             | Core executable unit in LangChain | Base abstraction            |   |
| RunnableParallel     | Executes chains simultaneously    | Parallel processing         |   |
| RunnableBranch       | Executes chains conditionally     | If-else workflows           |   |
| RunnableLambda       | Converts lambda to runnable       | Custom logic in chains      |   |
| Sequential Chain     | One-after-another pipeline        | Multi-step tasks            |   |
| Parallel Chain       | Simultaneous execution pipeline   | Faster workflows            |   |
| Conditional Chain    | Branch-based execution            | Dynamic behavior            |   |
| invoke()             | Executes chain                    | Running workflows           |   |
| get_graph()          | Visualizes chain structure        | Debugging and understanding |   |
| Literal              | Restricts values to fixed options | Controlled outputs          |   |
| BaseModel            | Pydantic base class               | Structured schemas          |   |

---

# 33. Final Summary

This video introduces one of the most important LangChain concepts:

# Chains

Key takeaways:

* Chains automate LLM workflows.
* Components are connected using LCEL pipe operator.
* Sequential chains support step-by-step workflows.
* Parallel chains improve speed and architecture.
* Conditional chains enable intelligent branching.
* Structured outputs are critical for reliable pipelines.
* Runnable architecture powers advanced LangChain execution.
