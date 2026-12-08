# NEON

## Memory Architecture and Design Specification

| Project detail | Information |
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

A proposed logical record:

\```json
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
\```

This is an illustrative schema, not a final database implementation.

### Proposed record fields

| Field | Purpose |
|:---|:---|
| **ID** | Unique memory identifier |
| **Content** | Stored information |
| **Category** | Type of memory |
| **Layer** | Authority and reliability level |
| **Source** | Origin of the information |
| **Context** | Situation and scope |
| **Confidence** | Estimated reliability |
| **Status** | Current validity |
| **Created** | Initial creation time |
| **Updated** | Most recent modification |
| **Last confirmed** | Most recent confirmation |
| **Relationships** | Links to related memories |
| **Version** | Record revision |

The actual schema may evolve as the system is implemented.

---

## 6. Sources and Evidence

Every important memory should ideally retain information about where it came from.

Potential source types:

- Explicit user statement.
- User correction.
- Observed interaction.
- Verified tool result.
- Imported document.
- Model-generated inference.
- Derived information from multiple existing memories.

These sources should not be treated as equally reliable.

For example:

An explicit user correction is stronger evidence about their intended preference than a model-generated interpretation of their behaviour.

Likewise, a tool result should retain the identity and date of the source that produced it.

The system should preserve provenance wherever practical rather than storing only the final interpreted statement.

---

## 7. Confidence and Uncertainty

Confidence is intended to help Neon assess how reliably a memory is supported.

### Proposed confidence scale

| Range | Interpretation |
|:---|:---|
| **0.90–1.00** | Strongly supported |
| **0.75–0.89** | Well supported |
| **0.50–0.74** | Plausible, but uncertain |
| **0.25–0.49** | Weakly supported |
| **0.00–0.24** | Very uncertain |

These ranges are illustrative and should not be treated as calibrated probabilities until an evaluation method exists.

Confidence should depend on evidence quality, source reliability, context and possible contradictions.

It should not be calculated from repetition alone.

The system should also distinguish confidence in the accuracy of a statement from confidence that the statement was actually expressed by a particular source.

---

## 8. Contradiction Detection and Memory Updates

A major requirement is that contradictory information should not automatically cause existing memories to be replaced.

Suppose Neon has an established memory that a user prefers blue.

Later, the user states that their favourite colour is red.

The system should not immediately assume that one statement is false.

Possible explanations include:

- The preference has changed.
- The statements refer to different contexts.
- One statement was temporary.
- The earlier information was incorrect.
- The new statement is a joke or hypothetical.

The memory system should compare the statements, examine their context and determine whether they genuinely conflict.

### 8.1 Contradiction states

Potential memory statuses:

- **Active:** Currently accepted information.
- **Uncertain:** Conflicting or insufficient evidence.
- **Superseded:** Replaced by a newer confirmed statement.
- **Archived:** Retained for historical reference.
- **Retracted:** Explicitly withdrawn or corrected.
- **Expired:** No longer considered current.

A contradiction should preserve the relevant history instead of destroying the previous record.

### 8.2 Clarification

When a contradiction materially affects future behaviour, Neon should ask a concise clarification.

For example:

> "Previously, you mentioned blue, but now you've said red. Has your preference changed, or are you referring to something different?"

If the user confirms a change, the new information can become active while the previous version remains available as historical information.

If the user does not answer, the contradiction should remain unresolved.

Silence is not confirmation.

### 8.3 Version history

Important memory changes should be versioned.

The system should be able to identify:

- What the previous value was.
- What the new value is.
- Why the update occurred.
- Which source supported it.
- Whether the update was confirmed by the user.

This makes memory corrections traceable and reversible.

---

## 9. Semantic Retrieval

Memory retrieval should use meaning and context rather than relying exclusively on keyword matching.

Potential retrieval signals include:

- Semantic similarity.
- Subject and project relevance.
- Contextual scope.
- Source reliability.
- Confidence.
- Recency where relevant.
- Relationships to other memories.
- Current task requirements.

A vector index or embedding model may support semantic search, but embeddings should not become the sole authority deciding what is true.

The retrieval system should use structured metadata and contextual filtering alongside semantic similarity.

### 9.1 Example

Suppose the user asks:

"How far did we get with the local AI setup?"

The system should identify relevant memories about:

- The Neon project.
- The selected local model.
- The inference server.
- The current application implementation.
- Previous setup decisions.

It should not retrieve unrelated memories merely because they contain similar words.

### 9.2 Relevance and scope

A memory about one project should not automatically influence another.

For example, a particular programming preference may apply to Neon but not necessarily to every future project.

The retrieval system should recognise the scope of each memory and use it accordingly.

### 9.3 Retrieval transparency

For important claims, Neon should ideally be able to identify the memory or evidence supporting the information.

This makes it easier to detect incorrect retrieval, outdated information and mistaken assumptions.

---

## 10. Memory Formation

Not every message should become a permanent memory.

A proposed memory-formation process:

1. **Observe:** Identify potentially relevant information.
2. **Interpret:** Determine what the information means.
3. **Classify:** Identify its category, scope and possible memory layer.
4. **Trace:** Record its source and supporting evidence.
5. **Evaluate:** Assess reliability, relevance and uncertainty.
6. **Compare:** Check for contradictions with existing memories.
7. **Propose:** Prepare a possible memory update.
8. **Validate:** Apply the relevant approval and authority rules.
9. **Store:** Save the accepted record.
10. **Index:** Make it available for future retrieval.

The system should be able to reject a proposed memory if it is redundant, unreliable, irrelevant or incorrectly interpreted.

### 10.1 Proposer and Verifier

A planned design separates memory creation from memory verification.

#### Proposer

- Identifies useful information.
- Creates candidate memories.
- Suggests relationships.
- Detects possible updates.

#### Verifier

- Checks the source.
- Examines supporting evidence.
- Evaluates confidence.
- Checks for contradictions.
- Determines whether the proposed memory meets storage requirements.

These roles may initially be implemented as separate software components rather than separate language models.

The purpose is to reduce the risk of the model simply accepting its own assumptions as facts.

---

## 11. Memory Relationships

Memories should be capable of referencing one another.

For example:

- A project memory can reference its architecture.
- An architecture memory can reference a technical decision.
- A decision can reference the conversation in which it was made.
- A preference can reference the project or context in which it applies.

This creates a network of related information.

A graph-based representation may eventually be useful.

However, relationships should be explicitly supported by evidence or clearly labelled as inferred.

The existence of a relationship should not automatically imply that one memory proves another.

---

## 12. Shared and Independent Memory Contexts

The memory architecture should support different logical contexts.

Potential contexts include:

- Global user information.
- Project-specific memory.
- Current task memory.
- Session memory.
- Assistant-specific internal state.
- Restricted or private information.

Access should depend on the relevant context and permissions.

A global memory should not mean every stored detail is automatically included in every interaction.

The system should retrieve only the information necessary for the current task.

This separation also allows future expansion to multiple processes or assistants without requiring all memory to be treated as one unrestricted shared conversation history.

The exact sharing model remains an architectural decision for future development.

---

## 13. Privacy and Data Management

Memory will potentially contain personal information and project details.

It should therefore be treated as sensitive application data.

**Planned requirements:**

- Local storage by default.
- Explicit external-transfer controls.
- Separation of memory from public repository files.
- Backup and recovery mechanisms.
- Controlled access to stored records.
- Traceable memory modifications.
- User-controlled correction and deletion.
- Protection against accidental exposure through logs or tool output.

Persistent memory should never be committed to the public-facing source tree.

Neon's repository should contain the memory architecture and implementation, not the user's actual private memory database.

---

## 14. Future Development Areas

Potential future research includes:

- Improved semantic retrieval.
- Memory importance and relevance estimation.
- Better contradiction resolution.
- More sophisticated relationship modelling.
- Time-sensitive information and memory expiry.
- Selective consolidation of related memories.
- Memory compression without losing important context.
- Improved source verification.
- Retrieval evaluation and benchmarking.
- Memory inspection and editing interfaces.
- Controlled memory export and backup.

These areas should be introduced incrementally and evaluated independently.

---

## 15. Guiding Principle

Neon's memory system should not simply remember more.

It should remember more meaningfully.

The objective is to preserve useful information with its context, distinguish evidence from interpretation, recognise uncertainty and retrieve the right information when it is needed.

A memory should not become reliable merely because it exists. It should be understood in terms of where it came from, what it means and how strongly it is supported.