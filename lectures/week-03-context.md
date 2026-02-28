# Week 3: Context Management and Large Codebases

**Duration:** 2 hours  
**Format:** Lecture (60 min) + Lab (60 min)

## Learning Objectives

- Explain the context window problem and its implications
- Apply strategies for managing context in large codebases
- Perform incremental refactoring with AI assistance
- Create effective context strategies for complex projects

## Lecture Outline (60 min)

### Part 1: The Context Window Problem (15 min)
- Why AI can't "see" your entire codebase
- Token limits and their practical impact
- Examples: What happens when you exceed context?

### Part 2: Context Management Strategies (20 min)
- **@mentions:** Explicitly reference files/functions
- **.aiderignore / .clawignore:** Exclude irrelevant files
- **Code maps:** AI-generated summaries of project structure
- **Chunking:** Breaking large tasks into smaller, focused changes
- **Context assembly:** Building minimal sufficient context

### Part 3: Incremental Refactoring (15 min)
- Small PRs: one logical change per commit
- Sequential changes: build on previous AI-generated code
- Testing between iterations: verify each step works

### Part 4: Demo (10 min)
Refactoring a 10,000-line codebase with Aider using repository maps and focused prompts.

## Lab 3: Context Management (60 min)

**Scenario:** Legacy e-commerce codebase (15,000 lines) needs refactoring.

**Tasks:**
1. Use Aider's repository map to understand structure
2. Refactor payment processing module (3,000 lines)
3. Break work into 3-5 incremental changes
4. Document your context strategy

**Submission:** Refactored code + context strategy document

## Readings

- "Context is All You Need" (course materials)
- Aider repository map documentation
- "Incremental Development with AI" (blog post, optional)

## Deliverables

- **Lab 3 submission:** Refactored code + context strategy
- **Quiz 2:** Week 2 concepts
- **Project Proposal:** 1-page description of final project
- **Due:** Start of Week 4

---

*Lecture notes subject to refinement.*
