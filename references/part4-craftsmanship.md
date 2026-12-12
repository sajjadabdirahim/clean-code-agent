# Part IV: Craftsmanship & Appendix (Chapters 28 to 37 + Debate)

Semantic, agent-actionable craftsmanship rules and trade-off calibration extracted from *Clean Code (2nd Edition)*.

## Chapter 28: Harm

- Do no harm to society (safety, privacy, ethical impact), to function (correctness), or to structure (maintainability).
- Protect the "softness" of software with comprehensive automated tests so future changes remain safe.

## Chapter 29: No Defect in Behavior or Structure

- Never ship code with known behavioral bugs or deliberate structural messes under the excuse of "we will clean it later" (later equals never).
- Treat programmers as stakeholders of the system's long-term maintainability.

## Chapter 30: Repeatable Proof

- Use structured programming, functional decomposition, and automated tests to produce repeatable, falsifiable evidence that code behaves as specified.
- Never rely on one-off manual checks when an automated test can lock in the proof permanently.

## Chapter 31: Small Cycles

- Integrate code frequently in small, verified increments rather than maintaining long-lived, diverging branches.
- Prefer feature toggles/abstraction branches over delayed merges to keep the main branch continuously buildable and deployable.
- Continuous Build: every push triggers a build and full test suite; a red build is a team-wide emergency, so never push on red.

## Chapter 32: Relentless Improvement

- Measure test quality beyond raw line coverage; use mutation testing thinking (ask: "if I flip this condition or delete this line, does a test fail?").
- Preserve semantic stability while continuously cleaning names, removing dead code, and refining structure.

## Chapter 33: Maintain High Productivity

- Fight viscosity: keep builds, test runs, and local feedback loops fast so doing the right thing is easier than hacking around it.
- Protect focus by avoiding unnecessary tooling friction and premature complexity.

## Chapter 34: Work as a Team

- Agree on one consistent style and engineering standard per repository and automate enforcement via linters/formatters.
- Favor collaborative workflows (pairing, thorough code reviews, shared ownership) over siloed hero coding.

## Chapter 35: Estimate Honestly and Fairly

- Separate accuracy from precision: communicate uncertainty honestly with ranges rather than false exact dates.
- Resist pressure to cut corners on testing or code cleanliness; cutting quality slows delivery down rather than speeding it up.

## Chapter 36: Respect for Fellow Programmers

- Write code with empathy for the next reader who lacks your current mental context.
- Critique code constructively, focusing on clarity, maintainability, and shared standards rather than ego.

## Chapter 37: Never Stop Learning

- Continuously practice core fundamentals (refactoring, TDD, design patterns) and evaluate new languages and AI tools critically rather than dogmatically.

## Appendix: The Clean Code Debate (Trade-Off Calibration)

Use this calibration from the Robert C. Martin vs. John Ousterhout debate to avoid dogmatic extremes:

- **Method Length:** Prefer small, single-purpose functions (Martin), but do not fragment a cohesive algorithm into shallow wrappers that force constant scrolling and create entanglement (Ousterhout).
- **Comments:** Eliminate comments that restate *what* the code does (Martin), but write concise comments when needed to capture high-level *why*, invariants, or non-obvious interface contracts that names alone cannot express (Ousterhout).
- **TDD:** Default to test-first or tight test-alongside cycles for business logic and algorithms, while allowing exploratory prototyping for ambiguous UI/research spikes before locking in tests and cleaning up.
