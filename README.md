# Multi-Agent Agentic AI System

## Overview

This project is a scalable Agentic AI System designed to handle complex multi-step tasks using multiple specialized AI agents. The system demonstrates task decomposition, asynchronous orchestration, streaming responses, manual batching, and fault-tolerant design principles.

The architecture is built to simulate how modern enterprise AI systems coordinate multiple intelligent agents to solve complex real-world problems efficiently.

---

# Objective

The goal of this project is to:

- Accept complex user requests
- Break tasks into smaller subtasks
- Assign subtasks to specialized agents
- Coordinate agent communication asynchronously
- Stream progressive responses in real time
- Demonstrate scalable and modular AI system design

---

# System Architecture

```text
                USER REQUEST
                      |
                      v
              FastAPI API Layer
                      |
                      v
                Planner Agent
           (Task Decomposition)
                      |
      ----------------------------------
      |               |               |
      v               v               v
Retriever Agent   Analyzer Agent   Writer Agent
      |               |               |
      ----------------------------------
                      |
                      v
              Aggregator Service
                      |
                      v
        Streaming Response to User
