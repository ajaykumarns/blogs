# Intent Formalization: A Grand Challenge for Reliable AI Coding

> **Source:** [RISE MSR Blog](https://risemsr.github.io/blog/2026-03-05-shuvendu-intent-formalization/)  
> **Author:** Shuvendu K. Lahiri (Microsoft Research RiSE)  
> **Complexity:** Advanced (assumes familiarity with verification, LLMs)  
> **Time to digest:** 60-90 minutes

---

## TL;DR

AI can write code, but **who checks it does what you actually meant?**  
The key challenge is **intent formalization** — translating vague human intent into precise, checkable specifications. Early research shows:
- LLMs can generate useful specifications
- Interactive formalization helps developers catch more bugs
- End-to-end pipelines can produce provably correct code from informal prose

---

## 1. The Problem: The Intent Gap

> "Given a list of integers, remove duplicates."

What does this mean?
- **Interpretation A:** Keep one copy of each element → `[1,2,3,2,4]` → `[1,2,3,4]`
- **Interpretation B:** Remove all elements that appear more than once → `[1,2,3,2,4]` → `[1,3,4]`

An LLM typically produces Interpretation A (using `dict.fromkeys`). But if you meant Interpretation B, the code is **silently wrong**.

This is the **intent gap** — the semantic distance between what a user means and what a program does.

### AI Amplifies the Problem

| Traditional Coding | AI Coding |
|-------------------|-----------|
| Human writes, human reviews | AI writes, human may not review |
| Ratio: 1:1 (code examined:code written) | Ratio: 1:100+ (vibe coding) |
| Errors caught in review | Plausible-looking bugs slip through |

---

## 2. The Solution: Intent Formalization

**Intent Formalization** = Automatically translating informal user intent into **formal, checkable specifications**.

Instead of asking "can AI write code?", we ask: **"can AI help us specify what the code should do — and verify it?"**

### The Specification Spectrum

```
Informal Intent (natural language)
         │
         ▼
┌──────────────────────────────────────────────────────────────┐
│  LEVEL 1: Tests (input/output examples)                      │
│  "remove_duplicates([1,2,3,2,4]) should return [1,3,4]"     │
│  → Lightweight, language-agnostic, immediate                 │
├──────────────────────────────────────────────────────────────┤
│  LEVEL 2: Code Contracts (assertions, pre/postconditions)   │
│  "assert all(numbers.count(x) == 1 for x in result)"        │
│  → Executable specifications, runtime checking               │
├──────────────────────────────────────────────────────────────┤
│  LEVEL 3: Logical Contracts (Dafny, F*, Verus)              │
│  "forall x :: x in result <==> (InArray(a,x) && InArray(b,x))"│
│  → Machine-checked proofs, SMT solvers                       │
├──────────────────────────────────────────────────────────────┤
│  LEVEL 4: Domain-Specific Languages (DSLs)                  │
│  → Complete formal spec, provably correct code synthesized   │
└──────────────────────────────────────────────────────────────┘
```

**Key insight:** These levels are complementary, not alternatives. Progress at any level enables progress at others.

---

## 3. Early Research Results

### 3.1 LLMs Can Generate Meaningful Specifications

On the **Defects4J** benchmark (hundreds of real Java bugs):
- LLM-generated postconditions caught **1 in 8 real bugs**
- Including bugs **missed by Daikon** (classic invariant detector)
- GPT-4 significantly outperformed GPT-3.5 and CodeLlama

Beyond postconditions:
- **ClassInvGen**: Synthesizes class invariants for C++ data structures
- **VeriStruct**: Verifies entire data-structure modules in Verus

> LLMs produce specs encoding **real semantic understanding**, not just syntactic patterns.

### 3.2 Measuring Specification Quality

**The Core Problem:** There's no oracle for specification correctness — only the user knows their intent.

**Two Automated Metrics:**

| Property | Definition | How to Measure |
|----------|------------|----------------|
| **Soundness** | Specification doesn't reject valid implementations | Passes all tests |
| **Completeness** | Specification catches incorrect implementations | Detects output mutations |

**Example:** A GPT-4 generated Dafny spec labeled "strong" by experts:

```dafny
ensures forall x :: x in result ==> (InArray(a, x) && InArray(b, x))
ensures forall i,j :: 0<=i<j<|result| ==> result[i] != result[j]
```

**Automated metrics found it incomplete!** The `==>` should be `<==>` (bi-implication). Without it, the empty list trivially satisfies the spec.

These metrics enabled **Auto-Verus**: 3.6× higher proof accuracy than GPT-4o zero-shot.

### 3.3 Interactive Intent Formalization: TiCoder

```
┌─────────────────────────────────────────────────────────────┐
│  TiCoder: Interactive Test-Driven Intent Formalization     │
│                                                             │
│  1. Generate candidate tests for ambiguous inputs          │
│  2. Ask user: Yes/No/Undef                                  │
│  3. Prune incorrect candidates via execution               │
│  4. Remaining candidates are more likely correct           │
└─────────────────────────────────────────────────────────────┘
```

**Example Interaction:**

```
Prompt: "Find shared elements from two lists"

Generated tests:
- common([1,2,3],[2,3,4]) == [2,3]  → User: Yes
- common([1,2,2],[2,2,3]) == [2,2]  → User: No  ← Disambiguates!
```

By rejecting test 2, user signals: "result should be a set, not multiset"

**User Study Results (15 professional developers):**
- ✅ Developers correctly evaluated code **~2× more often** with TiCoder (p < 0.001)
- ✅ Cognitive load **dropped significantly** (p = 0.007)
- ✅ Majority **preferred TiCoder** over baseline

### 3.4 End-to-End Verified Pipelines: 3DGen

At the far end of the spectrum: **3DGen** demonstrates full intent formalization:

1. **Multi-agent AI** translates informal RFC prose → formal DSL spec
2. **Symbolic test generation** provides feedback for refinement
3. **Verified compilation** via EverParse → provably correct C/Rust parsers

**Result:** Verified parsers for **20 network protocol formats** (DNS, TLS, QUIC) — from informal prose to deployable, memory-safe code.

---

## 4. Research Agenda: 7 Open Problems

### 1. From Benchmarks to Real-World Systems
- Current results target self-contained functions
- Real software has: side effects, mutable state, concurrency
- **Challenge:** What does "postcondition" mean for async handlers? ML pipelines?

### 2. Change Intent & Compositionality
- Most development is **changing existing code**, not writing fresh
- Intent = NL change description + existing code + tests + specs
- **Challenge:** Formalize what should change, compose with existing specs

### 3. Cost-Effective Clarification
- Value of spec = bugs prevented
- **Challenge:** Rank specs by expected impact, prioritize without exhaustive candidate enumeration

### 4. Automated Metrics for Spec Validation
- No oracle → user is the only source of truth
- **Challenge:** Combine tests, mutation analysis, user feedback, cross-checking

### 5. Rich Logics & Quantifiers
- Verification languages use: quantifiers, recursive predicates, ghost variables
- LLMs struggle with these
- **Challenge:** Handle complex logical contracts

### 6. Human-AI Interaction for Specification
- TiCoder's approve/reject is just the start
- **Challenge:** Natural language explanations, confidence-calibrated suggestions, templates

### 7. Integration into Developer Workflows
- From issue creation → code review → CI/CD
- **Challenge:** Specs become the primary interface between human intent and machine behavior

---

## 5. Key Concepts Explained

| Term | Meaning |
|------|---------|
| **Intent gap** | Semantic distance between what user means and what code does |
| **Intent formalization** | Translating informal intent into formal, checkable specs |
| **Postcondition** | Formal assertion about what a function must return |
| **Class invariant** | Property that holds for all methods in a class |
| **Soundness** | Spec doesn't reject valid implementations |
| **Completeness** | Spec catches incorrect implementations |
| **Vibe coding** | Karpathy's term: describe intent, accept AI code, "forget code exists" |
| **Autoformalization** | Translating full NL specs into formal logic (different from intent formalization) |

---

## 6. Related Work

| Area | What It Does | Intent Formalization's Role |
|------|-------------|----------------------------|
| **Specification mining** (Daikon) | Infers invariants from execution traces | LLM-based generation transcends observed behavior |
| **LLM code generation** (HumanEval) | Evaluates correctness via pass@k | Shifts to "do specs capture intent?" |
| **Formal verification** (SMT, Dafny, Verus) | Mature checking infrastructure | Provides missing input: specs themselves |
| **LLMs for verification** | Makes verification succeed | Focuses on given programs, not capturing intent |

---

## 7. Key Takeaways

1. **The bottleneck is not code generation — it's specification**
2. **Intent formalization is not autoformalization** — it's a cost-effective spectrum
3. **LLMs can generate specs** — but need better metrics to evaluate them
4. **Interactive formalization works** — a few user approvals yield big correctness gains
5. **Full pipeline exists** — informal prose → DSL → verified code (3DGen)
6. **The research agenda is massive** — 7 substantial open problems

---

## 8. Questions to Ponder

1. How would you apply intent formalization to your own code reviews?
2. What would "TiCoder for mobile development" look like?
3. How do you validate specs when the user doesn't know what they want?
4. Could vibe coding work if specs were mandatory before code generation?
5. What's the minimum spec level needed for safety-critical systems?

---

## 9. References & Further Reading

- [1] Karpathy - "Vibe Coding" (2025)
- [2] Endres et al. - "LLMs Transform NL into Postconditions" (FSE 2024)
- [3] Lahiri et al. - "TiCoder" (arXiv 2022)
- [4] Dafny: Automatic Program Verifier
- [5] F* - Dependent Types and Effects
- [6] Verus - Verifying Rust Programs
- [10] Z3 - Efficient SMT Solver
- [11] Defects4J Database
- [12] Daikon - Invariant Detector
- [13] ClassInvGen (SAIV 2025)
- [14] VeriStruct (TACAS 2026)
- [15] Lahiri - "Evaluating LLM-driven Intent Formalization" (FMCAD 2024)
- [16] HumanEval Benchmark
- [17] Misu et al. - "AI-Assisted Dafny Synthesis" (FSE 2024)
- [18] Chen et al. - "Auto Proof Generation for Rust" (ICLR 2025)
- [19] Fakhoury et al. - "LLM-Based Test-Driven Code Generation" (IEEE TSE 2024)
- [20] Fakhoury et al. - "3DGen" (ICSE 2025)
- [21] EverParse - Verified Binary Format Parsers
- [22] SpecTra - Spec-guided Code Translation

---

**Next:** [Agentic Skills (Google Cloud Tech)](./google-agentic-skills.md)