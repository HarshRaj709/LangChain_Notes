# LangChain Output Parsers – Complete Revision Notes

## Introduction

This chapter explains **Output Parsers in LangChain** and how they help convert raw LLM responses into structured formats.

The video is strongly connected to the previous topic:

* **Structured Output**
* `with_structured_output()`
* Working with LLM responses in JSON format

The main goal of this chapter is to understand:

* What Output Parsers are
* Why they are needed
* Different types of Output Parsers
* How to use them with LangChain
* Difference between each parser
* Schema enforcement and validation

---

# 1. Recap – Structured Output

## Problem with LLM Responses

Normally, when we ask something from an LLM, it returns:

* Plain text
* Human-readable response
* Unstructured data

Example:

```text
Black holes are regions of spacetime...
```

This response is difficult to directly use in:

* Databases
* APIs
* External systems
* Automation pipelines

---

## Solution → Structured Output

Instead of plain text, we force the model to return:

```json
{
  "name": "Rahul",
  "age": 25
}
```

Now this can easily be:

* Stored in databases
* Sent to APIs
* Processed by applications

---

## Two Types of LLMs

### 1. Models that CAN generate structured output

Examples:

* GPT models
* Some advanced fine-tuned models

These support structured output natively.

Used with:

```python
with_structured_output()
```

---

### 2. Models that CANNOT generate structured output reliably

Mostly:

* Open-source models
* Poorly fine-tuned models

Examples:

* TinyLlama
* Some HuggingFace models

These need **Output Parsers**.

---

# 2. What are Output Parsers?

## Definition

Output Parsers in LangChain help convert raw textual LLM responses into structured formats like:

* String
* JSON
* Pydantic objects
* CSV
* Lists
* Markdown
* etc.

---

## Main Purpose

They help in:

* Structuring responses
* Validation
* Consistency
* Easier integration with applications

---

# 3. Types of Output Parsers Covered

The chapter focuses on 4 important parsers:

| Parser                 | Purpose                      |
| ---------------------- | ---------------------------- |
| StrOutputParser        | Returns clean string output  |
| JsonOutputParser       | Returns JSON output          |
| StructuredOutputParser | Enforces schema structure    |
| PydanticOutputParser   | Enforces schema + validation |

---

# 4. StrOutputParser

## Purpose

The simplest parser.

It extracts only the textual content from LLM response.

---

## Problem Without Parser

Normally:

```python
result = model.invoke(prompt)

print(result.content)
```

The response contains:

* Metadata
* Token usage
* Extra info

You manually extract:

```python
result.content
```

---

## Solution with StrOutputParser

```python
from langchain_core.output_parsers import StrOutputParser
```

Now parser automatically extracts clean text.

---

# Example Use Case

## Scenario

### Step 1

Generate detailed report on:

```text
Black Hole
```

### Step 2

Send that report again to LLM and ask:

```text
Summarize in 5 lines
```

---

# Traditional Approach

```python
prompt1 -> model -> result.content
prompt2 -> model -> result.content
```

Manual extraction required every time.

---

# Better Approach Using Chain + Parser

## Flow

```text
Template1
   ↓
Model
   ↓
StrOutputParser
   ↓
Template2
   ↓
Model
   ↓
StrOutputParser
```

---

# Code Example

```python
# str_output_parser.py

from langchain_openai import ChatOpenAI
from langchain_core.prompts import PromptTemplate
from langchain_core.output_parsers import StrOutputParser

# Initialize Model
model = ChatOpenAI(
    model="gpt-3.5-turbo",
    temperature=0
)

# First Prompt
template1 = PromptTemplate(
    template="Write a detailed report on {topic}",
    input_variables=["topic"]
)

# Second Prompt
template2 = PromptTemplate(
    template="Write a 5 line summary of the following text:\n{text}",
    input_variables=["text"]
)

# Parser
parser = StrOutputParser()

# Chain
chain = (
    template1
    | model
    | parser
    | template2
    | model
    | parser
)

# Run Chain
result = chain.invoke({
    "topic": "Black Hole"
})

print(result)
```

---

## Main Benefit

Makes chaining extremely easy.

Without parser:

* Manual extraction needed

With parser:

* Clean pipeline
* Easier chaining
* Cleaner code

---

# 5. JsonOutputParser

## Purpose

Forces LLM to return JSON output.

---

## Import

```python
from langchain_core.output_parsers import JsonOutputParser
```

---

# Working Principle

The parser provides format instructions to the LLM.

---

# Important Function

```python
parser.get_format_instructions()
```

This generates instructions like:

```text
Return a JSON object
```

These instructions are inserted into prompt automatically.

---

# Prompt Example

```python
template = PromptTemplate(
    template="""
Give me the name, age and city of a fictional person.

{format_instructions}
""",
    input_variables=[],
    partial_variables={
        "format_instructions":
            parser.get_format_instructions()
    }
)
```

---

# Complete Flow

```python
prompt -> model -> JSON text -> parser.parse()
```

---

# Example

## LLM Output

```json
{
  "name": "Rahul",
  "age": 24,
  "city": "Lucknow"
}
```

---

# Parsing

```python
final_result = parser.parse(result.content)
```

---

# Final Output Type

Python converts JSON into:

```python
dict
```

So:

```python
type(final_result)
```

returns:

```python
dict
```

---

# Accessing Data

```python
print(final_result["name"])
```

---

# Cleaner Chain Version

```python
# json_output_parser.py

from langchain_openai import ChatOpenAI
from langchain_core.prompts import PromptTemplate
from langchain_core.output_parsers import JsonOutputParser

# Model
model = ChatOpenAI(
    model="gpt-3.5-turbo",
    temperature=0
)

# Parser
parser = JsonOutputParser()

# Prompt Template
template = PromptTemplate(
    template="""
Give me name, age and city of a fictional person.

{format_instructions}
""",
    input_variables=[],
    partial_variables={
        "format_instructions": parser.get_format_instructions()
    }
)

# Chain
chain = template | model | parser

# Run
result = chain.invoke({})

print(result)
print(type(result))

# Access Data
print("Name:", result["name"])
print("Age:", result["age"])
print("City:", result["city"])
```

---

# Limitation of JsonOutputParser

## Cannot Enforce Schema

Suppose you ask:

```text
Give 5 facts about black holes
```

You may get:

```json
{
  "facts": [
    "...",
    "...",
    "..."
  ]
}
```

But maybe you wanted:

```json
{
  "fact_1": "...",
  "fact_2": "...",
  "fact_3": "..."
}
```

JsonOutputParser cannot guarantee structure.

---

# 6. StructuredOutputParser

## Purpose

Provides structured JSON output based on predefined schema.

---

# Main Difference from JsonOutputParser

| JsonOutputParser   | StructuredOutputParser    |
| ------------------ | ------------------------- |
| JSON only          | JSON + Schema enforcement |
| No fixed structure | Fixed structure           |

---

# Import

```python
from langchain.output_parsers import (
    StructuredOutputParser,
    ResponseSchema
)
```

---

# Important Note

`StructuredOutputParser` is imported from:

```python
langchain
```

NOT:

```python
langchain_core
```

Because it is not considered a core reusable component.

---

# Creating Schema

Example:

```python
response_schemas = [
    ResponseSchema(
        name="fact_1",
        description="Fact 1 about topic"
    ),
    ResponseSchema(
        name="fact_2",
        description="Fact 2 about topic"
    ),
    ResponseSchema(
        name="fact_3",
        description="Fact 3 about topic"
    )
]
```

---

# Creating Parser

```python
parser = StructuredOutputParser.from_response_schemas(
    response_schemas
)
```

---

# Prompt

```python
template = PromptTemplate(
    template="""
Give 3 facts about {topic}

{format_instructions}
""",
    input_variables=["topic"],
    partial_variables={
        "format_instructions":
            parser.get_format_instructions()
    }
)
```

---

# Parsing

```python
final_result = parser.parse(result.content)
```

---

# Output Example

```json
{
  "fact_1": "...",
  "fact_2": "...",
  "fact_3": "..."
}
```

---

# Chain Version

```python
# structured_output_parser.py

from langchain_openai import ChatOpenAI
from langchain_core.prompts import PromptTemplate
from langchain.output_parsers import (
    StructuredOutputParser,
    ResponseSchema
)

# Model
model = ChatOpenAI(
    model="gpt-3.5-turbo",
    temperature=0
)

# Define Schema
response_schemas = [
    ResponseSchema(
        name="fact_1",
        description="First fact about the topic"
    ),
    ResponseSchema(
        name="fact_2",
        description="Second fact about the topic"
    ),
    ResponseSchema(
        name="fact_3",
        description="Third fact about the topic"
    ),
]

# Parser
parser = StructuredOutputParser.from_response_schemas(
    response_schemas
)

# Prompt
template = PromptTemplate(
    template="""
Give 3 facts about {topic}

{format_instructions}
""",
    input_variables=["topic"],
    partial_variables={
        "format_instructions": parser.get_format_instructions()
    }
)

# Chain
chain = template | model | parser

# Run
result = chain.invoke({
    "topic": "Black Hole"
})

print(result)
print(type(result))

print("Fact 1:", result["fact_1"])
print("Fact 2:", result["fact_2"])
print("Fact 3:", result["fact_3"])
```

---

# Biggest Advantage

✅ Schema Enforcement

---

# Biggest Limitation

❌ No Data Validation

Example:

You expect:

```python
age: int
```

But model returns:

```json
{
  "age": "35 years"
}
```

This parser cannot validate type correctness.

---

# 7. PydanticOutputParser

## Purpose

Provides:

* Structured output
* Schema enforcement
* Validation

This is the most powerful parser discussed.

---

# Main Idea

Instead of ResponseSchema, we use:

```python
Pydantic models
```

---

# Import

```python
from langchain_core.output_parsers import PydanticOutputParser

from pydantic import BaseModel, Field
```

---

# Creating Pydantic Model

```python
class Person(BaseModel):

    name: str = Field(
        description="Name of person"
    )

    age: int = Field(
        gt=18,
        description="Age of person"
    )

    city: str = Field(
        description="City of person"
    )
```

---

# Important Validation

```python
gt=18
```

Means:

```text
Age must be greater than 18
```

---

# Creating Parser

```python
parser = PydanticOutputParser(
    pydantic_object=Person
)
```

---

# Prompt

```python
template = PromptTemplate(
    template="""
Generate the name, age and city
of a fictional {place} person

{format_instructions}
""",
    input_variables=["place"],
    partial_variables={
        "format_instructions":
            parser.get_format_instructions()
    }
)
```

---

# Flow

```text
Prompt
   ↓
Model
   ↓
Pydantic Parser
   ↓
Validated Object
```

---

# Final Chain

```python
# pydantic_output_parser.py

from langchain_openai import ChatOpenAI
from langchain_core.prompts import PromptTemplate
from langchain_core.output_parsers import PydanticOutputParser

from pydantic import BaseModel, Field

# Model
model = ChatOpenAI(
    model="gpt-3.5-turbo",
    temperature=0
)

# Pydantic Schema
class Person(BaseModel):

    name: str = Field(
        description="Name of the person"
    )

    age: int = Field(
        gt=18,
        description="Age of the person"
    )

    city: str = Field(
        description="City of the person"
    )

# Parser
parser = PydanticOutputParser(
    pydantic_object=Person
)

# Prompt
template = PromptTemplate(
    template="""
Generate name, age and city of a fictional {place} person.

{format_instructions}
""",
    input_variables=["place"],
    partial_variables={
        "format_instructions": parser.get_format_instructions()
    }
)

# Chain
chain = template | model | parser

# Run
result = chain.invoke({
    "place": "Indian"
})

print(result)
print(type(result))

print("Name:", result.name)
print("Age:", result.age)
print("City:", result.city)
```

---

# Biggest Advantages

✅ Schema enforcement
✅ Data validation
✅ Type safety
✅ Cleaner integration

---

# 8. Comparison of All Parsers

| Parser                 | Output Type                 | Schema Enforcement | Validation |
| ---------------------- | --------------------------- | ------------------ | ---------- |
| StrOutputParser        | String                      | ❌                  | ❌          |
| JsonOutputParser       | JSON                        | ❌                  | ❌          |
| StructuredOutputParser | Structured JSON             | ✅                  | ❌          |
| PydanticOutputParser   | Validated structured output | ✅                  | ✅          |

---

# 9. Important LangChain Concepts Used

## PromptTemplate

Used for dynamic prompts.

---

## partial_variables

Variables filled before runtime.

Usually used for:

```python
format_instructions
```

---

## input_variables

Variables provided by user at runtime.

---

## Chains

Chains connect multiple steps into a pipeline.

Example:

```text
Prompt → Model → Parser
```

---

# 10. Why Output Parsers are Important

Without parsers:

* Manual processing required
* Difficult automation
* Hard to chain components

With parsers:

* Structured pipelines
* Easier integration
* Cleaner architecture
* Better reliability

---

# 11. Other Output Parsers in LangChain

Besides these four, LangChain also provides:

* CSV Output Parser
* List Output Parser
* Markdown Output Parser
* Numbered List Parser
* XML Output Parser
* Enum Output Parser
* Datetime Parser
* Output Fixing Parser

---

# Summary

In this chapter, we learned about **Output Parsers in LangChain**.

We first revised the concept of **Structured Output**, where LLM responses are converted into structured formats like JSON so they can interact with databases and APIs.

Then we studied four major output parsers:

---

## 1. StrOutputParser

* Simplest parser
* Extracts clean string output
* Very useful in chains

---

## 2. JsonOutputParser

* Converts output into JSON
* Easy way to get JSON responses
* Cannot enforce schema

---

## 3. StructuredOutputParser

* Enforces predefined schema
* Produces structured JSON
* No data validation

---

## 4. PydanticOutputParser

* Most powerful parser
* Uses Pydantic models
* Supports:

  * schema enforcement
  * validation
  * type safety

---

## Final Understanding

| Need                      | Best Parser            |
| ------------------------- | ---------------------- |
| Clean text                | StrOutputParser        |
| Simple JSON               | JsonOutputParser       |
| Structured JSON           | StructuredOutputParser |
| Validated structured data | PydanticOutputParser   |

---

# New Terms Learned in This Chapter

| Term                   | Explanation                                              |
| ---------------------- | -------------------------------------------------------- |
| Structured Output      | LLM response in fixed structured format like JSON        |
| Output Parser          | Converts raw LLM response into usable structured data    |
| Schema                 | Predefined structure of expected output                  |
| Validation             | Checking whether data follows rules                      |
| Metadata               | Extra information returned with LLM response             |
| Chain                  | Pipeline connecting prompts, models and parsers          |
| PromptTemplate         | Template for creating dynamic prompts                    |
| input_variables        | Variables filled by user at runtime                      |
| partial_variables      | Variables filled before runtime                          |
| Parser                 | Component that processes and formats output              |
| JSON                   | JavaScript Object Notation, structured data format       |
| Pydantic               | Python library for validation and type-safe data models  |
| Type Safety            | Ensuring correct data types                              |
| Schema Enforcement     | Forcing output to follow predefined structure            |
| ResponseSchema         | Schema object used in StructuredOutputParser             |
| Field                  | Pydantic function used for constraints and descriptions  |
| Validation Constraint  | Rule applied on data (example: age > 18)                 |
| Type Coercion          | Automatically converting one data type into another      |
| invoke()               | LangChain method used to execute models/chains           |
| parse()                | Converts raw response into structured output             |
| format_instructions    | Instructions added to prompt telling model output format |
| StrOutputParser        | Parser that extracts plain text                          |
| JsonOutputParser       | Parser that extracts JSON                                |
| StructuredOutputParser | Parser enforcing structured JSON schema                  |
| PydanticOutputParser   | Parser enforcing schema + validation                     |
