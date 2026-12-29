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

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/bonsaedev/cdn@main/images/editor-onboarding.png" alt="The onboarding flow in the Bonsae editor, and below it one run with the time each node took" width="100%">
</p>

This is the application itself, open in Bonsae's editor, not a diagram drawn from its code. The terminal below shows one run and how long each node took. The editor saves the same structure in `flows.json`.

## What a Node Looks Like

In Bonsae, a node combines a typed port contract with an idiomatic TypeScript implementation. A node receives messages through its typed input and sends results through named output ports, without needing to know what is connected downstream.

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

1. **Port contract:** `definePorts` and `port<T>()` declare a typed input and named outputs, allowing connections to be validated.
2. **Runtime boundary:** `IONode`, `onInput`, and `this.send` keep implementation logic in TypeScript while decoupling it from downstream functionality.
3. **Node type:** `defineNodeType` turns the class and its ports into a reusable building block that any flow can use.

## `flows.json`: Pre-Computed Architectural Context

Bonsae saves application flows as structured data in `flows.json`, capturing nodes, their configuration, and the directed connections (`wires`) that define how messages move between them.

This is the onboarding flow from the picture:

```json
[
  {
    "id": "a7c94e1b3f6d2058",
    "type": "onboarding/load-profile",
    "name": "Load Profile",
    "wires": [
      ["5d0e8b2a6c4f1973"]
    ]
  },
  {
    "id": "5d0e8b2a6c4f1973",
    "type": "onboarding/check-eligibility",
    "name": "Check Eligibility",
    "wires": [
      ["c2a6e0d4f8b17359"],
      ["b39f5c7d1e8a4620"]
    ]
  },
  {
    "id": "b39f5c7d1e8a4620",
    "type": "onboarding/manual-review",
    "name": "Manual Review",
    "wires": []
  },
  {
    "id": "c2a6e0d4f8b17359",
    "type": "onboarding/create-account",
    "name": "Create Account",
    "wires": [
      ["69d1f3b5e7a0c842"]
    ]
  },
  {
    "id": "69d1f3b5e7a0c842",
    "type": "onboarding/send-welcome-email",
    "name": "Send Welcome Email",
    "wires": []
  }
]
```

*(Shortened: the file also holds each node's settings and its position on the canvas. Each list in `wires` belongs to one output of the node, in order. Check Eligibility sends approved users to Create Account and the others to Manual Review.)*

### Pre-computed execution context

This is one of Bonsae's most important ideas.

The application's execution structure is explicitly represented as part of its composition. Its nodes, connections, and execution paths are already defined and saved as structured data.

`flows.json` is a static structural artifact, not a runtime execution trace. It provides **pre-computed architectural context**: an explicit representation of how the application is assembled and how its major execution paths are connected.

This changes how AI agents can understand an application:

- **Without Bonsae:** An agent must inspect source files, follow references, and reconstruct major execution paths from implementation details.
- **With Bonsae:** An agent can inspect `flows.json` first to understand the application's structure, identify relevant paths, and consult TypeScript implementations when deeper understanding or modifications are required.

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
4. **Deploy:** Save the application structure in `flows.json`.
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
