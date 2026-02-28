# Week 1: Foundations of AI-Assisted Development

**Duration:** 2 hours  
**Format:** Lecture (60 min) + Lab (60 min)

## Learning Objectives

By the end of this week, students will be able to:
- Explain the evolution of code generation tools
- Describe effective mental models for working with LLMs
- Write specific, context-rich prompts for code generation
- Identify characteristics of good vs. bad prompts

## Lecture Outline (60 min)

### Part 1: Introduction (15 min)
- Course overview and learning objectives
- Why this course matters: AI is transforming software development
- Student introductions and background poll

### Part 2: History of Code Generation (15 min)
- Timeline: Autocomplete → IntelliSense → TabNine → Copilot → Claude Code
- Key milestones: GPT-3 (2020), Copilot (2021), GPT-4 (2023), Claude Sonnet 3.5 (2024)
- Current state: What can AI do today? What can't it do?

### Part 3: Mental Models for LLMs (15 min)
- **Not an Oracle:** AI doesn't "know" the right answer
- **Not a Search Engine:** AI generates, doesn't retrieve
- **A Partner:** Collaborative, iterative, requires guidance
- **A Junior Developer:** Needs context, makes mistakes, learns from feedback

### Part 4: Prompt Engineering Fundamentals (15 min)
- **Specificity:** Vague prompts → vague code
- **Context:** Provide examples, constraints, style guides
- **Constraints:** Edge cases, performance requirements, dependencies
- **Iteration:** First prompt rarely perfect

**Demo:** Live coding with GitHub Copilot (sorting algorithms, API endpoints)

## Lab 1: Prompt Engineering Fundamentals (60 min)

### Exercise 1: Sorting Algorithms (20 min)
Write prompts to generate:
1. Bubble sort (basic)
2. Quicksort (intermediate)
3. Merge sort with custom comparator (advanced)

Compare outputs. Which prompts worked best?

### Exercise 2: Data Structures (20 min)
Generate implementations of:
1. Stack with array backing
2. Queue with linked list backing
3. Binary search tree with insert/search/delete

Test edge cases. Did AI handle them?

### Exercise 3: Prompt Iteration (20 min)
Take a failing prompt and iteratively improve it:
- Start: "Write a function to parse JSON"
- Iterate: Add language, error handling, type hints, examples
- Goal: Production-quality code in 3-5 iterations

## Readings

**Required:**
- "Prompt Engineering for Code" (course materials)
- [GitHub Copilot Documentation](https://docs.github.com/copilot)

**Optional:**
- "The Economics of Programming in the Age of AI" (blog post)
- Andrej Karpathy's tweets on LLM-assisted coding

## Deliverables

- **Lab 1 submission:** Code + reflection (What worked? What didn't? What surprised you?)
- **Due:** Start of Week 2

## Key Takeaways

1. AI coding tools are powerful but require good prompts
2. Specificity and context are critical for quality output
3. Iteration is normal and expected
4. Always test and verify AI-generated code

---

*Lecture notes subject to refinement. Last updated: February 2026.*
