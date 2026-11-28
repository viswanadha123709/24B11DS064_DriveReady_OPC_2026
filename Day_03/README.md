# Day 3 – LangChain Chatbot with Conversation Memory

## Overview

This project demonstrates how to build a conversational AI chatbot using **LangChain and Groq API**.

The chatbot is designed for a fictional bakery called **Sweet Crumbs Home Bakery**. It answers customer questions about the bakery menu, prices, eggless cakes, and ordering rules while maintaining conversation history.

## Features

- **LLM Integration:** Connects LangChain with Groq's language model.
- **Prompt Templates:** Uses `ChatPromptTemplate` to structure instructions and user questions.
- **Conversation Memory:** Stores previous user and AI messages to maintain context.
- **Output Parsing:** Uses `StrOutputParser` to convert model output into a string.
- **Chatbot Function:** Uses an `ask()` function to handle customer questions.
- **CSV Testing:** Tests chatbot responses against expected keywords.
- **Business Rules:** Follows bakery rules, such as requiring 24 hours' notice and not promising delivery times.

## Technologies Used

- Python
- LangChain
- LangChain-Groq
- Groq API
- Google Colab
- CSV

## Key Concepts Learned

1. ChatPromptTemplate
2. MessagesPlaceholder
3. StrOutputParser
4. LangChain Chains
5. `invoke()` method
6. Conversation History
7. CSV-based Testing

## Project Workflow

1. Configure the Groq API key.
2. Initialize the ChatGroq language model.
3. Define the system prompt with bakery information and rules.
4. Create a prompt template with conversation history.
5. Connect the prompt, LLM, and output parser into a chain.
6. Create an `ask()` function to handle conversations.
7. Store user and AI messages in history.
8. Test chatbot responses using a CSV file.

## Example Conversation

**User:** Hi, I'm Ravi. Do you make eggless cakes?

**Bot:** Hi Ravi! Yes, we offer eggless versions of all our cakes.

**User:** What's my name?

**Bot:** Your name is Ravi.

This demonstrates how the chatbot uses previous conversation messages to answer follow-up questions.

## Learning Outcome

Through this project, I learned how to build a conversational chatbot using LangChain, maintain conversation context, structure prompts, connect an LLM, and perform basic automated testing.

## Future Improvements

- Add Python functions as tools for the chatbot.
- Implement order placement and price calculation.
- Connect a database to store customer details and orders.
- Add better automated testing and error handling.

---

**Day 3 Learning – Agentic AI Journey**
