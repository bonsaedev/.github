<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/gh/bonsaedev/cdn@main/images/banner-animated.gif">
    <source media="(prefers-color-scheme: light)" srcset="https://cdn.jsdelivr.net/gh/bonsaedev/cdn@main/images/banner-animated-light.gif">
    <img src="https://cdn.jsdelivr.net/gh/bonsaedev/cdn@main/images/banner-animated.gif" alt="Bonsae" width="100%">
  </picture>
</p>

# Bonsae

Bonsae is a TypeScript framework for expressing applications as explicit execution graphs instead of hiding control flow across files and function calls. By keeping that structure as a pre-computed graph alongside your TypeScript code, it gives both developers and AI coding agents immediate context to understand and reason about what a program does.

## The Problem: Structure Hidden in Code

Source code describes behavior through functions, expressions, and control flow. As codebases grow, the relationships between components—dependencies, branching, and execution paths—end up scattered across files and call sites.

Developers have to mentally reconstruct how everything connects. AI coding agents face the same problem: they burn context tokens and inference steps chasing references across files before they can safely understand or change an application.

Bonsae makes that structure explicit as data.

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

The code is simple, yet branching, routing, and downstream dependencies remain implicit in function calls and control flow.

### Explicit Execution Flow in Bonsae

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/bonsaedev/cdn@main/images/editor-onboarding.png" alt="The onboarding flow in the Bonsae editor, and below it one run with the time each node took" width="100%">
</p>

This is the application itself, open in Bonsae's editor—not a diagram drawn from code. The terminal below shows one run and how long each node took.

### The Same Flow in `flows.json`

The editor saves that exact structure as a directed graph in `flows.json`:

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

*(Shortened: the file also holds each node's settings and canvas position. Each list in `wires` corresponds to an output port in order—here, Check Eligibility sends approved users on output 0 to Create Account, and others on output 1 to Manual Review.)*

### Why This Matters for AI: Zoom Out, Then Zoom In

`flows.json` is not a runtime execution trace—it is a **pre-computed graph** with architectural intelligence already encoded in it.

- **Zoom out:** An AI agent reads `flows.json` first and immediately grasps the full execution flow—what runs, where it branches, and how components connect—without parsing implementation code.
- **Zoom in:** It only steps into a node when it needs deeper context to debug or modify behavior. The further it goes in, the more detail it loads; the further it zooms out, the less noise it carries while keeping the main goal of the program clear.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/gh/bonsaedev/cdn@main/images/zoom-out-zoom-in.gif">
    <source media="(prefers-color-scheme: light)" srcset="https://cdn.jsdelivr.net/gh/bonsaedev/cdn@main/images/zoom-out-zoom-in-light.gif">
    <img src="https://cdn.jsdelivr.net/gh/bonsaedev/cdn@main/images/zoom-out-zoom-in.gif" alt="An AI agent zooms in from the whole application to the User Onboarding subflow, then to the code of one node, and out again" width="100%">
  </picture>
</p>

## Nodes and Subflows

In Bonsae, a **node** is a reusable unit with a typed input and named output ports. It can take two forms:

- **TypeScript node:** Backed by a TypeScript class (`IONode`) that implements custom logic directly.
- **Subflow:** A collection of other nodes wired together and exposed as a single reusable node.

To the surrounding flow, both look identical. Inside, a TypeScript node gives you code, while a subflow gives you another layer of graph structure—so you (and AI) can zoom in one level at a time.

```mermaid
flowchart TD
    subgraph Onboarding["User Onboarding (Subflow)"]
        A[Load Profile] --> B[Check Eligibility]
        B -->|approved| C[Create Account]
        B -->|rejected| D[Manual Review]
        C --> E[Send Welcome Email]
    end

    Onboarding -.->|used as a node in| F["Main Application Flow"]
    Onboarding -.->|used as a node in| G["Another Application Flow"]
```

### Example: A TypeScript Node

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

Three pieces define a TypeScript node:

1. **Port contract:** `definePorts` and `port<T>()` declare typed inputs and outputs so connections can be validated.
2. **Runtime boundary:** `IONode`, `onInput`, and `this.send` keep logic in TypeScript while decoupling it from what runs downstream.
3. **Node type:** `defineNodeType` registers the class and its ports as a reusable building block.

## What You Can Build with Bonsae

Because Bonsae is built on TypeScript, anything you can build in plain TypeScript can be built with Bonsae—there is no hard limit on what the framework can express. You keep full access to the TypeScript ecosystem and decide where to draw node boundaries and group logic into subflows.

It fits naturally across:

- Backend services and APIs
- Full-stack TypeScript applications
- Data and event-processing pipelines
- AI agents and multi-step LLM/tool orchestration
- Domain business logic and complex routing systems
- Modular integrations and reusable internal services

### One Blueprint, Many Programs

A node, a subflow or a flow that you've tested is a blueprint. Its code and structure stay the same, and its configuration decides what the program does.

So for a new program, an AI agent writes a new configuration instead of new code.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/gh/bonsaedev/cdn@main/images/blueprint-driven-ai-program-generation.jpeg">
    <source media="(prefers-color-scheme: light)" srcset="https://cdn.jsdelivr.net/gh/bonsaedev/cdn@main/images/blueprint-driven-ai-program-generation-light.jpeg">
    <img src="https://cdn.jsdelivr.net/gh/bonsaedev/cdn@main/images/blueprint-driven-ai-program-generation.jpeg" alt="AI Generated Config to Blueprint to Programs" width="720">
  </picture>
</p>

## Learn More

- **Documentation:** Visit the [Bonsae SDK Docs](https://bonsaedev.github.io/sdk/) to explore the API, node authoring guides, and examples.
