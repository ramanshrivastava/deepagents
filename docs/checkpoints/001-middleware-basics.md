# Checkpoint CP-001: Middleware Pattern Fundamentals

**Prerequisites**:
- Basic Python knowledge (classes, decorators, functions)
- Familiarity with LLM/agent concepts
- DeepAgents repository cloned and installed

**Estimated Time**: 2-3 hours

**Related ADRs**: [ADR-001: Middleware Architecture](../adrs/001-middleware-architecture.md)

---

## Learning Objectives

After completing this checkpoint, you will be able to:

- ✅ Explain what middleware is and what it's "in the middle" of
- ✅ Understand the handler/chain pattern and execution order
- ✅ Read and comprehend existing middleware implementations
- ✅ Implement a simple custom middleware
- ✅ Debug middleware ordering issues
- ✅ Recognize when middleware is the appropriate pattern

---

## Self-Assessment Quiz

### Question 1: Core Concept ⭐

**Q**: What is middleware "in the middle" of in DeepAgents?

<details>
<summary>Click to reveal answer</summary>

**A**: Middleware sits between two key points:

1. **Above (upstream)**: The agent's decision-making layer
   - LLM decides: "I should call the read_file tool"
   - LLM decides: "I need to invoke a subagent"

2. **Below (downstream)**: The actual execution layer
   - LLM API call happens
   - Tool execution happens
   - State updates happen

**Specifically, middleware intercepts**:
- `before_agent`: Before agent execution starts (modify initial state)
- `wrap_model_call`: Every LLM call (modify prompts, tools, responses)
- `wrap_tool_call`: Every tool execution (modify inputs, outputs)

**Visual**:
```
Agent Reasoning ("I should call read_file")
              ↓
    [MIDDLEWARE LAYERS]  ← This is what we mean by "middle"
              ↓
Actual Execution (file gets read)
```

**Reference**: ADR-001, section "Core Concept"

</details>

---

### Question 2: Execution Order ⭐⭐

**Q**: Given this middleware stack, in what order will the `wrap_model_call` methods execute?

```python
agent = create_agent(middleware=[
    MiddlewareA(),
    MiddlewareB(),
    MiddlewareC(),
])
```

**Options**:
- A) A → B → C on request, C → B → A on response
- B) C → B → A on request, A → B → C on response
- C) A → B → C for both request and response
- D) Random order based on hash

<details>
<summary>Click to reveal answer</summary>

**A**: **Option A** - A → B → C on request, C → B → A on response

**Explanation**:

The middleware forms a nested chain (like Russian dolls):

```
┌─────────────────────────────────────────┐
│ MiddlewareA.wrap_model_call()           │
│   ┌─────────────────────────────────────┤
│   │ MiddlewareB.wrap_model_call()       │
│   │   ┌─────────────────────────────────┤
│   │   │ MiddlewareC.wrap_model_call()   │
│   │   │   [ACTUAL LLM CALL]             │
│   │   │ ← C processes response          │
│   │   └─────────────────────────────────┘
│   │ ← B processes response              │
│   └─────────────────────────────────────┘
│ ← A processes response                  │
└─────────────────────────────────────────┘
```

**Request flow** (going down):
1. A's `wrap_model_call` starts
2. A calls `handler(request)` → enters B
3. B calls `handler(request)` → enters C
4. C calls `handler(request)` → actual LLM call

**Response flow** (coming back up):
1. LLM returns response
2. C can post-process response, returns to B
3. B can post-process response, returns to A
4. A can post-process response, returns to agent

**Reference**: ADR-001, "Execution Flow" diagram

</details>

---

### Question 3: Handler Pattern ⭐⭐

**Q**: What does the `handler` parameter represent in `wrap_model_call(request, handler)`?

<details>
<summary>Click to reveal answer</summary>

**A**: The `handler` is a callable that represents **"the rest of the middleware chain plus the actual execution"**.

When you call `handler(request)`:
- If there are more middleware below you, it calls the next middleware's `wrap_model_call`
- If you're the last middleware, it performs the actual LLM call

**This enables the chain pattern**:

```python
def wrap_model_call(self, request, handler):
    # 1. Pre-processing (before next middleware)
    request = modify_request(request)

    # 2. Pass to next layer
    response = handler(request)  # ← This is the key!

    # 3. Post-processing (after next middleware returns)
    response = modify_response(response)

    return response
```

**What if you DON'T call handler?**
```python
def wrap_model_call(self, request, handler):
    # Short-circuit! LLM never called
    return fake_response
```

This is useful for caching, testing, or blocking certain calls.

**Reference**: ADR-001, "Handler/Chain Pattern"

</details>

---

### Question 4: Code Comprehension ⭐⭐⭐

**Q**: What will be the final system prompt after this middleware chain executes?

```python
class MiddlewareA(AgentMiddleware):
    def wrap_model_call(self, request, handler):
        request = request.override(system_prompt="Base prompt. ")
        return handler(request)

class MiddlewareB(AgentMiddleware):
    def wrap_model_call(self, request, handler):
        prompt = request.system_prompt or ""
        request = request.override(system_prompt=prompt + "Added by B. ")
        return handler(request)

class MiddlewareC(AgentMiddleware):
    def wrap_model_call(self, request, handler):
        prompt = request.system_prompt or ""
        request = request.override(system_prompt=prompt + "Added by C. ")
        return handler(request)

agent = create_agent(
    system_prompt="Original. ",
    middleware=[MiddlewareA(), MiddlewareB(), MiddlewareC()]
)
```

<details>
<summary>Click to reveal answer</summary>

**A**: `"Base prompt. Added by B. Added by C. "`

**Trace**:

1. **Initial**: request.system_prompt = "Original. "
2. **MiddlewareA**: Overwrites to "Base prompt. "
3. **MiddlewareB**: Appends → "Base prompt. Added by B. "
4. **MiddlewareC**: Appends → "Base prompt. Added by B. Added by C. "

**Key Insight**:
- MiddlewareA uses `override()` which **replaces** the prompt
- MiddlewareB and C **append** to existing prompt
- The original "Original. " is lost because A overwrites it

**This is why FilesystemMiddleware does**:
```python
# libs/deepagents/deepagents/middleware/filesystem.py:744
request = request.override(
    system_prompt=request.system_prompt + "\n\n" + system_prompt
    if request.system_prompt else system_prompt
)
```
It **appends** instead of replacing!

</details>

---

### Question 5: When to Use Middleware ⭐⭐⭐⭐

**Q**: For which of these scenarios is middleware the RIGHT pattern?

1. Adding a "retry on failure" feature that applies to all tool calls
2. Implementing a specific business logic tool (e.g., `search_database`)
3. Logging every LLM call with timestamps and token counts
4. Changing how the agent reasons (e.g., forcing chain-of-thought)

<details>
<summary>Click to reveal answer</summary>

**A**:

**✅ 1. Retry on failure** - PERFECT for middleware
- Needs to intercept ALL tool calls
- Cross-cutting concern
- Reusable across agents

**❌ 2. Specific business logic tool** - NOT middleware
- This is just a tool, add it to `tools=[]`
- Not a cross-cutting concern
- Middleware is for intercepting, not implementing tools

**✅ 3. Logging** - PERFECT for middleware
- Needs to intercept ALL LLM calls
- Cross-cutting concern
- Doesn't modify behavior, just observes

**⚠️ 4. Forcing chain-of-thought** - MAYBE middleware
- Could be done by modifying system prompt in `wrap_model_call`
- But might be better as a system prompt template
- Middleware if you want it conditionally applied

**Rule of Thumb**:

**Use middleware when**:
- ✅ Feature needs to intercept multiple calls (LLM or tools)
- ✅ Cross-cutting concern (affects many parts of system)
- ✅ Want to compose features at runtime
- ✅ Feature manages shared state

**Don't use middleware when**:
- ❌ It's just adding a tool (use `tools=[]`)
- ❌ Feature is specific to one agent type
- ❌ Order doesn't matter (consider simple composition)

</details>

---

## Hands-On Exercises

### Exercise 1: Implement Logging Middleware ⭐⭐☆☆☆

**Objective**: Understand `wrap_tool_call` hook and handler pattern

**Task**: Create middleware that logs every tool call with:
- Tool name
- Arguments
- Result (truncated to 100 chars)
- Execution time

**Starter Code**:

```python
import time
from langchain.agents.middleware import AgentMiddleware

class LoggingMiddleware(AgentMiddleware):
    """Logs all tool calls."""

    def wrap_tool_call(self, request, handler):
        tool_name = request.tool_name
        args = request.tool_input

        # TODO: Log start
        print(f"[TOOL CALL] {tool_name}({args})")

        # TODO: Time the execution
        start_time = time.time()

        # TODO: Call the actual tool
        result = handler(request)

        # TODO: Calculate duration
        duration = time.time() - start_time

        # TODO: Log result (truncate if too long)
        result_str = str(result.content)[:100]
        print(f"[TOOL RESULT] {tool_name} → {result_str} ({duration:.2f}s)")

        return result
```

**Test**:
```python
from deepagents import create_deep_agent
from langchain_core.tools import tool

@tool
def add(a: int, b: int) -> int:
    """Add two numbers."""
    return a + b

agent = create_deep_agent(
    tools=[add],
    middleware=[LoggingMiddleware()]
)

result = agent.invoke({
    "messages": [{"role": "user", "content": "What is 5 + 3?"}]
})
```

**Expected Output**:
```
[TOOL CALL] add({'a': 5, 'b': 3})
[TOOL RESULT] add → 8 (0.01s)
```

**Solution**: Available in [solutions/001-logging-middleware.py](solutions/001-logging-middleware.py)

---

### Exercise 2: Fix Middleware Order Bug ⭐⭐⭐☆☆

**Objective**: Understand middleware dependencies and ordering

**Scenario**:

Your colleague wrote this code, but the filesystem tools don't work:

```python
from deepagents import create_deep_agent
from deepagents.middleware.filesystem import FilesystemMiddleware
from langchain.agents.middleware import TodoListMiddleware

agent = create_deep_agent(
    model="gpt-4",
    middleware=[
        FilesystemMiddleware(),
        TodoListMiddleware(),
    ]
)

result = agent.invoke({
    "messages": [{"role": "user", "content": "Create a file called test.txt"}]
})
```

**Problem**: Agent doesn't have access to filesystem tools (`ls`, `read_file`, etc.)

**Your Task**:
1. Find the bug
2. Explain WHY it's happening
3. Fix it
4. Explain the correct ordering principle

**Hints**:
- How does `create_deep_agent()` assemble middleware?
- What does it mean when middleware are in `middleware=[]` parameter?
- Look at `libs/deepagents/deepagents/graph.py:101-133`

<details>
<summary>Click to see solution</summary>

**Bug**: The `middleware=[]` parameter in `create_deep_agent` is **in addition to** the built-in middleware.

**What happens**:
```python
def create_deep_agent(middleware=()):
    deepagent_middleware = [
        TodoListMiddleware(),        # Built-in (comes first)
        FilesystemMiddleware(...),   # Built-in
        SubAgentMiddleware(...),     # Built-in
        *middleware,                 # User middleware APPENDED
    ]
```

So the actual order becomes:
```python
[
    TodoListMiddleware(),        # Built-in
    FilesystemMiddleware(),      # Built-in
    SubAgentMiddleware(),        # Built-in
    FilesystemMiddleware(),      # User's duplicate!
    TodoListMiddleware(),        # User's duplicate!
]
```

**Fix**: Don't pass built-in middleware in `middleware=[]`:

```python
# CORRECT - let create_deep_agent handle built-in middleware
agent = create_deep_agent(
    model="gpt-4",
    # No middleware parameter needed!
)

# OR if you want CUSTOM middleware:
agent = create_deep_agent(
    model="gpt-4",
    middleware=[
        CustomMiddleware(),  # Your custom middleware only
    ]
)
```

**Principle**: `create_deep_agent()` already includes TodoList, Filesystem, and SubAgent middleware. Only use `middleware=[]` for **additional custom middleware**.

</details>

---

### Exercise 3: Build Token Counter Middleware ⭐⭐⭐⭐☆

**Objective**: Build production-ready middleware with state management

**Task**: Create middleware that tracks token usage across all LLM calls.

**Requirements**:
1. Count tokens in every LLM request and response
2. Store cumulative counts in agent state
3. Provide a way to retrieve usage statistics
4. Handle both sync and async execution

**Starter Code**:

```python
from langchain.agents.middleware import AgentMiddleware
from typing_extensions import TypedDict

class TokenUsageState(TypedDict):
    """State schema for token usage tracking."""
    input_tokens: int
    output_tokens: int
    total_calls: int

class TokenCounterMiddleware(AgentMiddleware):
    """Tracks token usage across LLM calls."""

    state_schema = TokenUsageState

    def wrap_model_call(self, request, handler):
        # TODO: Count tokens in request
        # TODO: Call handler
        # TODO: Count tokens in response
        # TODO: Update state
        # TODO: Return response with state update
        pass

    async def awrap_model_call(self, request, handler):
        # TODO: Async version
        pass
```

**Test**:
```python
agent = create_agent(middleware=[TokenCounterMiddleware()])
result = agent.invoke({"messages": [...]})

# How do we retrieve token usage from state?
# Hint: Look at how state updates work in LangGraph
```

**Challenges**:
- How do you count tokens? (Use `tiktoken` library or LLM response metadata)
- How do you update state? (Return `Command` with state update)
- How do you make it work with different LLMs? (Some don't report token usage)

**Solution**: [solutions/001-token-counter.py](solutions/001-token-counter.py)

---

## Debugging Challenge

**Scenario**: Your agent crashes with this error:

```
AttributeError: 'TodoListMiddleware' object has no attribute 'backend'
```

**Buggy Code**:

```python
# libs/deepagents/deepagents/graph.py (BUGGY VERSION)
def create_deep_agent(backend=None, ...):
    deepagent_middleware = [
        TodoListMiddleware(),
        FilesystemMiddleware(backend=backend),
        SubAgentMiddleware(
            default_middleware=[
                TodoListMiddleware(),
                FilesystemMiddleware(),  # BUG: Missing backend parameter!
            ]
        ),
    ]
    return create_agent(middleware=deepagent_middleware)
```

**Your Tasks**:
1. **Identify**: What's the root cause?
2. **Explain**: Why does this bug exist?
3. **Fix**: Propose a solution
4. **Prevent**: How could this be prevented in the future?

<details>
<summary>Solution</summary>

**Root Cause**:
The `SubAgentMiddleware` creates subagents with their own middleware stack. The `FilesystemMiddleware()` inside the subagent's `default_middleware` is created without passing the `backend` parameter, so it uses the default `StateBackend`.

**Why it exists**:
In the real code (line 104-118), the `SubAgentMiddleware` correctly passes `backend=backend`:

```python
SubAgentMiddleware(
    default_middleware=[
        TodoListMiddleware(),
        FilesystemMiddleware(backend=backend),  # ✅ Correct!
        ...
    ]
)
```

But it's easy to forget when creating new subagent middleware stacks.

**Fix**:
```python
SubAgentMiddleware(
    default_middleware=[
        TodoListMiddleware(),
        FilesystemMiddleware(backend=backend),  # Pass backend explicitly
    ]
)
```

**Prevention**:
- **Type hints**: Make `backend` required, not optional
- **Factory function**: Helper to create standard middleware stack
  ```python
  def create_standard_middleware(backend):
      return [
          TodoListMiddleware(),
          FilesystemMiddleware(backend=backend),
      ]
  ```
- **Tests**: Integration test that verifies subagents have correct backend

</details>

---

## Comparative Analysis

### DeepAgents vs Express.js Middleware

| Aspect | DeepAgents | Express.js | Notes |
|--------|------------|-----------|-------|
| **Purpose** | Intercept agent execution | Intercept HTTP requests | Similar concept, different domain |
| **Hooks** | `before_agent`, `wrap_model_call`, `wrap_tool_call` | `app.use(fn)` | DeepAgents more specialized |
| **Order Control** | Explicit list | Registration order | Both explicit |
| **Short-circuiting** | Return without calling `handler()` | Return response early | Same pattern |
| **Error Handling** | Try/catch in middleware | Express error middleware | Similar |
| **State** | LangGraph state integration | Request/response objects | Different mechanisms |

**Key Insight**: DeepAgents borrowed the middleware pattern but specialized it for agent-specific concerns (LLM calls, tool execution, state management).

---

### DeepAgents vs Django Middleware

| Aspect | DeepAgents | Django | Notes |
|--------|------------|--------|-------|
| **Configuration** | List in code | `MIDDLEWARE` setting | Django more declarative |
| **Hooks** | 3 hooks (before_agent, wrap_model_call, wrap_tool_call) | Many hooks (process_request, process_view, etc.) | Django more granular |
| **Order** | First wraps rest | First processes first | DeepAgents follows Express pattern |
| **State** | Integrated with LangGraph | Session/database | Different persistence models |

---

## Performance Benchmark

**Task**: Measure middleware overhead

```bash
# Run benchmark
cd libs/deepagents
pytest tests/benchmarks/test_middleware_overhead.py -v --benchmark
```

**Expected Results**:

| Configuration | Time per call | Overhead |
|---------------|---------------|----------|
| No middleware | ~10ms | - |
| 1 middleware | ~10.5ms | 5% |
| 5 middleware (DeepAgents default) | ~12ms | 20% |
| 10 middleware | ~15ms | 50% |

**Analysis**:
- Each middleware adds ~0.5ms overhead (function call + logic)
- For LLM calls (which take 500-2000ms), this is negligible (<1%)
- Bottleneck is LLM API latency, not middleware

**Optimization**:
- Prompt caching (via `AnthropicPromptCachingMiddleware`)
- Lazy middleware activation (only execute if tools used)

---

## Reflection Questions

Before moving to the next checkpoint, reflect on these questions:

1. **Why is middleware better than inheritance for composing agent features?**
   - Write a 2-3 sentence answer

2. **What are the limitations of the middleware pattern?**
   - List at least 3 limitations

3. **When would you NOT use middleware?**
   - Describe a scenario where a different pattern is better

4. **How does middleware enable open/closed principle?**
   - Explain how you can extend agent behavior without modifying core code

---

## Next Steps

Congratulations! You now understand the middleware pattern fundamentals.

**Before proceeding to CP-002**, ensure you can:

- [ ] Explain middleware to someone unfamiliar with the concept
- [ ] Trace middleware execution order through a stack
- [ ] Implement a simple middleware from scratch
- [ ] Debug middleware-related issues
- [ ] Recognize when middleware is appropriate vs other patterns

**Ready for next checkpoint?** → [CP-002: Filesystem Middleware Deep Dive](002-filesystem-middleware.md)

---

## Additional Resources

- **Code to study**:
  - `libs/deepagents/deepagents/middleware/filesystem.py:619-746`
  - `libs/deepagents/deepagents/middleware/patch_tool_calls.py:11-44`

- **Related concepts**:
  - Chain of Responsibility pattern (GoF)
  - Aspect-Oriented Programming (AOP)
  - Decorator pattern vs middleware

- **Further reading**:
  - Express.js Middleware Guide: https://expressjs.com/en/guide/using-middleware.html
  - Django Middleware: https://docs.djangoproject.com/en/stable/topics/http/middleware/
