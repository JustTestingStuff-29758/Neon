# NEON

**A locally hosted, personalised AI assistant, designed and developed around its user's needs.**

A locally hosted, personalised AI assistant, designed and developed around its user's needs.

<p align="center">
  <img src="https://img.shields.io/badge/STATUS-EARLY_DEVELOPMENT-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/VERSION-0.0.1-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/PLATFORM-LOCAL-lightgrey?style=for-the-badge" />
</p>---

Neon is a long-term software development project focused on building a capable, adaptable and privacy-oriented AI assistant.

The project brings together local language-model inference, modular software architecture, contextual memory, controlled system interaction and personalised behaviour. Its objective is to develop an assistant whose underlying systems can be understood, maintained and progressively improved by its developer.

Rather than relying entirely on a preconfigured assistant, Neon is being developed as an independent application with control over its runtime, architecture, memory and behaviour.

---

## Project status

**Early development | v0.0.1**

The initial local runtime is operational. Development is currently focused on establishing a reliable foundation for future functionality.

Features described as planned or experimental are part of the intended development direction and should not be considered implemented.

---

## Core objectives

- **Local AI inference:** Run language models directly on the host machine.
- **Modular architecture:** Keep inference, identity, memory, context and system interaction independently maintainable.
- **Persistent memory:** Retain relevant information across sessions through contextual and semantic retrieval.
- **Adaptability:** Allow capabilities and behaviour to evolve through controlled development.
- **System interaction:** Introduce governed access to local applications, files and system functions.
- **Privacy and control:** Minimise unnecessary external dependencies and keep data handling local wherever possible.
- **Maintainability:** Build a system that can be inspected, tested, modified and expanded over time.

---

## Technical foundation

The current development environment includes:

- JavaScript and Node.js
- llama.cpp for local inference
- GGUF model format
- An OpenAI-compatible local inference interface
- Git and GitHub for version control
- Visual Studio Code

The application communicates with the locally hosted inference server through a loopback API endpoint.

---

## Planned architecture

Neon's intended architecture is divided into several independent areas:

| Component | Responsibility |
|:---|:---|
| **Inference** | Communication with the local language model |
| **Identity** | Core identity and behavioural configuration |
| **Context** | Construction and management of conversation context |
| **Memory** | Persistent information storage and retrieval |
| **Permissions** | Control over access to system functions |
| **Tools** | Interaction with approved applications and resources |
| **Communication** | Different interaction profiles and styles |

---

## Development direction

Neon is intended to evolve incrementally:

### 01 / Foundation

Reliable local inference and a functional application runtime.

### 02 / Memory

Persistent, contextual and meaning-oriented information management.

### 03 / Reasoning and interaction

More capable task handling, contextual understanding and tool integration.

### 04 / Advanced development

Further improvements to adaptability, behavioural modelling and system intelligence.

The roadmap is evolutionary rather than a fixed release schedule.

---

## Development philosophy

**Build the capability first. Refine the character over time.**

Neon is not intended to remain a simple chatbot with a customised personality prompt. It is an ongoing exploration of local AI, software engineering, memory architecture and the development of an adaptable personal assistant.

For the complete project blueprint, architecture and long-term development direction, see [NEON.md](NEON.md).