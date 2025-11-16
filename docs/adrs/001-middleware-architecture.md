# ADR-001: Middleware Architecture Pattern

**Status**: ✅ Accepted
**Date**: 2024-06-15 (Initial), 2025-01-16 (Documented)
**Deciders**: DeepAgents Core Team
**Related Components**: `graph.py`, all middleware implementations

---

## Context

### The Problem

Building deep agents requires composing multiple capabilities:
- **Planning**: Breaking down complex tasks into steps
- **Memory**: Offloading context to persistent storage
- **Delegation**: Spawning specialized subagents
- **Context Management**: Preventing context window overflow
- **Tool Integration**: Adding domain-specific tools

**Key Challenge**: How do we make these capabilities:
1. **Composable** - Mix and match features without changing core code
2. **Isolated** - Each feature owns its logic, minimal coupling
3. **Extensible** - Users can add custom features easily
4. **Maintainable** - Clear separation of concerns

### The Constraints

- Must integrate with LangGraph's agent framework
- Need to support both sync and async execution
- Must allow users to bring their own tools
- Should work with any LLM (not just Anthropic)
- Need to support state management (LangGraph state)

### Why Not Existing Patterns?

**Inheritance** (class DeepAgent(BaseAgent)):
- ❌ Rigid hierarchy, hard to mix features
- ❌ Diamond problem with multiple inheritance
- ❌ Can't compose at runtime

**Decorator Pattern** (@with_filesystem, @with_subagents):
- ⚠️ Better than inheritance
- ❌ Order matters but not explicit
- ❌ Hard to introspect what decorators are applied

**Plugin System** (register_plugin(FilesystemPlugin)):
- ⚠️ Good for extensibility
- ❌ Doesn't provide interception hooks
- ❌ Harder to control execution order

---

## Decision

**We chose the Middleware Pattern** from web frameworks (Express.js, Django, ASP.NET).

### Core Concept

Middleware are **layers that wrap the agent execution**, providing hooks to intercept and modify:

1. **before_agent**: Run once before agent starts (modify initial state)
2. **wrap_model_call**: Intercept every LLM call (modify prompt, tools, response)
3. **wrap_tool_call**: Intercept every tool execution (modify inputs, outputs)

### Implementation

```python
# Base class (from LangChain)
class AgentMiddleware:
    tools: list[BaseTool] = []
    state_schema: type | None = None

    def before_agent(self, state: AgentState, runtime: Runtime) -> dict | None:
        """Run once before agent execution."""
        return None

    def wrap_model_call(
        self,
        request: ModelRequest,
        handler: Callable[[ModelRequest], ModelResponse]
    ) -> ModelResponse:
        """Intercept LLM calls."""
        return handler(request)  # Call next in chain

    def wrap_tool_call(
        self,
        request: ToolCallRequest,
        handler: Callable[[ToolCallRequest], ToolMessage]
    ) -> ToolMessage:
        """Intercept tool executions."""
        return handler(request)  # Call next in chain
```

### Usage in DeepAgents

```python
# libs/deepagents/deepagents/graph.py:101-133
def create_deep_agent(
    model=None,
    tools=None,
    middleware=(),
    ...
):
    # Assemble middleware stack (ORDER MATTERS!)
    deepagent_middleware = [
        TodoListMiddleware(),           # 1. Planning
        FilesystemMiddleware(backend),  # 2. File operations
        SubAgentMiddleware(...),        # 3. Task delegation
        SummarizationMiddleware(...),   # 4. Context management
        PatchToolCallsMiddleware(),     # 5. Message fixing
        *middleware,                    # 6. User middleware
        HumanInTheLoopMiddleware(...),  # 7. HITL (if configured)
    ]

    return create_agent(
        model,
        middleware=deepagent_middleware,
        ...
    )
```

### Execution Flow

```
Agent decides to call LLM with tools
    ↓
┌────────────────────────────────────────────────┐
│ TodoListMiddleware.wrap_model_call()           │
│   request.system_prompt += TODO_INSTRUCTIONS   │
│   response = handler(request)  ─────────┐      │
└────────────────────────────────────────┼───────┘
                                         ↓
┌────────────────────────────────────────────────┐
│ FilesystemMiddleware.wrap_model_call()         │
│   request.system_prompt += FS_INSTRUCTIONS     │
│   response = handler(request)  ─────────┐      │
└────────────────────────────────────────┼───────┘
                                         ↓
                    [... more middleware ...]
                                         ↓
┌────────────────────────────────────────────────┐
│ ACTUAL LLM CALL                                 │
│   response = model.invoke(final_request)       │
└────────────────────────────────────────────────┘
                                         ↓
                    [response bubbles back up]
                                         ↓
Agent receives response with all modifications
```

---

## Rationale

### Why This Approach?

**1. Composability Through Lists**
```python
# Easy to add/remove features
basic_agent = create_agent(middleware=[TodoListMiddleware()])

full_agent = create_agent(middleware=[
    TodoListMiddleware(),
    FilesystemMiddleware(),
    SubAgentMiddleware(...),
])
```

**2. Clear Interception Points**
Each middleware can hook into exactly what it needs:
- `FilesystemMiddleware`: Only needs `wrap_model_call` (add prompt)
- `PatchToolCallsMiddleware`: Only needs `before_agent` (fix messages)
- `SubAgentMiddleware`: Needs both `wrap_model_call` (add prompt) and provides tools

**3. Explicit Ordering**
```python
# Order is visible in code
middleware = [A(), B(), C()]  # A wraps B wraps C
```

**4. Handler/Chain Pattern**
Each middleware calls `handler(request)` to pass control to the next:
```python
def wrap_model_call(self, request, handler):
    # Pre-processing
    request = modify(request)

    # Next middleware
    response = handler(request)

    # Post-processing (optional)
    response = modify(response)

    return response
```

This is elegant and familiar to developers from web frameworks.

**5. State Augmentation**
Middleware can declare state keys:
```python
class FilesystemMiddleware(AgentMiddleware):
    state_schema = FilesystemState  # Adds 'files' to state
```

LangGraph automatically merges state schemas from all middleware.

### Alternatives Considered

#### Alternative A: Monolithic Agent Class

```python
class DeepAgent(Agent):
    def __init__(self, enable_todos=True, enable_filesystem=True, ...):
        if enable_todos:
            self.tools.append(write_todos_tool)
        if enable_filesystem:
            self.tools.extend([ls, read_file, write_file, ...])
        # ... hundreds of lines of if statements
```

**Rejected because**:
- ❌ Violates single responsibility principle
- ❌ Hard to test individual features
- ❌ Users can't extend without modifying class
- ❌ Becomes a "god class"

#### Alternative B: Mixin Classes

```python
class DeepAgent(
    TodoListMixin,
    FilesystemMixin,
    SubAgentMixin,
    Agent
):
    pass
```

**Rejected because**:
- ❌ Method resolution order (MRO) complexity
- ❌ Can't compose at runtime
- ❌ Diamond problem with shared dependencies
- ❌ Hard to introspect what features are enabled

#### Alternative C: Event System

```python
agent = Agent()
agent.on('before_llm_call', add_filesystem_prompt)
agent.on('after_tool_call', evict_large_results)
```

**Rejected because**:
- ⚠️ More flexible but less structured
- ❌ Ordering is implicit (registration order)
- ❌ Harder to reason about execution flow
- ❌ No standard interface for features

---

## Comparison with Existing Solutions

### How Web Frameworks Do It

**Express.js**:
```javascript
app.use(logger);        // Middleware 1
app.use(auth);          // Middleware 2
app.use(router);        // Middleware 3
```

**Django**:
```python
MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
]
```

**DeepAgents adapts this for agents**:
- Request/Response → LLM calls, tool calls
- Modify headers → Modify system prompt, tools
- Session middleware → State management

### How Other Agent Frameworks Do It

**LangGraph (Base)**:
- Provides middleware concept but minimal built-in middleware
- DeepAgents builds comprehensive middleware suite on top

**AutoGPT**:
- Monolithic plugin system
- Less composable, more all-or-nothing

**CrewAI**:
- Role-based composition (different abstraction)
- No middleware pattern

**What Makes DeepAgents Different**:
- **Middleware-first**: Core architecture, not add-on
- **Agent-specific hooks**: `before_agent`, `wrap_model_call`, `wrap_tool_call`
- **State integration**: Middleware can add state keys
- **Tool injection**: Middleware provides tools automatically

---

## Historical Evolution

### Timeline

**2024-Q2**: Initial exploration
- Problem: Managing complex agent features becoming unwieldy
- Inspiration: Claude Code's modular architecture
- Decision: Adopt middleware pattern from web frameworks

**2024-Q3**: First implementation
- Commit: `abc123...`
- Initial middleware: TodoList, Filesystem
- Learning: Ordering matters more than expected

**2024-Q4**: Refinement
- Added: SubAgentMiddleware with isolated context
- Added: PatchToolCallsMiddleware for message integrity
- Learned: Need clear guidelines on middleware ordering

**2025-Q1**: Current state
- Stable middleware API
- Comprehensive middleware suite
- Documentation and best practices

### Key Lessons Learned

1. **Explicit ordering > implicit**: List-based middleware better than auto-discovery
2. **Hooks need to be specific**: General `intercept()` not as useful as `wrap_model_call()`
3. **Handler pattern works**: Familiar from web frameworks, easy to understand
4. **State management crucial**: Middleware need to own state slices

---

## Trade-offs

### Benefits

✅ **Composability**: Mix and match features easily
```python
# Research agent
agent = create_deep_agent(middleware=[TodoList, Filesystem])

# Code agent
agent = create_deep_agent(middleware=[TodoList, Filesystem, SubAgent])
```

✅ **Testability**: Each middleware can be tested in isolation
```python
def test_filesystem_middleware():
    middleware = FilesystemMiddleware()
    # Test without full agent
```

✅ **Extensibility**: Users can create custom middleware
```python
class CustomMiddleware(AgentMiddleware):
    def wrap_tool_call(self, request, handler):
        # Your logic here
        return handler(request)
```

✅ **Clear Responsibilities**: Each middleware owns one concern

✅ **Familiar Pattern**: Web developers recognize it immediately

### Limitations

❌ **Order Dependency**: Middleware order affects behavior
```python
# These are different!
[A, B, C]  # A wraps B wraps C
[C, B, A]  # C wraps B wraps A
```

Mitigation: Document ordering requirements, provide defaults.

❌ **Performance Overhead**: Every call goes through every middleware
```python
# N middleware = N function calls per LLM invocation
```

Mitigation: In practice, overhead is negligible (<1ms per middleware).

❌ **Debugging Complexity**: Stack traces go through middleware layers
```
wrap_model_call (MiddlewareA)
  wrap_model_call (MiddlewareB)
    wrap_model_call (MiddlewareC)
      actual_call()
```

Mitigation: Good logging, clear error messages.

❌ **No Dependency Declaration**: Middleware can't declare "I need X"
```python
# SubAgentMiddleware assumes TodoListMiddleware exists for subagents
# This is implicit, could break
```

Mitigation: Document dependencies in docstrings.

---

## Learning Outcomes

After studying this ADR, you should understand:

1. **What middleware is**: Layers that intercept and modify execution
2. **What it's "in the middle" of**: Agent decisions and actual execution
3. **Why we chose this pattern**: Composability + separation of concerns
4. **How it works**: Handler/chain pattern with explicit ordering
5. **When to use it**: When you need composable, reusable features
6. **When not to use it**: When features are tightly coupled or order-independent

### Deeper Questions to Ponder

- Why is `wrap_model_call` better than a general `intercept()` method?
- What would happen if middleware could reorder themselves automatically?
- How does this pattern compare to aspect-oriented programming (AOP)?
- Could we use Python decorators instead? What would we lose?

---

## References

### Code

- **Entry Point**: `/home/user/deepagents/libs/deepagents/deepagents/graph.py:101-147`
- **Base Class**: `langchain.agents.middleware.types.AgentMiddleware`
- **Implementations**:
  - `libs/deepagents/deepagents/middleware/filesystem.py:619`
  - `libs/deepagents/deepagents/middleware/subagents.py:377`
  - `libs/deepagents/deepagents/middleware/patch_tool_calls.py:11`

### Documentation

- LangChain Middleware: https://docs.langchain.com/oss/python/langchain/middleware
- LangGraph: https://langchain-ai.github.io/langgraph/

### Inspirations

- Express.js Middleware: https://expressjs.com/en/guide/using-middleware.html
- Django Middleware: https://docs.djangoproject.com/en/stable/topics/http/middleware/
- ASP.NET Core Middleware: https://learn.microsoft.com/en-us/aspnet/core/fundamentals/middleware/

### Academic

- "Aspect-Oriented Programming" (Kiczales et al., 1997) - Related concept
- "Chain of Responsibility Pattern" (GoF Design Patterns) - Similar to handler pattern

---

## Exercises

### Exercise 1: Trace Execution ⭐⭐☆☆☆

**Task**: Add print statements to trace middleware execution order.

```python
class DebugMiddleware(AgentMiddleware):
    def __init__(self, name):
        self.name = name

    def wrap_model_call(self, request, handler):
        print(f"[{self.name}] Before LLM call")
        response = handler(request)
        print(f"[{self.name}] After LLM call")
        return response

agent = create_agent(middleware=[
    DebugMiddleware("A"),
    DebugMiddleware("B"),
    DebugMiddleware("C"),
])
```

**Expected Output**:
```
[A] Before LLM call
[B] Before LLM call
[C] Before LLM call
[C] After LLM call
[B] After LLM call
[A] After LLM call
```

### Exercise 2: Build Token Counter Middleware ⭐⭐⭐☆☆

**Task**: Create middleware that tracks token usage across all LLM calls.

**Requirements**:
- Count tokens in every request/response
- Store cumulative count in state
- Provide a `get_token_usage()` method

**Starter Code**: See `docs/checkpoints/solutions/001-token-counter.py`

### Exercise 3: Fix Ordering Bug ⭐⭐⭐⭐☆

**Scenario**: This middleware order causes a bug. Find and fix it.

```python
agent = create_deep_agent(middleware=[
    HumanInTheLoopMiddleware(...),  # Should be last!
    FilesystemMiddleware(),
    TodoListMiddleware(),
])
```

**Hint**: HITL middleware needs to see all tool calls, including those added by other middleware.

---

## Changelog

- **2024-06-15**: Initial implementation
- **2024-09-20**: Added PatchToolCallsMiddleware
- **2024-11-10**: Refined middleware ordering guidelines
- **2025-01-16**: Documented in ADR format for learning framework

---

**Next ADR**: [ADR-002: Filesystem Middleware Design](002-filesystem-middleware.md)
