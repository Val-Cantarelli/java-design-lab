# Java Design Lab

This repository is dedicated to practicing Object-Oriented Design, design patterns, and architectural patterns in Java.

## Goals

- Model real-ish domains using OO (filesystems, pricing, booking workflow, connection pool, etc.).
- Recognise which design patterns naturally fit each problem (Strategy, State, Composite, Observer, Factory, etc.).
- Practice simple architectural patterns (layered architecture, ports & adapters / hexagonal).
- Keep code as simple as possible while still having a clean design.

## Structure

Each subfolder focuses on a single domain/problem:

- `filesystem/` – directory/file modelling, tree structure, Composite pattern, etc.
- `pricing/` – cart and discount rules (Strategy, Composite/Decorator).
- `booking/` – booking lifecycle and state transitions (State pattern, domain services).
- `connectionpool/` – resource management and pooling (Object Pool, Factory).

Each domain contains:

- `DESIGN.md` – problem description, domain model, responsibilities, and the patterns I *think* I'm using.
- `src/main/java/...` – Java implementation of the design.

## Workflow

1. Design first in `DESIGN.md` (plain language, classes, responsibilities, etc).
2. Refine;
3. Implement the solution in Java.
5. (optional) Add unit tests to validate behaviour

The goal is not to use as many patterns as possible, but to choose them intentionally when they help, and to keep things simple when they don’t.
