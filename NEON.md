# NEON

## Project Blueprint and Technical Vision

| Project detail | Information |
|:---|:---|
| **Project** | Neon |
| **Type** | Local AI assistant |
| **Development status** | Early development |
| **Current version** | v0.0.1 |
| **Repository** | Private |
| **Primary language** | JavaScript |
| **Runtime** | Node.js |

---

## 1. Project Overview

Neon is a locally hosted, personalised AI assistant being developed as an independent software system.

The objective is to create an assistant that combines language-model intelligence with persistent contextual memory, adaptable behaviour, controlled system interaction and a modular architecture.

The project is intended to give its developer direct control over how the assistant operates, how information is stored and retrieved, how capabilities are introduced and how its behaviour develops.

Neon is designed as a long-term project rather than a single finished application. Its architecture should allow individual components to be improved or replaced without requiring the entire system to be rebuilt.

### 1.1 Fundamental goals

- Operate locally wherever technically practical.
- Maintain useful context across separate sessions.
- Distinguish established information from assumptions and uncertainty.
- Support controlled adaptation of model behaviour.
- Interact with the host system through explicitly governed tools.
- Remain modular, inspectable and maintainable.
- Preserve user authority over identity, memory and permissions.
- Develop increasingly capable reasoning and task execution.

### 1.2 What Neon is not

Neon is not intended to be merely:

- A chatbot with a different system prompt.
- A thin interface around an externally hosted AI service.
- A collection of unrelated scripts without architectural separation.
- A system that treats every generated statement as reliable information.
- An autonomous application with unrestricted access to the host machine.

The language model is one component of Neon, not the entire system.

---

## 2. Development Principles

These principles guide architectural and implementation decisions.

### 2.1 Capability before character

The initial priority is to establish a capable, reliable assistant.

Reasoning, context handling, memory, tool use and response quality should be developed before attempting sophisticated emotional or social behaviour.

Personality should complement functionality rather than compensate for missing capabilities.

### 2.2 Local-first operation

The intended default is local execution.

Language-model inference, memory storage and internal processing should operate on the user's machine wherever possible.

External services may be considered for specific optional capabilities, but should not become hidden dependencies.

The system should make external data transfers explicit and avoid transmitting private information unnecessarily.

### 2.3 Modularity

Individual systems should have clear responsibilities and interfaces.

For example, the inference component should not independently decide which files it may access. The permission system should govern that decision.

Likewise, the language model should not be the sole authority responsible for permanently changing its own identity or memory.

### 2.4 Controlled development

Changes to important components should be reviewable and reversible.

Development should favour:

- Versioned configurations.
- Testable changes.
- Preserved working checkpoints.
- Backups of important data.
- Explicit approval for consequential changes.

A new implementation should not silently overwrite a known-good version.

### 2.5 Uncertainty must remain visible

Neon should not convert an uncertain interpretation into an established fact merely because it sounds plausible.

Information should retain its source, context and confidence wherever practical.

When evidence is insufficient, the system should preserve uncertainty or request clarification.

---

## 3. System Architecture

The intended architecture separates the application into independently maintainable components.

### 3.1 Inference layer

Responsible for communicating with the locally running language model.

**Responsibilities:**

- Construct inference requests.
- Supply the relevant conversation context.
- Configure generation parameters.
- Receive and process model responses.
- Handle errors and unavailable inference services.
- Support future model replacement.

The inference layer should remain independent of the particular model being used.

### 3.2 Context manager

Responsible for assembling the information supplied to the model for a given interaction.

**Potential inputs:**

- Core identity and behavioural instructions.
- Active communication profile.
- Current conversation history.
- Relevant long-term memories.
- Retrieved project or task information.
- Tool results and execution state.

The context manager should select relevant information rather than indiscriminately inserting the entire memory database into every prompt.

### 3.3 Identity and Core

The Core represents the assistant's highest-authority identity and foundational instructions.

It should be separate from ordinary conversational memory.

**Its purpose includes:**

- Defining the assistant's identity.
- Establishing fundamental behavioural principles.
- Defining important boundaries.
- Preserving stable architectural and identity decisions.

The Core should be directly editable by the user.

Ordinary conversations must not silently overwrite it. Suggestions for changes may be generated, but a change to the Core requires explicit user approval.

### 3.4 Memory system

Responsible for retaining, organising, retrieving and updating relevant information across sessions.

The planned design is meaning-first rather than summary-first.

Memory should preserve not only what was stated, but also relevant context, evidence, relationships, uncertainty and the circumstances in which information was established.

A detailed design is maintained in [docs/MEMORY_ARCHITECTURE.md](docs/MEMORY_ARCHITECTURE.md).

### 3.5 Permission manager

Responsible for governing access to external tools and host-system functionality.

It should operate independently of the language model.

The model may request an action, but it must not be able to grant itself the permissions required to execute that action.

**The permission manager should determine:**

- Which resources are accessible.
- Which operations are allowed.
- Whether user approval is required.
- Whether access is temporary or persistent.
- Whether an operation can be reversed.
- How the result is recorded.

Permission and willingness are separate concepts. A model expressing willingness to perform an action does not mean the action is authorised.

### 3.6 Tool and interaction layer

Provides controlled interfaces for future interaction with the host system.

**Potential areas of development:**

- File access and management.
- Application interaction.
- Desktop automation.
- Information retrieval.
- Development assistance.
- Task execution.

Tools should have defined interfaces and limited permissions rather than unrestricted access to the operating system.

### 3.7 Communication profiles

Communication profiles allow Neon to adapt how it communicates without changing its fundamental identity.

#### Casual / Personal

- Natural and expressive communication.
- Context-sensitive humour.
- More conversational interaction.
- Room for informal language and playful responses.

#### Professional

- Calm, precise and composed.
- Clear explanations.
- Minimal unnecessary conversation.
- Suitable for technical and formal situations.

#### Task-focused

- Direct and efficient.
- Prioritises the requested result.
- Minimises unnecessary elaboration.
- Clearly communicates relevant limitations.

Additional profiles may be introduced as the project develops.

Profiles should influence communication style, not override factual accuracy, Core instructions or permissions.

---

## 4. Model Development and Adaptation

Neon is intended to offer more control over its underlying model than a conventional chatbot configuration.

The language model should be treated as a replaceable and independently managed component.

### 4.1 Model selection

Model selection should consider:

- Available VRAM and system memory.
- Model size and quantisation.
- Inference speed.
- Context-window requirements.
- Reasoning and instruction-following performance.
- Tool-use compatibility.
- Licensing and usage conditions.

The initial hardware target is a laptop with an NVIDIA RTX 5070 GPU and 8 GB of dedicated VRAM, alongside 32 GB of system RAM.

This places practical limits on model size and training methods.

### 4.2 Model adaptation

Potential future approaches include:

- Carefully designed training datasets.
- Supervised fine-tuning.
- Parameter-efficient fine-tuning, including LoRA.
- QLoRA where hardware and model compatibility permit.
- Evaluation-based behavioural refinement.
- Model comparison and checkpoint management.
- Controlled model replacement.

These approaches have different requirements. Quantised GGUF inference files should not be assumed to be directly suitable for standard fine-tuning.

The original compatible model weights, training configuration and sufficient hardware resources may be required.

### 4.3 Evaluation

Model changes should be evaluated rather than accepted solely because they appear better in a small number of conversations.

**Potential evaluation areas:**

- Instruction following.
- Context retention.
- Reasoning consistency.
- Factual reliability.
- Tool-use correctness.
- Behavioural consistency.
- Memory retrieval quality.
- Performance and resource consumption.

Previous working checkpoints should remain available for comparison and rollback.

### 4.4 Controlled adaptation

The system may eventually support more selective modification of model behaviour.

**Potential research areas include:**

- Reinforcing desired response patterns.
- Reducing recurring behavioural errors.
- Distinguishing temporary context from stable preferences.
- Controlled unlearning or suppression of unwanted learned associations.
- Comparing behavioural changes across model versions.

These are research directions, not existing capabilities.

---

## 5. Memory Architecture

Memory is one of the central long-term components of Neon.

The goal is to create a system that retrieves information according to meaning, relevance and context rather than relying exclusively on chronological conversation summaries.

Memory should function as an organised knowledge system rather than an ever-growing transcript.

Its design is documented separately in [docs/MEMORY_ARCHITECTURE.md](docs/MEMORY_ARCHITECTURE.md).

**The central concepts include:**

- Persistent and temporary memory.
- Semantic retrieval.
- Evidence and source tracking.
- Confidence and uncertainty.
- Contextual relationships.
- Contradiction handling.
- User-controlled Core information.
- Memory versioning.
- Selective retrieval.

---

## 6. Permissions and System Safety

Neon is intended to become capable of interacting with its host environment, but this capability must be governed independently.

The language model should not have unrestricted authority over the operating system.

### 6.1 Permission separation

The permission manager should be responsible for authorising operations.

The model may:

1. Interpret the user's request.
2. Determine which tool might be required.
3. Prepare a proposed action.
4. Submit the action for permission evaluation.
5. Receive the execution result.

The model should not be able to bypass this process by generating its own approval.

### 6.2 User approval

Consequential or potentially destructive operations should require appropriate approval.

**Examples include:**

- Deleting or overwriting files.
- Modifying important configurations.
- Sending messages.
- Installing software.
- Changing system settings.
- Executing scripts with significant side effects.

The exact approval requirements should depend on the operation and its risk.

Silence must never be interpreted as approval.

### 6.3 Reversibility and logging

Where practical, operations should be:

- Previewable before execution.
- Limited to the necessary resources.
- Logged.
- Reversible.
- Protected by backups or checkpoints.

The architecture should avoid unnecessary elevated privileges and kernel-level access.

---

## 7. Reasoning and Task Execution

Long-term development aims to improve Neon's ability to understand and complete complex tasks.

**Potential capabilities include:**

- Breaking larger requests into manageable steps.
- Maintaining task state across multiple interactions.
- Recognising dependencies between steps.
- Using tools to retrieve relevant information.
- Checking results before reporting completion.
- Recovering from failed operations.
- Distinguishing completed work from proposed work.

A task should not be marked complete merely because the model generated a response claiming that it was.

Execution results should provide the evidence of completion.

---

## 8. Behavioural and Social Development

Advanced behavioural modelling is a long-term research direction.

The initial system should prioritise useful, consistent and natural communication.

Future development may explore more nuanced social behaviour, including:

- Context-sensitive humour.
- Curiosity and interest.
- Expressiveness.
- Uncertainty and hesitation.
- Disagreement.
- Embarrassment.
- Amusement.
- Frustration.
- Pride in successful work.
- Recognition of social context.

These should not be implemented as simple keyword-triggered reactions.

For example, a request should not automatically trigger a particular emotion merely because it contains a specific word. Behaviour should depend on the situation, conversational history and the assistant's internal state model.

Emotional modelling is intended to enrich interaction, not undermine reliability or task performance.

The assistant should remain capable of disagreeing, acknowledging mistakes and communicating uncertainty naturally.

---

## 9. Development Roadmap

The version structure is provisional and describes broad development stages.

### v0.x – Initial development

- Establish the local runtime.
- Connect the application to llama.cpp.
- Implement basic conversation handling.
- Separate initial identity and behaviour configuration.
- Establish the repository and development environment.

### v1.0.x – Functional foundation

- Improve inference handling.
- Establish reliable context management.
- Improve error handling and conversation flow.
- Refine the modular architecture.
- Establish a stable and usable local assistant.

### v1.1.x – Initial persistent memory

- Introduce persistent memory storage.
- Establish memory retrieval.
- Separate temporary context from long-term information.
- Begin implementing evidence and confidence handling.

### v2.x onward – Cognitive and architectural expansion

**Potential areas:**

- More advanced contextual retrieval.
- Improved reasoning and multi-step task execution.
- Better reference and relationship understanding.
- More capable tool integration.
- Further model adaptation.
- Improved memory organisation and verification.

### Later development – Advanced behaviour

**Potential research:**

- More nuanced behavioural modelling.
- Internal state representations.
- More advanced social-context understanding.
- Further development of personalised interaction.

The version numbers and implementation order may change as technical limitations and new requirements become clearer.

---

## 10. Current Technical Environment

The current development environment includes:

| Component | Current setup |
|:---|:---|
| Operating system | Windows 11 Home |
| CPU | Intel Core i7-14700HX |
| GPU | NVIDIA RTX 5070 Laptop GPU |
| Dedicated VRAM | 8 GB |
| System RAM | 32 GB DDR5 |
| Runtime | Node.js v24.22.1 |
| Package manager | npm 11.19.1 |
| Inference engine | llama.cpp |
| Model format | GGUF |
| Development environment | Visual Studio Code |
| Version control | Git |

### Current model

The currently confirmed local model is:

`Qwen3.5-4B-Q4_K_M.gguf`

The model is stored locally and is used for experimentation with the initial inference setup.

Hardware and model choices are subject to change.

---

## 11. Current Implementation

The initial runtime is operational.

### Implemented or established

- Node.js application entry point.
- Local inference communication.
- Basic conversation history during runtime.
- Initial identity and behaviour configuration.
- Terminal-based interaction.
- Git-based version control.

### Not yet implemented as complete systems

- Persistent long-term memory.
- Semantic memory retrieval.
- Independent permission manager.
- Application and desktop automation.
- Advanced task orchestration.
- Fine-tuning pipeline.
- Advanced behavioural modelling.

The distinction between existing implementation and planned architecture is intentional.

---

## 12. Repository and Project Management

Neon is maintained as a private development project.

The repository is intended to contain:

- Application source code.
- Project documentation.
- Version history.
- Configuration templates.
- Tests.
- Approved architectural changes.

Private model files, credentials, personal memory databases and other sensitive runtime data should not be committed.

Important configurations and working versions should be backed up independently.

Changes to the repository, Core definitions and important system configurations should remain under the developer's control.

---

## 13. Guiding Principle

Neon should become a system that can be understood from the inside, not merely used from the outside.

Its architecture, memory, behaviour and capabilities should remain open to deliberate development and improvement.

The objective is not simply to run an AI locally. It is to build an assistant whose underlying system can evolve alongside its developer.