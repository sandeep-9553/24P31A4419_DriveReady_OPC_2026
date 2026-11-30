# Agentic AI – Day 3: Building an AI Customer Support Assistant with LangChain and Groq

## 📌 Project Overview

This project documents my practical implementation from **Day 3 of the Drive Ready – AI Agents | One Person Company (OPC) 2026 learning journey**.

The session focused on exploring how Large Language Models (LLMs), prompt engineering, LangChain pipelines, automated evaluation, and fundamental AI agent concepts can be combined to develop intelligent customer support applications.

As part of this practical assignment, I continued working on **Sweet Crumbs Home Bakery**, a fictional home bakery business, and developed an AI-powered customer support assistant capable of responding to customer inquiries about bakery products, pricing, and order policies.

The project also involved evaluating chatbot performance through automated testing, experimenting with prompt improvements, and analyzing the effect of temperature settings on response consistency.

## 🎯 Learning Objectives

- Understand the role of system prompts in controlling LLM behaviour.
- Build LLM application pipelines using LangChain.
- Integrate Groq-hosted language models into Python applications.
- Implement conversation history to maintain contextual interactions.
- Develop automated test cases to evaluate LLM responses.
- Measure chatbot performance using test pass rates.
- Experiment with prompt optimization and temperature settings.
- Understand the differences between traditional Python programs, LLM applications, and AI agents.
- Prepare reusable Python functions for future agent-tool integration.

## 🛠️ Technologies and Tools

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Development Environment | Google Colab |
| LLM Framework | LangChain |
| LLM API Provider | Groq |
| Language Model | GPT-OSS 120B |
| Prompt Engineering | System Prompts, Prompt Optimization |
| Testing | Python, CSV-based Evaluation |
| Data Format | CSV |
| Core Concepts | LLM Chains, Conversation History, AI Agents |

## 🤖 Project Implementation: Sweet Crumbs Home Bakery AI Assistant

Developed an AI-powered customer support assistant for Sweet Crumbs Home Bakery using Python, LangChain, and the Groq API.

The chatbot uses a customized system prompt containing business-specific information and behavioural guidelines to generate relevant, consistent, and context-aware customer responses.

### Key Features

### 1. System Prompt Engineering

Designed a structured system prompt to establish the chatbot's identity, responsibilities, and operational guidelines.

Implementation included:

- Defining the chatbot's role and responsibilities.
- Incorporating five predefined business facts.
- Establishing three behavioural rules.
- Preventing incorrect product pricing and unsupported business commitments.
- Maintaining consistency in customer interactions.

### 2. LLM Chain Development

Developed an LLM processing pipeline using LangChain.

Key implementation components:

- Used `ChatPromptTemplate` to structure conversational prompts.
- Integrated the Groq-hosted GPT-OSS 120B model.
- Connected prompt templates with the LLM to generate responses.
- Implemented conversation history to maintain context across interactions.

### 3. Automated Chatbot Testing

Implemented an automated testing mechanism to evaluate chatbot responses against predefined expectations.

Key activities:

- Created `tests.csv` containing 10 customer questions and their expected response keywords.
- Developed a Python testing function to execute test cases.
- Compared generated responses against expected keywords.
- Calculated the overall test pass rate to measure response accuracy against the defined test criteria.

This approach provided a repeatable method for evaluating chatbot behaviour and identifying areas for improvement.

### 4. Prompt Improvement Experiment

Conducted a prompt optimization experiment to understand how system instructions influence chatbot performance.

**Experiment process:**

1. Executed the chatbot using the baseline system prompt.
2. Modified the system prompt by introducing an additional price-calculation instruction.
3. Reran the automated test suite.
4. Compared the results to evaluate the impact of the prompt modification.

This experiment demonstrated the importance of refining system instructions to improve the reliability of LLM-generated responses.

### 5. Temperature Experiment

Explored the effect of the temperature parameter on LLM response generation.

The model was configured with a temperature of `1.0`, and the automated evaluation was executed twice.

**Experimental Results**

| Experiment | Temperature | Test Pass Rate |
|---|---:|---:|
| Run 1 | 1.0 | 60% |
| Run 2 | 1.0 | 60% |

**Observation:**

Both executions achieved an identical test pass rate of 60%.

This demonstrates that repeated executions with the same temperature can produce the same overall evaluation score, even though individual generated responses may vary.

It also highlights that temperature alone does not determine chatbot performance; prompt quality, model behaviour, and evaluation criteria also play important roles.

### 6. Understanding the Fundamentals of AI Agents

Explored the conceptual differences between traditional Python programs, standalone LLM interactions, and AI agents.

| Approach | Description |
|---|---|
| Traditional Python | Executes predefined instructions and deterministic logic. |
| Single LLM Call | Generates responses based on provided prompts and input. |
| AI Agent | Can use an LLM to decide actions, interact with tools, and execute multi-step tasks toward a goal. |

To prepare for future agent-tool integration, developed two reusable Python functions:

**`get_price()`**

Calculates the total product price based on the selected bakery item and required quantity.

**`check_order_availability()`**

Checks the bakery's order policy, including the requirement for at least 24 hours of advance notice.

These functions establish the foundation for connecting external Python tools with LLM-powered applications.

## 📂 Repository Structure

```text
agenticAI-Day3/
│
├── agenticAI_Day3.ipynb
├── tests.csv
└── README.md
```

| File | Description |
|---|---|
| `agenticAI_Day3.ipynb` | Google Colab notebook containing the implementation, experiments, and execution results. |
| `tests.csv` | Dataset containing customer questions and expected response keywords for automated evaluation. |
| `README.md` | Project documentation describing the objectives, implementation, and learning outcomes. |

## 📚 Key Learning Outcomes

Through this practical implementation, I gained hands-on experience in:

- Designing structured system prompts for business-specific AI applications.
- Developing LLM pipelines using LangChain and `ChatPromptTemplate`.
- Integrating Groq-hosted language models into Python applications.
- Managing conversation history for contextual chatbot interactions.
- Building automated test frameworks for evaluating LLM-generated responses.
- Measuring chatbot performance using test pass rates.
- Understanding prompt optimization and temperature-based experiments.
- Exploring the fundamental architecture and behaviour of AI agents.
- Developing reusable Python functions for business operations and future tool integration.

One of the most important takeaways from Day 3 was understanding that building an LLM-powered application is not just about generating responses. It also involves systematic evaluation, prompt refinement, testing, and integrating reliable Python functionality.

## ✅ Project Status

**Completed Successfully**

Implemented and tested the Day 3 practical exercises, covering system prompt engineering, LangChain pipelines, automated chatbot evaluation, temperature experimentation, and fundamental AI agent concepts.

## 🚀 Learning Journey – Drive Ready 2026

This project represents **Day 3 of my Drive Ready – AI Agents | One Person Company (OPC) 2026 learning journey**.

### Learning Progress

- **Day 1:** Understanding LLMs and Making Your First API Call.
- **Day 2:** Prompts, Memory, and Python for AI Agents.
- **Day 3:** Building an AI Customer Support Assistant with LangChain and Groq.

Continuing to strengthen my practical understanding of Large Language Models, prompt engineering, AI application development, and Agentic AI through daily hands-on implementations.

---

*From understanding LLMs to building and evaluating intelligent AI applications — one step at a time.*