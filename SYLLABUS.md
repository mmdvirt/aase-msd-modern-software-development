# EECS 398-001: Modern Software Development — SYLLABUS

**Term:** Winter 2027 (Pilot)  
**Credits:** 2  
**Instructor:** Marcus M. Darden  
**Prerequisites:** EECS 281

## Course Structure

This course runs for **7 weeks** (half-semester format) with one 2-hour session per week combining lecture and hands-on lab work.

**Alternative format:** Full semester (14 weeks) with one 1-hour lecture per week.

## Grading Breakdown

| Component | Weight | Description |
|-----------|--------|-------------|
| **Lab Assignments** | 40% | 6 hands-on coding exercises (drop lowest) |
| **Project** | 35% | Build a tool/feature using AI-assisted development |
| **Quizzes** | 15% | Short weekly quizzes on readings/concepts |
| **Participation** | 10% | Active engagement in class and Discord |

### Grading Scale

- **A:** 93-100%
- **A-:** 90-92%
- **B+:** 87-89%
- **B:** 83-86%
- **B-:** 80-82%
- **C+:** 77-79%
- **C:** 73-76%
- **C-:** 70-72%
- **D+:** 67-69%
- **D:** 60-66%
- **F:** <60%

## Lab Assignments (40%)

Weekly hands-on exercises applying AI coding tools to real problems:

1. **Lab 1:** Prompt Engineering Fundamentals — Write prompts to implement algorithms
2. **Lab 2:** Tool Comparison — Solve the same problem with Copilot, Aider, and Claude Code
3. **Lab 3:** Context Management — Refactor a large codebase using AI with limited context
4. **Lab 4:** Testing AI Code — Write tests for AI-generated functions, fix bugs
5. **Lab 5:** Code Review — Review and improve AI-generated pull requests
6. **Lab 6:** CI/CD Integration — Add AI tools to a CI/CD pipeline

**Submission:** Via GitHub Classroom  
**Late Policy:** 10% penalty per day, up to 3 days late (then 0%)

## Course Project (35%)

Build a meaningful tool or feature using AI-assisted development. Students choose from:

- **Option A:** Extend an open-source project (submit PR upstream)
- **Option B:** Build a personal productivity tool (CLI, web app, script)
- **Option C:** Implement a complex algorithm or data structure with AI assistance

**Deliverables:**
- **Week 3:** Project proposal (1 page)
- **Week 5:** Mid-project check-in (demo + code review)
- **Week 7:** Final presentation (5 min) + code submission

**Evaluation Criteria:**
- Code quality and correctness (40%)
- Effective use of AI tools (30%)
- Testing and documentation (20%)
- Presentation and reflection (10%)

## Weekly Quizzes (15%)

Short (5-10 min) quizzes at the start of each class covering:
- Previous week's lecture concepts
- Assigned readings
- Best practices for AI-assisted development

**Format:** Multiple choice + short answer on Canvas  
**Drop Policy:** Lowest quiz score dropped

## Participation (10%)

Active engagement with course material:
- **In-class participation:** Asking questions, contributing to discussions, pair programming
- **Discord activity:** Helping peers, sharing insights, posting interesting AI coding examples
- **Office hours:** Attending at least once during the semester

## Required Tools

### AI Coding Assistants (at least 2 required)

- **GitHub Copilot** — Free for students via GitHub Student Developer Pack
- **Aider** — Open-source CLI tool (free)
- **Claude Code** — Free tier available via Anthropic
- **Cursor** — Free tier available

### Development Environment

- **Language:** Python 3.10+ (primary) or C++17+ (optional)
- **Version Control:** git + GitHub
- **Testing:** pytest (Python) or gtest (C++)
- **Linting:** ruff, mypy (Python) or clang-tidy (C++)

### LLM API Access (Optional)

- **OpenAI API** — $5 credit provided by course
- **Anthropic API** — Free tier available
- **Local Models** — LM Studio or Ollama (free)

## Course Policies

### Academic Integrity

AI coding tools are **encouraged and required** for this course. However:

- ✅ **Allowed:** Using AI tools for code generation, debugging, refactoring, documentation
- ✅ **Allowed:** Sharing prompts and techniques with classmates
- ✅ **Allowed:** Using open-source code as context for AI tools
- ❌ **Not Allowed:** Submitting code you don't understand or can't explain
- ❌ **Not Allowed:** Copying another student's AI-generated code without attribution
- ❌ **Not Allowed:** Using AI to complete quizzes or exams

**Rule of Thumb:** If you can't explain every line of your submitted code, you haven't learned it.

### Collaboration Policy

- **Lab Assignments:** Work individually, but discuss approaches with peers
- **Project:** Individual work (collaboration requires prior approval)
- **Quizzes:** Individual work, closed-note

### Accommodations

Students with disabilities or requiring accommodations should contact the instructor within the first week of class. All accommodations will be handled in accordance with University policy.

### Attendance

Attendance is not formally graded, but participation is. Missing more than 2 classes may impact your participation grade.

### Late Work

- **Lab Assignments:** 10% penalty per day, up to 3 days (then 0%)
- **Project Milestones:** Extensions granted on a case-by-case basis (email instructor)
- **Quizzes:** No makeups (lowest score dropped)

### Communication

- **Primary:** Canvas Announcements + Discord
- **Email:** Use for private matters only (allow 24-48 hours for response)
- **Office Hours:** Posted on Canvas (drop-in or by appointment)

## Weekly Time Commitment

- **In-Class:** 2 hours/week (lecture + lab)
- **Out-of-Class:** 2-3 hours/week
  - Reading (30 min)
  - Lab assignments (1-2 hours)
  - Project work (variable, ~3-5 hours total across semester)
  - Quiz prep (15 min)

**Total:** ~4-5 hours/week

## Learning Outcomes Mapped to Assessments

| Learning Outcome | Lab Assignments | Project | Quizzes | Participation |
|------------------|-----------------|---------|---------|---------------|
| Write effective prompts | ✓ | ✓ | ✓ | ✓ |
| Use AI coding tools | ✓ | ✓ | | ✓ |
| Manage context effectively | ✓ | ✓ | ✓ | |
| Verify and test AI code | ✓ | ✓ | ✓ | |
| Integrate AI into workflows | ✓ | ✓ | ✓ | |
| Recognize AI limitations | ✓ | ✓ | ✓ | ✓ |
| Apply best practices | ✓ | ✓ | ✓ | ✓ |

## Additional Resources

- **Prompt Engineering Guide:** promptingguide.ai
- **Aider Documentation:** aider.chat
- **GitHub Copilot Docs:** docs.github.com/copilot
- **Claude Code Docs:** docs.anthropic.com
- **Cursor Docs:** cursor.sh/docs

## Questions?

Post in the `#questions` channel on Discord or attend office hours.

---

*Syllabus subject to change. Last updated: February 2026.*
