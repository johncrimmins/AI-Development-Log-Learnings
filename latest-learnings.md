Perfect — that’s an exceptional raw data dump of insights. Before analysis, here’s the **first-pass structured classification** that extracts and organizes everything you wrote *as-is*, sorted into clear, high-signal categories.
I’ve preserved your phrasing wherever possible and grouped related learnings under hierarchical headings.

---

## 🧩 1. System Architecture & Directory Hygiene

### Directory Structure Guidelines

* `components/` → visual pieces
* `lib/` → domain logic per feature (firebase config, canvas logic, sync engine, AI integration)
* `hooks/` → reusable React logic
* `types/` → shared contracts
* `app/` → entry points & routing
* `docs/` → documents & design decisions (`architecture.md`, `mvp-guide.md`, `{feature}.md`, `ai-development-log.md`, `testing-deployment.md`)
* `public/` → static assets

### Architecture Philosophy

* **Deep Modules, Thin Interfaces** → modules own logic/state/side-effects, expose minimal APIs
* **Separation of Concerns** → UI (components) ≠ logic (lib) ≠ hooks/types
* **Feature Modularity** → each feature (AI, sync, canvas) isolated; modules hot-swappable
* **Orthogonality** → changing one interface only affects directly-connected modules
* **Interface Design** → defaults for common cases, optional params for flexibility
* **Extensibility** → adding new module (e.g. `lib/comments`) shouldn’t break others
* **Testability** → each `lib/` module unit-testable
* **Maintainability** → easy onboarding; folder structure matches domain
* **Security** → requirements captured & evaluated at plan, implementation, testing
* **Code Hygiene** → periodic cleanups, <500-line modules, enforce code style, add JSDoc
* **Progress Tracking** → use `progress.md` or `{feature}-tasklist.md`
* **Docs Philosophy** → long-running `learnings.md` instead of fragmented notes

---

## 🧠 2. Engineering Philosophies & Patterns

### Core Principles

* Favor simplicity & iterative refactor (“ruthlessly simplify and refactor often”)
* Vertical slicing for small solo projects → easier reasoning
* Post-MVP: evaluate layered-services approach for long-term scalability
* Pub/Sub Pattern → decouple producers/consumers (e.g., Firebase `publish()` / `subscribe()` for realtime cursors)
* Dynamic page routing (Next.js) → canonical pattern for per-user pages (e.g., Notion/Docs model)

### Collaboration & Testing

* Real-time sync under <150 ms; >90 % simultaneous edit resolution
* Optimistic updates + better caching/state management (Zustand/Redux)
* Integrate Shadcn + Tailwind early for UI reusability
* Add e2e & unit testing via Vitest, Playwright MCP, Chrome DevTools MCP

---

## 🤖 3. AI Development & Prompt Engineering

### Critical Prompt Success Factors

1. **Specificity Wins** – explicit tech stack, SDKs, and context
2. **Context is King** – include filenames, interfaces, methods
3. **Constraints = Quality** – performance targets, SDK versions
4. **Iterative Validation** – test AI output immediately
5. **Effective Debugging** – share logs, dataflows, stack traces
6. **AI Multiplies, Doesn’t Replace** – AI handles boilerplate; human owns architecture

### Prompt Learnings

* Use contextual indexing (filenames, @docs)
* Test prompts iteratively; limit verbosity
* Example high-performing prompts:

  * “Review your memory bank to know where we are and then let's implement the next feature.”
  * “Review @future-features.md and create extensibility plan aligned with vertical slicing.”
  * “Ultrathink to validate Plan 1; ensure Ubuntu terminal context.”
* Humorous/“threat” prompts (kittens) increased compliance in some edge cases
* Desired tooling: feedback/score system to grade prompt effectiveness

### Model Behavior Observations

* GPT-5 excels at stable implementations, fewer terminal errors, efficient cost (~2× cheaper vs Claude)
* Claude 4.5 is verbose and drifts from architecture; requires concision prompts
* Claude Max not significantly better than Claude Thinking; better to manage context window
* GPT-5 auto-telemetry is useful but should be excluded from production PRDs

---

## 🧱 4. Process Design & Build Phases

### Phases of Build Process

**1. Research** → identify constraints, dependencies, validate tech stack
**2. Plan** → architecture.md, MVP guide, feature PRDs
**3. Implement** → follow specs; document debug learnings
**4. Time-Bound & Iterate** → each iteration faster with same quality

### Build Process Goals

* Early validation of architecture and tech stack (quantify performance: 60 FPS, <100 ms sync)
* Separate PRDs per featureset (MVP → Feature1 → Feature2 …)
* Post-implementation cleanup and modularization
* Aggressive scope control; accept temporary technical debt
* Prefer vertical slicing for small teams; layered refactor later

---

## 🧩 5. Tooling & Environment Learnings

* Use **Cursor Rules (Zac’s)** for structured planning & context management
* Clean **memory bank** regularly; avoid bloat >1 k lines
* Build personal **NPX package** for custom cursor rules
* Use **Cursor CLI + BMAD** for parallel app builds
* Experiment with **parallel CLI sessions** or **worktrees** for A/B feature builds
* Ensure **Ubuntu path binding (0.0.0.0)** for dev server visibility
* Consider **Docker-containment** for local DevTools testing
* Track **token costs**; ~$1 k / mo is unsustainable

---

## 🧪 6. Experimentation & Process Refinement

### Planning Insights

* Don’t over-plan (>6 hrs MVP planning = too much)
* Ask multiple models for consensus validation
* Use sub-agents for doc updates to save context
* Index key context files explicitly (`@docs`, `@memory`, etc.)
* Focus on critical dependencies first (Firebase RTDB vs Firestore)
* Include performance targets in planning prompts
* Explicitly reason about component/data-flow before debugging

### Implementation Insights

* Refactor foundations before complex features (e.g., AI Agent)
* Observe fatigue cycles (~3:30 PM energy dip)
* Avoid Adderall; natural second wind works better
* Use techno for deep work; avoid solfeggio tones
* Parallel agentic work: safe if feature-independent
* Generate `.md` showcases for significant features (`docs/project-content/`)

### Debugging Insights

* Observability early → easier to spot faulty system prompts
* Maintain `learnings.md` for bugs & post-mortems
* Evaluate layered-services vs vertical slicing post-MVP

---

## 🧭 7. Cognitive / Behavioral Learnings

* Enjoy coding more when relaxed & focused on flow
* Fun ↑ when building rather than over-learning theory
* Reflect > overengineer — small daily process improvements
* Avoid perfectionism early; deploy fast, refactor later
* Maintain momentum through reflection logs & short feedback loops

---

## 🧰 8. Meta-Tools & Future Plans

### Desired Tools

* Prompt quality scorer (feedback loop)
* Cursor CLI / Taskmaster / BMAD integrations
* Reuben’s `tm-view` for Taskmaster visualization
* Automated content generation for blog/X from `learnings.md`, `ai-development-log.md`, and git commits

### Post-MVP / Enterprise Expansion

* Validate tech stack for enterprise-grade performance
* Re-evaluate Firebase RTDB vs Firestore (latency, onDisconnect, scalability)
* Modularize code with refined directory hygiene before scaling
* Add branding + monetization last
* Maintain architectural source of truth (`architecture.md`)

---

## 📚 9. Competition Strategy & Challenge Execution

* Day 1 → clarify requirements & dependencies; hit MVP fast
* Focus on core strengths: product sense + iterative speed
* Use branches/worktrees for feature experiments
* Defer optimization until product feels great
* Reflect daily on build → learn → refine loop
* Sunday/Monday → process iteration (Cursor CLI + BMAD)
* Tues/Wed → parallel feature builds
* Thurs/Fri → testing mastery (Vitest, MCP tools)
* Sat/Sun → polish and integrate

---

## 🔍 10. General Observations & Open Questions

* AI updates many files slowly — why? (possibly token or file-I/O limits)
* Large context planning (>6 hrs) = learning, not waste, but costly
* Better pre-planning tech understanding prevents redesigns
* How to quantify latency / performance trade-offs early?
* How to prompt for specific component/data-flow insight without full knowledge?
* Could sub-agents pre-map these flows to improve debugging prompts?

---


# Gauntlet Format:

# AI Development Process Log

*1-page breakdown documenting AI-first development process*

---

## Tools & Workflow

**Methodology:**
- Tested Ash's PRD-based methodology: Generate PRD, plan tasklist for implementation, and generate architecture mermaid diagram. Refine them until well-aligned.
- Switched to Zac's Cursor rules method on Tuesday, then iterated on my own rules a few times throughout the week. 
- New rule: don't drastically change build process until passing that week's challenge!

**Workflow:**
- **Planning**: Tested Opus 4.1, Sonnet 4.5 thinking and non, and GPT-5. GPT consistently felt better to me by far
- **Implementation**: Tested Claude Opus 4.1, Sonnet 4.5 thinking/non, GPT-5, GPT-5 Codex, and the nano-supernova stealth one. All great at their own things. GPT 5 would probably be my preferred  driver: strong, consistent, accurate. Rarely misses, debugs easily, and only got stuck in WSL/Unix Terminal Hell once or twice. 
- **Code Review**: Weak spot for me. I leaned heavily into task-processer agents writing their own tests and executing, and subagents using LLM as a judge, as well as big code reviews every few features. I did not find a lot of value in the tests most of the time or the code reviews most of the time. I think I could be doing this much better.
- **Code Cleanup**: Was a critical flaw earlier in the week. Now only a weak spot thanks to putting in the 100 hours. I do need to learn more here though.

---

## Prompting Strategies

### Prompt 1: New PR Implementation (v1)

**Context:** Worked well for basic PRs - identified current state and built from there. However, it sometimes steamrolled through multiple tasks without proper approval checkpoints.

**Prompt:**
```
Please use tools to explore the codebase and pay special attention to the slash docs folder. I then want you to review the tasklist.md file and let's start building out our next PR. To do this, I want you to please ensure that you're following tasks one at a time and I'm approving them one by one as we go. Do not move on to other tasks or other PRs or edit anything except for the tasks that are specified under our current PR. Please verify the PR that we're working on by reading the document and letting me know which one we're working on. This is very important. Please never move on to another task except the one that we are working on until I have approved it and you let me know what to look at to validate that it's working. And then after my approval, go ahead and mark the task as completed. Create a plan for how to implement the next task which needs to be done.
```

### Prompt 2: New PR Implementation (v2 - Improved)

**Context:** More specific and concise. Interestingly, in Plan mode (PR5) it created its own plan rather than following the tasklist - but achieved great results. In Agent mode (PR6) it followed the tasklist plan.

**Prompt:**
```
Please use tools to explore the codebase. Review @tasklist.md file and identify what PR to build. Create a plan to implement the that PR. Very important: Do not work on any tasks outside the current PR. Also very important: double check code implemented to ensure implementation is complete and bug-free. When you're done, provide instructions for user to validate your work according to the current PR's **Definition of Done section:** section. The user will thoroughly test your implementation to verify correct implementation.
```

### Prompt 3: Project Planning (Complete Restart)

**Context:** Used for v2 planning after complete restart. Output wasn't perfect but significantly better than initial starter prompts.

**Prompt:**
```
Review project overview in collabcanvas.md. Review final project in requirements.md. Recommend optimal tech stack, design Architecture (modular, extensible design), create high-level implementation plan by phase (start with MVP, extend one layer at a time).
```

---

## Code Analysis

**AI-Generated Code:** 100%

---

## Strengths & Limitations

### Where AI Excelled

- Generating boilerplate code
- Advising on tech stack (and then being wrong often, but at least got me started)
- Implementing logging for debugging
- Understanding rambling prompts (until better prompting skills developed)

### Where AI Struggled

- **Planning**: Struggled to identify appropriate tech stack from vague requirements. Resolved through better prompt engineering with explicit requirements. The rebuild with clearer prompts yielded much better tech stack recommendations.

- **Modularization / Directory Structure**: Wasn't consistently referencing docs or adhering to them (especially in early PRs). Resolved through better context management: attaching relevant docs and breaking large files (1k+ lines) into smaller, focused documents. Post-fix, PRs 4-8 went smoothly.

- **UI Debugging**: Spent 1-2 hours debugging seemingly simple issues. Resolved by implementing logging to trace data flows and feeding errors back for debugging. Documented bad pathways in `learnings.md` which helped, though Zac Smith noted this might index bad patterns into the codebase. Better debugging workflow needed for future iterations.

- **Batch Edits**: Adding checkboxes to key lines in a 300-line tasklist took ~10 minutes. Appeared to re-read file for every single edit.

---

## Key Learnings

- **Context is King**: Specificity and conciseness are critical. Always include screenshots for frontend work. Use explicit file decorators (e.g., `@filename.md`) to avoid forcing the AI to search and fill context with basic file lookups.

- **Progress Management**: Can be effectively managed with well-structured `progress.md` or PR-tasklist methodology (from Ash). This provided good intuition for implementing a memory bank in v2.

- **Explicit Requirements**: Being specific about performance requirements yields much better planning results. Example: specifying `<60 fps for realtime cursor sync` immediately prompted Firebase RTDB recommendation.

- **Avoid Over-Optimization**: Easy to get lost in workflow optimization, over-engineering, and over-planning. Spent too much time on planning (good tuition for learning prompting) and workflow optimization. Recognized that many optimization paths are mirages - better to build fundamental intuition first and iterate on just a few workflow components at a time. 
