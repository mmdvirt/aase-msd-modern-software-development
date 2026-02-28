# Week 6: Advanced Techniques and Limitations

**Duration:** 2 hours  
**Format:** Lecture (60 min) + Lab (60 min)

## Learning Objectives

- Recognize when AI coding tools fail and how to recover
- Apply advanced prompt engineering techniques
- Use local LLMs for privacy-sensitive projects
- Identify security and correctness issues in AI-generated code

## Lecture Outline (60 min)

### Part 1: When AI Fails (15 min)
- **Hallucinations:** AI invents functions/libraries that don't exist
- **Incorrect Patterns:** AI applies wrong design patterns
- **Security Issues:** SQL injection, XSS, hardcoded secrets
- **Performance Problems:** Inefficient algorithms, memory leaks
- **Recovery Strategies:** Iterative prompting, manual fixes, fallback to traditional methods

### Part 2: Advanced Prompt Engineering (20 min)
- **Chain-of-Thought:** Ask AI to "think step-by-step"
- **Few-Shot Examples:** Provide 2-3 examples of desired output
- **Constraint Specification:** Explicit requirements (time complexity, dependencies, style)
- **Iterative Refinement:** Build on previous outputs, add constraints incrementally
- **Meta-Prompting:** Ask AI to improve your prompts

### Part 3: Local LLMs for Privacy (15 min)
- Why use local models? (privacy, security, cost)
- Tools: LM Studio, Ollama, llama.cpp
- Trade-offs: smaller models, slower inference, no API costs
- Use cases: sensitive codebases, airgapped environments, learning

### Part 4: Demo (10 min)
Claude Code using chain-of-thought reasoning to refactor a complex authentication system.

## Lab 6: CI/CD Integration (60 min)

### Exercise 1: Set Up AI in CI/CD (40 min)
- Create a GitHub Actions workflow that:
  - Runs AI-generated linting on PRs
  - Auto-generates tests for new functions
  - Uses Copilot to review code for common issues
- Test on a sample repository

### Exercise 2: Team Onboarding Document (20 min)
- Write an onboarding guide for new developers
- Include: how to install tools, example workflows, common pitfalls
- Explain CI/CD integration and how to interpret AI feedback

**Submission:** GitHub Actions workflow + onboarding document

## Readings

- "When AI Coding Tools Fail" (course materials)
- "Running Local LLMs for Development" (guide)
- "Privacy and Security Implications of AI Coding Assistants" (whitepaper, optional)

## Deliverables

- **Lab 6 submission:** CI/CD workflow + onboarding doc
- **Quiz 5:** Week 5 concepts
- **Due:** Start of Week 7

---

*Lecture notes subject to refinement.*
