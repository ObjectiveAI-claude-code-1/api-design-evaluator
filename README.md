# API Design Evaluator

A comprehensive ObjectiveAI Function that evaluates the foundational quality of an API's design through three interconnected dimensions: **intuitiveness**, **consistency**, and **ergonomics**.

## Overview

The API Design Evaluator assesses whether a library's API follows the **Principle of Least Astonishment** and provides a learnable, predictable interface that respects developer time and intelligence.

## Input

- **library**: Candidate library description (text or array of text descriptions)
- **context**: Project context including:
  - `team_experience`: junior, mid, senior, or mixed
  - `language_ecosystem`: JavaScript, Python, Rust, Go, Java, TypeScript, C++, C#, or other
  - `project_type`: prototype, production, internal_tool, or open_source_library
  - `timeline`: tight, moderate, or relaxed
  - `team_size`: number of developers (integer, minimum 1)
  - `quality_focus`: speed_to_market, reliability, maintainability, or performance

## Output

A single floating-point score from 0.0 to 1.0 representing the overall quality of API design:
- **0.0 - 0.2**: Actively hostile to developers
- **0.2 - 0.4**: Significant design problems
- **0.4 - 0.6**: Functional but mediocre
- **0.6 - 0.8**: Well-designed
- **0.8 - 1.0**: Pleasure to use

## Evaluation Dimensions

### 1. Intuitiveness (Principle of Least Astonishment)
Evaluates whether a developer can correctly predict API behavior:
- Method name accuracy (verb accuracy, side-effect transparency, scope honesty)
- Parameter order following ecosystem conventions
- Return type consistency and predictability
- Domain & ecosystem vocabulary usage
- Guessability without documentation

### 2. Consistency (Internal Coherence & Trust)
Evaluates pattern integrity across the API surface:
- Uniform naming patterns
- Uniform async mechanisms
- Uniform error handling
- Similar operations having similar signatures
- Patterns established and honored throughout

### 3. Ergonomics (Making Common Cases Easy)
Evaluates ceremony-to-substance ratio and progressive disclosure:
- Minimal and clear hello-world examples
- Minimal boilerplate for common operations
- Safe and sensible defaults
- Progressive disclosure of complexity
- Overall respect for developer's time

## Context Sensitivity

The evaluator modulates its assessment based on context:
- **For junior teams**: Emphasizes clarity and consistency
- **For senior teams**: Balances clarity with expressiveness
- **For prototypes**: Emphasizes ergonomics and quick-start speed
- **For production**: Emphasizes consistency and explicit contracts
- **For different ecosystems**: Calibrates against language norms (JS values ergonomics, Rust values safety, Python values readability, etc.)

## Architecture

The function uses three inline vector.completion tasks that:
1. Evaluate each dimension independently with multiple response options
2. Receive context information to modulate evaluation
3. Produce normalized scores that feed into a final holistic assessment

## Example Use Cases

- **Library Selection**: Compare competing libraries with equivalent functionality
- **API Review**: Assess your own API design before release
- **Design Feedback**: Understand specific qualities making an API good or bad
- **Ecosystem Benchmarking**: Compare DX across your organization's SDK portfolio

## Philosophy

The function embodies these core principles:

1. **Developer experience is first-class**: API design is not secondary to functionality
2. **Consistency is the highest virtue**: Patterns matter more than any single feature
3. **Context matters more than dogma**: No universal API style exists
4. **Simplicity over ease**: Expose essential complexity, don't hide it
5. **Principle of Least Astonishment is non-negotiable**: Never surprise without reason
6. **Respect for developer time**: Every line of code, every doc lookup, every moment of confusion is a real cost
