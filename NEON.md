# NEON

## Vision
A fully personalised, locally running AI assistant.

## Principles
- Designed around the user's needs and preferences.
- Local-first, privacy-focused.
- Modular and independently developed.
- Customisable and expandable.
- No unnecessary dependencies.

## Project Goals
- Build a local AI assistant.
- Develop a distinct personality and behaviour.
- Implement persistent memory.
- Create a custom interface.
- Add tools and PC integrations.
- Support local AI models.

## Architecture
To be defined.

## Personality & Behaviour
To be defined.

## Memory System
To be defined.

## Tools & Capabilities
To be defined.

## Interface
To be defined.

## Development Roadmap
To be defined.

## Development Progress

### 2026-11-18: First Local Model

- Installed Node.js 24.22.1.
- Set up llama.cpp (build 12317).
- Downloaded Qwen3.5-4B Q4_K_M.
- Detected and selected the NVIDIA RTX 5070 Laptop GPU through Vulkan.
- Successfully launched the local inference server.
- Verified communication through the OpenAI-compatible API.
- Tested Neon's first system prompt and identity.

### Current Runtime Configuration

- Inference engine: llama.cpp
- Model: Qwen3.5-4B Q4_K_M
- Backend: Vulkan
- GPU: NVIDIA RTX 5070 Laptop GPU
- Local API: http://127.0.0.1:8080
- Model storage: Outside the Neon repository.

### Current Limitations

- No dedicated Neon application or interface yet.
- No persistent memory system.
- No permanent personality configuration.
- No integrated tools or PC controls.
- Conversations are currently sent manually through the API.
