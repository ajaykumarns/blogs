# Agentic Flutter → NX/React Migration Plan

> **Approach:** Iterative Refinement with Multi-Agent Feedback Loop  
> **Inspired by:** [OpenHands COBOL to Java Migration](https://openhands.dev/blog/20251218-cobol-to-java-refactoring)  
> **Date:** 2026-03-24

---

## TL;DR

Use a **two-agent iterative refinement loop** to migrate a legacy Flutter web app to TypeScript/NX/React:
1. **Migration Agent** — Converts Flutter code to React/TypeScript
2. **Critique Agent** — Evaluates quality, flags issues, scores correctness
3. **Loop** — Repeat until quality threshold is met

---

## 1. The Problem: Legacy Flutter Web App

### Challenges
- **No unit tests** — Nothing to verify correctness
- **No integration tests** — Nothing to verify behavior
- **Flutter-specific patterns** — Need equivalent React patterns
- **State management** — May use Provider, Riverpod, Bloc, or setState
- **Navigation** — Flutter's Navigator vs React Router
- **UI toolkit** — Flutter widgets → React components + Tailwind/CSS

### Goal
Migrate to a modern **NX/React/TypeScript** stack while preserving all business logic and behavior.

---

## 2. The Solution: Iterative Refinement

Based on OpenHands' successful COBOL→Java approach:

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│   ┌──────────────────┐      ┌──────────────────┐              │
│   │   MIGRATION      │      │    CRITIQUE      │              │
│   │    AGENT         │─────►│    AGENT         │              │
│   │                  │      │                  │              │
│   │  Converts Flutter│      │  Evaluates       │              │
│   │  to React/TS     │      │  quality & score │              │
│   └──────────────────┘      └──────────────────┘              │
│            ▲                         │                        │
│            │                         ▼                        │
│            │               ┌──────────────────┐              │
│            │               │  Score Check     │              │
│            │               │  if score < X:   │              │
│            │               │    repeat        │              │
│            │               └──────────────────┘              │
│            │                         │                        │
│            └─────────────────────────┘                        │
│                       (iterate)                                │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. Pre-Migration Assessment (Phase 0)

Before starting, assess the Flutter app:

### 3.1 Codebase Analysis

```bash
# Find all Dart files
find . -name "*.dart" -type f | wc -l

# Find main entry points
find . -name "main.dart" -o -name "lib/main.dart"

# List all dependencies
cat pubspec.yaml

# Identify state management
grep -r "Provider" --include="*.dart" | head -20
grep -r "Riverpod" --include="*.dart" | head -20
grep -r "Bloc" --include="*.dart" | head -20

# Find all screens/pages
find . -name "*screen*.dart" -o -name "*page*.dart"

# Find all models/data classes
find . -name "model*.dart" -o -name "*model.dart"

# Find API/network calls
grep -r "http" --include="*.dart" | grep -v "test"
grep -r "dio" --include="*.dart" | head -10
```

### 3.2 Output: Migration Inventory

Create a mapping document:

| Flutter File/Module | Type | Est. Complexity | React Equivalent |
|---------------------|------|-----------------|------------------|
| lib/main.dart | Entry | Low | App.tsx |
| lib/screens/home.dart | Screen | Medium | HomePage.tsx |
| lib/models/user.dart | Model | Low | User.ts |
| lib/providers/user_provider.dart | State | High | useUserStore.ts |
| lib/services/api.dart | Service | Medium | apiClient.ts |
| lib/widgets/button.dart | Widget | Low | Button.tsx |

### 3.3 NX Workspace Setup

```bash
# Install NX globally
npm install -g nx

# Create new NX workspace
npx create-nx-workspace@latest my-app \
  --preset=apps \
  --appName=my-app \
  --style=ts \
  --packageManager=npm

# Add React
npm install @nx/react

# Generate React app
nx g @nx/react:application my-app
```

---

## 4. Agent Setup

### 4.1 Migration Agent (The Worker)

**Role:** Converts Flutter code to React/TypeScript

**Instructions:**
```
You are a Flutter→React migration expert. Convert the given Flutter code to idiomatic 
React/TypeScript following these rules:

1. **State Management:**
   - Provider → React Context + useReducer or Zustand
   - Riverpod → React Query + Zustand
   - Bloc → useReducer or XState
   - setState → useState

2. **Navigation:**
   - Navigator 1.0 → React Router (useNavigate, useParams)
   - Navigator 2.0 → React Router (Routes, Route)

3. **UI Components:**
   - Flutter widgets → React components
   - Column/Row → Flex (Tailwind)
   - Container → div with styles
   - Text → span/p
   - Button → button element
   - ListView → map() + ul/li

4. **Patterns:**
   - build() → component function returning JSX
   - initState() → useEffect with empty deps
   - dispose() → useEffect cleanup return
   - @override → N/A (React doesn't need this)

5. **Type Conversion:**
   - int/double → number
   - String → string
   - bool → boolean
   - List<Type> → Type[]
   - Map<String, Type> → Record<string, Type> or { [key: string]: Type }
   - dynamic → any (use sparingly)
   - nullable (?) → optional (?) or null | undefined

6. **Business Logic:**
   - Preserve ALL logic
   - Convert async/await as-is
   - Keep validation logic
   - Maintain data transformation

Output: Complete, runnable TypeScript/React code
```

### 4.2 Critique Agent (The Reviewer)

**Role:** Evaluates migration quality, scores it, identifies issues

**Instructions:**
```
You are a code quality reviewer specializing in Flutter→React migrations.

Evaluate the migrated code against the original Flutter code on:

1. **Functional Equivalence (0-40 points)**
   - Does the React code do everything the Flutter code did?
   - Are all user interactions preserved?
   - Are all states handled?

2. **Code Quality (0-20 points)**
   - TypeScript best practices followed?
   - No any types where specific types work
   - Clean component structure
   - Proper separation of concerns

3. **Pattern Correctness (0-20 points)**
   - Appropriate state management choice?
   - Correct React hooks usage?
   - Proper routing?

4. **Completeness (0-20 points)**
   - All files in original app accounted for?
   - No functionality omitted?
   - Imports resolved?

Output: JSON format
{
  "score": 0-100,
  "functional_equivalence": { "score": 0-40, "issues": [] },
  "code_quality": { "score": 0-20, "issues": [] },
  "pattern_correctness": { "score": 0-20, "issues": [] },
  "completeness": { "score": 0-20, "issues": [] },
  "recommendations": []
}
```

---

## 5. The Migration Workflow

### Step 1: Initialize NX Workspace
```bash
cd /home/ubuntu/blogs
# Set up NX/React as target platform
```

### Step 2: Create File Mapping
Map Flutter files to target React files (from Phase 0)

### Step 3: Run Iterative Loop

```python
# Pseudocode for migration loop
QUALITY_THRESHOLD = 85
MAX_ITERATIONS = 5

file_mapping = load_mapping()  # From Step 2

for flutter_file, react_file in file_mapping:
    current_iteration = 0
    current_score = 0
    
    while current_score < QUALITY_THRESHOLD and current_iteration < MAX_ITERATIONS:
        # Migration Agent converts the file
        migration_agent.convert(flutter_file, react_file)
        
        # Critique Agent evaluates
        critique = critique_agent.evaluate(flutter_file, react_file)
        current_score = critique.score
        
        if current_score < QUALITY_THRESHOLD:
            # Get feedback and retry
            feedback = critique.recommendations
            migration_agent.retry(flutter_file, react_file, feedback)
        
        current_iteration += 1
    
    if current_score >= QUALITY_THRESHOLD:
        commit(react_file)
    else:
        flag_for_manual_review(flutter_file)
```

### Step 4: Integration Testing
After individual files pass, verify the whole app works:

```bash
# Build the app
nx build my-app

# Start dev server
nx serve my-app

# Run manual/e2e tests
# (You'll need to create these - see below)
```

---

## 6. Handling Common Flutter→React Migrations

### 6.1 State Management Conversion Guide

| Flutter | React |
|---------|-------|
| `setState` | `useState` |
| `Provider.of<T>(context)` | `useContext(TContext)` |
| `ChangeNotifierProvider` | `useReducer` or Zustand |
| `FutureProvider` | React Query |
| `StreamProvider` | SWR or React Query + refetch |
| `BlocBuilder` | `useReducer` switch or XState |
| `GetXController` | Zustand store |

### 6.2 Widget Conversion Examples

```dart
// Flutter
Column(
  children: [
    Text('Hello'),
    ElevatedButton(
      onPressed: () => print('clicked'),
      child: Text('Click me'),
    ),
  ],
)
```

```tsx
// React
<div className="flex flex-col gap-4">
  <span>Hello</span>
  <button 
    className="bg-blue-500 text-white px-4 py-2 rounded"
    onClick={() => console.log('clicked')}
  >
    Click me
  </button>
</div>
```

### 6.3 Lifecycle Conversion

| Flutter | React |
|---------|-------|
| `initState()` | `useEffect(() => {...}, [])` |
| `dispose()` | `useEffect(() => { return () => {...} }, [])` |
| `didUpdateWidget()` | `useEffect(() => {...}, [deps])` |
| `build()` | Component function body |

---

## 7. Since There Are No Existing Tests...

### 7.1 The Challenge
Without existing tests, how do you verify correctness?

### 7.2 Solution: Create Tests During Migration

**Approach:** For each migrated module:

1. **Analyze Flutter code behavior** → Derive expected inputs/outputs
2. **Write test cases** → Based on observed behavior
3. **Run against React code** → Verify equivalence

### 7.3 Test Generation Agent

Add a third agent to the loop:

```
TEST AGENT: Generate test cases from Flutter source

For each Flutter function/widget:
1. Analyze what it does
2. Identify all possible states
3. Generate input/output test cases
4. Write Jest/React Testing Library tests
```

### 7.4 Test Types to Create

| Test Type | Purpose | Tool |
|-----------|---------|------|
| Unit tests | Individual functions | Jest |
| Component tests | UI components | React Testing Library |
| Integration tests | User flows | Playwright/Cypress |
| Snapshot tests | UI consistency | Jest snapshots |

---

## 8. Scaling to Large Apps

For apps with many files, use the **Large Codebase approach**:

### 8.1 Dependency Analysis
Identify which modules depend on which → migrate in order

```
lib/
├── main.dart        # Entry point (migrate LAST)
├── services/        # Independent (migrate FIRST)
│   └── api.dart
├── models/          # Independent (migrate FIRST)
│   └── user.dart
├── providers/       # Depends on models
│   └── user_provider.dart
├── screens/         # Depends on providers/widgets
│   └── home.dart
└── widgets/         # Independent
    └── button.dart
```

### 8.2 Parallel Migration
Use multiple agents in parallel for independent modules

### 8.3 Progress Tracking
```bash
# Create a tracking spreadsheet or use GitHub Projects
| Module | Status | Score | Iterations | Notes |
|--------|--------|-------|------------|-------|
| models | ✅ Done | 92 | 2 | |
| services | ✅ Done | 88 | 3 | |
| widgets | 🔄 In Progress | 75 | 1 | Needs retry |
```

---

## 9. Required Tools

### 9.1 Software
- [ ] NX workspace
- [ ] React + TypeScript
- [ ] LLM API (OpenAI, Anthropic, etc.)
- [ ] GitHub/GitLab for version control

### 9.2 Optional (for automation)
- [ ] OpenHands SDK or similar agent framework
- [ ] Custom scripts for batch processing

---

## 10. Expected Outcomes

### Timeline Estimate
| App Size | Files | Est. Time |
|----------|-------|-----------|
| Small | < 20 | 2-4 hours |
| Medium | 20-50 | 1-2 days |
| Large | 50-100 | 3-5 days |
| Very Large | 100+ | 1+ weeks |

### Quality Target
- **85+ score** on critique agent = acceptable
- **Manual review** for anything below threshold

---

## 11. Key Success Factors

1. **Start with models/services** — Less UI, more logic, easier to verify
2. **Build incrementally** — Don't migrate everything then test
3. **Preserve business logic** — UI changes, logic stays
4. **Create tests as you go** — Build confidence in migrated code
5. **Iterate** — First pass won't be perfect, that's expected

---

## 12. Next Steps

1. **Inventory the Flutter app** — Run the assessment commands
2. **Set up NX workspace** — Create the target React app
3. **Define file mapping** — Which Flutter file → which React file
4. **Run pilot** — Pick one screen, test the loop
5. **Scale up** — Process all files
6. **Integration test** — Verify the whole app works

---

## Appendix: Quick Reference

### Migration Agent Prompt Template
```
Convert this Flutter code to React/TypeScript:

[INSERT FLUTTER CODE HERE]

Requirements:
- Preserve all business logic
- Use TypeScript with proper types
- Follow React best practices
- Use [preferred state management]
- Output complete, runnable code
```

### Critique Agent Prompt Template
```
Evaluate this React migration against the original Flutter:

Original Flutter:
[INSERT FLUTTER CODE]

Migrated React:
[INSERT REACT CODE]

Score 0-100 on:
- Functional equivalence (40%)
- Code quality (20%)
- Pattern correctness (20%)
- Completeness (20%)

Output JSON with score and specific issues.
```

---

*Plan inspired by OpenHands' Agentic COBOL→Java Migration*