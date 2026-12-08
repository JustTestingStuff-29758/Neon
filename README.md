NEON

A locally hosted, personalised AI assistant, designed and developed around its user's needs.

<p align="center">
  <img src="https://img.shields.io/badge/STATUS-EARLY_DEVELOPMENT-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/VERSION-0.0.1-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/PLATFORM-LOCAL-lightgrey?style=for-the-badge" />
</p>---

◈ PROJECT OVERVIEW

Neon is a long-term software development project focused on building a capable, adaptable and privacy-oriented AI assistant.

The project brings together several areas of software engineering:

- Local language-model inference
- Modular software architecture
- Contextual and persistent memory
- Controlled system interaction
- Personalised behaviour and adaptability

Its objective is to develop an assistant whose underlying systems can be understood, maintained and progressively improved by its developer.

Rather than relying entirely on a preconfigured assistant, Neon is being developed as an independent application with control over its runtime, architecture, memory and behaviour.

---

◈ CURRENT STATUS

Early development · v0.0.1

The initial local runtime is operational. Development is currently focused on establishing a reliable foundation for future functionality.

«Development note

Features described as planned or experimental are part of the intended development direction and should not be considered implemented.»

---

◈ CORE OBJECTIVES

Area| Objective
Local AI inference| Run language models directly on the host machine.
Modular architecture| Keep inference, identity, memory, context and system interaction independently maintainable.
Persistent memory| Retain relevant information across sessions through contextual and semantic retrieval.
Adaptability| Allow capabilities and behaviour to evolve through controlled development.
System interaction| Introduce governed access to local applications, files and system functions.
Privacy and control| Minimise unnecessary external dependencies and keep data handling local wherever possible.
Maintainability| Build a system that can be inspected, tested, modified and expanded over time.

---

◈ TECHNICAL FOUNDATION

The current development environment includes:

Component| Technology
Programming language| JavaScript
Runtime| Node.js
Inference engine| llama.cpp
Model format| GGUF
API interface| OpenAI-compatible local API
Version control| Git / GitHub
Development environment| Visual Studio Code

The application communicates with the locally hosted inference server through a loopback API endpoint.

---

◈ PLANNED ARCHITECTURE

Neon's intended architecture is divided into several independent components.

Component| Responsibility
Inference| Communication with the local language model.
Identity| Core identity and behavioural configuration.
Context| Construction and management of conversation context.
Memory| Persistent information storage and retrieval.
Permissions| Control over access to system functions.
Tools| Interaction with approved applications and resources.
Communication| Different interaction profiles and styles.

The separation of these components is intended to make individual systems independently maintainable and replaceable.

---

◈ DEVELOPMENT ROADMAP

The project is intended to evolve through several broad stages.

01 / FOUNDATION

Establish reliable local inference, conversation handling and a functional application runtime.

02 / MEMORY

Introduce persistent, contextual and meaning-oriented information management.

03 / REASONING & INTERACTION

Expand task handling, contextual understanding, multi-step execution and tool integration.

04 / ADVANCED DEVELOPMENT

Explore further improvements to adaptability, behavioural modelling, reasoning and system intelligence.

The roadmap is evolutionary rather than a fixed release schedule. Individual stages may overlap or change as development progresses.

---

◈ DEVELOPMENT PHILOSOPHY

«Build the capability first. Refine the character over time.»

Neon is not intended to remain a simple chatbot with a customised personality prompt.

It is an ongoing exploration of local AI, software engineering, memory architecture and the development of an adaptable personal assistant.

The goal is to build a system that can be understood from the inside, rather than merely used from the outside.

---

◈ DOCUMENTATION

Document| Description
"NEON.md" (NEON.md)| Complete project blueprint, architecture, design principles and long-term vision.
"CHANGELOG.md" (CHANGELOG.md)| Record of actual development changes and version history.
"Memory Architecture" (docs/MEMORY_ARCHITECTURE.md)| Detailed specification of the planned memory system.

---

<p align="center">
  <sub>NEON · A personal, local-first AI development project</sub>
</p>