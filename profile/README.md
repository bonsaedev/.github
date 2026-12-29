<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/gh/bonsaedev/cdn@main/images/banner-animated.gif">
    <source media="(prefers-color-scheme: light)" srcset="https://cdn.jsdelivr.net/gh/bonsaedev/cdn@main/images/banner-animated-light.gif">
    <img src="https://cdn.jsdelivr.net/gh/bonsaedev/cdn@main/images/banner-animated.gif" alt="Bonsae" width="100%">
  </picture>
</p>

# Bonsae

Bonsae is a TypeScript framework for building applications with typed, reusable nodes composed into explicit execution flows. It combines regular TypeScript implementations with a spatial and machine-readable representation of application architecture, giving developers and AI coding agents a direct way to understand how a system is structured and how its components work together.

## The Problem: Structure Hidden in Code

Source code describes application behavior through functions, expressions, and control-flow statements. But understanding an application also requires understanding the relationships between its components, dependencies, and execution paths.

As codebases grow, these relationships become distributed across files, implementations, and call sites. Developers must mentally reconstruct how everything fits together. AI coding agents face a similar challenge: they spend context tokens and inference steps inspecting source code, following references, and inferring execution paths before they can confidently understand or modify an application.

Bonsae makes application structure explicit:

- **Spatial reasoning:** See how functionality connects, how data moves, and where execution branches without reading every implementation detail.
- **Structural context:** Expose execution relationships directly as machine-readable data.
- **Typed composition:** Connect reusable nodes through typed inputs and named output ports.
- **Selective abstraction:** Choose which parts become visible nodes and which details remain encapsulated in regular TypeScript.

## See the Difference

Consider a user onboarding process:

1. Load the user's profile.
2. Check eligibility.
3. Route ineligible users to manual review.
4. Create an account for eligible users.
5. Send a welcome email.

### Conventional TypeScript

```ts
export async function onboardUser(userId: string) {
  const profile = await loadProfile(userId);
  const eligibility = await checkEligibility(profile);

  if (!eligibility.approved) {
    return sendToManualReview(profile);
  }

  const account = await createAccount(profile);
  await sendWelcomeEmail(account);

  return account;
}
```

The implementation is straightforward, yet branching, routing, and downstream dependencies remain implicit in function calls and control flow.

### Explicit Execution Flow in Bonsae

```mermaid
flowchart TD
    A([Start]) --> B[Load Profile]
    B --> C[Check Eligibility]
    C --> D{Approved?}
    D -->|No| E[Manual Review]
    D -->|Yes| F[Create Account]
    F --> G[Send Welcome Email]
```

This diagram is a direct visualization of the application's declared composition, not something inferred afterward from TypeScript source code. The same structural information is available programmatically and can be exported as `flow.json`.

## What a Node Looks Like

In Bonsae, a node combines a typed port contract with an idiomatic TypeScript implementation. Nodes receive messages through defined inputs and emit results through named output ports, without needing to know what is connected downstream.

```ts
import { definePorts, port, type Message } from "@bonsae/core";
import { defineNodeType, IONode } from "@bonsae/core/runtime";

type Order = {
  readonly price: number;
  readonly quantity: number;
};

export const ports = definePorts({
  input: port<Order>(),
  outputs: {
    priced: port<{ readonly total: number }>(),
  },
});

class OrderTotal extends IONode<{ ports: typeof ports }> {
  protected override onInput({ price, quantity }: Message<Order>) {
    this.send("priced", { total: price * quantity });
  }
}

export default defineNodeType("order-total", OrderTotal, { ports });
```

Three pieces define a reusable node:

1. **Port contract:** `definePorts` and `port<T>()` declare typed inputs and named outputs, allowing connections to be validated.
2. **Runtime boundary:** `IONode`, `onInput`, and `this.send` keep implementation logic in TypeScript while decoupling it from downstream functionality.
3. **Registration:** `defineNodeType` registers the implementation and its port schema as a reusable building block.

## `flow.json`: Pre-Computed Architectural Context

Bonsae exports application flows as structured data in `flow.json`, capturing nodes, their implementations, and the directed connections (`wires`) that define how messages move between them.

For example:

```json
[
  {
    "id": "load-profile",
    "type": "ts",
    "name": "Load Profile",
    "code": "return await loadProfile(userId);",
    "wires": [
      ["check-eligibility"]
    ]
  },
  {
    "id": "check-eligibility",
    "type": "ts",
    "name": "Check Eligibility",
    "code": "const result = await checkEligibility(profile); return result.approved ? [null, profile] : [profile, null];",
    "wires": [
      ["manual-review"],
      ["create-account"]
    ]
  },
  {
    "id": "manual-review",
    "type": "ts",
    "name": "Manual Review",
    "code": "return await sendToManualReview(profile);",
    "wires": []
  },
  {
    "id": "create-account",
    "type": "ts",
    "name": "Create Account",
    "code": "return await createAccount(profile);",
    "wires": [
      ["welcome-email"]
    ]
  },
  {
    "id": "welcome-email",
    "type": "ts",
    "name": "Welcome Email",
    "code": "return await sendWelcomeEmail(account);",
    "wires": []
  }
]
```

*(Simplified illustrative export. In this representation, each entry in `wires` maps positionally to an output branch of the node.)*

### Pre-computed execution context

This is one of Bonsae's most important ideas.

The application's execution structure is explicitly represented as part of its composition. Its nodes, connections, and execution paths are already defined and can be exported as structured data.

`flow.json` is a static structural artifact, not a runtime execution trace. It provides **pre-computed architectural context**: an explicit representation of how the application is assembled and how its major execution paths are connected.

This changes how AI agents can understand an application:

- **Without Bonsae:** An agent must inspect source files, follow references, and reconstruct major execution paths from implementation details.
- **With Bonsae:** An agent can inspect `flow.json` first to understand the application's structure, identify relevant paths, and consult TypeScript implementations when deeper understanding or modifications are required.

Instead of repeatedly rediscovering how an application fits together, AI can use architectural information that developers have already made explicit.

## Core Architectural Principles

### 1. Spatial Reasoning

Code expresses logic through sequences of programming language constructs, while application behavior involves relationships, dependencies, and execution paths.

Bonsae makes these relationships spatially visible, providing a compressed representation of application architecture that developers can inspect, navigate, and reason about directly.

### 2. Recursive Composition

Any flow can become a node.

An entire sequence of operations can be encapsulated as a reusable building block and composed into larger applications.

```mermaid
flowchart TD
    subgraph Onboarding["User Onboarding"]
        A[Load Profile] --> B[Check Eligibility]
        B --> C[Create Account]
        C --> D[Send Welcome Email]
    end

    Onboarding --> E["Reusable Onboarding Node"]
    E --> F["Main Application Flow"]
    E --> G["Another Application Flow"]
```

This enables layered abstractions and reuse without losing visibility into how the system is assembled.

### 3. Separation of Implementation and Composition

Node implementations live in TypeScript, while connections and execution flows live in structured data.

The same TypeScript nodes can be recombined across applications without rewriting their underlying logic. You control the granularity: keep an entire feature inside one node or decompose important execution paths into smaller, reusable units.

### 4. Composable Building Blocks for AI-Assisted Engineering

Generating code is fast; understanding and maintaining a coherent system is harder.

Source code tells AI *how* individual pieces work internally, while structured flows tell AI *how* those pieces connect and interact.

Think of nodes as integrated circuits: their internal functionality is already implemented behind defined interfaces. Rather than rewriting existing functionality for every variation, developers and AI agents can inspect, configure, and rewire existing nodes, writing new TypeScript implementations only when genuinely new functionality is needed.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/gh/bonsaedev/cdn@main/images/blueprint-driven-ai-program-generation.jpeg">
    <source media="(prefers-color-scheme: light)" srcset="https://cdn.jsdelivr.net/gh/bonsaedev/cdn@main/images/blueprint-driven-ai-program-generation-light.jpeg">
    <img src="https://cdn.jsdelivr.net/gh/bonsaedev/cdn@main/images/blueprint-driven-ai-program-generation.jpeg" alt="AI Generated Config to Blueprint to Programs" width="720">
  </picture>
</p>
<p align="center"><em>AI generates structured composition over typed TypeScript nodes—turning blueprints into deterministic programs.</em></p>

## Development Workflow

1. **Implement:** Write functionality in TypeScript as typed, reusable nodes.
2. **Compose:** Connect nodes into explicit execution flows.
3. **Encapsulate:** Promote complete flows into reusable higher-level nodes.
4. **Export:** Persist application structure in `flow.json`.
5. **Evolve:** Let developers and AI agents configure, reuse, and extend existing flows.
6. **Inspect:** Understand application execution visually and structurally as the system grows.

## What Bonsae Is—and What You Can Build

Bonsae is a **TypeScript application framework**, not a no-code automation platform or visual workflow builder like n8n or Zapier.

You write real TypeScript, retain full control over implementation, and decide which parts of an application's execution should be exposed spatially.

It is suited for:

- Backend services and APIs.
- Full-stack TypeScript applications.
- Data and event-processing pipelines.
- AI agents and multi-step LLM/tool orchestration.
- Domain business logic and complex routing systems.
- Modular integrations and reusable internal services.

## The Idea Behind Bonsae

Software does not have to be understood exclusively through its source code.

By combining TypeScript implementations with spatial representations and structured graph data, Bonsae gives developers a clearer way to reason about their systems and gives AI agents an explicit layer of context to understand and compose them.

Write code as you always have. Make its execution flow visible. Build with reusable functionality. Give AI structured context to reason about.
