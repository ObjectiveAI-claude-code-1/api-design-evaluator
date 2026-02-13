# API Design Evaluator Tasks

The api-design-evaluator function evaluates the foundational quality of an API's design through three interconnected dimensions: **intuitiveness**, **consistency**, and **ergonomics**. Each dimension is assessed through a dedicated task that examines multiple sub-qualities and synthesizes them into an overall judgment. The tasks are context-sensitive, modulating their evaluation based on team experience, project type, language ecosystem, timeline, team size, and quality focus.

---

## Task 1: Evaluate Intuitiveness (Principle of Least Astonishment)

**Purpose:** Assess whether the API follows the Principle of Least Astonishment — whether a developer with relevant background can correctly predict how the API works without constantly consulting documentation.

**Evaluation Focus:**

This task evaluates whether the API **makes developers feel competent** by rewarding correct guesses and minimizing cognitive distance between intention and invocation. It examines:

1. **Method Name Accuracy**: Do method names accurately describe their behavior? This includes:
   - Verb accuracy (does `get` actually get? does `create` actually create?)
   - Side-effect transparency (do names signal mutation vs. purity?)
   - Scope honesty (does `deleteAll` really delete all? does `find` return one or many?)

2. **Parameter Order Conventions**: Does parameter ordering follow ecosystem conventions?
   - Can a developer guess the order without looking it up?
   - Does the API follow the ecosystem's norms (e.g., callbacks last in Node.js, options objects after required parameters)?
   - Are related parameters adjacent? Are required parameters first?

3. **Return Type Predictability**: Are return types consistent and predictable?
   - Does the same method always return the same type?
   - Are absent values handled consistently (null vs. undefined vs. empty vs. Optional)?
   - Do errors come back through a consistent channel (exceptions vs. error codes vs. Result types)?

4. **Domain & Ecosystem Vocabulary**: Does the API use established terminology?
   - Does it use the established vocabulary of its problem domain?
   - Does it use terminology consistent with its language ecosystem?
   - Does it avoid invented jargon when standard terms exist?

5. **Guessability Without Documentation**: The ultimate test — can a developer with relevant background correctly guess how to use an API feature without consulting documentation?
   - Can IDE autocomplete guide a developer toward the right method?
   - Once a developer learns one part of the API, can they predict how other parts work?
   - When a developer guesses wrong, do error messages point toward the right answer?

**Context Sensitivity:**
- For **junior teams**: Weight clarity and explicit naming heavily. Junior developers have smaller vocabularies of ecosystem conventions.
- For **senior teams**: Balance clarity with expressiveness. Senior developers can handle more subtle conventions if they're ecosystem-idiomatic.
- For **different ecosystems**: Calibrate against ecosystem norms (Ruby's `!` for mutation, JavaScript's async conventions, Rust's ownership patterns, Python's duck typing, etc.).

**Output:** A scalar score from 0.0 (astonishing, surprising, unintuitive) to 1.0 (perfectly predictable, follows Principle of Least Astonishment).

---

## Task 2: Evaluate Consistency (Internal Coherence & Trust)

**Purpose:** Assess whether the API demonstrates internal consistency — whether patterns established in one part of the API are honored throughout, allowing developers to reliably extrapolate from one part to another.

**Evaluation Focus:**

This task evaluates the API's **pattern integrity** — the discipline to establish conventions and honor them uniformly. Consistency has multiplicative value because it enables pattern recognition, while inconsistency has multiplicative cost because it undermines the developer's mental model. It examines:

1. **Uniform Naming Patterns**: Are naming conventions applied consistently?
   - Is the same action always named with the same verb (get/fetch/retrieve — pick one)?
   - Are entities named consistently across modules?
   - Is grammatical structure uniform (verb-noun vs. noun-verb)?
   - Is casing (camelCase, snake_case, PascalCase) applied uniformly?
   - If abbreviations are used, are they consistent (`config` everywhere or `configuration` everywhere)?

2. **Uniform Async Mechanisms**: Do all async operations use the same pattern?
   - Do all async operations use callbacks, Promises, async/await, event emitters, or some other mechanism consistently?
   - If multiple mechanisms are used, is there a clear boundary (e.g., different mechanisms for different categories)?
   - Does the async mechanism match ecosystem conventions?

3. **Uniform Error Handling**: Is error handling consistent across the API surface?
   - Are all errors returned through the same mechanism (exceptions, Result types, error callbacks, error codes)?
   - Are errors equally descriptive across the API?
   - Does the API consistently distinguish recoverable from unrecoverable errors?
   - Are edge cases (null inputs, empty collections, boundary conditions) handled uniformly?

4. **Similar Operations Having Similar Signatures**: Do conceptually similar operations have structurally similar signatures?
   - If `createUser(name, email, options)` takes positional arguments plus options, does `createProject` follow the same pattern?
   - Are similar arguments in the same position across similar methods?
   - Are optional parameters handled the same way across similar methods?

5. **Patterns Established and Honored**: Does the API demonstrate pattern integrity?
   - Once a pattern is established (e.g., all collection methods return iterators), is it honored throughout?
   - Are there unexplained exceptions to established patterns?
   - When exceptions to patterns exist, are they clearly documented and obviously motivated?

**Context Sensitivity:**
- For **junior teams**: Consistency is CRITICAL. Junior developers are still building mental models, and inconsistencies derail learning.
- For **senior teams**: Consistency remains important, but seniors can handle justified exceptions if clearly documented.
- For **production systems**: Consistency in error handling and async patterns is paramount for reliability.
- For **large teams**: Self-documenting consistency is essential; patterns requiring "tribal knowledge" are liabilities.

**Output:** A scalar score from 0.0 (inconsistent, unpredictable patterns) to 1.0 (perfectly consistent, reliable pattern integrity).

---

## Task 3: Evaluate Ergonomics (Making Common Cases Easy)

**Purpose:** Assess whether the API demonstrates good ergonomics — whether the difficulty of using the API is proportional to the complexity of what the developer is trying to do. Simple things should be simple, common things should be easy, complex things should be possible.

**Evaluation Focus:**

This task evaluates the **ceremony-to-substance ratio** and whether the API respects the developer's time. Good ergonomics means progressive disclosure: the surface API is simple, but depth is available when needed. It examines:

1. **Minimal and Clear Hello-World**: How easy is the first encounter?
   - How many lines to achieve the simplest useful result?
   - How much import/setup overhead is required before the first meaningful call?
   - Can a developer read the hello-world and understand what's happening without comments?
   - Does the hello-world demonstrate the API's core value proposition?

2. **Minimal Boilerplate for Common Operations**: How much ceremony is required for everyday use?
   - What is the ceremony-to-substance ratio? (How much code is meaningful logic vs. required scaffolding?)
   - Are developers forced to copy-paste the same patterns repeatedly?
   - Do sensible defaults eliminate configuration for common cases?

3. **Safe and Sensible Defaults**: Are defaults well-chosen?
   - Do defaults avoid dangerous behaviors (e.g., no default `*` CORS, no default auto-commit of transactions)?
   - Do defaults match the most common use case?
   - Are defaults documented and discoverable?
   - Can defaults be changed when needed without fighting the API?

4. **Progressive Disclosure**: Is complexity revealed gradually?
   - Is the primary API surface appropriately small and approachable?
   - Are advanced features accessible when needed but not forced on beginners?
   - Does the API reward incremental learning, or does it require understanding everything before anything works?
   - When the API's abstractions don't fit, can developers drop down to lower levels ("escape hatches")?

5. **Overall Ceremony-to-Substance Assessment**: Taken holistically, does the API respect the developer's time?
   - For any given task, what fraction of the code is substance (solves the developer's problem) vs. ceremony (satisfies the API's requirements)?
   - Does the API feel like a force multiplier or a tax on productivity?

**Context Sensitivity:**
- For **prototypes and rapid iteration**: Emphasize quick-start speed, aggressive defaults, and minimal hello-world. Speed to first working code is paramount.
- For **production systems**: Tolerate more verbosity if it buys explicitness and safety. Explicit is better than implicit when reliability matters.
- For **different ecosystems**: 
  - JavaScript values concise, chainable, ergonomic APIs
  - Rust values explicitness and zero-cost abstractions
  - Python values readability and "one obvious way"
  - Go values simplicity and minimal abstraction
- For **tight timelines**: Weight hello-world simplicity and documentation quality heavily.
- For **long-term projects**: Weight the qualities that matter over time (consistency, predictability) over short-term convenience.

**Output:** A scalar score from 0.0 (high ceremony, poor ergonomics, hostile to productivity) to 1.0 (excellent ergonomics, respects developer's time, progressive disclosure).

---

## Synthesis and Scoring Philosophy

The three tasks produce three scalar scores corresponding to the three dimensions of API quality. These scores must be synthesized into a single overall score from 0.0 to 1.0.

The synthesis should recognize that:
- **Consistency enables intuitiveness at scale.** When an API is consistent, learning one part teaches you the rest.
- **Ergonomics without consistency is dangerous.** Convenience methods added haphazardly destroy long-term predictability.
- **Intuitiveness without ergonomics is incomplete.** Understanding what to do is necessary but not sufficient; it should also be easy.

The overall score represents the answer to the question: **Does this API, taken as a whole, respect the developer's time, intelligence, and cognitive limitations?**

Score interpretation:
- **0.0 - 0.2**: Actively hostile to developers. Inconsistent, surprising, verbose. Documentation cannot save it.
- **0.2 - 0.4**: Significant design problems creating ongoing friction. Patterns frequently violated.
- **0.4 - 0.6**: Functional but mediocre. Some conventions followed, but missed opportunities for consistency or elegance.
- **0.6 - 0.8**: Well-designed. Conventions followed consistently, common operations reasonably easy, mental models hold up.
- **0.8 - 1.0**: A pleasure to use. Consistent, intuitive, ergonomic. Developers reach for it by choice.
