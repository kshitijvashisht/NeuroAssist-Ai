# NeuroAssist-AI

<p align="center">
  <img width="1907" height="971" alt="image" src="https://github.com/user-attachments/assets/59360125-14bc-47f9-973a-5c185a6581a8" />
</p>

## Overview

NeuroAssist-AI is a domain-specific Retrieval-Augmented Generation (RAG) platform designed to provide grounded, context-aware assistance across psychiatry, psychology, neurology, and mental-health research domains.

Unlike general-purpose AI systems, NeuroAssist-AI combines large language models with specialized knowledge retrieval to reduce hallucinations and deliver responses aligned with domain-specific information sources. The platform adapts explanations and reasoning depth based on the user's expertise level, enabling both educational and professional use cases.

---

## Motivation

Mental-health and neuroscience information often requires a balance between accessibility, educational clarity, and professional precision.

General AI systems frequently provide responses that are either overly simplified, insufficiently grounded, or inconsistent across specialized medical and psychological topics.

NeuroAssist-AI was developed to explore how Retrieval-Augmented Generation can be used to create a reliable, knowledge-driven AI workspace capable of serving multiple user groups through adaptive response generation.

---

## Key Features

### Adaptive Interaction Modes

#### General Mode

Designed for everyday users seeking understandable explanations and practical guidance.

* Simplified language
* Context-aware explanations
* Mental-health and wellness support
* Accessible educational content

#### Student Mode

Designed for learners and examination preparation.

* Structured learning material
* Memory aids and study notes
* Examination-oriented explanations
* Concept simplification

#### Professional Mode

Designed for advanced users and domain professionals.

* Clinical-style reasoning
* Structured analysis
* Differential considerations
* Evidence-informed responses

---

## Knowledge Domains

NeuroAssist-AI integrates information across four specialized domains:

* Psychiatry
* Psychology
* Neurology
* Mental Health Research

The platform retrieves relevant information from a curated knowledge base before generating responses, ensuring that model outputs remain grounded in domain-specific context.

---

## System Architecture

The platform follows a Retrieval-Augmented Generation workflow:

```text
User Query
    ↓
Mode Selection
    ↓
Knowledge Retrieval
    ↓
Context Assembly
    ↓
LLM Reasoning
    ↓
Mode-Specific Response Generation
    ↓
Final Response
```

This architecture enables the system to combine knowledge retrieval with adaptive language generation while maintaining contextual relevance.

---

## Platform Highlights

* 65,000+ indexed knowledge records
* Multi-domain knowledge retrieval
* Adaptive response generation
* Context-aware reasoning pipeline
* Retrieval-Augmented Generation (RAG)
* Production deployment
* Responsive web interface
* Light and Dark themes

---

## Screenshots

### Platform Interface

![Homepage](screenshots/homepage-dark.png)

Production-ready conversational AI workspace supporting adaptive interaction modes.

---

### General Mode

![General Mode](screenshots/general-mode.png)

Provides user-friendly explanations and guidance for non-specialist users.

---

### Student Mode

![Student Mode](screenshots/student-mode.png)

Transforms retrieved knowledge into structured educational material, memory aids, and examination-focused learning resources.

---

### Professional Mode

![Professional Mode](screenshots/professional-mode.png)

Delivers structured domain-specific analysis and advanced reasoning tailored for professional and academic use cases.

---

## Technology Stack

### Backend

* Python
* FastAPI

### AI Infrastructure

* Retrieval-Augmented Generation (RAG)
* Large Language Models (LLMs)
* Groq API

### Vector Search

* Pinecone Vector Database

### Frontend

* Next.js
* TypeScript

### Deployment

* Vercel

---

## Research & Engineering Focus

NeuroAssist-AI explores the intersection of:

* Retrieval-Augmented Generation
* Knowledge Systems
* Human-AI Interaction
* Educational AI
* Cognitive Assistance
* Domain-Specific AI Systems

The project serves as an investigation into how specialized knowledge retrieval and adaptive response generation can improve the reliability and usefulness of AI systems operating within high-context domains.

---

## Live Deployment

**Application:**
https://neuroassist-ai-nine.vercel.app

---

## Author

**Kshitij Vashisht**

AI Engineer | Researcher | Builder of Knowledge-Driven AI Systems

Areas of Interest:

* Retrieval-Augmented Generation (RAG)
* Large Language Models (LLMs)
* Cognitive AI
* Knowledge Systems
* Human-AI Interaction
* Intelligent Agent Architectures
