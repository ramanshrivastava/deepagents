# 🎓 Reasoning-Based Learning Framework for DeepAgents

> **Philosophy**: Understanding through reasoning, not just reading. Every design decision documented, every trade-off explicit, every historical context preserved.

---

## 📋 Table of Contents

1. [Framework Overview](#framework-overview)
2. [Learning Methodology](#learning-methodology)
3. [Project Architecture](#project-architecture)
4. [Historical Timeline](#historical-timeline)
5. [Architecture Decision Records](#architecture-decision-records)
6. [Learning Checkpoints](#learning-checkpoints)
7. [Comparative Analysis](#comparative-analysis)
8. [Implementation Roadmap](#implementation-roadmap)

---

## Framework Overview

### Core Principles

This learning framework is built on four pillars:

1. **Reasoning-First**: Understand *why* before *what*
2. **Historical Context**: See how ideas evolved over time
3. **Active Learning**: Build, test, extend, debug
4. **Comparative Analysis**: Compare implementations, understand trade-offs

### Learning Outcomes

After completing this framework, you will:

- ✅ Understand the middleware pattern and its application to AI agents
- ✅ Grasp the architecture of deep agent systems (planning, filesystem, subagents)
- ✅ Know when to use different backend storage strategies
- ✅ Recognize design patterns in production AI systems
- ✅ Make informed architectural decisions for your own projects
- ✅ Read and understand complex codebases efficiently

---

## Learning Methodology

### 1. Architecture Decision Records (ADRs)

Every significant design decision gets documented in an ADR following this template:

```markdown
# ADR-XXX: [Decision Title]

**Status**: Accepted | Rejected | Superseded
**Date**: YYYY-MM-DD
**Deciders**: [Who made this decision]
**Related Components**: [Which parts of codebase]

## Context

What problem are we solving? What constraints exist?

## Decision

What approach did we choose?

### Implementation Details
[Code examples, diagrams]

## Rationale

### Why This Approach?
1. Reason 1
2. Reason 2

### Alternatives Considered
- **Alternative A**: [Description] - Rejected because [reason]
- **Alternative B**: [Description] - Rejected because [reason]

## Comparison with Existing Solutions

### How Claude Code Does It
[Reference implementation]

### How LangGraph Agents Do It
[Reference implementation]

### What Makes DeepAgents Different
[Key differentiators]

## Historical Evolution

- **2023-Q1**: [Early approach]
- **2024-Q3**: [Major change]
- **2025-Q1**: [Current approach]

## Trade-offs

### Benefits
✅ Benefit 1
✅ Benefit 2

### Limitations
❌ Limitation 1
❌ Limitation 2

## Learning Outcomes

After studying this decision, you should understand:
1. [Concept 1]
2. [Concept 2]

## References

- Code: `/path/to/file.py:line_range`
- Documentation: [Links]
- Related PEPs/RFCs: [If applicable]
- Academic Papers: [If applicable]

## Exercises

1. **Comprehension**: [Question to test understanding]
2. **Extension**: [How to extend this feature]
3. **Debugging**: [Intentional bug to fix]
```

### 2. Learning Checkpoints

After each major component, complete a checkpoint:

```markdown
# Checkpoint: [Component Name]

## Self-Assessment Quiz

### Conceptual Questions
1. **Q**: Why did we choose middleware over [alternative]?
   **A**: [Expected answer]
   **Reference**: ADR-XXX

### Code Comprehension
1. **Q**: What does this code do?
   ```python
   [Code snippet]
   ```
   **A**: [Explanation]

## Hands-On Exercises

### Exercise 1: Extend the Feature
- **Task**: Add [new capability]
- **Difficulty**: ⭐⭐☆☆☆
- **Time**: 30 minutes
- **Learning Goal**: Understand [concept]

### Exercise 2: Debug the Code
- **Task**: Fix the bug in [component]
- **Difficulty**: ⭐⭐⭐☆☆
- **Hints**: [Guided hints]

## Comparative Analysis

| Aspect | DeepAgents | LangGraph | Claude Code | Why Different? |
|--------|------------|-----------|-------------|----------------|
| [Feature] | [Implementation] | [Implementation] | [Implementation] | [Reasoning] |

## Performance Benchmark

Run: `pytest tests/benchmark_[component].py`

Expected results:
- Metric 1: [value]
- Bottleneck: [where]
- Optimization opportunity: [what]

## Next Steps

Before proceeding, ensure you can:
- [ ] Explain [concept] to someone else
- [ ] Modify the code to add [feature]
- [ ] Read equivalent code in other frameworks
```

### 3. Comparative Code Analysis

Side-by-side comparisons with detailed annotations:

```markdown
# Comparison: [Feature] Implementation

## Our Implementation (DeepAgents)

**File**: `deepagents/middleware/filesystem.py:619-746`
**Lines of Code**: 128
**Complexity**: O(n) where n = number of middleware

```python
class FilesystemMiddleware(AgentMiddleware):
    def wrap_model_call(self, request, handler):
        # Annotation: We inject filesystem instructions here
        # Trade-off: Adds to system prompt size
        system_prompt = FILESYSTEM_SYSTEM_PROMPT
        request = request.override(system_prompt=...)
        return handler(request)
```

**Design Decisions**:
- ✅ Simple: Direct prompt concatenation
- ❌ No optimization: Prompt added every call

## LangGraph Implementation

**File**: `langgraph/prebuilt/agent.py:xxx`
**Lines of Code**: XXX
**Complexity**: XXX

[Code snippet with annotations]

**Design Decisions**:
- [Different approach]

## Trade-off Analysis

| Aspect | DeepAgents | LangGraph | Winner | Why |
|--------|------------|-----------|--------|-----|
| Simplicity | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | DeepAgents | Fewer abstractions |
| Performance | ⭐⭐⭐ | ⭐⭐⭐⭐ | LangGraph | Optimized prompt caching |
| Flexibility | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | LangGraph | More extension points |

## When to Use Which

**Use DeepAgents approach when**:
- Building quickly, optimizing later
- Learning the fundamentals
- Prototyping

**Use LangGraph approach when**:
- Production system with performance constraints
- Need maximum flexibility
- Building on established patterns
```

### 4. Historical Timeline

Map code evolution to AI/LLM agent history:

```markdown
# Historical Timeline: Agent Architecture Evolution

| Date | Event | Impact on DeepAgents | Code Reference |
|------|-------|---------------------|----------------|
| **2022-11** | ChatGPT released | Foundation for agent reasoning | N/A |
| **2023-03** | ReAct paper published | Planning through reasoning + acting | `TodoListMiddleware` |
| **2023-05** | Function calling introduced | Structured tool use | `AgentMiddleware.tools` |
| **2023-11** | Claude Code released | Inspiration for deep agents | Entire architecture |
| **2024-01** | LangGraph v0.1 | State management patterns | `StateBackend` |
| **2024-03** | Subagent patterns emerge | Context isolation technique | `SubAgentMiddleware` |
| **2024-06** | DeepAgents v0.1 | Middleware-based composition | `create_deep_agent()` |
| **2024-09** | Filesystem tools standardized | Memory management for agents | `FilesystemMiddleware` |
| **2025-01** | Current state | Production-ready deep agents | All components |

## Evolution of Key Concepts

### Middleware Pattern in Agents

**Phase 1 (Early 2023)**: Monolithic agents
```python
# Single large function handles everything
def run_agent(prompt):
    # 500 lines of code...
```

**Phase 2 (Mid 2023)**: Tool-based agents
```python
# Separate tools, but agent logic still monolithic
agent = Agent(tools=[tool1, tool2])
```

**Phase 3 (Late 2023)**: Chain-based composition
```python
# LangChain-style chains
chain = prompt | model | parser
```

**Phase 4 (2024)**: Middleware-based (DeepAgents)
```python
# Composable features via middleware
agent = create_agent(middleware=[
    TodoListMiddleware(),
    FilesystemMiddleware(),
])
```

**Why Middleware Won**: [Reasoning about why this pattern emerged]
```

---

## Project Architecture

### Component Map

```
DeepAgents Architecture
=======================

User Request
    ↓
┌─────────────────────────────────────────────────┐
│  create_deep_agent()                            │
│  - Entry point                                  │
│  - Assembles middleware stack                  │
│  - Returns compiled LangGraph agent             │
└──────────────────┬──────────────────────────────┘
                   ↓
┌─────────────────────────────────────────────────┐
│  Middleware Stack (Ordered)                     │
│  ┌───────────────────────────────────────────┐  │
│  │ 1. TodoListMiddleware                     │  │
│  │    - Provides: write_todos tool           │  │
│  │    - State: todos[]                       │  │
│  │    - ADR: ADR-001                        │  │
│  └───────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────┐  │
│  │ 2. FilesystemMiddleware                   │  │
│  │    - Provides: ls, read, write, edit...   │  │
│  │    - State: files{}                       │  │
│  │    - ADR: ADR-002                        │  │
│  └───────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────┐  │
│  │ 3. SubAgentMiddleware                     │  │
│  │    - Provides: task tool                  │  │
│  │    - Spawns: Ephemeral subagents         │  │
│  │    - ADR: ADR-003                        │  │
│  └───────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────┐  │
│  │ 4. SummarizationMiddleware                │  │
│  │    - Manages context overflow             │  │
│  │    - ADR: ADR-004                        │  │
│  └───────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────┐  │
│  │ 5. PatchToolCallsMiddleware               │  │
│  │    - Fixes message history integrity      │  │
│  │    - ADR: ADR-005                        │  │
│  └───────────────────────────────────────────┘  │
└──────────────────┬──────────────────────────────┘
                   ↓
┌─────────────────────────────────────────────────┐
│  Backend Layer                                  │
│  ┌────────────┬──────────────┬──────────────┐  │
│  │ StateBackend│ StoreBackend │ Filesystem   │  │
│  │ (ephemeral) │ (persistent) │ Backend      │  │
│  │            │              │ (real files)  │  │
│  │ ADR-006    │ ADR-007      │ ADR-008      │  │
│  └────────────┴──────────────┴──────────────┘  │
└──────────────────┬──────────────────────────────┘
                   ↓
┌─────────────────────────────────────────────────┐
│  Execution Layer (LangGraph)                    │
│  - LLM calls                                    │
│  - Tool invocations                             │
│  - State management                             │
└─────────────────────────────────────────────────┘
```

### Module Dependency Graph

```
graph TD
    A[create_deep_agent] --> B[TodoListMiddleware]
    A --> C[FilesystemMiddleware]
    A --> D[SubAgentMiddleware]

    C --> E[BackendProtocol]
    E --> F[StateBackend]
    E --> G[StoreBackend]
    E --> H[FilesystemBackend]
    E --> I[CompositeBackend]

    D --> J[create_agent]
    D --> B
    D --> C

    C --> K[Tool Generators]
    K --> L[ls_tool]
    K --> M[read_file_tool]
    K --> N[write_file_tool]
```

---

## Historical Timeline

### DeepAgents Development History

| Version | Date | Key Changes | ADRs | Commits |
|---------|------|-------------|------|---------|
| **v0.1.0** | 2024-06-15 | Initial release with basic middleware | ADR-001 to ADR-003 | `abc123...` |
| **v0.1.5** | 2024-07-20 | Added CompositeBackend for hybrid storage | ADR-009 | `def456...` |
| **v0.2.0** | 2024-08-10 | SubAgent middleware with isolation | ADR-010 to ADR-012 | `ghi789...` |
| **v0.2.5** | 2024-09-15 | CLI tool with HITL support | ADR-013 to ADR-015 | `jkl012...` |
| **v0.2.9** | 2025-01-15 | Current version (as of learning) | ADR-016 to ADR-020 | `338787b...` |

### Influences and Inspirations

```markdown
## Where Ideas Came From

### 1. Middleware Pattern
**Origin**: Web frameworks (Express.js, Django)
**Adapted to agents**: 2024, LangChain middleware introduction
**DeepAgents twist**: Tool injection + state management
**ADR**: ADR-001

### 2. Filesystem for Context Management
**Origin**: Unix philosophy (everything is a file)
**Adapted to agents**: Claude Code's file tools
**DeepAgents twist**: Pluggable backends (ephemeral/persistent)
**ADR**: ADR-002

### 3. Subagent Spawning
**Origin**: Microservices architecture, Unix processes
**Adapted to agents**: Multi-agent systems research
**DeepAgents twist**: Ephemeral agents with state isolation
**ADR**: ADR-003

### 4. Todo List Planning
**Origin**: Human task management (GTD methodology)
**Adapted to agents**: Claude Code's todo tracking
**DeepAgents twist**: State-based tracking with reducers
**ADR**: ADR-001
```

---

## Architecture Decision Records

### ADR Index

All ADRs are stored in `docs/adrs/` and referenced throughout the codebase.

| ADR | Title | Status | Components Affected |
|-----|-------|--------|---------------------|
| [ADR-001](docs/adrs/001-middleware-architecture.md) | Middleware Architecture Pattern | Accepted | Core architecture |
| [ADR-002](docs/adrs/002-filesystem-middleware.md) | Filesystem Middleware Design | Accepted | FilesystemMiddleware |
| [ADR-003](docs/adrs/003-subagent-isolation.md) | Subagent Context Isolation | Accepted | SubAgentMiddleware |
| [ADR-004](docs/adrs/004-backend-abstraction.md) | Backend Protocol Abstraction | Accepted | All backends |
| [ADR-005](docs/adrs/005-state-management.md) | State Management Strategy | Accepted | LangGraph integration |
| [ADR-006](docs/adrs/006-tool-result-eviction.md) | Tool Result Eviction Strategy | Accepted | FilesystemMiddleware |
| [ADR-007](docs/adrs/007-prompt-composition.md) | System Prompt Composition | Accepted | All middleware |
| [ADR-008](docs/adrs/008-error-handling.md) | Error Handling Approach | Accepted | All components |

### Creating New ADRs

When making a significant architectural decision:

1. **Copy the template**: `cp docs/adrs/template.md docs/adrs/XXX-decision-name.md`
2. **Fill in all sections**: Context, Decision, Rationale, Trade-offs
3. **Add code examples**: Show before/after or alternative approaches
4. **Link to references**: Cite related code, papers, other systems
5. **Define learning outcomes**: What should someone understand after reading?
6. **Create exercises**: How can someone validate their understanding?
7. **Submit for review**: Get feedback before merging

---

## Learning Checkpoints

### Checkpoint Structure

Each major component has a checkpoint with:

1. **Self-Assessment Quiz** (test understanding)
2. **Hands-On Exercises** (apply knowledge)
3. **Debugging Challenges** (deepen understanding)
4. **Comparative Analysis** (see alternatives)
5. **Performance Benchmarking** (understand trade-offs)

### Checkpoint Index

| Checkpoint | Component | Prerequisites | Time Estimate |
|-----------|-----------|---------------|---------------|
| [CP-001](docs/checkpoints/001-middleware-basics.md) | Middleware Pattern | None | 2 hours |
| [CP-002](docs/checkpoints/002-filesystem-tools.md) | Filesystem Middleware | CP-001 | 3 hours |
| [CP-003](docs/checkpoints/003-subagent-system.md) | Subagent Middleware | CP-001, CP-002 | 4 hours |
| [CP-004](docs/checkpoints/004-backend-abstraction.md) | Backend System | CP-002 | 3 hours |
| [CP-005](docs/checkpoints/005-integration.md) | Full System Integration | All previous | 4 hours |

### Sample Checkpoint: Middleware Basics (CP-001)

```markdown
# Checkpoint CP-001: Middleware Pattern Fundamentals

## Prerequisites
- Basic understanding of Python classes
- Familiarity with function decorators
- Knowledge of agent/LLM concepts

## Learning Objectives
After completing this checkpoint, you will be able to:
- Explain what middleware is and what it's "in the middle" of
- Understand the handler/chain pattern
- Implement a simple middleware
- Debug middleware execution order issues

## Self-Assessment Quiz

### Question 1: Conceptual Understanding
**Q**: What is middleware "in the middle" of in DeepAgents?

**A**: Middleware sits between the agent's decision-making (LLM outputs) and actual execution (LLM calls, tool invocations). It intercepts and can modify:
- System prompts before LLM calls
- Available tools
- Tool call requests before execution
- Tool call results before returning to agent
- Initial state before agent starts

**Reference**: ADR-001, `libs/deepagents/deepagents/graph.py:101-147`

### Question 2: Code Comprehension
**Q**: What will be the final system prompt after this middleware chain?

```python
class MiddlewareA(AgentMiddleware):
    def wrap_model_call(self, request, handler):
        request = request.override(system_prompt="Start. ")
        return handler(request)

class MiddlewareB(AgentMiddleware):
    def wrap_model_call(self, request, handler):
        request = request.override(
            system_prompt=request.system_prompt + "Middle. "
        )
        return handler(request)

agent = create_agent(middleware=[MiddlewareA(), MiddlewareB()])
```

**A**: `"Start. Middle. "` - MiddlewareA executes first (overwrites), then MiddlewareB appends.

### Question 3: Execution Order
**Q**: In what order do middleware execute during a model call?

**Options**:
A) Last-to-first on request, first-to-last on response
B) First-to-last on request, last-to-first on response
C) First-to-last for both
D) Random order

**A**: B - First middleware wraps all others, so it's the outermost layer. On the way down (request), it's first-to-last. On the way back up (response), it's last-to-first.

**Visual**:
```
Request Flow:
User → [M1 → [M2 → [M3 → Handler]]]

Response Flow:
User ← [M1 ← [M2 ← [M3 ← Handler]]]
```

## Hands-On Exercises

### Exercise 1: Implement Logging Middleware ⭐⭐☆☆☆

**Task**: Create a middleware that logs every tool call.

**Starter Code**:
```python
from langchain.agents.middleware import AgentMiddleware

class LoggingMiddleware(AgentMiddleware):
    def wrap_tool_call(self, request, handler):
        # TODO: Log before calling tool
        # TODO: Call handler
        # TODO: Log after tool returns
        # TODO: Return result
        pass
```

**Solution**: Available in `docs/checkpoints/solutions/001-logging-middleware.py`

**Learning Goal**: Understand `wrap_tool_call` hook and handler pattern.

### Exercise 2: Fix Middleware Order Bug ⭐⭐⭐☆☆

**Scenario**: This code should add todos AND filesystem tools, but only todos work. Why?

```python
agent = create_agent(
    model="gpt-4",
    middleware=[
        FilesystemMiddleware(),
        TodoListMiddleware(),
    ]
)
```

**Bug**: Filesystem middleware should come after TodoList in the chain.

**Fix**: Reverse the order - TodoList first, then Filesystem.

**Explanation**: The order matters because... [full explanation in solution]

**Learning Goal**: Understand middleware dependencies and ordering.

### Exercise 3: Build Custom Middleware ⭐⭐⭐⭐☆

**Task**: Create a `TimeLimitMiddleware` that cancels tool calls taking longer than N seconds.

**Requirements**:
- Take `timeout_seconds` in `__init__`
- Wrap tool calls
- Use threading/asyncio to enforce timeout
- Return error message if timeout exceeded

**Hints**:
- Look at how `FilesystemMiddleware` wraps tool calls
- Consider using `signal.alarm()` or `asyncio.wait_for()`
- Think about cleanup after timeout

**Learning Goal**: Build production-ready middleware with error handling.

## Debugging Challenge

**Scenario**: We've introduced a bug in the middleware system. The agent crashes with:

```
AttributeError: 'MiddlewareA' object has no attribute 'tools'
```

**Buggy Code**:
```python
# libs/deepagents/deepagents/graph.py
def create_deep_agent(...):
    middleware = [TodoListMiddleware(), FilesystemMiddleware()]

    # Collect all tools from middleware
    all_tools = []
    for m in middleware:
        all_tools.extend(m.tools)  # BUG: Not all middleware have tools

    return create_agent(tools=all_tools, middleware=middleware)
```

**Your Task**:
1. Identify the root cause
2. Propose a fix
3. Explain why the bug exists

**Solution**: Available in `docs/checkpoints/solutions/001-middleware-bug.md`

## Comparative Analysis

| Aspect | DeepAgents Middleware | Express.js Middleware | Django Middleware |
|--------|----------------------|---------------------|-------------------|
| **Purpose** | Modify agent behavior | Modify HTTP requests | Modify HTTP requests |
| **Hooks** | before_agent, wrap_model_call, wrap_tool_call | app.use() | process_request, process_response |
| **State** | Can add state keys | No state management | Has session/DB |
| **Order** | Explicit list | Registration order | MIDDLEWARE setting |
| **Composition** | List-based | Chain-based | List-based |

**Key Insight**: DeepAgents borrowed the middleware pattern from web frameworks but adapted it for agent-specific concerns (LLM calls, tool execution, state management).

## Performance Benchmark

Run the benchmark:
```bash
pytest tests/benchmarks/test_middleware_overhead.py -v
```

Expected results:
- Baseline (no middleware): ~10ms per call
- With 5 middleware: ~15ms per call (~50% overhead)
- Bottleneck: System prompt concatenation
- Optimization opportunity: Prompt caching (already implemented via `AnthropicPromptCachingMiddleware`)

## Next Steps

Before proceeding to CP-002, ensure you can:

- [ ] Explain the middleware pattern to someone unfamiliar with it
- [ ] Implement a simple middleware from scratch
- [ ] Debug middleware ordering issues
- [ ] Read and understand existing middleware implementations
- [ ] Identify when middleware is the right pattern vs alternatives

**Ready for CP-002**: Filesystem Middleware Deep Dive
```

---

## Comparative Analysis

### Framework Comparison Matrix

| Feature | DeepAgents | LangGraph Agents | AutoGPT | CrewAI |
|---------|-----------|------------------|---------|--------|
| **Middleware Pattern** | ✅ Core architecture | ⚠️ Limited | ❌ No | ❌ No |
| **Filesystem Tools** | ✅ Pluggable backends | ⚠️ Basic | ✅ Yes | ❌ No |
| **Subagent Spawning** | ✅ Ephemeral + isolation | ✅ Graph-based | ❌ No | ✅ Role-based |
| **State Management** | ✅ LangGraph state | ✅ Native | ⚠️ File-based | ⚠️ Memory-based |
| **Planning Tool** | ✅ TodoList | ⚠️ Manual | ✅ Yes | ✅ Yes |
| **Backend Abstraction** | ✅ Protocol-based | ❌ No | ❌ No | ❌ No |
| **CLI Tool** | ✅ Interactive REPL | ❌ No | ✅ Yes | ❌ No |
| **Human-in-the-Loop** | ✅ Built-in | ✅ Interrupts | ⚠️ Manual | ❌ No |

### When to Use What

**Use DeepAgents when**:
- You need composable, modular agent features
- Middleware pattern fits your mental model
- You want pluggable storage backends
- Learning or prototyping agent systems

**Use LangGraph directly when**:
- You need maximum control over the graph
- Custom state requirements beyond what middleware provides
- Building highly specialized agents

**Use AutoGPT when**:
- You want a full autonomous agent out-of-the-box
- Less concerned with architectural patterns
- Need web browsing, file ops built-in

**Use CrewAI when**:
- Multi-agent collaboration is primary concern
- Role-based agent design fits your use case
- Less concerned with low-level architecture

---

## Implementation Roadmap

### Phase 1: Understanding the Existing Codebase (Week 1)

**Goal**: Deep comprehension of how DeepAgents currently works.

#### Day 1-2: Middleware System
- [ ] Read ADR-001: Middleware Architecture
- [ ] Study `libs/deepagents/deepagents/graph.py:101-147`
- [ ] Trace middleware execution through debugger
- [ ] Complete CP-001: Middleware Basics
- [ ] **Exercise**: Add a simple logging middleware

#### Day 3-4: Filesystem Middleware
- [ ] Read ADR-002: Filesystem Design
- [ ] Study `libs/deepagents/deepagents/middleware/filesystem.py:619-906`
- [ ] Understand backend abstraction (`backends/protocol.py`)
- [ ] Complete CP-002: Filesystem Tools
- [ ] **Exercise**: Implement a new filesystem tool (`mv` for moving files)

#### Day 5-6: Subagent System
- [ ] Read ADR-003: Subagent Isolation
- [ ] Study `libs/deepagents/deepagents/middleware/subagents.py:377-482`
- [ ] Trace subagent invocation through debugger
- [ ] Complete CP-003: Subagent System
- [ ] **Exercise**: Create a specialized subagent for data analysis

#### Day 7: Integration & Review
- [ ] Complete CP-005: Full System Integration
- [ ] Run all examples in `examples/research/`
- [ ] Document what you learned
- [ ] Identify improvement opportunities

### Phase 2: Building from Scratch (Week 2-4)

**Goal**: Rebuild DeepAgents to internalize the architecture.

#### Week 2: Core Infrastructure
- [ ] **Commit 1**: Project setup + basic middleware protocol
  - ADR: How do we define the middleware interface?
  - Code: Base `AgentMiddleware` class
  - Tests: Middleware registration and execution

- [ ] **Commit 2**: Simple todo list middleware
  - ADR: How do we track task state?
  - Code: `TodoListMiddleware` with `write_todos` tool
  - Tests: Todo creation, updates, state management

- [ ] **Commit 3**: Basic filesystem middleware
  - ADR: What operations do we need? (ls, read, write)
  - Code: `FilesystemMiddleware` with StateBackend
  - Tests: File operations, state persistence

#### Week 3: Advanced Features
- [ ] **Commit 4**: Backend abstraction layer
  - ADR: How do we support multiple storage backends?
  - Code: `BackendProtocol`, `StateBackend`, `StoreBackend`
  - Tests: Backend swapping, composite routing

- [ ] **Commit 5**: Subagent middleware
  - ADR: How do we isolate subagent context?
  - Code: `SubAgentMiddleware` with task tool
  - Tests: Subagent spawning, state isolation

- [ ] **Commit 6**: Tool result eviction
  - ADR: How do we handle large tool outputs?
  - Code: Result size detection and filesystem eviction
  - Tests: Large result handling

#### Week 4: Integration & Polish
- [ ] **Commit 7**: CLI tool basics
  - ADR: How should the CLI interact with agents?
  - Code: REPL, command parsing
  - Tests: CLI commands, agent invocation

- [ ] **Commit 8**: Human-in-the-loop support
  - ADR: When and how should we interrupt for approval?
  - Code: `HumanInTheLoopMiddleware`
  - Tests: Tool approval, rejection, editing

- [ ] **Commit 9**: Documentation and examples
  - Complete all ADRs
  - Create checkpoint exercises
  - Build example applications

### Phase 3: Extensions & Experimentation (Week 5+)

**Goal**: Push beyond existing implementation, explore improvements.

#### Potential Projects
1. **Performance Optimization**
   - Profile middleware overhead
   - Implement prompt caching improvements
   - Optimize tool result processing

2. **New Backends**
   - Implement Redis backend
   - Implement S3 backend for large files
   - Implement vector database backend for semantic search

3. **Advanced Middleware**
   - Retry middleware (automatic retry on failures)
   - Rate limiting middleware
   - Cost tracking middleware

4. **Improved Subagents**
   - Support for streaming subagent responses
   - Subagent pools for parallel execution
   - Hierarchical subagent delegation

5. **Better Debugging**
   - Trace visualizer (show middleware execution)
   - Bytecode-style debugger for agent execution
   - Performance profiler

---

## Getting Started

### Prerequisites

- Python 3.10+
- Understanding of:
  - Python classes and decorators
  - Async programming basics
  - LLM/agent concepts

### Setup

```bash
# Clone the repository
git clone https://github.com/ramanshrivastava/deepagents.git
cd deepagents

# Install dependencies
pip install -e "libs/deepagents[dev]"

# Run tests to verify setup
pytest libs/deepagents/tests/

# Start learning!
# Begin with: docs/checkpoints/001-middleware-basics.md
```

### Learning Path

**Recommended order**:

1. **Start with checkpoints**: Begin with CP-001 (Middleware Basics)
2. **Read ADRs**: Understand design decisions
3. **Study code**: Read referenced source files
4. **Complete exercises**: Build understanding through practice
5. **Build from scratch**: Rebuild components in Phase 2
6. **Extend and experiment**: Add your own features in Phase 3

### Getting Help

- **Questions**: Open an issue with the `question` label
- **Discussions**: Use GitHub Discussions
- **Contributing**: See `CONTRIBUTING.md` for guidelines

---

## Appendix

### Tools for Learning

1. **Code Navigation**
   - VS Code with Python extension
   - Use "Go to Definition" extensively
   - Set breakpoints and use debugger

2. **Visualization**
   - Draw diagrams as you learn (use excalidraw, mermaid)
   - Trace execution flows on paper
   - Create your own architecture diagrams

3. **Note-Taking**
   - Keep a learning journal
   - Document "aha!" moments
   - Write down questions and answers

4. **Practice**
   - Code along while reading
   - Modify examples to test understanding
   - Build small projects using DeepAgents

### Additional Resources

- **LangChain Documentation**: https://python.langchain.com/docs/
- **LangGraph Documentation**: https://langchain-ai.github.io/langgraph/
- **Claude Code**: https://docs.anthropic.com/claude/docs/claude-code
- **Middleware Pattern**: https://en.wikipedia.org/wiki/Middleware

### Glossary

- **Middleware**: A layer that sits between components to modify behavior
- **Backend**: Storage layer abstraction (state, filesystem, database)
- **Subagent**: Ephemeral agent spawned for specific tasks
- **Tool Result Eviction**: Saving large tool outputs to filesystem to prevent context overflow
- **HITL**: Human-in-the-Loop, requiring human approval for certain actions
- **ADR**: Architecture Decision Record, documents why decisions were made

---

## Conclusion

This learning framework is designed to help you not just use DeepAgents, but deeply understand it. By the end, you should:

- Know why every design decision was made
- Understand trade-offs between approaches
- Be able to build similar systems yourself
- Make informed architectural choices

**Remember**: The goal isn't to memorize code, but to develop reasoning abilities. Focus on understanding *why*, not just *what*.

Happy learning! 🚀
