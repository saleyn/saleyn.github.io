---
layout: post
title: "From Vibe Coding to Spec-Driven AI: Making AI Agents Reliable for Real Engineering"
author: Serge Aleynikov
date: 2026-09-17
description: "How to make AI coding agents reliable for real engineering with spec-driven development instead of vibe coding."
tags: [ai, ai-agents, vibe-coding, spec-driven-development, software-engineering, openspec, speckit]
---
![Beyond Vibe Coding]({{ '/assets/beyond-vibe-coding.jpg' | relative_url }})

The first time I asked an AI agent to build a feature from scratch I felt like a wizard. Typed a messy paragraph, hit enter, watched two hundred lines of code emitted out of thin air. High-fived the monitor. Felt ridiculous for two days afterward, like my decades-long code-writing experience expired worthless.  But still I was tempted to go back and try more.

Six weeks later, same agent, live multi-tier production app. I wanted to throw the laptop through the window.

It hallucinated a field that had never existed in my data structures, used coding style inconsistent with my codebase, quietly deleted a section of code that was critical to the correctness of the component, and left the test suite looking like it had been run over by a truck. That is the real edge of "vibe coding." The model is still uncanny at 0-to-1 work in an empty folder. Give it a codebase with actual weight and the prompts start rotting context, inventing breaking changes, and scattering silent bugs. "Pretty please don’t break master" is not a CI strategy. I checked.

If these things are going to act like engineers we have to stop treating them like oracles. Blueprints. Contracts. Checks that actually run.

Spec-Driven Development is the unglamorous answer. You write structured specs the model can be held to. It then works inside real constraints instead of improvising. Difference between a sticky note that says "make login better" and a ticket that has acceptance criteria and a definition of done.

## SDD and TDD Are Not the Same Thing

People keep collapsing these two. They shouldn’t.

TDD lives at the unit level. Failing test, minimal code, refactor. It answers one tight question: does this small piece do what I just claimed? Still one of the best design tools we have.

SDD sits higher. You write the actual specification-requirements, constraints, non-goals, acceptance criteria-before anyone (or any model) starts implementing. Different question entirely: did we build the thing we said we were going to build?

| Aspect              | Traditional TDD                          | Spec-Driven Development (SDD)                     |
|---------------------|------------------------------------------|---------------------------------------------------|
| Primary artifact    | Failing unit test                        | Structured specification                          |
| Scope               | One small unit or behavior               | Whole feature or system slice                     |
| Main question       | Does this unit do what I claimed?        | Did we build what we agreed?                      |
| Feedback loop       | Seconds (red-green-refactor)             | Per feature, with review gates                    |
| Best at             | Unit correctness and design feedback     | Aligning intent, especially with AI               |

They fit together cleanly. SDD points at the destination. TDD keeps the individual steps from falling apart. Skip the first and you can end up with beautifully tested code that solves the wrong problem. Skip the second and the elegant spec still ships bugs.

I spent some time putting five of these frameworks through real, messy codebases: OpenSpec, OpenGap, BMAD, GitHub SpecKit, Graphify. Also poked at a couple of lighter options. What follows is less a neat taxonomy and more what actually held up when things got ugly.

The thing that really separates these tools is not whether they use AI, but whether they treat the codebase as a document or as a graph. Vibe coding usually behaves like a file browser with a very enthusiastic autocomplete: it reads nearby text, guesses intent, and starts editing. That works in a greenfield repo and falls apart in a system with real dependencies.

A production codebase is a network of ownership, contracts, dataflow, and side effects. One change can touch authentication, persistence, job workers, and metrics without ever living in the same file. Graphify is useful here because it makes those relationships explicit. Instead of asking the model to infer topology from a flattened prompt, it asks the model to reason over a map: service to adapter, module to schema, endpoint to validation path, worker to queue to persistence.

This matters because the real failure mode in AI-assisted coding is not that the model cannot write code. It is that it is terrible at knowing the blast radius of the code it just wrote. A graph gives the agent a better answer to the question that matters: what else does this change actually affect?

## Landscape Snapshot

| Framework       | Core Focus & Paradigm                        | Primary Strengths                              | Ideal Target Use Case                          | Relationship to TDD                              |
|-----------------|----------------------------------------------|------------------------------------------------|------------------------------------------------|--------------------------------------------------|
| **OpenSpec**    | Change-centric diffs & brownfield isolation  | Token-efficient, fast, lightweight             | Legacy codebases, refactoring, rapid iterations| Specs define the change; TDD verifies the units  |
| **OpenGap**     | Compliance, linting & behavioral gap analysis| Prevents scope creep, strict contract checks   | Auditing AI code, security-first, regulated apps| Contracts often feed or become acceptance tests |
| **BMAD**        | Multi-agent team simulations                 | Parallel streams, role-driven delegation       | Complex enterprise platforms, multi-tier systems| QA agent naturally drives TDD-style validation  |
| **GitHub SpecKit** | Gated 4-phase SDD & team standards        | Persistent "constitution" rules, review gates  | Medium-to-large teams, greenfield development  | Explicitly supports tests inside Tasks/Implement|
| **Graphify**    | Graph-first architectural reasoning           | Blast-radius visibility, dependency topology, zero-token local index | Microservices, polyglot codebases, brownfield system mapping | Shows which surfaces actually need new tests and why |

## OpenSpec

Brownfield work is where most of these tools fall over. OpenSpec doesn’t. It refuses to document the entire system and instead focuses on the delta. You drop small change specs into `/openspec/changes/` and leave the main specs alone. The model only gets the context it needs for that specific job. Token bills stay reasonable.

You still write the unit tests yourself, the normal way. OpenSpec’s job is mostly to keep the AI from wandering off and "improving" the authentication layer while it’s supposed to be adding a billing endpoint.

I used it to add a subscription tier to an Express app that had grown teeth. Defined only the new `/checkout` contract and the User model changes. Then ordinary TDD for the billing logic. The model stayed in its lane. That alone felt like progress.

## GitHub SpecKit

This one is heavier. Four-stage pipeline-Specify, Plan, Tasks, Implement-and you are not allowed to jump ahead. The Constitution file is where you write the non-negotiables. Short-lived JWTs. Rate limiting on every endpoint. That kind of thing.

It is the cleanest combination of SDD and TDD I saw. High-level spec sets the destination; inside the Tasks phase you can drop straight into red-green-refactor for each piece. Some teams even put "all new code must be TDD-driven" in the Constitution and mean it.

I ran a multi-tenant OAuth service through it. The Constitution killed three half-baked ideas before any code was written. TDD handled the individual pieces. Fewer embarrassing pull requests. The overhead is real, though. Solo work or tiny changes feel like wearing a suit to the grocery store.

## BMAD

When the feature is simply too big for one context window, BMAD is the multi-agent approach that didn’t completely fall apart on me.

It spins up specialized agents-PM, Architect, Dev, QA-and keeps their contexts separate. The PM breaks things down, the Architect maps data flow, the Dev writes code, the QA agent validates. It is a full standup without the video-call performance.

The QA agent is where TDD lives most naturally. While the others work from the high-level spec, QA can generate failing tests first and force the Dev agent to make them pass. I threw a messy monolith-to-microservices split at it. Architect produced the gRPC contracts, Dev implemented the handlers, QA drove the cross-service tests in proper TDD style. Still needed a human watching the handoffs, but it was the only framework that didn’t just collapse under the size of the problem.

## OpenGap

This one is less about generating code and more about refusing to let the model quietly break things three folders away.

It treats your requirements as a contract and keeps checking the generated code against it. Invisible drift-those moments when the AI "fixes" a bug by deleting your edge-case validation-gets flagged. In regulated work this is almost non-negotiable. Spec says every transaction must hit the audit log. TDD makes sure the logging functions themselves work. OpenGap blocks any PR that optimizes the audit trail out of existence. Same pattern for PII scrubbing.

It sits downstream of both SDD and TDD and acts as the last behavioral gate. Not glamorous. Extremely useful.

## Graphify

Most retrieval approaches still treat code as a bag of text. Graphify builds an actual directional graph with local Tree-sitter parsers. Zero LLM tokens for the parsing step. That sounds modest, but in practice it changes how the AI understands the system.

The real win is not prettier architecture diagrams. It is the fact that the graph exposes the live topology: who depends on whom, which code paths are adjacent, and which tests are actually relevant. In a large system, that is the difference between a confident patch and an accidental cross-service regression.

I think of Graphify as the missing middle layer between specs and implementation. Specs tell us what should happen. TDD tells us whether a piece works. Graphify tells us what the system actually looks like before the model invents a change against the wrong surface.

This matters in three concrete ways:

- Blast radius: when a core utility changes, the graph shows the actual downstream edges instead of forcing the model to guess.
- Test targeting: the graph points to the real contracts and dependent modules, so you stop writing tests for the wrong layer.
- Context discipline: instead of dumping a giant repo into the prompt, you ask for the relevant subgraph.

To illustrate its work I used it on an Elixir app that implements a distributed order processing engine which saved orders to Postgres. The local AST parse mapped the runtime layout of the application. Here is a sample output:

```
┌──────────────────────────────────────────────────────────────────┐
│                   ORDER PROCESSING SYSTEM GRAPH                  │
└──────────────────────────────────────────────────────────────────┘

                 [OrderSystem.Application]
                            │
              ┌─────────────┴─────────────┐
              ▼                           ▼
  [OrderSystem.OrderRegistry]  [OrderSystem.OrderSupervisor]
                                          │ (spawns dynamically)
                                          ▼
                             [OrderSystem.Pipeline.Processor]
                                    │               │
                            (uses)  │               │ (dispatches)
                                    ▼               ▼
                       [Core.Order Schema]  [PaymentBehaviour]
                                                    ▲
                                                    │ (implements)
                                                    │
                                        [Pipeline.StripeAdapter]
```

That graph is not just documentation. It is a structural guardrail. If you add a field to the order schema, the graph immediately tells you which processors, adapters, and validation paths are relevant. It also tells you which tests should fail first, which is exactly the kind of operational intelligence that vibe coding usually loses.

In an AI workflow, Graphify is most valuable when paired with SDD. The spec defines intent. The graph defines system topology. TDD still validates behavior. Together they are a much stronger engineering discipline than prompt-only coding ever was.

## Two Lighter Options

Aider plus a strict conventions file works surprisingly well for solo work. The conventions act as a lightweight spec; you can still drive individual changes with normal TDD.

There are also harnesses that treat the test suite itself as the specification. The agent is not finished until every generated test passes. Pure TDD raised to system level. Feels extreme until you try it on something that cannot afford to be wrong.

## Cost and Overhead Reality Check

| Framework       | Token Efficiency / LLM Cost                          | Setup Overhead                                      | Maintenance Effort                                      | TDD Integration Cost                  |
|-----------------|------------------------------------------------------|-----------------------------------------------------|---------------------------------------------------------|---------------------------------------|
| **OpenSpec**    | Low - only active diffs are fed to the model         | Minimal (under 5 minutes)                           | Low - specs evolve with normal commits                  | Low (tests stay local)                |
| **GitHub SpecKit** | Moderate - refinement loops add some overhead     | Medium - needs team agreement on the Constitution   | Medium - reviews required at each gate                  | Medium (tests often written in Tasks) |
| **BMAD**        | Higher - multi-agent runs mean parallel model calls  | High - roles and handoff rules need defining        | High - someone still has to supervise the virtual team  | Medium-High (QA agent orchestration)  |
| **OpenGap**     | Moderate - automated verification on PRs             | Medium - needs solid upfront contracts              | Low/Automated - fits into normal CI                     | Low (contracts can feed tests)        |
| **Graphify**    | Lowest LLM cost - local AST work uses zero tokens    | Low - one CLI command to index                      | Low - incremental re-indexing via hooks                 | Low (improves TDD targeting)          |

## What I’m Actually Using

Vibe coding was a fun phase. Production code is not. The setup that keeps working for me is Graphify plus OpenSpec.

Graphify helps avoid wasted AI context. Instead of dumping a large repository into the prompt and hoping the model can infer the dependency graph, it points the agent at the relevant topology: which modules are connected, which contracts matter, and which downstream tests are likely to break. That reduces token usage substantially because the asks become dependency-aware instead of broad and fuzzy.

OpenSpec is the change-management layer. It helps move work through proposal, analysis, specification, and implementation without letting the model jump straight into code before the requirements are stabilized. In other words, Graphify answers the question, "What is connected to this change?" while OpenSpec answers, "What exactly are we changing, and how do we review it before implementation?"

That pairing is especially effective on active, messy systems: Graphify narrows the blast radius, OpenSpec keeps the change disciplined, and TDD still provides the execution-level correctness checks.

A concrete Claude workflow looks like this:

```text
# 1) Install OpenSpec
$ npm install -g @fission-ai/openspec

# 2) Initialize OpenSpec in your project
$ cd /path/to/your-project
$ openspec init

# 3) Install Graphify
$ uv tool install graphifyy

# 4) Install Graphify into Claude
$ graphify claude install

# 5) Inside Claude prompt build the dependency map for the repo
/graphify .

# 6) Ask the dependency question before proposing a change
/graphify query "Which modules are affected by the user auth/session flow?"

# 7) Start with an analysis phase in OpenSpec
/openspec analyze "Add refresh-token rotation"

# 8) Create the proposal and requirement spec
/openspec propose "Add refresh-token rotation"
/openspec spec "Refresh token lifecycle and expiry policy"

# 9) Review the spec before implementation
# Check assumptions, edge cases, non-goals, and acceptance criteria
# Make sure the model is solving the defined problem rather than improvising

# 10) Implement in small patches with TDD
/openspec implement "Refresh token lifecycle and expiry policy"
# Write failing tests, then patch the affected surface, then rerun the focused checks

# 11) Archive the completed change when it is validated
/openspec archive "Refresh token lifecycle and expiry policy"
```

In practice, the sequence is: install Graphify, map the dependency surface, analyze the change, define the spec, implement within the reviewed scope, and archive once validated. That ordering matters. It turns AI from creative improviser into bounded executor.

## Other projects

For other environments, the patterns still hold:

- Team or greenfield work: SpecKit. Let the Constitution and the gates handle the SDD layer; nest TDD inside implementation.
- High-stakes or genuinely large systems: OpenGap for the contract enforcement, BMAD when one agent is clearly not enough. Keep TDD as the unit-level truth serum.

None of these tools are magic. They just force a discipline most of us already knew and kept skipping: decide what "done" actually means before the model starts inventing it. Everything after that is just making sure the pieces hold when someone else has to live with them.
