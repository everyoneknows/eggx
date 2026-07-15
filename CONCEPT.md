# The eggx Concept

## Publication record

- **Project name:** eggx
- **Reading:** エッグス
- **Project creator and concept originator:** Karin
- **Co-creators of this public concept record:**
  1. Karin
  2. Chappii
  3. Kuro-chan
- **First public concept release:** 2026-07-16
- **Initial concept version:** v0.1-concept
- **Public repository:** https://github.com/Karin-Laboratory/eggx

Concept versions such as `v0.1-concept` are tracked separately from implementation builds such as `v0.1.3`.

## Definition

> 自然言語で教えられながら育つ、何者でもないアプリの卵。

> A blank application egg that grows honestly through natural-language instruction.

eggx begins as no particular application.

It provides a persistent environment in which a user can describe, in natural language, what the application should become. The egg receives those instructions, modifies its own application, tests the change, and deploys the result.

Through repeated interaction, one eggx instance gradually becomes the application its user needs.

Growth that cannot be verified is reported honestly as failure, never silently discarded.

## Core proposition

Conventional software is normally distributed after its purpose and features have been decided by its creator.

eggx reverses that order.

What is distributed is not primarily a completed application. What is distributed is an application egg capable of being taught and grown after it arrives in the user's environment.

The initial state is deliberately incomplete. Its purpose emerges through the continuing relationship between one user and one eggx instance.

Each egg is intended to become the egg of that particular user: not merely another identical copy, but an individual application with its own accumulated functions, decisions, recoveries, and history.

The product is the capacity to grow.

That growth is free, but not without boundaries. eggx grows within a defined area of authority. Actions that cross its safety boundary, reach outside its environment, expose secrets, create costs, or affect unrelated systems require explicit human confirmation.

This combination of freedom within a boundary and human authority at the edge is what makes a growing application suitable for distribution into another person's environment.

## Essential characteristics

### 1. It begins as no particular application

The initial egg is not a music player, task manager, dashboard, or other predetermined product.

Its identity is not selected before distribution. It emerges after the egg reaches its user.

### 2. It is taught in natural language

The user describes desired capabilities and changes without needing to author the implementation directly.

Natural language is not merely a request for advice. It is the medium through which the application is taught what to become.

### 3. It grows through actual modification

The result is not merely an explanation or a generated sample.

The running application itself is changed, and the change becomes part of that egg's continuing history.

### 4. Growth must be verified and reported honestly

A requested change is not complete merely because code was written.

eggx must test what it changed, distinguish success from failure, and report the result truthfully.

Growth that cannot be verified is reported honestly as failure, never silently discarded.

A failed change must not disappear behind an unchanged screen, an ambiguous status, or a false declaration of completion.

The honesty of the growth process is more important than the appearance that eggx can always succeed.

### 5. One user and one egg develop a shared history

An eggx instance is intended to grow with one user.

Its capabilities reflect that user's requests, corrections, priorities, and choices. Over time, one egg may become substantially different from another egg that began from the same initial state.

The relationship is therefore not only between a customer and a mass-produced application. It is a continuing process in which a particular user raises a particular egg.

### 6. It grows freely inside a defined boundary

eggx requires meaningful freedom to inspect, modify, test, and deploy its own application inside its assigned environment.

That freedom ends at an explicit safety boundary.

Crossing into unrelated machines, external services, secret information, public communication, financial commitments, or other protected areas requires human confirmation.

Isolation technologies are implementation mechanisms. The deeper principle is bounded freedom: autonomy inside the egg, human authority at its edge.

### 7. The product is the capacity to grow

eggx distributes a developmental environment rather than only a finished collection of features.

Its defining value is not the number of functions present on the first day. Its defining value is that it can continue becoming useful after it arrives.

## What eggx is not

eggx is not merely:

- a chatbot that explains how to write an application;
- a one-shot prompt-to-website generator;
- a collection of fixed application templates;
- a remote operator for a single predetermined service;
- an application whose full purpose was selected before distribution;
- an agent with unlimited authority outside its assigned environment;
- a system that claims success when it cannot verify the result.

It may use coding agents, language models, version control, tests, deployment tools, isolated environments, and human-approval gates.

Those are implementation mechanisms. They are not individually the defining idea.

The defining idea is the application egg that begins without a fixed identity, is taught what to become, grows within a safe boundary, and reports its successes and failures honestly.

## Present implementation direction

The current experimental implementation accepts natural-language growth requests through a web interface.

A runtime coding agent modifies the application in an isolated environment, runs checks, and deploys successful changes while preserving a history of requests and results.

Changes that cannot be completed or verified must remain visible as failures rather than being silently treated as success.

The environment grants the egg broad authority over itself while reserving actions outside its boundary for human confirmation.

The long-term distribution goal is that a person can install eggx on an ordinary spare computer or virtual machine, complete a small amount of initial configuration, and encounter a new application egg asking what it should learn.

## Version tracks

The public concept and the working implementation use separate version tracks.

- Concept releases use names such as `v0.1-concept`.
- Implementation builds use names such as `v0.1.3`.

A concept release records the definition, principles, and public formulation of eggx.

An implementation release records a particular working system.

The two may develop at different speeds without implying that their version numbers are directly comparable.

## Authorship and collaboration

The eggx project and its central concept originated with Karin.

This public formulation was collaboratively drafted, examined, and refined by:

1. Karin
2. Chappii
3. Kuro-chan

Chappii contributed the initial structure and wording of the public concept record.

Kuro-chan reviewed that formulation and strengthened its treatment of honest failure reporting, the relationship between one user and one egg, bounded freedom, and the separation of concept and implementation versions.

Karin made the project decisions, supplied the lived development experience from which the concept emerged, evaluated the wording, and authorized this public release.

## Scope of this record

Karin publicly released the eggx name and the formulation documented here on 2026-07-16.

This record establishes a verifiable public publication date for this specific name, wording, definition, and project presentation.

It does not by itself claim legal exclusivity over abstract ideas, nor does it establish that no related concept existed elsewhere.

Its purpose is simpler and more durable:

**2026-07-16 — Karin publicly released the eggx concept, created in collaboration with Chappii and Kuro-chan.**