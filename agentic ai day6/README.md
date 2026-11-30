# Agentic AI – Day 6: Workflows, Planning & LangGraph

## 🍰 Project: Sweet Crumbs Home Bakery – Intelligent Workflow System

## 📌 Project Overview

This project documents my hands-on implementation from **Day 6 of the Drive Ready – AI Agents | One Person Company (OPC) 2026 learning journey**.

The session focused on understanding AI workflows, planning techniques, state management, and conditional execution using the LangGraph framework.

As part of this practical assignment, I developed an **Intelligent Workflow System for Sweet Crumbs Home Bakery** using Python, LangChain, LangGraph, and Groq-hosted Large Language Models (LLMs).

The system analyzes incoming customer messages, identifies their intent, and dynamically routes requests to specialized workflow branches based on the detected intent.

The application supports three primary workflows:

- **FAQ Workflow:** Handles customer inquiries about bakery products, delivery policies, pricing, opening hours, and other business information.
- **Order Workflow:** Handles cake booking requests, price calculations, and order processing.
- **Other Workflow:** Handles greetings and messages unrelated to the bakery's primary operations.

This implementation demonstrates how multiple AI components, specialized agents, and Python tools can be organized into a structured, stateful workflow.

## 🎯 Learning Objectives

- Understand the differences between traditional workflows and autonomous AI agents.
- Explore basic AI planning and task decomposition techniques.
- Implement intent classification using structured LLM outputs.
- Understand state management using LangGraph.
- Build workflow nodes and connect them using graph edges.
- Implement conditional routing based on classified user intent.
- Integrate specialized AI agents and custom tools into workflows.
- Visualize graph architecture and monitor execution using streaming updates.
- Develop and test multi-branch AI applications.

## 🛠️ Technologies and Tools

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Development Environment | Google Colab |
| LLM API Provider | Groq |
| LLM Framework | LangChain |
| Workflow Framework | LangGraph |
| Structured Output Validation | Pydantic |
| Knowledge Retrieval | ChromaDB |
| State Management | Python TypedDict |
| Visualization | Mermaid |
| Core Concepts | AI Workflows, Planning, Conditional Routing, Agent Integration |

## ⚙️ Project Implementation: Intelligent Workflow System

Developed a structured AI workflow that processes customer messages through multiple stages, from intent identification to final response generation.

The system uses LangGraph to coordinate the execution of specialized nodes and determine the appropriate processing path for each customer request.

### 1. Intent Classification

Implemented an LLM-powered intent classification mechanism using Pydantic structured output.

The classifier identifies incoming customer messages and assigns one of three predefined categories:

- `faq` – Questions about bakery information and policies.
- `order` – Cake booking and order-related requests.
- `other` – Greetings and unrelated messages.

This classification determines which workflow branch should process the customer's request.

### 2. State Management Using TypedDict

Created a custom `BakeryState` using Python's `TypedDict` to maintain information throughout workflow execution.

The state contains:

- **Customer Message:** Stores the original user input.
- **Detected Intent:** Stores the classification result.
- **Generated Reply:** Stores the final response produced by the workflow.

This shared state allows different workflow nodes to access and update relevant information as execution progresses.

### 3. LangGraph Node Development

Implemented separate Python functions as workflow nodes to handle different stages of processing.

The primary nodes include:

- **Classification Node:** Analyzes customer messages and identifies their intent.
- **FAQ Node:** Processes frequently asked questions using the specialized FAQ agent.
- **Order Node:** Handles cake booking requests and order-related operations.
- **Other Node:** Generates appropriate responses for greetings and unrelated messages.

Each node performs a specific responsibility, making the workflow modular and easier to maintain.

### 4. Conditional Routing Using LangGraph

Implemented conditional edges to dynamically determine the next execution path based on the detected customer intent.

The workflow routes requests to the appropriate node:

| Detected Intent | Workflow Destination |
|---|---|
| `faq` | FAQ Node |
| `order` | Order Node |
| `other` | Other Node |

This approach avoids executing unnecessary operations and ensures that each customer request is handled by the appropriate workflow component.

### 5. Integration of Specialized AI Agents and Tools

Integrated specialized AI agents with custom Python tools to perform bakery-related operations.

**FAQ Agent**

Responsible for answering customer questions using the available business knowledge and tools.

Integrated tools:

- `search_faq` – Retrieves relevant information from the bakery FAQ knowledge base.
- `get_price` – Calculates product prices.
- `is_open` – Checks bakery opening hours.

**Order Agent**

Responsible for handling cake booking requests and related business operations.

Integrated tools:

- `get_price` – Calculates the total order price.
- `log_order` – Records confirmed customer orders.

This modular architecture separates customer support operations from order-processing operations.

### 6. Graph Visualization and Execution Monitoring

Explored LangGraph's graph visualization capabilities to understand the workflow architecture and execution paths.

Used Mermaid visualization to represent the nodes, edges, and conditional routing structure.

Also implemented streaming updates to monitor workflow execution and observe how information moves between different nodes.

These features helped in understanding, debugging, and analyzing multi-step AI workflows.

## 🔀 Workflow Architecture

The application follows a structured execution pipeline:

1. **START:** Receives an incoming customer message.
2. **Classify Intent:** Uses an LLM to identify the customer's intent.
3. **Conditional Routing:** Determines the appropriate workflow branch.
4. **FAQ Node:** Executes the FAQ agent to retrieve and provide relevant business information.
5. **Order Node:** Executes the order agent to handle pricing and order-processing operations.
6. **Other Node:** Generates an appropriate response for greetings or unrelated messages.
7. **END:** Returns the generated response to the customer.

### Workflow Diagram

```text
                 START
                    |
                    v
             Classify Intent
                    |
                    v
            Conditional Routing
              /      |      \
             /       |       \
            v        v        v
           FAQ      ORDER    OTHER
            |         |        |
            v         v        v
         Answer    Process   Direct
          Query     Order    Reply
             \       |       /
              \      |      /
                    v
                   END
```

The architecture demonstrates how LangGraph coordinates different processing components through shared state and conditional execution.

## 🧪 Testing and Results

Tested the workflow using different customer messages to verify intent classification, conditional routing, and branch-specific response generation.

### Test Scenarios

| Customer Message | Detected Intent | Expected Result |
|---|---|---|
| Do you deliver to my area? | FAQ | Delivery information returned |
| Book 2 eggless plum cakes for 24 Dec | Order | Order successfully saved |
| Good morning! | Other | Greeting response returned |
| Is the plum cake nut-free? | FAQ | FAQ agent handles the question |

**Testing Result:** All three workflow branches were successfully tested, demonstrating the system's ability to classify customer requests and route them to the appropriate processing nodes.

## 📚 Key Learning Outcomes

Through this practical implementation, I gained hands-on experience in:

- Understanding the architecture of AI workflows and agent-based systems.
- Building stateful AI applications using LangGraph.
- Implementing structured intent classification with Pydantic.
- Managing shared workflow state using Python's `TypedDict`.
- Designing modular workflow nodes and graph edges.
- Implementing conditional routing for dynamic execution.
- Integrating specialized LLM-powered agents with Python tools.
- Visualizing graph architecture using Mermaid.
- Monitoring execution through LangGraph streaming updates.
- Testing and debugging multi-branch AI applications.

One of the most important takeaways from Day 6 was understanding that an intelligent AI application does not always need to operate as a single autonomous agent.

By organizing tasks into specialized nodes, defining shared state, and implementing conditional routing, LangGraph makes it possible to build structured and manageable AI workflows.

## 🚀 Future Enhancements

Potential improvements for future development include:

- Introducing human approval before confirming customer orders.
- Implementing persistent conversation memory.
- Improving FAQ retrieval accuracy using advanced RAG techniques.
- Adding customer order-status tracking.
- Integrating additional bakery business operations.
- Developing a user-friendly web-based chatbot interface.
- Improving workflow monitoring and error handling.

## ⚙️ How to Run the Project

### 1. Open the Google Colab Notebook

Open the Day 6 implementation notebook in Google Colab.

### 2. Install Required Dependencies

Install the Python packages required for LangChain, LangGraph, Groq, Pydantic, and ChromaDB according to the notebook setup.

### 3. Configure API Credentials

Add your `GROQ_API_KEY` securely using Google Colab Secrets or environment variables.

### 4. Execute the Notebook

Run the notebook cells sequentially to initialize the LLM, configure the workflow state, define graph nodes, and register conditional edges.

### 5. Initialize the Workflow

Compile the LangGraph workflow and configure the required agents and tools.

### 6. Test Customer Messages

Submit different customer requests to test FAQ handling, order processing, and general message routing.

### 7. Inspect Workflow Execution

Review the graph visualization and streaming updates to understand how customer messages move through the workflow.

**Security Note:** Never expose API keys, authentication credentials, or sensitive customer information in publicly accessible GitHub repositories.

## ✅ Project Status

**Completed Successfully**

Implemented and tested the Sweet Crumbs Intelligent Workflow System using LangGraph, including structured intent classification, state management, conditional routing, specialized AI agents, and graph execution monitoring.

## 🚀 Learning Journey – Drive Ready 2026

This project represents **Day 6 of my Drive Ready – AI Agents | One Person Company (OPC) 2026 learning journey**.

### Learning Progress

- **Day 1:** Understanding LLMs and Making Your First API Call.
- **Day 2:** Prompts, Memory, and Python for AI Agents.
- **Day 3:** Building an AI Customer Support Assistant with LangChain and Groq.
- **Day 4:** Building an AI Bakery Order Assistant with Tools, Structured Output, and Google Sheets.
- **Day 5:** Building an AI Bakery Assistant with Memory and RAG.
- **Day 6:** Workflows, Planning, and LangGraph.

Continuing to explore AI agent architectures, intelligent workflow automation, planning, and multi-agent systems through practical implementations.

---

⭐ *From individual AI tools to intelligent workflows — building structured and scalable AI applications one day at a time.*