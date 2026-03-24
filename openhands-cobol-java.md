# Agentic COBOL to Java Migration with OpenHands

> **Source:** [OpenHands Blog](https://openhands.dev/blog/20251218-cobol-to-java-refactoring)  
> **Complexity:** Intermediate  
> **Time to digest:** 25-35 minutes

---

## 1. Why This Matters

**The scale of the problem:**
- **200+ billion lines** of COBOL code exist today
- **80%** of world business systems run on COBOL
- **95%** of credit/debit card transactions still use COBOL (as of 2020)
- **47%** of organizations struggle to fill COBOL roles
- Salaries rising **25% annually**
- By 2027, **92% of remaining COBOL developers will have retired**

This is one of the biggest enterprise modernization challenges — and AI agents are now solving it.

---

## 2. The Problem with Traditional Approaches

- High failure rates
- COBOL's unique syntax is difficult for human teams
- Converting syntax ≠ preserving business logic
- Converted code needs to be maintainable

---

## 3. The Solution: Iterative Refinement Pattern

Instead of a one-shot conversion, OpenHands uses a **feedback loop** with multiple agents:

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│   ┌──────────────────┐      ┌──────────────────┐              │
│   │  REFACTORING     │      │    CRITIQUE      │              │
│   │    AGENT         │─────►│    AGENT         │              │
│   │                  │      │                  │              │
│   │  Converts COBOL  │      │  Evaluates       │              │
│   │  to Java         │      │  quality & score │              │
│   └──────────────────┘      └──────────────────┘              │
│            ▲                         │                        │
│            │                         ▼                        │
│            │               ┌──────────────────┐              │
│            │               │  Score Check     │              │
│            │               │  if score < threshold:           │
│            │               │    repeat with   │              │
│            │               │    feedback      │              │
│            │               └──────────────────┘              │
│            │                         │                        │
│            └─────────────────────────┘                        │
│                       (iterate)                                │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Two Agents, One Loop

1. **Refactoring Agent** — Converts COBOL to Java
   - Preserves business logic
   - Uses Java naming conventions
   - Implements error handling
   - Adds documentation

2. **Critique Agent** — Evaluates the conversion
   - Scores: correctness, code quality, completeness, best practices
   - Produces structured report with specific issues
   - If not good enough → loop back with feedback

---

## 4. The Code Pattern

```python
from openhands import Agent

while current_score < QUALITY_THRESHOLD and iteration < MAX_ITERATIONS:
    # Refactoring agent converts COBOL to Java
    refactoring_conversation.send_message(refactoring_prompt)
    refactoring_conversation.run()

    # Critique agent evaluates the conversion
    critique_conversation.send_message(critique_prompt)
    critique_conversation.run()

    # Parse the score and decide whether to continue
    current_score = parse_critique_score(critique_file)
```

---

## 5. Example: COBOL → Java Conversion

### Before (COBOL)
```cobol
1000-MAIN-PROCESS.
    DISPLAY "CUSTOMER MANAGEMENT SYSTEM"
    EVALUATE TRUE
        WHEN OP-ADD
            PERFORM 2000-ADD-CUSTOMER
        WHEN OP-UPDATE
            PERFORM 3000-UPDATE-CUSTOMER
        WHEN OP-DELETE
            PERFORM 4000-DELETE-CUSTOMER
    END-EVALUATE.
```

### After (Java)
```java
public class CustomerManagement {
    public void mainProcess() {
        System.out.println("CUSTOMER MANAGEMENT SYSTEM");
        switch (operation) {
            case ADD -> addCustomer();
            case UPDATE -> updateCustomer();
            case DELETE -> deleteCustomer();
            default -> System.out.println("INVALID OPERATION");
        }
    }
}
```

The agent:
- Converts `EVALUATE TRUE / WHEN` → Java switch expressions
- Converts `PERFORM` → method calls
- Makes it idiomatic Java, not just syntactic translation

---

## 6. Try It Yourself

### Prerequisites
```bash
export LLM_API_KEY="your-api-key"
cd software-agent-sdk
uv run python examples/01_standalone_sdk/31_iterative_refinement.py
```

### Resources
- **Code:** [examples/01_standalone_sdk/31_iterative_refinement.py](https://github.com/OpenHands/software-agent-sdk/blob/main/examples/01_standalone_sdk/31_iterative_refinement.py)
- **Documentation:** [Iterative Refinement Guide](https://docs.openhands.dev/sdk/guides/iterative-refinement)
- **Test Data:** [AWS CardDemo application](https://github.com/aws-samples/aws-mainframe-modernization-carddemo/tree/main/app/cbl) — representative mainframe app for testing

---

## 7. Scaling Up: Large Codebase SDK

For enterprise systems (millions of lines, thousands of programs), the basic pattern isn't enough. OpenHands' **Large Codebase SDK** adds:

| Feature | Purpose |
|---------|---------|
| **Dependency Analysis** | Identify independent components, optimal migration order |
| **Parallel Orchestration** | Process multiple files simultaneously |
| **Progress Tracking** | Dashboards to monitor modernization status |
| **Semantic Equivalence Verification** | Ensure new Java behaves exactly like COBOL |

### Specialized Workflows
- CICS transactions → Java equivalents
- JCL jobs → modern job scheduling
- VSAM file handling → database/file solutions

---

## 8. Key Takeaways

1. **Iterative refinement > one-shot conversion** — agent loops until quality threshold met
2. **Two-agent pattern** — one does work, another checks; feedback drives improvement
3. **Preserve semantics, not just syntax** — the goal is functionally equivalent, maintainable code
4. **Scales to enterprise** — large codebase SDK handles millions of lines
5. **Real-world problem** — this is a massive enterprise challenge that AI is uniquely positioned to solve

---

## 9. Questions to Ponder

1. What other legacy languages could use this pattern? (Fortran? PL/I?)
2. How do you verify semantic equivalence beyond unit tests?
3. What are the risks of fully automated migration vs. human-in-the-loop?
4. How would you handle COBOL's infamous "paragraphs" and "sections" in Java?

---

## 10. Related Concepts

- **Program transformation** — formal code migration
- **Technical debt** — legacy systems as debt
- **Refactoring agents** — AI that improves its own output
- **Multi-agent协作** — multiple AI agents working together

---

**Next:** [Intent Formalization (RISE MSR)](./risemsr-intent-formalization.md)