# LangChain Structured Output
## Introduction

Normally, Large Language Models (LLMs) like OpenAI GPT models interact with humans using plain text.

Example:

**Input:**

> What is the capital of India?

**Output:**

> New Delhi is the capital of India.

This response is called **Unstructured Output** because it is just free-form text.

But in real-world applications, we often want LLMs to communicate with:

* Databases
* APIs
* External tools
* Agents
* Applications

For that, plain text is not enough.

We need:

# Structured Output

---

# What is Structured Output?

Structured Output means:

> Getting the LLM response in a predefined data format instead of normal text.

Usually formats like:

* JSON
* Dictionary
* Lists
* Objects

Example:

Instead of:

```text
Morning: Visit Eiffel Tower
Afternoon: Visit Museum
Evening: Dinner
```

We can get:

```json
[
  {
    "time": "Morning",
    "activity": "Visit Eiffel Tower"
  },
  {
    "time": "Afternoon",
    "activity": "Visit Museum"
  },
  {
    "time": "Evening",
    "activity": "Dinner"
  }
]
```

This is called **Structured Output** because data follows a fixed structure.

---

# Definition

Structured Output in LangChain means:

> Making LLMs return responses in a well-defined format.

This makes the output:

* Easy to parse
* Easy to validate
* Easy to store
* Easy to send to other systems

---

# Why Do We Need Structured Output?

## Main Benefit

Structured output allows:

> LLMs to communicate with machines and systems.

Without structured output:

* Humans can understand responses
* Machines struggle to process them

With structured output:

* Databases
* APIs
* Applications
* Tools
* Agents

can directly use the LLM output.

---

# Important Use Cases of Structured Output

---

# 1. Data Extraction

Suppose users upload resumes on a job portal.

You want to extract:

* Name
* Last company
* 10th marks
* 12th marks
* College marks

Flow:

```text
Resume → Extract Text → Send to LLM → Structured JSON → Store in Database
```

Example Output:

```json
{
  "name": "Rahul",
  "last_company": "Infosys",
  "college_marks": 8.4
}
```

This makes automatic database insertion possible.

---

# 2. API Building

Suppose you analyze product reviews.

You can extract:

* Topics
* Pros
* Cons
* Sentiment

Example:

```json
{
  "topics": ["battery", "display"],
  "pros": ["good battery"],
  "cons": ["slow charging"],
  "sentiment": "positive"
}
```

Now this data can be served through APIs using:

* Flask
* FastAPI

---

# 3. Building AI Agents

Agents use tools.

Example:

A math agent uses a calculator tool.

User says:

```text
Find square root of 2
```

Calculator cannot understand plain English.

So LLM converts this into structured data:

```json
{
  "operation": "square_root",
  "number": 2
}
```

Then the calculator tool can process it.

This is one of the core ideas behind AI agents.

---

# Core Idea

Earlier:

```text
Human ↔ LLM
```

Now with structured output:

```text
Human ↔ LLM ↔ Machines/Systems
```

This is why structured output is extremely important.

---

# Ways to Generate Structured Output

There are 2 types of LLMs:

---

## 1. Models That Natively Support Structured Output

Example:

* GPT models from OpenAI

These models can directly return JSON/structured responses.

LangChain provides:

```python
with_structured_output()
```

for these models.

---

## 2. Models That Do NOT Support Structured Output

Some open-source models cannot generate structured output directly.

For them, LangChain uses:

# Output Parsers

These convert unstructured text into structured format.

---

# `with_structured_output()` Function

This is the main LangChain function for structured outputs.

Normal flow:

```python
model.invoke(prompt)
```

Structured flow:

```python
structured_model = model.with_structured_output(schema)

structured_model.invoke(prompt)
```

The only extra thing:

> You provide a schema.

---

# Ways to Define Schema

LangChain supports 3 methods:

1. TypedDict
2. Pydantic
3. JSON Schema

---

# 1. TypedDict

## What is TypedDict?

TypedDict defines:

* Which keys exist in a dictionary
* What data types they should have

---

# Basic Syntax

```python
from typing import TypedDict

class Person(TypedDict):
    name: str
    age: int
```

Usage:

```python
new_person: Person = {
    "name": "Rahul",
    "age": 25
}
```

---

# Important Point

TypedDict only provides:

* Type hints
* Structure guidance

It does NOT perform validation.

Even this works:

```python
{
    "name": "Rahul",
    "age": "twenty"
}
```

No error occurs.

---

# Structured Output Using TypedDict

Example:

```python
from typing import TypedDict
from langchain_openai import ChatOpenAI

class Review(TypedDict):
    summary: str
    sentiment: str

model = ChatOpenAI()

structured_model = model.with_structured_output(Review)

result = structured_model.invoke(review_text)

print(result)
```

Output:

```python
{
    "summary": "...",
    "sentiment": "positive"
}
```

---

# Accessing Values

```python
print(result["summary"])
print(result["sentiment"])
```

---

# Behind the Scenes

LangChain internally generates a system prompt like:

```text
Extract:
- summary
- sentiment

Return in JSON format
```

Then sends it to the LLM.

---

# Using `Annotated`

You can provide descriptions to guide the LLM better.

```python
from typing import Annotated

summary: Annotated[
    str,
    "Brief summary of review"
]
```

This improves reliability.

---

# Lists in TypedDict

```python
themes: list[str]
```

Example Output:

```json
{
  "themes": ["battery", "processor"]
}
```

---

# Optional Fields

```python
from typing import Optional

pros: Optional[list[str]]
```

Optional means:

* Field may exist
* Or may be absent

---

# Literal

Restricts values to fixed choices.

```python
from typing import Literal

sentiment: Literal["POS", "NEG"]
```

Now LLM can only return:

* POS
* NEG

---

# Problem with TypedDict

No validation.

LLM may still return invalid data.

Example:

* Wrong types
* Missing values
* Invalid formats

For validation, use:

# Pydantic

---

# 2. Pydantic

## What is Pydantic?

Pydantic is:

> A data validation and parsing library for Python.

Very commonly used with:

* FastAPI

---

# Basic Syntax

```python
from pydantic import BaseModel

class Student(BaseModel):
    name: str
```

---

# Validation Example

```python
student = Student(name=123)
```

Error:

```text
Input should be a valid string
```

Unlike TypedDict, validation actually happens.

---

# Default Values

```python
class Student(BaseModel):
    name: str = "Nitesh"
```

---

# Optional Fields

```python
from typing import Optional

class Student(BaseModel):
    age: Optional[int] = None
```

---

# Type Coercion

Pydantic intelligently converts types.

Example:

```python
age="32"
```

Automatically becomes:

```python
32
```

(integer)

---

# Email Validation

```python
from pydantic import EmailStr

email: EmailStr
```

Invalid emails throw errors.

---

# Field Function

Very powerful feature.

Used for:

* Constraints
* Default values
* Descriptions
* Regex validation

---

# Constraints Example

```python
from pydantic import Field

cgpa: float = Field(
    ge=0,
    le=10
)
```

Meaning:

```text
0 <= cgpa <= 10
```

---

# Description Example

```python
cgpa: float = Field(
    description="Student CGPA"
)
```

Helps the LLM understand fields better.

---

# Converting Pydantic Objects

## To Dictionary

```python
model.model_dump()
```

## To JSON

```python
model.model_dump_json()
```

---

# Structured Output Using Pydantic

Example:

```python
from pydantic import BaseModel, Field

class Review(BaseModel):
    summary: str = Field(
        description="Brief review summary"
    )

    sentiment: str = Field(
        description="Overall sentiment"
    )

structured_model = model.with_structured_output(Review)
```

---

# Benefits of Pydantic

Compared to TypedDict:

| Feature         | TypedDict | Pydantic |
| --------------- | --------- | -------- |
| Type hints      | ✅         | ✅        |
| Validation      | ❌         | ✅        |
| Default values  | ❌         | ✅        |
| Type conversion | ❌         | ✅        |
| Constraints     | ❌         | ✅        |

---

# 3. JSON Schema

Used when:

* Multiple programming languages are involved
* Backend and frontend both need schema

Because JSON is language-independent.

---

# Basic Structure of JSON Schema

```json
{
  "title": "Student",
  "description": "Schema about students",
  "type": "object",

  "properties": {
    "name": {
      "type": "string"
    },
    "age": {
      "type": "integer"
    }
  },

  "required": ["name"]
}
```

---

# Important Components

| Component   | Meaning            |
| ----------- | ------------------ |
| title       | Schema name        |
| description | Schema explanation |
| type        | Data type          |
| properties  | Fields             |
| required    | Mandatory fields   |

---

# Arrays in JSON Schema

```json
"themes": {
  "type": "array",
  "items": {
    "type": "string"
  }
}
```

---

# Enum in JSON Schema

Equivalent to Literal.

```json
"enum": ["positive", "negative"]
```

---

# Optional Fields

```json
"type": ["array", "null"]
```

Meaning:

* Array allowed
* Null allowed

---

# Structured Output Using JSON Schema

```python
structured_model = model.with_structured_output(json_schema)
```

Output becomes a Python dictionary.

---

# When to Use What?

| Scenario               | Best Choice |
| ---------------------- | ----------- |
| Only type hints needed | TypedDict   |
| Validation needed      | Pydantic    |
| Multi-language project | JSON Schema |

---

# Comparison Table

| Feature                | TypedDict | Pydantic | JSON Schema |
| ---------------------- | --------- | -------- | ----------- |
| Type hints             | ✅         | ✅        | ✅           |
| Validation             | ❌         | ✅        | ✅           |
| Default values         | ❌         | ✅        | ❌           |
| Type coercion          | ❌         | ✅        | ❌           |
| Cross-language support | ❌         | ❌        | ✅           |

---

# Important Parameter in `with_structured_output()`

There is a parameter:

```python
method=
```

Two possible values:

---

# 1. JSON Mode

Returns structured JSON.

Used mostly for:

* APIs
* Storage
* Data transfer

---

# 2. Function Calling

Used mainly with:

* Agents
* Tools

Example:

```text
Agent → Tool → Result
```

Recommended:

| Model         | Recommended Method |
| ------------- | ------------------ |
| OpenAI GPT    | function_calling   |
| Gemini/Claude | json_mode          |

---

# Models That Do NOT Support Structured Output

Some open-source models lack support.

Example:

* TinyLlama

These models cannot use:

```python
with_structured_output()
```

In such cases:

# Output Parsers

are required.

---

# Final Architecture

```text
Prompt
   ↓
LLM
   ↓
Structured Output
   ↓
Database / API / Agent / Tool
```

---

# Complete Flow of Structured Output

```text
1. Define Schema
2. Pass Schema to with_structured_output()
3. Invoke Model
4. Receive Structured Data
5. Use in Applications
```

---

# Summary

In this chapter, we learned one of the most important concepts in LangChain:

# Structured Output

Key learnings:

* Normal LLM responses are unstructured text.
* Structured output converts responses into machine-readable formats.
* Structured outputs are extremely important for:

  * APIs
  * Databases
  * AI agents
  * Tool calling
  * Automation systems
* LangChain provides:

  ```python
  with_structured_output()
  ```

  for generating structured data.
* Three schema methods were discussed:

  * TypedDict
  * Pydantic
  * JSON Schema
* TypedDict provides structure only.
* Pydantic adds validation, constraints, and type conversion.
* JSON Schema is useful for cross-language projects.
* Function calling is heavily used in AI agents.
* Some models support structured outputs natively, while others require output parsers.

This topic is foundational for advanced AI systems and agents.

---

# New Terms Learned in This Chapter

| Term                         | Explanation                                                           |
| ---------------------------- | --------------------------------------------------------------------- |
| Structured Output            | LLM response returned in a predefined format like JSON                |
| Unstructured Output          | Free-form text response from LLM                                      |
| Schema                       | Blueprint defining structure of output data                           |
| TypedDict                    | Python feature for defining dictionary structure with type hints      |
| Pydantic                     | Python library for data validation and parsing                        |
| Validation                   | Checking whether data follows required rules                          |
| Type Hint                    | Information about expected data type                                  |
| Type Coercion                | Automatic conversion of one datatype into another                     |
| Optional Field               | Field that may or may not exist                                       |
| Literal                      | Restricts values to predefined choices                                |
| JSON Schema                  | Language-independent schema format using JSON                         |
| Function Calling             | Mechanism where LLM prepares structured arguments for tools/functions |
| JSON Mode                    | Mode where LLM directly returns JSON output                           |
| Output Parser                | Tool used to convert unstructured output into structured data         |
| Field Function               | Pydantic utility for constraints, defaults, and descriptions          |
| Enum                         | Fixed set of allowed values                                           |
| Agent                        | AI system capable of performing actions using tools                   |
| Tool Calling                 | Allowing LLM/agents to invoke external tools                          |
| Type Validation              | Ensuring data follows expected datatype                               |
| Cross-language Compatibility | Ability to use same schema across different programming languages     |
