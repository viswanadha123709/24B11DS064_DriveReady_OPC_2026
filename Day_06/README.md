# Agentic AI – Day 6: Building AI Workflows with LangGraph

## Overview
On Day 6, I learned how to build structured AI agent workflows using **LangGraph**. Instead of allowing the LLM to handle everything in one step, we can divide the application into smaller tasks and connect them using a graph.

## Topics Covered

### 1. Structured Output with Pydantic
- Used Pydantic models to define the expected output format.
- Used `Literal` to restrict values to predefined options.
- Used `llm.with_structured_output()` to get structured responses from the LLM.

### 2. State Management
- Learned how to maintain shared information using `TypedDict`.
- Created a state structure to store user messages and classified intent.
- Passed state between different workflow steps.

### 3. LangGraph Nodes
- Created separate functions for different tasks.
- Each function acts as a node in the graph.
- Examples: intent classification, FAQ answering, order handling, and handling other queries.

### 4. Conditional Edges
- Used conditional edges to decide which node should execute next.
- Routed user requests based on their classified intent.
- For example:
  - `order` → Order handling
  - `faq` → FAQ answering
  - `other` → General response

### 5. Building and Running the Graph
- Created a `StateGraph`.
- Added nodes and connected them using edges.
- Compiled the graph and executed it using `invoke()`.

## Workflow

User Message → Intent Classification → Conditional Routing → Appropriate Node → Final Response

## Key Learnings
- How to create structured LLM outputs using Pydantic.
- How to maintain shared state in LangGraph.
- How nodes divide an AI application into smaller tasks.
- How conditional edges control workflow execution.
- How to build and execute a complete LangGraph workflow.

## Conclusion
Day 6 helped me understand how to move from a simple LLM-based chatbot to a structured AI workflow using LangGraph. I learned how to classify user requests, route them to the correct functions, and manage information across different steps.

#AgenticAI #LangGraph #Pydantic #Python #AI #LLM #LearningJourney
