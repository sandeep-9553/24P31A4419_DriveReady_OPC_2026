# Agentic AI – Day 4: Building an AI Bakery Order Assistant with Tools, Structured Output & Google Sheets

## 🍰 Project Overview

This project documents my hands-on implementation from **Day 4 of the Drive Ready – AI Agents | One Person Company (OPC) 2026 learning journey**.

The session focused on understanding how AI agents interact with external tools, generate structured outputs, validate user-provided information, and integrate with external applications to perform real-world tasks.

As part of this practical assignment, I developed **Sweet Crumbs – AI Bakery Order Assistant**, an AI-powered conversational application built using Python, LangChain, and the Groq API.

The assistant helps customers check bakery product prices, view opening hours, and place cake orders through a conversational interface. It uses custom Python tools to execute business operations, Pydantic for structured data validation, and Google Sheets to store confirmed customer orders.

## 🎯 Learning Objectives

- Understand how AI agents interact with external tools.
- Create custom tools using LangChain's `@tool` decorator.
- Implement structured output using Pydantic models.
- Validate customer order information before processing.
- Integrate Python applications with Google Sheets.
- Automate the storage of confirmed customer orders.
- Understand agent tool calling and execution traces.
- Build conversational AI applications that combine LLM reasoning with Python functionality.

## 🛠️ Technologies and Tools

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Development Environment | Google Colab |
| LLM API Provider | Groq |
| LLM Framework | LangChain |
| Structured Data Validation | Pydantic |
| Spreadsheet Integration | Google Sheets |
| Python Integration Library | gspread |
| AI Concepts | Tool Calling, Structured Output, Agent Execution |

## 🤖 Project Implementation: Sweet Crumbs – AI Bakery Order Assistant

Developed an AI-powered bakery order assistant that combines conversational AI with custom Python tools and external data storage.

The application enables customers to interact naturally while the underlying tools handle specific business operations and order-processing tasks.

### Key Features and Implementations

### 1. Bakery Price Checking

Implemented a custom Python tool named `get_price` to calculate product prices based on the predefined bakery menu.

- Retrieves product prices from the bakery menu.
- Calculates the total cost based on the requested quantity.
- Provides pricing information through conversational responses.

### 2. Bakery Opening Hours

Implemented an `is_open` tool to check the bakery's operating hours.

- Checks the bakery's predefined opening schedule.
- Determines whether the bakery is open or closed.
- Provides customers with relevant business-hour information.

### 3. Structured Order Validation Using Pydantic

Integrated Pydantic to define and validate structured customer order information.

The validation process covers:

- Customer order details.
- Bakery menu item selection.
- Product quantity.
- Required pickup date information.
- Validation of missing or invalid order fields.

This ensures that customer information follows the expected data structure before proceeding with order processing.

### 4. Google Sheets Integration

Integrated Google Sheets with Python using the `gspread` library to maintain customer order records.

Implemented a custom `log_order` tool to save validated and confirmed orders into a Google spreadsheet.

Key capabilities:

- Connect Python applications with Google Sheets.
- Record customer order information.
- Automatically append confirmed orders to the spreadsheet.
- Maintain an organized record of bakery orders.

This demonstrates how an AI-powered application can interact with external services to perform useful business operations.

### 5. Conversational AI and Agent Tool Calling

Developed a conversational assistant using LangChain and Groq.

The assistant uses a system prompt and conversation history to maintain contextual interactions.

Key implementation aspects:

- Understands customer requests through natural language.
- Selects appropriate tools for specific tasks.
- Executes Python functions through agent tool calls.
- Uses tool results to generate relevant customer responses.
- Maintains conversational context across interactions.

### 6. Agent Execution Traces

Explored agent execution traces to understand how an AI agent processes user requests and interacts with tools.

Observed the relationship between user input, tool selection, tool execution, and generated responses.

This provided practical exposure to the internal workflow of tool-enabled AI applications.

## 🍰 Bakery Menu

The assistant uses the following predefined product menu:

| Product | Price |
|---|---:|
| Plum Cake | ₹500 |
| Chocolate Cake | ₹650 |
| Cupcake | ₹80 |

**Additional Information:** Eggless versions are available for all bakery products.

## 🧪 Testing and Validation

Tested the assistant using different customer queries and order scenarios to verify its functionality and data validation behaviour.

### Test Scenarios

- Price calculation and product-related queries.
- Bakery opening-hours inquiries.
- Handling invalid or unavailable menu items.
- Identifying missing pickup dates.
- Validating incorrect or invalid quantities.
- Extracting structured order information from natural-language customer messages.
- Verifying the storage of confirmed orders in Google Sheets.

These tests helped evaluate the assistant's ability to process customer requests, validate information, and execute the appropriate business operations.

## ⚙️ How to Run the Project

### 1. Open the Google Colab Notebook

Open the Day 4 implementation notebook in Google Colab.

### 2. Configure the Groq API Key

Add your `GROQ_API_KEY` securely through Google Colab Secrets.

### 3. Execute the Notebook

Run all notebook cells sequentially to install dependencies, initialize the LLM, configure tools, and set up the application.

### 4. Authenticate Google Account

Complete Google account authentication when prompted to enable access to the connected spreadsheet.

### 5. Interact with the Assistant

Start sending customer queries about bakery products, pricing, opening hours, and cake orders.

### 6. Verify Order Records

Open the connected Google Sheet and verify that confirmed customer orders have been recorded successfully.

**Security Note:** Store API keys and authentication credentials securely. Never upload private credentials or sensitive customer information to a public GitHub repository.

## 📚 Key Learning Outcomes

Through this practical implementation, I gained hands-on experience in:

- Creating custom AI agent tools using LangChain's `@tool` decorator.
- Understanding how LLMs select and invoke external Python functions.
- Implementing structured data models using Pydantic.
- Validating customer inputs before processing orders.
- Integrating Python applications with Google Sheets using `gspread`.
- Automating the storage of confirmed customer orders.
- Managing conversational context in AI applications.
- Understanding agent execution traces and tool-calling workflows.
- Combining LLM capabilities with deterministic Python business logic.

One of the most important takeaways from Day 4 was understanding that an AI agent becomes more useful when it can interact with external tools and applications rather than simply generating text responses.

By combining LLMs, Python functions, structured validation, and Google Sheets, I explored how AI agents can perform practical business operations.

## ✅ Project Status

**Completed Successfully**

Implemented the Sweet Crumbs AI Bakery Order Assistant with custom Python tools, structured order validation, conversational interactions, and Google Sheets integration.

## 🚀 Learning Journey – Drive Ready 2026

This project represents **Day 4 of my Drive Ready – AI Agents | One Person Company (OPC) 2026 learning journey**.

### Learning Progress

- **Day 1:** Understanding LLMs and Making Your First API Call.
- **Day 2:** Prompts, Memory, and Python for AI Agents.
- **Day 3:** Building an AI Customer Support Assistant with LangChain and Groq.
- **Day 4:** Building an AI Bakery Order Assistant with Tools, Structured Output, and Google Sheets.

Continuing to explore the development of intelligent AI applications through practical implementations, tool integration, structured data processing, and automation.

---

*From conversational AI to tool-enabled agents — building practical AI solutions one day at a time.*