# Part III: Architecture (Chapters 23 to 27)

Semantic, agent-actionable architecture rules extracted chapter by chapter from *Clean Code (2nd Edition)*.

## Chapter 23: The Two Values of Software

- Balance both values of software:
  - **Behavior:** Making the machine do what stakeholders want today.
  - **Structure (Softness):** Keeping the system easy and cheap to change tomorrow.
- Prioritize preserving structural softness; a system that works today but cannot be changed will die, whereas a clean structure can always be fixed.
- Keep architectural options open by deferring low-level technology commitments (database, web framework, vendor SDK) as long as possible.

## Chapter 24: Independence

- Structure architecture to support four dimensions of independence:
  - **Use Cases:** System intent should be obvious from top-level structure ("screaming architecture").
  - **Operation:** Support operational scaling and runtime topology without rewriting core domain logic.
  - **Development:** Partition components so multiple developers or teams can work without stepping on each other.
  - **Deployment:** Enable independent compilation, packaging, and deployment of high-level policy and low-level details.

## Chapter 25: Architectural Boundaries

- Draw architectural boundaries between things that matter (business rules) and things that do not (I/O, UI, databases, frameworks).
- Use a **Plug-in Architecture**: low-level detail modules plug into high-level policy modules via interfaces, never the reverse.
- Only pay for full physical boundaries (services, separate binaries) when warranted; start with clean source-level boundaries that can be split later.

## Chapter 26: Clean Boundaries

- Wrap third-party libraries, IoT/hardware SDKs, and external APIs behind thin, domain-specific adapter interfaces.
- Keep UI and presentation logic strictly separated from application use cases so UI changes never corrupt business rules.
- Write learning tests for third-party boundaries to verify assumptions and catch breaking upgrades safely.

## Chapter 27: The Clean Architecture

- Enforce **The Dependency Rule**: source-code dependencies must point strictly inward, from outer detail layers toward inner policy layers.
- Layer responsibilities from innermost to outermost:
  1. **Entities:** Enterprise-wide, framework-free core business rules and data structures.
  2. **Use Cases (Interactors):** Application-specific business rules orchestrating entities.
  3. **Interface Adapters:** Controllers, presenters, gateways, and DTO mappers translating data between use cases and external formats.
  4. **Frameworks and Drivers:** Databases, web servers, UI frameworks, and external devices.
- Pass simple, flat data structures across boundaries; never leak database ORM entities or framework request objects into inner domain layers.
