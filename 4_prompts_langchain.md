# LangChain Prompts

---

# 1. Quick Recap of Previous Videos

Before learning prompts, these topics were already covered:

1. Introduction to LangChain
2. Why LangChain is needed as a framework
3. 6 important LangChain components
4. Models component (deep dive)
5. Working with LLMs using `invoke()`

Current topic:

* **Prompts**
* How prompts work in LangChain
* Prompt templates
* Dynamic prompts
* Chat prompt templates
* Messages
* Message placeholders

---

# 2. Temperature Parameter Correction

## Earlier Misunderstanding

The explanation:

* `temperature = 0` → deterministic output
* `temperature = 2` → creative output

was incomplete.

---

## Correct Understanding

Temperature controls **randomness** in output generation.

### Low Temperature (`0` or near `0`)

* Same input → almost same output every time
* More deterministic
* Best for:

  * QA systems
  * Production APIs
  * Structured responses

### High Temperature (`1.5` or `2`)

* Same input → different output every time
* More creative/random
* Best for:

  * Story generation
  * Poetry
  * Creative writing

---

## Example

```python
from langchain_openai import ChatOpenAI

model = ChatOpenAI(
    model="gpt-4",
    temperature=0
)

result = model.invoke("Write a 5 line poem on cricket")

print(result.content)
```

---

## Increasing Temperature

```python
model = ChatOpenAI(
    model="gpt-4",
    temperature=1.5
)
```

Now outputs become more creative and varied.

---

# 3. What are Prompts?

A **prompt** is the message sent to an LLM.

Example:

```python
model.invoke("Write a 5 line poem on cricket")
```

This string is the prompt.

---

# 4. Types of Prompts

## 1. Text Prompts

Most common.

Example:

```python
"Explain LangChain"
```

---

## 2. Multimodal Prompts

Can include:

* Images
* Audio
* Video

Examples:

* Upload image + ask question
* Upload audio + ask singer name
* Upload video + ask summary

---

# 5. Why Prompts are Important

LLM output heavily depends on prompts.

Small prompt changes can completely change output.

This is why:

* Prompt engineering exists
* Prompt design is important

---

# 6. Static vs Dynamic Prompts

---

# Static Prompt

Hardcoded prompt.

Example:

```python
model.invoke("Summarize attention is all you need paper")
```

Problem:

* User has full control
* Can make mistakes
* Output becomes inconsistent

---

# Real-world Issue

Suppose user writes:

```text
Summarize paper in code-heavy format
```

Another user writes:

```text
Summarize paper in simple format
```

Outputs become inconsistent.

---

# Dynamic Prompt

Instead of letting users write the entire prompt:

* You create a template
* Users only fill variables

This gives:

* Controlled output
* Better consistency
* Safer applications

---

# 7. Research Assistant Example (Streamlit)

---

# Goal

Build a UI where user selects:

1. Paper
2. Explanation style
3. Explanation length

Then LangChain generates summary.

---

# Basic Streamlit UI

```python
import streamlit as st

st.header("Research Tool")

user_input = st.text_input("Enter your prompt")

if st.button("Summarize"):
    st.write("Result")
```

Run:

```bash
streamlit run app.py
```

---

# 8. PromptTemplate

Used for creating dynamic prompts.

---

# Import

```python
from langchain_core.prompts import PromptTemplate
```

---

# Example Template

```python
template = PromptTemplate(
    template="""
    Please summarize the research paper titled {paper_input}

    Explanation Style: {style_input}

    Explanation Length: {length_input}
    """,

    input_variables=[
        "paper_input",
        "style_input",
        "length_input"
    ]
)
```

---

# Fill Template

```python
prompt = template.invoke({
    "paper_input": "Attention Is All You Need",
    "style_input": "Simple",
    "length_input": "Short"
})
```

---

# Send to Model

```python
result = model.invoke(prompt)

print(result.content)
```

---

# 9. Full Dynamic Research Assistant

```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import PromptTemplate
import streamlit as st

model = ChatOpenAI()

paper_input = st.selectbox(
    "Select Research Paper",
    [
        "Attention Is All You Need",
        "BERT",
        "GPT"
    ]
)

style_input = st.selectbox(
    "Explanation Style",
    [
        "Simple",
        "Math Heavy",
        "Code Heavy"
    ]
)

length_input = st.selectbox(
    "Explanation Length",
    [
        "Short",
        "Medium",
        "Long"
    ]
)

template = PromptTemplate(
    template="""
    Please summarize the research paper titled {paper_input}

    Explanation Style: {style_input}

    Explanation Length: {length_input}
    """,

    input_variables=[
        "paper_input",
        "style_input",
        "length_input"
    ]
)

if st.button("Summarize"):

    prompt = template.invoke({
        "paper_input": paper_input,
        "style_input": style_input,
        "length_input": length_input
    })

    result = model.invoke(prompt)

    st.write(result.content)
```

---

# 10. Why Use PromptTemplate Instead of f-Strings?

---

# 1. Validation

It validates placeholders automatically.

Example:

```python
validate_template=True
```

Detects:

* Missing variables
* Extra variables

---

# 2. Reusability

Templates can be saved separately.

---

# Saving Prompt Template

```python
template.save("template.json")
```

---

# Loading Prompt Template

```python
from langchain_core.prompts import load_prompt

template = load_prompt("template.json")
```

---

# 3. Works Well with LangChain Ecosystem

Can easily integrate with:

* Chains
* Agents
* LCEL

---

# 11. Chains

Instead of:

```python
prompt = template.invoke(data)

result = model.invoke(prompt)
```

You can create a chain.

---

# Example

```python
chain = template | model

result = chain.invoke({
    "paper_input": paper_input,
    "style_input": style_input,
    "length_input": length_input
})
```

---

# Benefits

* Cleaner code
* Easier chaining
* Reusable workflows

---

# 12. Building a Simple Chatbot

---

# Basic Chatbot

```python
from langchain_openai import ChatOpenAI

model = ChatOpenAI()

while True:

    user_input = input("You: ")

    if user_input == "exit":
        break

    result = model.invoke(user_input)

    print("AI:", result.content)
```

---

# Problem

No memory/context.

Example:

```text
User: Which is greater, 2 or 0?
AI: 2

User: Multiply the bigger number by 10
```

LLM forgets previous conversation.

---

# 13. Chat History

Need to maintain conversation history.

---

# Solution

Store all messages.

```python
chat_history = []
```

Append user messages:

```python
chat_history.append(user_input)
```

Send full history:

```python
result = model.invoke(chat_history)
```

---

# 14. Problem with Simple Lists

This:

```python
[
   "Hi",
   "Hello",
   "Tell me about AI"
]
```

doesn't tell:

* Who said what?

Need labeled messages.

---

# 15. LangChain Message Types

LangChain provides 3 message types.

---

# 1. SystemMessage

Instructions for model behavior.

Example:

```text
You are a helpful assistant
```

---

# 2. HumanMessage

Sent by user.

---

# 3. AIMessage

Generated by AI.

---

# Import Messages

```python
from langchain_core.messages import (
    SystemMessage,
    HumanMessage,
    AIMessage
)
```

---

# Example

```python
messages = [

    SystemMessage(
        content="You are a helpful assistant"
    ),

    HumanMessage(
        content="Tell me about LangChain"
    )
]
```

---

# Send to Model

```python
result = model.invoke(messages)
```

---

# Store AI Response

```python
messages.append(
    AIMessage(content=result.content)
)
```

---

# 16. Chatbot with Proper Message Types

```python
from langchain_openai import ChatOpenAI
from langchain_core.messages import (
    SystemMessage,
    HumanMessage,
    AIMessage
)

model = ChatOpenAI()

chat_history = [

    SystemMessage(
        content="You are a helpful AI assistant"
    )
]

while True:

    user_input = input("You: ")

    if user_input == "exit":
        break

    chat_history.append(
        HumanMessage(content=user_input)
    )

    result = model.invoke(chat_history)

    chat_history.append(
        AIMessage(content=result.content)
    )

    print("AI:", result.content)
```

---

# 17. ChatPromptTemplate

Used when:

* Working with multiple messages
* Need dynamic placeholders in messages

---

# Import

```python
from langchain_core.prompts import ChatPromptTemplate
```

---

# Example

```python
chat_template = ChatPromptTemplate([

    (
        "system",
        "You are a helpful {domain} expert"
    ),

    (
        "human",
        "Explain {topic} in simple terms"
    )
])
```

---

# Fill Template

```python
prompt = chat_template.invoke({

    "domain": "cricket",

    "topic": "Doosra"
})
```

---

# Output

Creates dynamic message list.

---

# Important Note

Using:

```python
SystemMessage()
HumanMessage()
```

inside `ChatPromptTemplate` may behave unexpectedly sometimes.

Preferred modern syntax:

```python
[
   ("system", "..."),
   ("human", "...")
]
```

---

# 18. MessagePlaceholder

Used for dynamically inserting:

* Chat history
* Previous conversations
* List of messages

inside a `ChatPromptTemplate`.

---

# Import

```python
from langchain_core.prompts import (
    ChatPromptTemplate,
    MessagesPlaceholder
)
```

---

# Real-world Example

Customer support chatbot.

Previous history exists.

New query:

```text
Where is my refund?
```

LLM needs previous refund context.

---

# Example

```python
chat_template = ChatPromptTemplate([

    (
        "system",
        "You are a customer support agent"
    ),

    MessagesPlaceholder(
        variable_name="chat_history"
    ),

    (
        "human",
        "{query}"
    )
])
```

---

# Previous Chat History

```python
chat_history = [

    HumanMessage(
        content="I want refund for order 123"
    ),

    AIMessage(
        content="Refund initiated"
    )
]
```

---

# Fill Template

```python
prompt = chat_template.invoke({

    "chat_history": chat_history,

    "query": "Where is my refund?"
})
```

---

# Final Prompt Structure

The final message list becomes:

```text
System Message
↓
Previous Chat History
↓
Current Human Query
```

This gives proper context to LLM.

---

# 19. Key Difference Summary

| Concept             | Used For                  |
| ------------------- | ------------------------- |
| PromptTemplate      | Single dynamic message    |
| ChatPromptTemplate  | Multiple dynamic messages |
| MessagesPlaceholder | Injecting chat history    |
| HumanMessage        | User message              |
| AIMessage           | AI response               |
| SystemMessage       | System instructions       |