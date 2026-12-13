# Unified Capability

![Unified Capability | Agentic Interface Controller, built on mobile](unified-capability.webp)

**An agent workspace built from an iPhone.**

Unified Capability was built to send work from a phone, route it to an agent in an isolated workspace, and review the result with its execution evidence.

## From command to evidence

| Component | Responsibility |
| --- | --- |
| Unified Controller | Checks owner policy and selects a capability for each request. |
| Launch Room | Brings commands, conversations, and run status into one workspace. |
| Hermes Adapter | Routes authorized work through MCP, CLI, HTTP, or an agent integration. |
| Workspace Sandbox | Provides an isolated workspace for agent tasks. |
| Evidence and audit | Records execution results for owner review. |

## Hermes Workspace Sandbox

![Hermes workspace sandbox artwork](hermes-sandbox.jpeg)

Hermes adapts tool calls to the selected runtime. The workspace sandbox defines where agent tasks run and what they can access.

## WAVE and local execution

The WAVE portfolio concept pairs local execution through terminal and developer tools with the coordination and record-keeping of the Stone System.

<details>
<summary>View the WAVE architecture concept</summary>

<img src="wave-concept.webp" width="600" alt="WAVE portfolio concept showing local execution and the Stone System">

</details>

## The Stone System

![Green Stone | One Line Session; Yellow Stone | Tools and Control Panel](stone-system.webp)

**Green Stone** carries work context across sessions through One Line Session. **Yellow Stone** manages access to tools and the control panel.

## Illustrated workflow

![Illustrated command-to-evidence workflow](unified-mobile-demo.gif)

### Model and integration references

- [gpt-oss-20b setup and reference code](https://github.com/Ogenicchocolate21debug/OpenAI-s-open-weight-models) · [Model weights on Hugging Face](https://huggingface.co/openai/gpt-oss-20b)
- OpenBot was evaluated as an external staging integration. End-to-end execution is pending verification.
