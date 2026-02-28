# EECS 398-001: Modern Software Development — CALENDAR

**Term:** Winter 2027 (Pilot)  
**Format:** 7 weeks, 2 hours/week (lecture + lab)

## Weekly Schedule

### Week 1: Foundations of AI-Assisted Development

**Lecture Topics:**
- Course overview and learning objectives
- History of code generation tools (autocomplete → Copilot → Claude Code)
- Mental models for working with LLMs: partners, not oracles
- Prompt engineering fundamentals: specificity, context, constraints
- Demo: Live coding with GitHub Copilot

**Lab 1: Prompt Engineering Fundamentals**
- Write prompts to implement sorting algorithms, data structures
- Experiment with prompt variations (specificity, examples, constraints)
- Reflect on what makes a good vs. bad prompt

**Readings:**
- "Prompt Engineering for Code" (course materials)
- GitHub Copilot documentation
- Optional: "The Economics of Programming in the Age of AI" (blog post)

**Due:** Lab 1 (submit by Week 2)

---

### Week 2: AI Coding Tools Landscape

**Lecture Topics:**
- Tool comparison: Copilot vs. Aider vs. Claude Code vs. Cursor
- When to use each tool (inline suggestions vs. chat vs. CLI vs. editor-integrated)
- Context windows: how much code can AI "see"?
- Demo: Solving the same problem with 3 different tools

**Lab 2: Tool Comparison**
- Implement the same feature (e.g., REST API endpoint) with Copilot, Aider, and Claude Code
- Compare speed, code quality, ease of use
- Document strengths and weaknesses of each tool

**Readings:**
- Aider documentation and architecture
- "Choosing the Right AI Coding Assistant" (course materials)
- Optional: Cursor vs. Copilot comparison articles

**Due:** Lab 1 | Quiz 1 (Week 1 concepts)

---

### Week 3: Context Management and Large Codebases

**Lecture Topics:**
- The context window problem: why AI can't "see" your whole codebase
- Strategies for managing context: @mentions, .aiderignore, code maps
- Refactoring with AI: breaking down large changes into incremental steps
- Demo: Refactoring a 10,000-line codebase with Aider

**Lab 3: Context Management**
- Refactor a legacy codebase using AI tools with limited context
- Practice incremental changes (small PRs, focused prompts)
- Write a "context strategy" document for a large project

**Readings:**
- "Context is All You Need" (course materials)
- Aider's repository map feature documentation
- Optional: "Incremental Development with AI" (blog post)

**Due:** Lab 2 | Quiz 2 | **Project Proposal** (1 page)

---

### Week 4: Testing and Verification of AI-Generated Code

**Lecture Topics:**
- Why AI-generated code needs rigorous testing
- Common failure modes: off-by-one errors, edge cases, security vulnerabilities
- Writing tests first vs. generating tests with AI
- Code review strategies for AI-generated code
- Demo: Finding and fixing bugs in AI code with pytest

**Lab 4: Testing AI Code**
- Generate functions with AI, write comprehensive tests
- Debug failing tests and fix AI-generated bugs
- Use AI to generate tests, then verify and improve them

**Readings:**
- "Verifying AI-Generated Code" (course materials)
- pytest documentation (best practices)
- Optional: "Security Risks of AI-Generated Code" (research paper)

**Due:** Lab 3 | Quiz 3

---

### Week 5: Professional Workflow Integration

**Lecture Topics:**
- Integrating AI tools into git workflows (branches, commits, PRs)
- AI in code review: using Claude Code to review PRs
- CI/CD with AI tools: running Copilot in GitHub Actions
- Team collaboration: shared prompts, style guides, AI policies
- Demo: Full workflow from prompt → code → test → PR → review → merge

**Lab 5: Code Review with AI**
- Review AI-generated pull requests (find bugs, suggest improvements)
- Use Claude Code to review a peer's code
- Write a team "AI usage policy" document

**Readings:**
- "AI in the Software Development Lifecycle" (course materials)
- GitHub Actions + Copilot integration guide
- Optional: "How Teams Use AI Coding Tools" (industry survey)

**Due:** Lab 4 | Quiz 4 | **Project Mid-Point Check-In** (demo + code review)

---

### Week 6: Advanced Techniques and Limitations

**Lecture Topics:**
- When AI coding tools fail (and what to do about it)
- Recognizing hallucinations, incorrect patterns, and security issues
- Advanced prompt engineering: chain-of-thought, examples, constraints
- Using local LLMs for privacy/security-sensitive projects
- Demo: Claude Code chain-of-thought reasoning for complex refactoring

**Lab 6: CI/CD Integration**
- Add AI tools to a CI/CD pipeline (linting, test generation, code review)
- Set up GitHub Actions with Copilot or Aider
- Document AI tool integration for team onboarding

**Readings:**
- "When AI Coding Tools Fail" (course materials)
- "Running Local LLMs for Development" (guide)
- Optional: "Privacy and Security Implications of AI Coding Assistants" (whitepaper)

**Due:** Lab 5 | Quiz 5

---

### Week 7: Ethics, Future, and Final Presentations

**Lecture Topics:**
- Ethics of AI-assisted development: attribution, copyright, responsibility
- Impact on the software engineering profession
- Future trends: multi-agent systems, autonomous code generation
- Preparing for EECS 498 (AASE): from assisted development to agentic systems

**Final Presentations:**
- Each student presents their project (5 min)
- Q&A and peer feedback
- Reflection on what worked/didn't work with AI tools

**Readings:**
- "The Future of Programming with AI" (course materials)
- Optional: "AI and the Future of Software Engineering Jobs" (article)

**Due:** Lab 6 | Quiz 6 | **Final Project Submission** (code + documentation + reflection)

---

## Alternative: Full-Semester Format (14 Weeks)

If running as a full semester (1 meeting/week):

- **Weeks 1-2:** Foundations (split Week 1 content)
- **Weeks 3-5:** Tools and Context (expand Week 2-3 content)
- **Weeks 6-8:** Testing and Verification (expand Week 4 content)
- **Weeks 9-11:** Workflows and Integration (expand Week 5 content)
- **Weeks 12-13:** Advanced Techniques (expand Week 6 content)
- **Week 14:** Ethics, Future, Presentations

## Important Dates

| Week | Date | Deliverable |
|------|------|-------------|
| 1 | TBD | Lab 1 due |
| 2 | TBD | Lab 2 due, Quiz 1 |
| 3 | TBD | Lab 3 due, Quiz 2, **Project Proposal** |
| 4 | TBD | Lab 4 due, Quiz 3 |
| 5 | TBD | Lab 5 due, Quiz 4, **Project Mid-Point** |
| 6 | TBD | Lab 6 due, Quiz 5 |
| 7 | TBD | Quiz 6, **Final Project Submission** |

---

## Reading Load

- **Weekly:** 1-2 articles/guides (30-60 min reading)
- **Total:** ~7 required readings, ~7 optional readings

## Lab Assignment Difficulty

- **Labs 1-2:** Beginner (1-2 hours)
- **Labs 3-4:** Intermediate (2-3 hours)
- **Labs 5-6:** Advanced (2-3 hours)

## Project Timeline

- **Week 3:** Proposal (1 hour)
- **Weeks 4-5:** Development (3-5 hours total)
- **Week 5:** Mid-point check-in (1 hour prep)
- **Weeks 6-7:** Polish and presentation (2-3 hours total)

**Total project time:** ~7-10 hours across semester

---

*Calendar subject to change. Last updated: February 2026.*
