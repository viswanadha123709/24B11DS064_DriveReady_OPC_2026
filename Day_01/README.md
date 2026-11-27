# Day 1 – Introduction to LLMs and LangChain

## Overview

Day 1 focuses on understanding Large Language Models (LLMs), connecting to AI models using APIs, and learning how to interact with them using Python and LangChain.

We explored Groq as an LLM provider and learned different ways to communicate with its models.

## Topics Covered

1. Introduction to Large Language Models (LLMs)
2. API keys and environment variables
3. Connecting to Groq API
4. Understanding models and temperature
5. Using LangChain with ChatGroq
6. Understanding System and User messages
7. Using `invoke()` to interact with LLMs
8. Working with the OpenAI SDK and Groq
9. Working with the direct Groq SDK
10. Difference between SDK and LangChain
11. Introduction to AI agents using `create_agent()`

## 1. Connecting to Groq using LangChain

### Installation

```python
!pip install langchain-groq
```

### Importing and initializing the model

```python
from langchain_groq import ChatGroq

llm = ChatGroq(
    model="openai/gpt-oss-120b",
    temperature=0
)
```

- `ChatGroq`: Connects LangChain to Groq-hosted models.
- `model`: Specifies the model to use.
- `temperature`: Controls response randomness.

## 2. Understanding System Prompts

A system prompt defines the role, behavior, instructions, and rules of an AI assistant.

```python
SYSTEM = """
You are the assistant for Sweet Crumbs Home Bakery.

Facts:
- We bake to order.
- Orders need 24 hours' notice.
- All cakes have eggless versions.

Rules:
- Never promise delivery times.
- If you do not know, say so.

Format:
- Reply politely in under 60 words.
"""
```

## 3. Interacting with an LLM using LangChain

```python
def ask(question):
    return llm.invoke([
        ("system", SYSTEM),
        ("human", question)
    ]).content

print(ask("Do you make eggless cakes?"))
```

- `invoke()`: Sends messages to the model.
- `system`: Provides instructions to the AI.
- `human`: Contains the user's question.
- `.content`: Extracts the generated text.

## 4. API Keys and Environment Variables

API keys authenticate requests to an AI provider.

Example using Google Colab Secrets:

```python
import os
from google.colab import userdata

os.environ["GROQ_API_KEY"] = userdata.get("myapi")
```

Here, `myapi` is the name of the secret stored in Google Colab.

**Important:** Never expose API keys in public repositories or hardcode them in source code.

## 5. Using the OpenAI SDK with Groq

Groq provides an OpenAI-compatible API. This allows us to use the OpenAI Python SDK to communicate with Groq.

### Installation

```python
!pip install openai
```

### Example

```python
from google.colab import userdata
from openai import OpenAI

client = OpenAI(
    api_key=userdata.get("myapi"),
    base_url="https://api.groq.com/openai/v1"
)

response = client.chat.completions.create(
    model="openai/gpt-oss-120b",
    messages=[
        {"role": "system", "content": "You are a funny joker"},
        {"role": "user", "content": "Tell me a joke"}
    ]
)

print(response.choices[0].message.content)
```

- `OpenAI()`: Creates an OpenAI SDK client.
- `api_key`: Authenticates using the Groq API key.
- `base_url`: Redirects API requests to Groq.
- `chat.completions.create()`: Sends a chat completion request.

## 6. Using the Direct Groq SDK

Instead of using the OpenAI SDK, we can use Groq's own Python SDK.

### Installation

```python
!pip install groq
```

### Example

```python
from google.colab import userdata
from groq import Groq

client = Groq(
    api_key=userdata.get("myapi")
)

response = client.chat.completions.create(
    model="openai/gpt-oss-120b",
    messages=[
        {"role": "system", "content": "You are a funny joker"},
        {"role": "user", "content": "Tell me a joke"}
    ]
)

print(response.choices[0].message.content)
```

The Groq SDK automatically uses Groq's API endpoint, so we do not need to specify `base_url`.

## 7. Difference Between SDK and LangChain

| Feature | Direct SDK | LangChain |
|---|---|---|
| Purpose | Communicate with an API | Build LLM-powered applications |
| API calls | Direct | Through model integrations |
| Prompt templates | Manual | Built-in support |
| Chains | Manual implementation | Built-in composition |
| Tool integration | Manual | Framework support |
| Agent creation | Manual implementation | Agent framework |

## 8. Introduction to AI Agents

LangChain provides `create_agent()` to create an AI agent.

```python
from langchain.agents import create_agent

agent_order = create_agent(
    model=llm,
    tools=[],
    system_prompt=SYSTEM
)
```

### Sending a request

```python
result_order = agent_order.invoke({
    "messages": [
        {
            "role": "user",
            "content": "Do you make eggless cakes?"
        }
    ]
})

print(result_order["messages"][-1].content)
```

- `create_agent()`: Creates an agent.
- `model`: Specifies the LLM.
- `tools`: Provides tools the agent can use.
- `system_prompt`: Defines the agent's behavior.
- `invoke()`: Executes the agent with the given input.

**Note:** Here, `tools=[]` means no external tools are provided. This is a basic introduction to agent creation.

## Key Learnings

By the end of Day 1, I learned:

- What LLMs are and how to interact with them.
- How API keys authenticate requests.
- How to connect Python applications to Groq.
- How to initialize and configure an LLM.
- How system and user messages work.
- How to use LangChain's `ChatGroq`.
- How to communicate with Groq using OpenAI and Groq SDKs.
- The difference between SDKs and LangChain.

## Technologies Used

- Python
- Google Colab
- Groq API
- LangChain
- OpenAI Python SDK
- Groq Python SDK

## Conclusion

Day 1 provided the foundation for building AI-powered applications using Python. I learned how to connect to LLMs, send prompts, receive responses, and create a basic AI agent using LangChain.

**Next:** Day 2 – Python logic, order processing, JSON, and conversation history.
