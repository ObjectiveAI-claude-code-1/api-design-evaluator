# API Design Evaluator: An Essay on Measuring the Foundational Quality of an API

## Introduction

An API is a promise. It is a contract between a library's creator and every developer who will ever encounter it — a declaration that says: *"This is how you talk to me, and this is what I will do in return."* The quality of that promise determines everything downstream: how quickly a team can ship, how many bugs will be written, how many Stack Overflow questions will be asked, how much joy or frustration will accumulate in the daily lives of the developers who depend on it.

The **api-design-evaluator** function exists to measure the foundational quality of an API's design through three interconnected lenses: **intuitiveness**, **consistency**, and **ergonomics**. These are not aesthetic preferences. They are structural properties that determine whether an API will be a force multiplier or a tax on every team that adopts it. This function takes a candidate library — described through text, images, audio, video, or multimodal composites — along with project context, and returns a single scalar score from 0.0 to 1.0 representing the overall quality of the API's design and usability.

This essay explores the philosophy, mechanics, and nuances of each evaluation dimension, the role of context sensitivity, and the deeper values that must guide the function's judgment.

---

## The Nature of API Quality

Before we dissect the individual dimensions, we must confront a foundational question: what makes an API "good"?

The answer is deceptively simple: **a good API makes the developer feel competent.** It rewards correct guesses. It punishes nothing that wasn't genuinely wrong. It teaches through structure rather than through documentation. A developer encountering a well-designed API for the first time should experience a sensation of *recognition* — not because they've seen this exact API before, but because the API speaks the shared language of its ecosystem, its domain, and of good design itself.

A bad API, by contrast, makes the developer feel stupid. It creates traps. It demands memorization where it should offer patterns. It surprises where it should confirm. Every moment spent deciphering a poorly designed API is a moment stolen from the actual problem the developer is trying to solve.

The api-design-evaluator function must internalize this fundamental truth: API quality is not about cleverness, feature richness, or theoretical elegance. It is about the lived experience of the developer who must use it under time pressure, with incomplete understanding, in a codebase that is already complex enough.

---

## Dimension 1: Intuitiveness (The Principle of Least Astonishment)

### What Intuitiveness Means

The Principle of Least Astonishment (POLA) is the single most important design principle in API design. It states: *a component of a system should behave in a way that most users will expect it to behave.* In API terms: when a developer guesses how something works, they should be right.

Intuitiveness is not about making an API "easy" — some domains are inherently complex, and an API that hides necessary complexity is dishonest, not intuitive. Rather, intuitiveness means that the **mapping between what a developer expects and what actually happens** is as tight as possible. The cognitive distance between intention and invocation should be minimal.

### The Sub-Qualities of Intuitiveness

#### Method Names as Accurate Descriptions of Behavior

The most fundamental unit of an API is the method name. A method name is a micro-contract: it promises a behavior. When `array.sort()` sorts in-place and returns the array, but `sorted(array)` returns a new sorted array, the ecosystem has established a convention about naming and mutation. An API that names a mutating method with a pure-sounding name (or vice versa) has broken the developer's trust at the most atomic level.

The evaluator must assess: *Do method names accurately describe their behavior?* This means checking for:

- **Verb accuracy**: Does `get` actually get? Does `create` actually create? Does `update` update or does it replace?
- **Side-effect transparency**: Do names signal mutation? Do names signal purity? A method called `validate` that also modifies the input is a betrayal.
- **Scope honesty**: Does `deleteAll` really delete all? Does `find` return one or many? Does `save` persist immediately or queue?

The evaluator must be sensitive to the fact that naming accuracy is relative to the ecosystem. In Ruby, `sort!` signals mutation. In JavaScript, `splice` mutates while `slice` does not — and developers are expected to know this. The evaluator must calibrate against what a "reasonably experienced developer in this ecosystem" would expect.

#### Parameter Order Following Ecosystem Conventions

Parameter order is a form of muscle memory. When an ecosystem has established that callbacks come last (Node.js), or that options objects follow required parameters (most modern APIs), or that the target comes before the source (many C-style APIs), breaking these conventions creates friction that compounds with every call site.

The evaluator must assess whether parameter ordering follows established patterns. This includes:

- **Positional predictability**: Can a developer guess the order without looking it up?
- **Convention adherence**: Does the API follow the ecosystem's norms for parameter ordering?
- **Logical grouping**: Are related parameters adjacent? Are required parameters first?

#### Return Type Consistency and Predictability

Few things erode developer confidence faster than unpredictable return types. When a method sometimes returns an object and sometimes returns null, or sometimes returns a promise and sometimes returns synchronously, the developer must add defensive code at every call site. This is a design failure, not a feature.

The evaluator must assess:

- **Return type stability**: Does the same method always return the same type?
- **Null/undefined discipline**: Are absent values handled consistently (null vs. undefined vs. empty vs. Optional)?
- **Error channel consistency**: Do errors come back as exceptions, error codes, Result types, or callbacks? Is this consistent?

#### Use of Established Domain and Ecosystem Vocabulary

Every domain has a lexicon. In HTTP, we speak of "requests," "responses," "headers," and "status codes." In databases, we speak of "queries," "transactions," "migrations," and "schemas." An API that invents its own vocabulary when perfectly good words already exist is forcing developers to maintain a mental translation layer.

The evaluator must assess whether the API uses the right words — the words that developers in this domain already know. This includes:

- **Domain fidelity**: Does the API use the established vocabulary of its problem domain?
- **Ecosystem alignment**: Does the API use terminology consistent with its language ecosystem?
- **Jargon discipline**: Does the API avoid invented terminology when standard terms exist?

#### Guessability Without Documentation

The ultimate test of intuitiveness is the "guess test": can a developer with relevant background correctly guess how to use an API feature without consulting documentation? This is not about zero-documentation usability — documentation is essential. It is about whether the API's structure is learnable through exploration.

This quality encompasses all the above sub-qualities and adds:

- **Discoverability**: Can IDE autocomplete guide a developer toward the right method?
- **Pattern recognition**: Once a developer learns one part of the API, can they predict how other parts work?
- **Error message guidance**: When a developer guesses wrong, do error messages point toward the right answer?

---

## Dimension 2: Consistency (Internal Coherence & Trust)

### What Consistency Means

If intuitiveness is about the first encounter, consistency is about the long relationship. Consistency means that once a developer learns how one part of the API works, they can *reliably extrapolate* to other parts. Consistency builds trust; inconsistency erodes it.

Consistency is perhaps the most underappreciated quality in API design. An API can be somewhat unintuitive in its conventions but still be excellent if those conventions are perfectly consistent — because developers can learn arbitrary conventions quickly if they're applied uniformly. But an API that is sometimes intuitive and sometimes surprising, sometimes follows one pattern and sometimes another, is worse than one that is consistently unconventional.

This is because **inconsistency has a multiplicative cost.** Every inconsistency forces the developer to remember not just the rule, but also the exceptions. Exceptions don't add linearly to cognitive load — they undermine the entire pattern-recognition system that developers rely on to work efficiently.

### The Sub-Qualities of Consistency

#### Uniform Naming Patterns Across the API

Naming consistency means that the same semantic operation always uses the same word, the same grammatical structure, and the same casing convention. If one module uses `getUser()` and another uses `fetchAccount()` and a third uses `retrieveOrder()`, the API has three names for the same conceptual operation. Each name may be individually reasonable, but collectively they are an inconsistency tax.

The evaluator must assess:

- **Verb consistency**: Is the same action always named with the same verb?
- **Noun consistency**: Are entities named consistently across modules?
- **Grammatical consistency**: If some methods are verb-noun (`createUser`), are all methods verb-noun? Or are some noun-verb (`userCreate`)?
- **Casing consistency**: Is camelCase, snake_case, PascalCase, or kebab-case applied uniformly?
- **Abbreviation consistency**: If one method abbreviates (`config`), do all methods abbreviate the same way?

#### Uniform Async Mechanisms

In modern software, asynchronous operations are ubiquitous. An API that uses callbacks in one place, Promises in another, and event emitters in a third is creating a consistency nightmare. Each async mechanism has different composition rules, error-handling patterns, and mental models.

The evaluator must assess:

- **Mechanism uniformity**: Do all async operations use the same pattern?
- **If mixed, is the boundary clear?**: Are different mechanisms used for genuinely different categories of operations?
- **Ecosystem alignment**: Does the async mechanism match ecosystem conventions?

#### Uniform Error Handling

Error handling is where APIs most commonly break consistency. A library that throws exceptions for some errors, returns error codes for others, and silently swallows a third category is genuinely dangerous. Developers cannot build reliable systems on inconsistent error contracts.

The evaluator must assess:

- **Error mechanism consistency**: Exceptions, Result types, error callbacks, or error codes — is one pattern used throughout?
- **Error granularity consistency**: Are errors equally descriptive across the API?
- **Error recoverability signals**: Does the API consistently distinguish recoverable from unrecoverable errors?
- **Edge case handling**: Are null inputs, empty collections, and boundary conditions handled uniformly?

#### Similar Operations Having Similar Signatures

When two operations are conceptually similar, their method signatures should be structurally similar. If `createUser(name, email, options)` takes positional arguments followed by an options object, then `createProject(name, description, options)` should follow the same pattern. Structural similarity allows developers to transfer knowledge between API surfaces.

The evaluator must assess:

- **Structural parallelism**: Do similar operations have parallel signatures?
- **Argument position consistency**: Are similar arguments in the same position across similar methods?
- **Optional argument consistency**: Are optional parameters handled the same way across similar methods?

#### Patterns Established and Honored

This is the meta-quality of consistency: the API establishes patterns and then **never** breaks them. Once a developer sees that all collection methods return iterators, or that all mutations return the mutated object, or that all factory methods are static, they build a mental model. Every honored pattern strengthens that model; every violation fractures it.

The evaluator must assess whether the API demonstrates what might be called **pattern integrity** — the discipline to honor its own conventions even when a specific case might seem to warrant an exception. The rare cases where exceptions are genuinely justified should be clearly documented and obviously motivated.

---

## Dimension 3: Ergonomics (Making Common Cases Easy)

### What Ergonomics Means

Ergonomics is the study of fit — how well a tool fits the human who must use it. In API design, ergonomics means that **the difficulty of using the API is proportional to the complexity of what the developer is trying to do.** Simple things should be simple. Common things should be easy. Complex things should be possible. Rare things can be hard.

This principle, sometimes called "progressive disclosure," is the antidote to two opposite API design failures: the **over-simplified API** that makes simple things easy but complex things impossible, and the **over-generalized API** that makes everything possible but nothing easy.

### The Sub-Qualities of Ergonomics

#### Minimal and Clear Hello-World

The hello-world example is the API's first impression. It should be achievable in as few lines as possible, with each line being obviously necessary. A hello-world that requires boilerplate, configuration, or ceremony that the developer doesn't yet understand is a barrier to adoption and a signal of poor design.

The evaluator must assess:

- **Line count**: How many lines to achieve the simplest useful result?
- **Import/setup overhead**: How much configuration is needed before the first meaningful call?
- **Clarity**: Can a developer read the hello-world and understand what's happening without comments?
- **Relevance**: Does the hello-world demonstrate the API's core value proposition?

#### Minimal Boilerplate for Common Operations

Beyond the hello-world, the evaluator must assess everyday use. The operations that developers perform most often should require the least code. If 80% of use cases require the same 20 lines of setup, that setup should be encapsulated in a default or a convenience method.

The evaluator must assess:

- **Ceremony-to-substance ratio**: How much of each code block is meaningful logic vs. required scaffolding?
- **Repetition**: Are developers copy-pasting the same patterns repeatedly?
- **Default-driven design**: Do sensible defaults eliminate configuration for common cases?

#### Safe and Sensible Defaults

Defaults are opinionated decisions embedded in the API. Good defaults are safe (they don't create security holes or data loss), sensible (they do what most users want most of the time), and overridable (they can be changed when needed).

The evaluator must assess:

- **Safety**: Do defaults avoid dangerous behaviors (e.g., no default `*` CORS, no default auto-commit)?
- **Sensibility**: Do defaults match the most common use case?
- **Discoverability**: Are defaults documented and discoverable?
- **Overridability**: Can defaults be changed without fighting the API?

#### Progressive Disclosure

Progressive disclosure is the architectural principle that complexity should be revealed gradually as the developer needs it. The surface API should be small and simple; deeper layers should be accessible but not forced upon beginners.

The evaluator must assess:

- **Surface area management**: Is the primary API surface appropriately small?
- **Depth availability**: Are advanced features accessible when needed?
- **Learning curve shape**: Does the API reward incremental learning, or does it require understanding everything before anything works?
- **Escape hatches**: When the API's abstractions don't fit, can developers drop down to lower levels?

#### Ceremony-to-Substance Ratio

This is the quantitative expression of ergonomics: for any given task, what fraction of the code the developer writes is *substance* (logic that directly solves their problem) versus *ceremony* (boilerplate, configuration, type annotations, error handling, setup, teardown, etc.)?

An API with a high ceremony-to-substance ratio is one where the developer spends more time satisfying the API's requirements than solving their own problem. The evaluator must penalize APIs that impose ceremony disproportionate to the complexity of the task.

---

## Context Sensitivity: Why One Size Cannot Fit All

### The Role of Context

A critical insight of the api-design-evaluator is that API quality is not absolute — it is contextual. An API that is excellent for a team of senior Rust developers building a distributed system may be terrible for a team of junior JavaScript developers building a prototype. The function must modulate its evaluation based on the provided context.

### Team Experience

**For junior teams**, the evaluator should heavily weight **clarity and consistency.** Junior developers rely more on pattern recognition and have smaller vocabularies of established conventions. An API that requires deep ecosystem knowledge or uses advanced language features will be disproportionately difficult for them. Consistency is especially critical: junior developers are still building their mental models, and inconsistencies can derail learning entirely.

**For senior teams**, the evaluator should balance clarity with **expressiveness and compositional power.** Senior developers can handle more complex APIs if that complexity enables more powerful abstractions. They value APIs that can be composed in ways the designer didn't anticipate. They're willing to accept a steeper learning curve if the payoff is greater long-term productivity. However, even for senior teams, unnecessary complexity remains a negative — the question is where "unnecessary" begins.

### Project Type

**For prototypes and rapid iterations**, the evaluator should emphasize **ergonomics and quick-start speed.** When the goal is to validate an idea quickly, the speed from zero to working code is paramount. Progressive disclosure matters less because the developer may never need the advanced features. Defaults should be aggressive in reducing setup time.

**For production systems**, the evaluator should emphasize **consistency and explicit contracts.** In production, the API will be used by multiple developers over months or years. Implicit behavior becomes a source of bugs. Explicitness — even at the cost of verbosity — is a virtue. Error handling contracts must be rock-solid. The API's promises must be reliable enough to build critical infrastructure on.

### Language Ecosystem

Different ecosystems have different value hierarchies:

- **JavaScript** values ergonomics, flexibility, and quick iteration. APIs that are concise, chainable, and forgiving of type imprecision are idiomatic.
- **Rust** values safety, explicitness, and zero-cost abstractions. APIs that make invalid states unrepresentable and enforce correctness at compile time are idiomatic.
- **Python** values readability and "one obvious way to do it." APIs that follow PEP conventions, use duck typing wisely, and read like pseudocode are idiomatic.
- **Java** values type safety, backward compatibility, and enterprise patterns. APIs that use the Builder pattern, follow JavaBeans conventions, and provide exhaustive Javadoc are idiomatic.
- **Go** values simplicity, explicit error handling, and minimal abstraction. APIs that return errors as values, avoid interface proliferation, and use concrete types are idiomatic.

The evaluator must calibrate its expectations against these ecosystem norms. An API that would be excellent in JavaScript might be terrible in Rust, and vice versa, not because one ecosystem is better but because the values are genuinely different.

### Timeline

**For tight timelines**, the evaluator should place extra weight on how quickly developers can become productive — emphasizing hello-world simplicity, documentation quality, and forgiving error messages.

**For long-term projects**, the evaluator should weight the qualities that matter over time: consistency, predictability, and the ability to build robust abstractions on top of the API.

### Team Size

**For small teams**, consistency is naturally easier to maintain through convention and code review. The evaluator can be somewhat more forgiving of APIs that require tribal knowledge.

**For large teams**, the API must be self-documenting and self-enforcing. Patterns that require oral tradition to understand are liabilities. The API's design must communicate its intent even to developers who have never spoken to the original authors.

---

## The Interplay Between Dimensions

The three dimensions — intuitiveness, consistency, and ergonomics — are not independent. They interact in important ways that the evaluator must capture.

**Consistency enables intuitiveness.** When an API is consistent, learning one part teaches you how the rest works. Consistency is the mechanism by which intuitiveness scales from individual methods to entire API surfaces.

**Ergonomics without consistency is dangerous.** A library that adds convenience methods haphazardly — special-casing common operations without a coherent pattern — may improve short-term ergonomics while destroying long-term predictability. The evaluator must recognize this trap.

**Intuitiveness without ergonomics is incomplete.** An API can be perfectly named and logically structured but still require too much code for simple operations. Understanding what to do is necessary but not sufficient; it should also be easy to do it.

**Ergonomics enables intuitiveness for newcomers.** When common operations are simple, developers can explore the API through use rather than through documentation. This builds intuition faster than any tutorial.

The evaluator must synthesize across all three dimensions, recognizing that the whole is more than the sum of its parts. A holistic assessment must ask: *Does this API, taken as a whole, respect the developer's time, intelligence, and cognitive limitations?*

---

## What the Score Means

The output of the api-design-evaluator is a single floating-point score from 0.0 to 1.0. This scalar must compress a rich, multidimensional assessment into a single number. Here is the philosophy of that compression:

- **0.0 - 0.2**: The API is actively hostile to developers. It is inconsistent, surprising, and verbose. Using it is an exercise in frustration. Documentation cannot save it because the problems are structural.
- **0.2 - 0.4**: The API has significant design problems that create ongoing friction. Some patterns are present but frequently violated. Common operations require too much code. Developers need to frequently consult documentation for basic tasks.
- **0.4 - 0.6**: The API is functional but mediocre. It follows some conventions but misses opportunities for consistency or elegance. Common operations are somewhat verbose. Developers can be productive but are not delighted.
- **0.6 - 0.8**: The API is well-designed. It follows conventions consistently, names things accurately, and makes common operations reasonably easy. Developers can build mental models that hold up. Minor inconsistencies or verbosity exist but don't dominate the experience.
- **0.8 - 1.0**: The API is a pleasure to use. It is consistent, intuitive, and ergonomic. It respects the developer's time and intelligence. It feels like it was designed by someone who has used it extensively themselves. Developers reach for it by choice.

---

## Inputs and Their Significance

### The Library Input

The primary input is a description of the candidate library. This can take many forms:

- **Text**: API documentation, README files, code samples, method signatures, or prose descriptions of the library's interface. This is the most common and information-rich input.
- **Image**: Screenshots of documentation, diagrams of API structure, visual representations of class hierarchies or module relationships.
- **Audio**: Verbal descriptions of the API, recorded walkthroughs, or podcast discussions about the library.
- **Video**: Screencasts demonstrating API usage, conference talks about the library, or video tutorials.
- **Multimodal composites**: Combinations of the above, such as a README (text) paired with architecture diagrams (images) and a demo video.

The evaluator must be capable of extracting relevant signals from any of these modalities. A screenshot of a method signature carries the same information as a text listing of that signature, and the evaluator must be equally capable of assessing both.

### The Context Input

The context object provides the situational factors that modulate evaluation:

- **team_experience**: The experience level of the team that will use this API (junior, mid, senior, mixed).
- **language_ecosystem**: The programming language and its conventions (JavaScript, Python, Rust, Go, Java, etc.).
- **project_type**: The nature of the project (prototype, production, internal tool, open-source library, etc.).
- **timeline**: The project timeline constraints (tight, moderate, relaxed).
- **team_size**: The number of developers who will interact with this API.
- **quality_focus**: What the team values most (speed-to-market, reliability, maintainability, performance).

These context fields allow the evaluator to assess API quality not in the abstract but in the specific situation where it will be used. An API is not generically good or bad — it is good or bad *for a particular team solving a particular problem in a particular ecosystem under particular constraints.*

---

## Use Cases

The api-design-evaluator serves several critical use cases:

### Library Selection

When a team is choosing between competing libraries that solve the same problem, API design quality can be the deciding factor. Two libraries with equivalent functionality but different API designs will have dramatically different long-term costs. The evaluator provides an objective basis for this comparison.

### API Review During Development

Library authors can use the evaluator to assess their API design before release. By evaluating their API across different context configurations (junior team, senior team, prototype, production), they can identify design decisions that work well in some contexts but poorly in others.

### API Evolution Assessment

When a library releases a new major version with API changes, the evaluator can assess whether the changes improve or degrade the API's design quality. This is particularly valuable for open-source maintainers who must balance backward compatibility with design improvement.

### Developer Experience Benchmarking

Organizations that produce multiple libraries or SDKs can use the evaluator to benchmark the developer experience across their portfolio, identifying libraries that need design attention and setting quality standards for new development.

### Education and Design Feedback

The evaluator's dimensional breakdown provides educational value: developers learning API design can use it to understand which specific qualities make an API good or bad, and how different contexts change what "good" means.

---

## Philosophical Commitments

The api-design-evaluator embodies several philosophical commitments that must be made explicit:

1. **Developer experience is a first-class concern.** API design is not secondary to functionality. A powerful library with a bad API is a bad library.

2. **Consistency is the highest virtue.** When forced to choose between local optimization and global consistency, the evaluator favors consistency. A consistently mediocre API is more usable than an inconsistently brilliant one.

3. **Context matters more than dogma.** There is no universally correct API style. What matters is fit between the API and its context of use.

4. **Simplicity is not the same as ease.** Simple APIs expose the essential complexity of their domain without adding accidental complexity. Easy APIs hide complexity, sometimes dangerously. The evaluator values simplicity over ease.

5. **The Principle of Least Astonishment is non-negotiable.** No matter the context, an API should never surprise a developer who has formed a reasonable expectation based on names, patterns, and conventions.

6. **Respect for the developer's time.** Every unnecessary line of code, every trip to the documentation that could have been avoided, every moment of confusion caused by poor naming — these are costs imposed on real people. The evaluator treats them seriously.

---

## Conclusion

The api-design-evaluator function measures something that every developer has felt but few have systematically articulated: the quality of the contract between a library and the developers who depend on it. By decomposing this quality into intuitiveness, consistency, and ergonomics — and by modulating the evaluation based on context — the function provides a rigorous, nuanced assessment of API design.

The function's output is a single number, but its evaluation is anything but simple. Behind that scalar lies a deep engagement with naming, structure, patterns, conventions, ecosystem norms, team dynamics, and the fundamental question of what it means for a tool to respect the people who use it.

In the end, the api-design-evaluator is measuring trust. Does this API earn the developer's trust? Can a developer rely on its patterns? Can they predict its behavior? Can they build on it without fear? That trust — hard-won and easily broken — is the true measure of API design quality.
