# Runnable Notes – LangChain

Based on transcript: 

---

# 1. Recap – Why Runnable Was Introduced

Earlier in LangChain, different components had different methods:

| Component      | Method                     |
| -------------- | -------------------------- |
| PromptTemplate | `format()`                 |
| LLM            | `predict()`                |
| Parser         | `parse()`                  |
| Retriever      | `get_relevant_documents()` |

Problem:

* Components were **not standardized**
* Hard to connect components together
* Difficult to build flexible workflows

### Solution → Runnable

LangChain introduced a common abstraction called **Runnable**.

All components:

* inherit from Runnable
* implement common methods like:

  * `invoke()`
  * `batch()`
  * `stream()`

Result:

* Every component follows same interface
* Components can be chained easily
* Output of one becomes input of another automatically

---

# 2. Types of Runnables

Runnable can be divided into 2 categories:

---

## A) Task Specific Runnables

These are actual LangChain components converted into runnables.

Examples:

* PromptTemplate
* ChatOpenAI
* Retrievers
* Output Parsers

Purpose:

* Perform specific tasks

Examples:

* PromptTemplate → create prompts
* LLM → generate responses
* Parser → parse outputs

---

## B) Runnable Primitives

These help connect task-specific runnables together.

Purpose:

* Build workflows
* Control execution logic

Examples:

* RunnableSequence
* RunnableParallel
* RunnablePassthrough
* RunnableLambda
* RunnableBranch

---

# 3. RunnableSequence

## Purpose

Used to connect multiple runnables sequentially.

Flow:

```text
R1 → R2 → R3
```

Output of previous runnable becomes input of next runnable.

---

## Example Workflow

```text
Prompt → Model → Parser
```

---

## Code Example

```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import PromptTemplate
from langchain_core.output_parsers import StrOutputParser
from dotenv import load_dotenv
from langchain.schema.runnable import RunnableSequence

load_dotenv()

prompt1 = PromptTemplate(
    template='Write a joke about {topic}',
    input_variables=['topic']
)

model = ChatOpenAI()

parser = StrOutputParser()

prompt2 = PromptTemplate(
    template='Explain the following joke - {text}',
    input_variables=['text']
)

chain = RunnableSequence(prompt1, model, parser, prompt2, model, parser)

print(chain.invoke({'topic':'AI'}))
```

---

## Multi-Step Sequence Example

```text
Prompt1 → Model → Parser → Prompt2 → Model → Parser
```

Use case:

1. Generate joke
2. Explain joke

---

# 4. RunnableParallel

## Purpose

Execute multiple runnables in parallel.

Each runnable:

* receives same input
* runs independently

Output:

* returned as dictionary

---

## Example Use Case

Input:

```text
Topic = AI
```

Parallel tasks:

* Generate Tweet
* Generate LinkedIn Post

---

## Workflow

```text
                → Tweet Chain
Input Topic →
                → LinkedIn Chain
```

---

## Output

```python
{
    "tweet": "...",
    "linkedin": "..."
}
```

---

## Code Example

```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import PromptTemplate
from langchain_core.output_parsers import StrOutputParser
from dotenv import load_dotenv
from langchain.schema.runnable import RunnableSequence, RunnableParallel

load_dotenv()

prompt1 = PromptTemplate(
    template='Generate a tweet about {topic}',
    input_variables=['topic']
)

prompt2 = PromptTemplate(
    template='Generate a Linkedin post about {topic}',
    input_variables=['topic']
)

model = ChatOpenAI()

parser = StrOutputParser()

parallel_chain = RunnableParallel({   #parallel dict
    'tweet': RunnableSequence(prompt1, model, parser),
    'linkedin': RunnableSequence(prompt2, model, parser)
})

result = parallel_chain.invoke({'topic':'AI'})

print(result['tweet'])
print(result['linkedin'])

```

---

# 5. RunnablePassthrough

## Purpose

Returns input exactly as it is.

No processing.

---

## Example

```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import PromptTemplate
from langchain_core.output_parsers import StrOutputParser
from dotenv import load_dotenv
from langchain.schema.runnable import RunnableSequence, RunnableParallel, RunnablePassthrough

load_dotenv()

prompt1 = PromptTemplate(
    template='Write a joke about {topic}',
    input_variables=['topic']
)

model = ChatOpenAI()

parser = StrOutputParser()

prompt2 = PromptTemplate(
    template='Explain the following joke - {text}',
    input_variables=['text']
)

joke_gen_chain = RunnableSequence(prompt1, model, parser)

parallel_chain = RunnableParallel({
    'joke': RunnablePassthrough(), #if not then we will not get the joke in result
    'explanation': RunnableSequence(prompt2, model, parser)
})

final_chain = RunnableSequence(joke_gen_chain, parallel_chain)

print(final_chain.invoke({'topic':'cricket'}))
```

Output:

```python
2
```

---

## Why Is It Useful?

Useful when we want:

* original data
* along with processed data

---

## Example Use Case

Need both:

* Joke
* Joke explanation

---

## Workflow

```text
                → Explanation Chain
Joke Output →
                → Passthrough
```

Result:

* original joke preserved
* explanation generated separately

---

## Output

```python
{
    "joke": "...",
    "explanation": "..."
}
```

---

## Code Example

```python
parallel_chain = RunnableParallel({
    "joke": RunnablePassthrough(),

    "explanation": RunnableSequence(
        prompt2,
        model,
        parser
    )
})
```

---

# 6. RunnableLambda

## Purpose

Convert any Python function into Runnable.

This allows custom Python logic to become part of chain.

---

## Why Useful?

Sometimes we need:

* preprocessing
* postprocessing
* custom calculations
* filtering
* NLP cleaning

inside chain workflow.

---

## Example Use Case

Customer reviews contain:

* HTML tags
* emojis
* punctuation

Need preprocessing before sending to LLM.

---

## Basic Example

```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import PromptTemplate
from langchain_core.output_parsers import StrOutputParser
from dotenv import load_dotenv
from langchain.schema.runnable import RunnableSequence, RunnableLambda, RunnablePassthrough, RunnableParallel

load_dotenv()

def word_count(text):
    return len(text.split())

prompt = PromptTemplate(
    template='Write a joke about {topic}',
    input_variables=['topic']
)

model = ChatOpenAI()

parser = StrOutputParser()

joke_gen_chain = RunnableSequence(prompt, model, parser)

parallel_chain = RunnableParallel({
    'joke': RunnablePassthrough(),
    'word_count': RunnableLambda(word_count)
})

final_chain = RunnableSequence(joke_gen_chain, parallel_chain)

result = final_chain.invoke({'topic':'AI'})

final_result = """{} \n word count - {}""".format(result['joke'], result['word_count'])

print(final_result)
```

## Joke + Word Count Example

Need:

* joke
* total word count

---

## Workflow

```text
Prompt → Model → Parser
                    ↓
         ---------------------
         ↓                   ↓
    Passthrough       RunnableLambda
         ↓                   ↓
       Joke             Word Count
```

---

## Code Example

```python
parallel_chain = RunnableParallel({

    "joke": RunnablePassthrough(),

    "word_count": RunnableLambda(
        lambda x: len(x.split())
    )
})
```

---

# 7. RunnableBranch

## Purpose

Used for conditional execution.

Acts like:

```python
if / else
```

inside LangChain workflows.

---

## Example Use Case

Email processing system:

| Email Type    | Action          |
| ------------- | --------------- |
| Complaint     | Send to support |
| Refund        | Trigger refund  |
| General Query | Chatbot reply   |

---

## Workflow

```text
Email
  ↓
Classification Prompt
  ↓
LLM
  ↓
RunnableBranch
 ├── Complaint Branch
 ├── Refund Branch
 └── General Query Branch
```

---

# Report Summarization Example

Requirement:

* If report > 500 words → summarize
* Else → print directly

---

## Workflow

```text
Generate Report
      ↓
Check Word Count
      ↓
IF > 500
    → Summarize
ELSE
    → Passthrough
```

---

## Code Example

```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import PromptTemplate
from langchain_core.output_parsers import StrOutputParser
from dotenv import load_dotenv
from langchain.schema.runnable import RunnableSequence, RunnableParallel, RunnablePassthrough, RunnableBranch, RunnableLambda

load_dotenv()

prompt1 = PromptTemplate(
    template='Write a detailed report on {topic}',
    input_variables=['topic']
)

prompt2 = PromptTemplate(
    template='Summarize the following text \n {text}',
    input_variables=['text']
)

model = ChatOpenAI()

parser = StrOutputParser()

report_gen_chain = prompt1 | model | parser

branch_chain = RunnableBranch(     #tuple with last default
    (lambda x: len(x.split())>300, prompt2 | model | parser),
    RunnablePassthrough()
)

final_chain = RunnableSequence(report_gen_chain, branch_chain)

print(final_chain.invoke({'topic':'Russia vs Ukraine'}))
```

---

# 8. LCEL (LangChain Expression Language)

## Problem

RunnableSequence syntax becomes lengthy.

Old syntax:

```python
RunnableSequence(
    r1,
    r2,
    r3
)
```

---

## Solution → LCEL

LangChain introduced pipe syntax.

New syntax:

```python
r1 | r2 | r3
```

This is:

* cleaner
* more readable
* declarative

---

## Example

Old:

```python
chain = RunnableSequence(
    prompt,
    model,
    parser
)
```

LCEL:

```python
chain = prompt | model | parser
```

---

# 9. Key Takeaways

| Primitive           | Purpose                               |
| ------------------- | ------------------------------------- |
| RunnableSequence    | Sequential execution                  |
| RunnableParallel    | Parallel execution                    |
| RunnablePassthrough | Return input unchanged                |
| RunnableLambda      | Convert Python function into runnable |
| RunnableBranch      | Conditional workflows                 |

---

# 10. Important Interview Points

### Why Runnable introduced?

To standardize LangChain components and simplify chaining.

---

### Most commonly used primitive?

`RunnableSequence`

---

### Difference between Sequence and Parallel?

| RunnableSequence          | RunnableParallel           |
| ------------------------- | -------------------------- |
| Sequential execution      | Parallel execution         |
| Output flows step-by-step | Same input to all branches |

---

### Why RunnableLambda important?

Allows custom Python logic inside chains.

---

### What is LCEL?

Pipe-based syntax for defining chains.

```python
prompt | model | parser
```
