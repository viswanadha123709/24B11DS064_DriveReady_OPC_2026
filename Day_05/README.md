# Agentic AI – Day 5: ChromaDB, RAG & Agent Memory

## Overview

Day 5 focuses on improving AI agents by giving them the ability to retrieve relevant information from a knowledge base and remember previous conversations.

Instead of depending only on the LLM's existing knowledge, we can store our own information and retrieve it whenever the user asks a question.

## Topics Covered

### 1. ChromaDB
- Introduction to ChromaDB, a vector database.
- Creating a ChromaDB client and collection.
- Storing documents in a collection.
- Using `upsert()` to insert or update documents.
- Retrieving relevant documents using `query()`.

### 2. Embeddings
- Understanding what embeddings are.
- Converting text into numerical vectors.
- Understanding how embedding models represent the meaning of text.
- Learning how similar meanings produce nearby vectors.
- Understanding how embeddings help in semantic search.

### 3. Semantic Search
- Searching based on meaning instead of exact keywords.
- Converting user queries into embeddings.
- Comparing query embeddings with stored document embeddings.
- Retrieving the most relevant information from ChromaDB.

### 4. RAG (Retrieval-Augmented Generation)
- Understanding the concept of RAG.
- Retrieving relevant information from a knowledge base.
- Providing retrieved information as context to the LLM.
- Generating answers using the retrieved information.
- Building a chatbot that answers questions using custom FAQs.

### 5. Creating Tools with ChromaDB
- Converting the FAQ search function into an AI tool using `@tool`.
- Allowing the agent to call the FAQ search tool.
- Using retrieved information to answer customer questions.

### 6. Agent Memory
- Understanding why AI agents need memory.
- Using `InMemorySaver` for conversation checkpoints.
- Understanding `thread_id`.
- Maintaining conversation history across multiple messages.
- Continuing conversations without losing previous context.

## Workflow

1. Store FAQ documents in ChromaDB.
2. Convert documents into numerical embeddings.
3. Receive a user query.
4. Generate an embedding for the query.
5. Search for similar documents in ChromaDB.
6. Retrieve the relevant FAQ information.
7. Pass the retrieved information to the LLM.
8. Generate a response based on the retrieved information.
9. Maintain conversation history using agent memory.

## Key Learnings

- ChromaDB stores and retrieves vector embeddings.
- Embeddings help computers compare the meaning of text.
- Semantic search can find relevant information even when the user's wording is different.
- RAG connects external knowledge with LLM responses.
- Tools allow agents to access stored information.
- `InMemorySaver` helps preserve conversation state.
- `thread_id` identifies a conversation thread.

## Conclusion

Day 5 helped me understand how to build smarter AI agents using vector databases, embeddings, semantic search, and RAG. I also learned how to give agents conversational memory using checkpoints and thread IDs.

These concepts help build AI assistants that can retrieve custom knowledge and maintain context across conversations.

**Next Step:** Explore workflow orchestration and conditional routing using LangGraph.

#AgenticAI #Python #ChromaDB #RAG #Embeddings #VectorDatabase #LangChain #LangGraph #LearningJourney
