# Part II: Design (Chapters 18 to 22)

Semantic, agent-actionable design rules extracted chapter by chapter from *Clean Code (2nd Edition)*.

## Chapter 18: Simple Design

- Follow Kent Beck's four rules of Simple Design in priority order:
  1. **Covered by Tests:** The system runs all tests and is verifiable.
  2. **Minimize Duplication:** Eliminate essential duplication of logic and knowledge.
  3. **Maximize Expression:** Clearly communicate developer intent through names, structure, and small units.
  4. **Minimal Elements (YAGNI):** Ask "What if we are not going to need it?" and omit speculative abstractions unless growth is concrete.

## Chapter 19: The SOLID Principles

- **SRP (Single Responsibility Principle):** A module should be responsible to one, and only one, actor/stakeholder group so changes for one actor do not break another.
- **OCP (Open-Closed Principle):** Design modules so new behavior can be added by extension (new classes/plug-ins) rather than modifying stable existing code.
- **LSP (Liskov Substitution Principle):** Subtypes must honor the behavioral contract of their base types without surprising callers or requiring type-checking hacks.
- **ISP (Interface Segregation Principle):** Split fat interfaces into small, role-specific interfaces so clients do not depend on methods they do not use.
- **DIP (Dependency Inversion Principle):** High-level policy must not depend on low-level details; both should depend on abstractions, and abstractions should not depend on details.

## Chapter 20: Component Principles

- Apply **Component Cohesion** rules when grouping classes into deployable packages/modules:
  - **REP (Reuse/Release Equivalence):** Group classes that are released and versioned together.
  - **CCP (Common Closure):** Group classes that change for the same reasons at the same times.
  - **CRP (Common Reuse):** Do not force users of a component to depend on things they do not need.
- Apply **Component Coupling** rules to govern dependencies between components:
  - **ADP (Acyclic Dependencies):** Eliminate dependency cycles between components.
  - **SDP (Stable Dependencies):** Depend in the direction of stability (volatile components depend on stable ones).
  - **SAP (Stable Abstractions):** Stable components should be abstract enough to extend without modification.

## Chapter 21: Continuous Design

- Treat software design as a continuous, incremental activity rather than a one-time upfront phase.
- Re-evaluate boundaries, names, and abstractions as requirements evolve; refactor early before design debt compounds.
- Make small, reversible design adjustments backed by automated tests so the codebase stays adaptable.

## Chapter 22: Concurrency

- Separate concurrency-management code from core business logic.
- Limit access to shared mutable data; prefer immutable data structures and defensive copies.
- Keep synchronized/locked sections as small as possible and avoid calling external code while holding locks.
- Know the thread-safety guarantees of standard library classes (for example, never share non-thread-safe formatters or parsers across threads).
- Design for clean shutdown, test under contention, and avoid naive thread-spawning assumptions when reproducing race conditions.
