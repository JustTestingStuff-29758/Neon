# NEON

## Memory Architecture and Design Specification

| Document detail | Status |
|:---|:---|
| **Status** | Planned architecture |
| **Implementation status** | Not yet implemented as a complete persistent memory system |
| **Parent document** | [NEON.md](../NEON.md) |

---

## 1. Purpose

Neon's memory system is intended to provide persistent, contextual and meaning-oriented information management.

The objective is not simply to preserve previous conversations. It is to allow Neon to retain relevant information, understand how memories relate to one another and retrieve the appropriate information when needed.

A conventional conversation history stores what was said.

A conventional summary attempts to shorten what was said.

Neon's intended memory system should go further: it should preserve useful meaning, context, evidence, relationships and uncertainty.

The system should be able to distinguish:

- What the user explicitly stated.
- What Neon observed.
- What Neon inferred.
- What remains uncertain.
- What has changed.
- What information is no longer relevant.
- Which information should remain authoritative.

Memory should support continuity without turning every conversation into permanent knowledge.

---

## 2. Fundamental Design Principles

### 2.1 Meaning over wording

Memory retrieval should be based primarily on meaning rather than exact wording.

For example, the following statements may communicate the same preference:

- "I prefer working locally."
- "I'd rather not rely on cloud services."
- "I want the AI to run on my own PC."

A semantic retrieval system should recognise their relationship even when their wording differs.

This does not mean treating similar statements as automatically identical. Context and intent must still be considered.

### 2.2 Context preservation

Information should retain the context in which it was established.

A preference expressed for one particular project should not automatically become a universal preference.

For example, preferring minimal communication during technical tasks does not necessarily mean preferring minimal communication in casual conversations.

### 2.3 Evidence and confidence

Memory should distinguish between established information and interpretations.

A memory should ideally retain:

- Its content.
- Its source.
- Its context.
- Its creation time.
- Its last confirmation or update.
- Its confidence.
- Its current status.

Confidence should represent the reliability of the information, not how convincingly the model can phrase it.

### 2.4 No automatic certainty

Repeatedly generating the same assumption must not increase its reliability.

An inference should remain an inference unless additional evidence supports it.

Likewise, an uncertain memory should not silently become a confirmed fact simply because it has been retrieved several times.

### 2.5 Controlled modification

Memory updates should be evaluated before being permanently stored.

The system should distinguish between:

- A temporary conversational detail.
- A potentially useful observation.
- A confirmed preference.
- A correction.
- A contradiction.
- A proposed long-term memory.

Important information should not be silently overwritten.

---

## 3. Memory Categories

The intended system should distinguish between different kinds of stored information.

### 3.1 Core

The Core is the highest-authority identity and instruction layer.

It is not ordinary memory.

It contains foundational information such as:

- Assistant identity.
- Fundamental behavioural principles.
- Important boundaries.
- Stable architectural decisions.
- User-approved foundational instructions.

The Core is directly editable by the user.

Ordinary conversation must never modify it automatically.

Neon may propose a change, explain why it might be useful and wait for explicit approval.

The Core should remain separate from the ordinary memory database so that retrieval or memory updates cannot accidentally override it.

### 3.2 Episodic memory

Episodic memory represents specific events, interactions or experiences.

Examples:

- A project milestone.
- A decision made during development.
- A technical problem and its resolution.
- A significant conversation.
- A previously completed task.

An episodic memory should retain enough information to reconstruct why an event matters.

It should not necessarily preserve the entire original conversation.

### 3.3 Semantic memory

Semantic memory contains more general knowledge extracted from information and experiences.

Examples:

- The user's preferred programming language.
- The architecture of Neon.
- A confirmed preference.
- A relationship between two technical concepts.
- A recurring project requirement.

Semantic memories should be connected where useful, allowing related information to be retrieved together.

### 3.4 Procedural memory

Procedural memory represents established methods and workflows.

Examples:

- How a development environment is configured.
- How to start a local inference server.
- How a particular project is built or tested.
- A user-approved workflow for a recurring task.

Procedural memory should distinguish verified procedures from experimental instructions.

### 3.5 Working memory

Working memory contains information relevant to the current interaction or active task.

It may include:

- Current objectives.
- Temporary decisions.
- Intermediate reasoning results.
- Active task state.
- Recently retrieved memories.
- Pending actions.

Working memory should be temporary and should not automatically become permanent memory.

### 3.6 Session memory

Session memory provides continuity during a particular session.

It can retain the immediate conversational context and temporary details needed to complete an ongoing interaction.

Session memory should be distinguishable from persistent information so that short-lived details do not accumulate indefinitely.

---

## 4. Memory Layers

Memory should also be organised into layers according to authority, stability and purpose.

A proposed logical structure:

### L0 – Foundational memory

Contains the most authoritative user-approved information outside the separately managed Core.

Examples:

- Stable user-approved facts.
- Fundamental project requirements.
- Long-term preferences.
- Important corrections.

L0 should not be casually overwritten by a newly generated inference.

### L1 – Established contextual memory

Contains information that is supported by evidence and useful within a particular context.

Examples:

- Project-specific decisions.
- Confirmed workflows.
- Established technical configurations.
- Contextual preferences.

L1 information should retain its relationship to the project or subject it concerns.

### L2 – Observations and hypotheses

Contains less certain interpretations and potentially useful patterns.

Examples:

- A possible preference inferred from repeated behaviour.
- A suspected relationship between two events.
- A recurring pattern that has not been confirmed.
- A tentative explanation for an observed issue.

L2 information must remain identifiable as uncertain.

It should not automatically be promoted into L1 or L0.

These layers describe memory authority and reliability, not a simple chronological sequence.

An L1 memory does not automatically become L0 merely because it has existed for a long time.

---

## 5. Memory Records

A memory should ideally be represented as structured information rather than an isolated text fragment.

### Proposed logical record

```json
{
  "id": "memory_identifier",
  "content": "The user prefers local AI inference.",
  "category": "preference",
  "layer": "L0",
  "source": {
    "type": "explicit_user_statement",
    "reference": "conversation_reference"
  },
  "context": {
    "scope": "Neon project"
  },
  "confidence": 0.95,
  "status": "active",
  "created_at": "timestamp",
  "updated_at": "timestamp",
  "last_confirmed_at": "timestamp",
  "relationships": [],
  "version": 1
}