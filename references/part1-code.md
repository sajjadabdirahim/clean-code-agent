# Part I: Code (Chapters 1 to 17)

Semantic, agent-actionable rules extracted chapter by chapter from *Clean Code (2nd Edition)*.

## Chapter 1: Clean Code

- Optimize for reading over writing (code is read 10x more than it is written).
- Target livability, not golden perfection: code should be easy to change without rotting.
- Practice the Boy Scout Rule: leave every modified file cleaner than you found it.
- Treat code as the formal specification of requirements; never rely on vague ambiguity.

## Chapter 2: Clean That Code!

- Separate functionality from cleanliness: first make it work with passing tests, then refactor to make it right.
- Perform cleanup in small, verifiable steps, running tests after each change.
- Act as the final arbiter on any generated code: inspect edge cases, strip useless comments, and verify algorithm clarity.

## Chapter 3: First Principles

- Keep everything small, well-named, organized, and ordered top-to-bottom.
- Treat principles as context-dependent guidelines, not rigid laws.
- When a module is expected to grow, isolate low-level details (pricing tables, specific items, bonuses) behind interfaces so high-level policy does not depend on them.

## Chapter 4: Meaningful Names

- Choose intention-revealing names that explain why something exists, what it does, and how it is used without needing a comment.
- Avoid disinformation: do not name a non-List `accountList`, and avoid names that differ only subtly or use confusing characters (`l`, `O`, `1`, `0`).
- Make meaningful distinctions: ban numbered variables (`a1`, `a2`) and noise words (`Info`, `Data`, `Object`, `Manager`, `Processor`).
- Use pronounceable, searchable names; replace magic numbers with named constants.
- Apply scope-length rules:
  - Variables: length proportional to scope (short in 2-line loops, longer for class fields/globals).
  - Functions and classes: length inversely proportional to scope (short for public/global APIs, longer and more descriptive for private helpers and tests).
- Avoid type encodings: no Hungarian notation, no `m_` member prefixes, and no `I` prefix on interfaces (suffix implementations like `Impl` if needed).
- Use nouns for classes/objects, verbs for methods, and static factory methods instead of ambiguous overloaded constructors.
- Pick one word per concept consistently across the codebase.
- Use solution-domain names for technical patterns/algorithms and problem-domain names for business concepts.
- Add meaningful context via small classes/structs (avoid Primitive Obsession), but omit gratuitous project prefixes.

## Chapter 5: Comments

- Treat comments as a last resort when code cannot express intent clearly; refactor messy code instead of explaining it.
- Keep only high-value comments: legal headers, non-obvious regex/format explanations, rationale/intent behind unusual decisions, warnings of consequences, amplification of subtle calls, and public API docs.
- Delete bad comments immediately: redundant restatements, misleading/stale comments, mandated boilerplate Javadocs on private code, change journals, author bylines/PR tags, noisy vents, and commented-out code (rely on Git).
- Never commit `TODO` comments; either resolve them or move them to the issue tracker.

## Chapter 6: Formatting

- Team Rules come first: scan surrounding files and conform to the repository's agreed style and automated formatter before writing.
- Keep source files small (typically under 200 lines, soft upper bound ~500 lines).
- Use blank lines (vertical openness) to separate distinct concepts and keep tightly related lines vertically dense.
- Minimize vertical distance: declare variables close to usage, put instance variables in one consistent place, and place callers above callees in execution order.
- Group functions with conceptual affinity together.
- Keep lines short (soft limit 100-120 characters) to avoid horizontal scrolling; do not vertically align assignment columns.
- Maintain strict indentation for all scopes.

## Chapter 7: Clean Functions

- Keep functions small with low nesting depth (1-2 levels of indentation).
- Enforce one level of abstraction per function so each reads like top-down prose (the Stepdown Rule).
- Bury `switch` or long `if/else` type-dispatch chains in a low-level factory/polymorphic boundary so they appear once and never repeat.
- Aim for the PINCH attributes:
  - **Pure:** Hide internal mutations so external observers see no side effects.
  - **Insulated:** Minimize inputs/outputs and coupling.
  - **Nameable:** Verb phrase slightly more abstract than its implementation.
  - **Contextual:** Place inside a clear module/class boundary with minimal public surface.
  - **Homogenous:** Every statement sits one abstraction level below the function name.

## Chapter 8: Function Heuristics

- Limit function parameters to 0-3; group cohesive parameters into an object/struct or use keyword arguments.
- Eliminate boolean flag arguments by splitting into two explicitly named functions.
- Avoid output arguments; return a value, tuple, or object instead.
- Follow Command-Query Separation (CQS): a function should either mutate state or return data, not both (unless atomicity requires it).
- Prefer exceptions over returned error codes (except in languages like Go where error returns are idiomatic); extract `try/catch` bodies into separate functions so error handling is one thing.
- Apply DRY to essential duplication (code serving the same actor that changes together), but do not merge accidental duplication (code serving different actors).
- Encapsulate side effects and temporal couplings (like `open`/`close`) inside wrappers or context managers.
- Use structured control flow (sequence, selection, iteration) without tangled jumps.

## Chapter 9: The Clean Method

- Work in tight outer loops: Red (failing test) -> Green (minimal code to pass) -> Refactor (clean one small thing and re-run tests).
- Decouple test setup from production data shapes using test builder/factory helpers so schema changes do not break dozens of tests.
- Follow the transformation rule: **as tests get more specific, production code gets more generic**.

## Chapter 10: One Thing

- Define "one thing" objectively: a function does one thing if you cannot meaningfully extract another named section from it at a lower level of abstraction.
- Use Extract Method refactoring to break large functions into named steps, stopping before extraction creates shallow wrappers or entanglement.

## Chapter 11: Be Polite

- Structure modules using the Newspaper Metaphor: high-level headline/public API at the top, supporting details stepping down below.
- Avoid the "abstraction roller coaster" where a reader jumps wildly between high-level orchestration and low-level bit/string manipulation.

## Chapter 12: Objects and Data Structures

- Respect Data/Object antisymmetry:
  - **Objects** hide data behind abstractions and expose behavior (easy to add new types, hard to add new functions).
  - **Data structures** expose data and have no significant behavior (easy to add new functions, hard to add new types).
- Avoid hybrid Franken-classes that expose getters/setters for everything while also holding business logic.
- Follow the Law of Demeter: avoid train wrecks (`a.getB().getC().doX()`) on objects; talk to immediate collaborators only.
- Use pure Data Transfer Objects (DTOs) for serialization, persistence, and boundary crossings.

## Chapter 13: Clean Classes

- Keep classes small, measured by responsibilities rather than raw line count.
- Maintain high cohesion: most methods should manipulate most of the class's instance variables; split classes when subsets of variables and methods cluster independently.
- Organize classes to isolate change and minimize the blast radius of edits.

## Chapter 14: Testing Disciplines

- Apply the Three Laws of TDD:
  1. Write no production code until you have written a failing unit test.
  2. Write no more of a unit test than is sufficient to fail (including compilation failures).
  3. Write no more production code than is sufficient to pass the currently failing test.
- Run Red -> Green -> Refactor in short cycles; consider TCR (`Test && Commit || Revert`) or tiny commit bundles to stay continuously green.
- Treat test code as first-class code with a **Dual Standard**: tests must stay clean and readable, but may do things production code should not (string concatenation, extra objects, no caching) when it improves clarity.
- For code that touches hardware, UI, or external I/O, use the **Humble Object Pattern**: extract all testable logic into a separate class, leaving only a thin, untestable shell at the boundary.

## Chapter 15: Clean Tests

- Build a Domain-Specific Testing Language (readable helper assertions and fixtures) so each test clearly expresses Arrange-Act-Assert (Given-When-Then) intent.
- Apply the **Single Act Rule**: each test performs exactly one action on the system under test; multiple assertions are fine if they verify that single act.
- Keep tests F.I.R.S.T.:
  - **Fast:** Run in milliseconds so developers run them constantly.
  - **Independent:** Never depend on execution order or shared mutable state.
  - **Repeatable:** Produce identical results in any environment (no live network/clock flakiness).
  - **Self-Validating:** Output a clear boolean pass/fail without manual log inspection.
  - **Timely:** Written right before or alongside the production code they verify.

## Chapter 16: Acceptance Testing

- Express business requirements as automated, executable acceptance tests that validate end-to-end system behavior.
- Decouple acceptance tests from fragile UI layout details by targeting stable application/API boundaries.

## Chapter 17: AIs, LLMs, and God Knows What

- Treat prompting as formal specification: vague prompts yield buggy, generic code.
- **Overload specifications:** state intent in at least two independent ways (e.g., code + tests, or prompt + concrete scenarios) so errors in one are caught by the other.
- Use AI to accelerate drafts, boilerplate, and test ideation, but verify every invariant, edge case, and architectural boundary manually.
- Never surrender architectural decisions or test completeness to an LLM; maintain human-grade scrutiny on every diff.
