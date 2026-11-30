# Day 1 – Understanding LLMs and Making Your First API Call

## Overview

Day 1 focuses on understanding the fundamentals of Large Language Models (LLMs) and gaining hands-on experience integrating them into Python applications through APIs.

The practical exercises explore LLM integration using **Groq and LangChain**, implementation of system prompts for controlling chatbot behaviour, and prompt injection detection using Meta's Prompt Guard 2 model.

As part of this exercise, an AI-powered chatbot was developed for a fictional home bakery, demonstrating how LLMs can be customized to handle business-specific queries while following predefined operational guidelines.

## Learning Objectives

- Understand the fundamentals and working principles of Large Language Models (LLMs).
- Establish API connectivity with Groq using Python.
- Integrate and interact with LLMs through the LangChain framework.
- Design and implement system prompts to control AI behaviour and responses.
- Develop a basic AI-powered chatbot with business-specific instructions.
- Understand prompt injection attacks and experiment with detection mechanisms using Prompt Guard 2.

## Technologies and Tools

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Development Environment | Google Colab |
| LLM API Provider | Groq |
| LLM Framework | LangChain |
| Language Model | GPT-OSS 120B |
| Security Model | Meta Llama Prompt Guard 2 |
| Key Concepts | Prompt Engineering, System Prompts, API Integration, Prompt Injection Detection |

## Implementation and Tasks Completed

### 1. Groq API Integration

Established a connection between a Python application and the Groq API to access and interact with Large Language Models.

Implemented API authentication and configured the required credentials to send requests and receive AI-generated responses.

### 2. LLM Integration Using LangChain

Integrated Groq-hosted language models using LangChain's `ChatGroq` interface.

Explored how to construct conversational messages, submit prompts to an LLM, and process the generated responses within a Python application.

### 3. AI-Powered Home Bakery Chatbot

Developed a basic AI-powered chatbot for **Sweet Crumbs Home Bakery**, designed to respond to customer inquiries regarding cake orders and bakery services.

The chatbot operates according to predefined business policies:

- All cakes are freshly prepared upon order.
- Customers must place orders at least 24 hours in advance.
- Eggless cake options are available.
- Specific delivery times cannot be guaranteed.

The implementation demonstrates how an LLM can be adapted to a specific business use case through carefully defined instructions.

### 4. System Prompt Engineering

Designed and implemented a structured system prompt to define the chatbot's identity, responsibilities, business information, operational constraints, and communication style.

This ensures that the chatbot maintains consistent responses and follows the bakery's predefined rules throughout customer interactions.

### 5. Prompt Injection Detection Using Prompt Guard 2

Integrated **Meta Llama Prompt Guard 2** to explore security risks associated with LLM-based applications.

Experimented with identifying potentially malicious inputs and instruction-manipulation attempts, gaining practical exposure to prompt injection detection and the importance of securing AI-powered systems.

## Project Files

| File | Description |
|---|---|
| `task.py` | Python source code containing the practical implementation. |
| `agenticAI_Day1.ipynb` | Google Colab notebook containing implementation code, experiments, and execution results. |
| `README.md` | Project documentation describing the objectives, technologies, implementation, and learning outcomes. |

## Key Learning Outcomes

Through this practical implementation, I gained hands-on experience in:

- Connecting Python applications with external LLM APIs.
- Integrating and interacting with LLMs using LangChain.
- Understanding the role of system prompts in controlling model behaviour.
- Developing a business-oriented AI chatbot.
- Exploring prompt injection vulnerabilities and detection techniques.
- Managing API credentials securely using environment variables and Google Colab Secrets.
- Understanding the importance of security and reliability in LLM-powered applications.

## Project Status

**Completed Successfully**

All planned Day 1 practical exercises were implemented and tested, providing a foundation for working with LLM APIs, prompt engineering, and AI application security.

## Learning Journey – Drive Ready 2026

This implementation marks **Day 1 of my Drive Ready – AI Agents | One Person Company (OPC) 2026 learning journey**.

The journey focuses on developing practical skills in Artificial Intelligence, LLM applications, and Agentic AI through structured daily exercises and hands-on projects.

I will continue documenting each day's implementation, technical learnings, and project outcomes in this repository as I progress through the program.

---

*Building practical AI solutions, one day at a time.*