# ModuLink Contract

**ModuLink — Connecting AI Applications & Multi-Model Infrastructure**

ModuLink is an open contract for interoperability between AI applications and multi-model infrastructure. It defines consistent patterns for model discovery, invocation, configuration, billing, and observability across heterogeneous providers.

## Goals

- Provide a provider-neutral interface for AI applications
- Support multiple model types and deployment environments
- Enable portable prompts, tools, and workflows
- Standardize usage, quotas, and cost reporting
- Improve tracing and debugging across model providers
- Make integrations secure, auditable, and extensible

## Core Concepts

| Concept | Description |
|---|---|
| Application | A client that uses AI models through ModuLink |
| Provider | A service that exposes one or more AI models |
| Model | A deployable model offering with defined capabilities |
| Request | A provider-independent description of an AI operation |
| Response | The normalized result and usage metadata for a request |
| Route | A policy that selects a provider or model |
| Trace | Correlated telemetry for an AI execution |

## Example Request

```json
{
  "model": "gpt-4o",
  "messages": [
    {
      "role": "user",
      "content": "Summarize the latest deployment status."
    }
  ],
  "stream": false
}
