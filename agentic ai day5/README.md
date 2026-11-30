# Agentic AI – Day 5: Building an AI Bakery Assistant with Memory & RAG

## 🍰 Project Overview

This project documents my hands-on implementation from **Day 5 of the Drive Ready – AI Agents | One Person Company (OPC) 2026 learning journey**.

The session focused on understanding Retrieval-Augmented Generation (RAG), vector databases, semantic search, and conversational memory in the development of intelligent AI-powered applications.

As part of this practical assignment, I developed **Sweet Crumbs – Agentic AI Bakery Assistant**, an AI-powered conversational application that uses a ChromaDB vector database to retrieve relevant business information and provide accurate responses to customer inquiries.

The assistant combines RAG with LangChain and LangGraph memory capabilities to retrieve relevant bakery policies, maintain conversation context, and generate responses grounded in stored business knowledge.

## 🎯 Learning Objectives

- Understand the fundamentals and architecture of Retrieval-Augmented Generation (RAG).
- Store business information in a vector database.
- Perform semantic search to retrieve relevant information.
- Integrate custom retrieval functionality into an AI agent as a tool.
- Implement conversational memory using LangGraph.
- Understand thread-based checkpointing for conversation management.
- Improve response reliability by grounding LLM outputs in retrieved information.
- Explore techniques to reduce hallucinations in LLM-powered applications.

## 🛠️ Technologies and Tools

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Google Colab | Development and execution environment |
| Groq API | LLM inference |
| LangChain | LLM integration and agent-tool development |
| LangGraph | Agent workflows, memory, and checkpointing |
| ChromaDB | Vector database for knowledge storage |
| RAG | Retrieval-Augmented Generation |
| Semantic Search | Contextually relevant information retrieval |

## 🤖 Project Implementation: Sweet Crumbs – AI Bakery Assistant

Developed an intelligent bakery customer support assistant that retrieves relevant information from a predefined knowledge base before generating responses.

The application combines vector-based knowledge retrieval with conversational memory to provide context-aware and business-specific customer support.

### Key Features and Implementations

### 1. ChromaDB Knowledge Base

Created a ChromaDB collection named `sweet_crumbs_faq` to store and organize 12 predefined bakery-related facts.

The knowledge base covers:

- Delivery policies and charges.
- Accepted payment methods.
- Order cancellation policies.
- Photo cake requirements.
- Advance order notice periods.
- Eggless cake availability.
- Allergen information.
- Cake storage instructions.
- Custom cake messages.
- Candle availability.
- Discounts and offers.
- Customer pickup timings.

This knowledge base acts as the information source for answering bakery-related customer questions.

### 2. Semantic Search and Information Retrieval

Implemented vector-based semantic search to retrieve relevant information based on the meaning and context of customer queries.

Unlike traditional keyword matching, semantic search helps identify relevant information even when customers use different words to express similar questions.

**Example Interaction:**

**Customer Query:**

"What is your delivery policy and delivery charge?"

**Retrieved Information:**

"We deliver within 5 km of the bakery. Delivery is ₹50 and is free for orders above ₹1,000."

This demonstrates how relevant business information can be retrieved from the vector database using natural-language queries.

### 3. Custom FAQ Search Tool

Developed a custom Python tool named `search_faq` to connect the AI agent with the ChromaDB knowledge base.

Key functionalities:

- Accepts customer questions as input.
- Searches the stored bakery information.
- Retrieves relevant documents through semantic similarity.
- Provides retrieved information to the AI agent.
- Enables the agent to answer policy-related questions using stored business facts.

This implementation demonstrates how external knowledge retrieval can be integrated into an AI agent through custom tools.

### 4. Conversational Memory Using LangGraph

Implemented checkpoint-based conversational memory using LangGraph to maintain context across multiple interactions.

Key capabilities:

- Maintains conversation history across messages.
- Uses checkpointing to preserve conversational state.
- Supports separate thread IDs for different customer conversations.
- Keeps different customers' conversational contexts independent.
- Enables the assistant to respond with awareness of previous interactions.

This helps create more natural conversational experiences without treating every customer message as an isolated request.

### 5. Reliable and Knowledge-Grounded Responses

Configured the assistant to prioritize information retrieved from the ChromaDB knowledge base when answering bakery policy-related questions.

The implementation follows these guidelines:

- Use retrieved information when responding to business-related questions.
- Avoid inventing policies, prices, or business information.
- Indicate when requested information is unavailable in the knowledge base.
- Maintain consistency with the bakery's predefined information.

This approach helps reduce unsupported LLM-generated responses and improves the reliability of the assistant.

## 🧪 Testing and Validation

Tested the assistant using different customer queries and conversation scenarios to evaluate retrieval functionality and memory management.

### Test Scenarios

- Retrieving bakery delivery policies and charges.
- Accessing allergen-related information.
- Checking advance notice requirements for photo cakes.
- Verifying UPI payment availability.
- Handling questions outside the bakery's knowledge base.
- Maintaining conversation context across multiple interactions.
- Verifying independent conversations using different customer thread IDs.

These tests helped evaluate the assistant's ability to retrieve relevant information, maintain conversational context, and handle unsupported queries appropriately.

## ⚙️ How to Run the Project

### 1. Open the Google Colab Notebook

Open the Day 5 implementation notebook using Google Colab.

### 2. Install Required Dependencies

Install the Python packages required for Groq, LangChain, LangGraph, and ChromaDB according to the notebook's setup instructions.

### 3. Configure API Credentials

Add your `GROQ_API_KEY` securely using Google Colab Secrets or environment variables.

### 4. Initialize the Knowledge Base

Execute the notebook cells to create the ChromaDB collection and store the 12 predefined bakery FAQ documents.

### 5. Configure the Retrieval Tool

Implement the custom `search_faq` tool and connect it to the ChromaDB vector database.

### 6. Configure the AI Agent and Memory

Initialize the agent with the retrieval tool and configure LangGraph checkpoint-based memory using conversation thread IDs.

### 7. Execute the Tests

Run customer conversation scenarios to evaluate semantic retrieval, knowledge-grounded responses, and conversation memory.

**Security Note:** Never expose API keys, authentication credentials, or other sensitive information in publicly accessible source code or GitHub repositories.

## 📚 Key Learning Outcomes

Through this practical implementation, I gained hands-on experience in:

- Understanding Retrieval-Augmented Generation (RAG) architecture.
- Working with vector databases using ChromaDB.
- Storing and retrieving business information through embeddings.
- Implementing semantic search for natural-language queries.
- Integrating custom retrieval tools into AI agents.
- Managing conversational state using LangGraph.
- Understanding thread-based checkpointing and memory isolation.
- Grounding LLM responses in retrieved knowledge.
- Improving AI assistant reliability by handling unavailable information.

One of the most important takeaways from Day 5 was understanding that an LLM does not always need to rely entirely on its pre-trained knowledge. By integrating RAG, an AI application can retrieve relevant information from an external knowledge base and use it to generate more contextually relevant and business-specific responses.

## 🚀 Future Enhancements

Potential improvements for future development include:

- Expanding the bakery knowledge base with additional business information.
- Improving retrieval relevance and accuracy.
- Exploring advanced RAG techniques and document chunking strategies.
- Developing a web-based chatbot interface.
- Integrating customer order tracking and support functionality.
- Exploring more advanced AI agent workflows.

## ✅ Project Status

**Completed Successfully**

Implemented the Sweet Crumbs Agentic AI Bakery Assistant with ChromaDB-based knowledge retrieval, semantic search, custom FAQ tools, and LangGraph conversational memory.

## 📅 Learning Journey – Drive Ready 2026

This project represents **Day 5 of my Drive Ready – AI Agents | One Person Company (OPC) 2026 learning journey**.

### Learning Progress

- **Day 1:** Understanding LLMs and Making Your First API Call.
- **Day 2:** Prompts, Memory, and Python for AI Agents.
- **Day 3:** Building an AI Customer Support Assistant with LangChain and Groq.
- **Day 4:** Building an AI Bakery Order Assistant with Tools, Structured Output, and Google Sheets.
- **Day 5:** Building an AI Bakery Assistant with Memory and RAG.

Continuing to strengthen my practical understanding of LLMs, AI agents, knowledge retrieval, memory management, and intelligent application development through hands-on implementations.

---

⭐ *Building smarter AI assistants through knowledge retrieval, memory, and intelligent tool integration.*