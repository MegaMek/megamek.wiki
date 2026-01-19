# Guidelines for AI-Assisted Code in MegaMek

## Purpose

These guidelines aim to establish responsible use of AI tools in MegaMek development while maintaining code quality, maintainability, and project integrity. AI is a tool, and these guidelines help us learn how best to use it.

## Core Principles

### 1. Contributor Requirements

**AI-generated code may only be submitted by established project developers.**

- Rationale: AI is prone to being "confidently wrong." Developors familiar with the codebase can recognize when AI suggestions are problematic. Outside contributors lack this context and won't catch AI making poor architectural decisions.
- An "established developer" is someone who has demonstrated familiarity with the MegaMek codebase and is an active member of the Dev team.

### 2. Mandatory Disclosure

**All AI-generated or AI-assisted code must be clearly labeled as such. AI-assisted code is defined as any PR where a significant portion of code added comes from an AI source. As 'significant' is a loose term, the development team reserves the right to make judgment calls as needed.**

- Label AI-assisted PRs in the title or description (e.g., "[AI-Assisted]")
- All PR's will be labeled as AI Code
- Any PR with AI help, the whole PR will be considered an AI implementation. 
- Rationale: Reviewers need to know they should be extra careful and thorough during review. AI code requires different scrutiny than human-authored code.

### 3. Scope Limitations

**AI assistance should be limited to bounded, well-defined tasks.**

Appropriate uses:
- Simple feature implementations building on existing patterns
- Ammunition types, weapon variants that follow established templates
- Errata implementation based on existing similar features
- UI components that don't touch core systems
- Bug fixes for isolated, non-critical issues

Inappropriate uses:
- Art assets (unless ethically sourced, such as using a model trained only on licensed images - this must be demonstrable)
- Core functionality (e.g., Princess, game engine fundamentals)
- Complex bugs (e.g., race conditions, threading issues)
- Major new features (e.g., A new bot, New Unit Type, or complex equipment)
- Large-scale refactoring (thousands of lines)
- Security-critical code
- Performance-critical code paths

### 4. Enhanced Review Requirements

**AI-assisted code requires more rigorous review than typical contributions.**

Reviewers should specifically check for:
- **Confident incorrectness**: Does the code make assumptions that seem plausible but are wrong?
- **Style consistency**: Is the AI copying outdated patterns from legacy code?
- **Architectural fit**: Does the implementation integrate cleanly with existing systems?
- **Edge cases**: Has the AI considered boundary conditions and error cases?
- **Test coverage**: Are there comprehensive tests, not just happy-path scenarios?
- **Maintainability**: Can a human developer understand and modify this code?

At least one active developer must approve AI-assisted PRs.

### 5. Author Accountability

**The contributor submitting AI-assisted code must:**

- Understand what the code is doing
- Be able to prove the implementation aligns with the rules being implementment. 
- Or be able to explain the need of the implementation (e.g. a new UI element)
- Have thoroughly tested the code (not just run it once)
- Be prepared to maintain and debug the code
- Be willing to iterate based on reviewer feedback

If you can't explain what the AI code does or can't test it properly, don't submit it.

### 6. Testing Requirements

**AI-assisted code must meet higher testing standards.**

Required evidence before submission:
- Multiple test games or scenarios exercising the new functionality
- Edge case testing (boundary conditions, error states)
- Integration testing showing it works with related systems
- Test pilot validation for complex features (beyond just the author's testing)

Document your testing process in the PR description.

### 7. Complexity and Maintainability Concerns
The key consideration is complexity, not just lines of code.
Simple implementations that may involve many lines:

- Adding new equipment with standard patterns
- Implementing straightforward errata that follows existing examples
- Data-driven features that create many similar lines
- UI components that extend existing patterns

These are more likely to be acceptable even if they involve hundreds of lines, because the complexity is low and the patterns are clear.
Complex implementations that should be avoided:

- Complete refactoring of existing systems
- Large complex tasks requiring novel architectural approaches
- Features that require understanding multiple interconnected systems
- Code that fundamentally changes how core systems work

### 8. Style and Modernization

**AI must not perpetuate outdated code patterns.**

- Train AI prompts to follow current MegaMek coding standards
- Actively review for legacy patterns that AI might copy
- When AI suggests outdated approaches, correct the prompts rather than accepting the code
- Reviewers should reject PRs that introduce deprecated patterns, even if functionally correct

The project has invested significant effort in modernizing the codebase - don't let AI undo that work.

### 9. Iteration and Learning

**This is an evolving process.**

- These guidelines should be revisited regularly (e.g., quarterly)
- Contributors using AI should share lessons learned
- Failed experiments are valuable - document what didn't work
- Guidelines may need adjustment as AI tools improve or as we learn more

## Process for AI-Assisted Contributions

### Before Starting

1. Verify the task is appropriate for AI assistance (see Scope Limitations)
2. Check that you understand the area of code being modified
3. Gather relevant documentation (rules, forum posts, existing implementations)

### During Development

1. Train AI with proper context (rules, architectural patterns, existing code)
2. Ask AI to explain architectural approach before generating code
3. Review AI output critically - don't blindly accept suggestions
4. Test incrementally - don't wait until everything is "done"
5. Keep uncommitted branches when AI can't solve the problem

### Before Submission

1. Label the PR as AI-assisted
2. Document your testing process thoroughly
3. Document which portions used AI and which were human-written
4. Be prepared to explain the implementation
5. Have at least one test pilot validate (for non-trivial changes)

### During Review

1. Respond to reviewer feedback promptly
2. Be willing to iterate on prompts to address issues
3. Accept that some AI approaches may be rejected
4. Learn from reviewer feedback to improve future AI use

## Red Flags

Reviewers should be particularly cautious if they see:

- Code that "just works" but is hard to understand
- Overly complex solutions to simple problems
- Inconsistent naming or style within the PR
- Missing error handling or edge cases
- Tests that only cover happy paths
- Code that duplicates existing functionality instead of reusing it
- Comments that don't match what the code actually does

## Philosophy

We recognize that AI is here to stay and can help address our massive backlog when used responsibly. However, MegaMek's longevity depends on maintainable, understandable code that volunteers can continue to improve.

AI is a tool to help established Developers work more efficiently on appropriate tasks - not a replacement for human judgment, testing, or review.

Bad code is a time bomb. Eventually the amount of bad code in a codebase will hit a critical mass and face mass, cascading failures that will take months to unravel. These guidelines aim to prevent that outcome.

## Questions or Concerns?

These are proposed guidelines for discussion. Feedback, suggestions, and concerns are welcome as we figure out how to use AI responsibly in MegaMek development.