# Week 4: Testing and Verification of AI-Generated Code

**Duration:** 2 hours  
**Format:** Lecture (60 min) + Lab (60 min)

## Learning Objectives

- Identify common failure modes in AI-generated code
- Write comprehensive tests for AI-generated functions
- Debug and fix AI-generated bugs systematically
- Use AI to generate tests (and verify they're correct)

## Lecture Outline (60 min)

### Part 1: Why AI Code Needs Testing (15 min)
- AI is probabilistic, not deterministic
- Common failure modes:
  - Off-by-one errors
  - Edge case mishandling
  - Security vulnerabilities (injection, XSS, etc.)
  - Performance issues (O(n²) when O(n) exists)
  - Incorrect assumptions about libraries

### Part 2: Testing Strategies (20 min)
- **Test-first approach:** Write tests, then generate code
- **Test-AI-generated code:** Write tests after generation
- **AI-generated tests:** Use AI to write tests, then verify
- **Edge case coverage:** Ensure AI handles nulls, empty inputs, large datasets
- **Property-based testing:** QuickCheck-style tests for algorithms

### Part 3: Code Review for AI Code (15 min)
- What to look for in AI-generated code
- Security checklist: injection, validation, authentication
- Performance checklist: time complexity, memory usage
- Readability: is the code maintainable?

### Part 4: Demo (10 min)
Generate a function with Claude Code, write pytest tests, find bugs, fix them iteratively.

## Lab 4: Testing AI Code (60 min)

### Exercise 1: Generate and Test (30 min)
- Generate 3 functions with AI (sorting, parsing, API client)
- Write comprehensive tests (happy path + edge cases)
- Debug and fix any failing tests

### Exercise 2: AI-Generated Tests (30 min)
- Use AI to generate tests for existing code
- Critically review AI-generated tests
- Add missing edge cases
- Run coverage report (aim for >90%)

**Submission:** Code + tests + test coverage report + reflection on what bugs you found

## Readings

- "Verifying AI-Generated Code" (course materials)
- pytest best practices documentation
- "Security Risks of AI-Generated Code" (research paper, optional)

## Deliverables

- **Lab 4 submission:** Code + tests + coverage report
- **Quiz 3:** Week 3 concepts
- **Due:** Start of Week 5

---

*Lecture notes subject to refinement.*
