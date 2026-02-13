Evaluate the foundational quality of an API's design through intuitiveness, consistency, and ergonomics.

This function assesses whether a library's API follows the Principle of Least Astonishment and provides a learnable, predictable interface.

Input Schema:
- library: Candidate library description (text, image, audio, video, or multimodal composite)
- context: Project context (team_experience, language_ecosystem, project_type, timeline, team_size, quality_focus)

Evaluation Dimensions:

1. INTUITIVENESS (Principle of Least Astonishment):
   - Do method names accurately describe their behavior?
   - Do parameter orders follow ecosystem conventions?
   - Are return types consistent and predictable?
   - Does the API use established vocabulary from the domain and ecosystem?
   - Can a developer with relevant background guess correct usage without constantly consulting docs?

2. CONSISTENCY (Internal Coherence & Trust):
   - Are naming patterns uniform across the API?
   - Do async operations use the same mechanism (e.g., all return Promises)?
   - Is error handling uniform across the API surface?
   - Do similar operations have similar signatures?
   - Are patterns established and then honored throughout?

3. ERGONOMICS (Making Common Cases Easy):
   - Is the hello-world example minimal and clear?
   - Can common operations be accomplished with minimal boilerplate?
   - Are defaults safe and sensible for the stated use cases?
   - Does the API support progressive disclosure (simple things simple, complex things possible)?
   - What is the ceremony-to-substance ratio?

Context Sensitivity:
- For junior teams: Emphasize clarity and consistency (consistency is harder to learn but critical)
- For senior teams: Balance clarity with expressiveness and compositional power
- For prototypes: Emphasize ergonomics and quick-start speed
- For production: Emphasize consistency and explicit contracts
- For different ecosystems: Calibrate against ecosystem norms (JS values ergonomics, Rust values safety)

Output: A single floating-point score from 0.0 to 1.0 representing the overall quality of API design and usability.

Type: scalar.function