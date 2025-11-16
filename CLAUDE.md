# A2A Python SDK - Project Documentation

## Project Overview

The **A2A Python SDK** is a protocol and software development kit that enables **Agent-to-Agent (A2A)** communication. This is a prototype/early version of a Python implementation for building and interacting with autonomous agents that can communicate with each other using the A2A protocol.

**Key Purpose:** Facilitate seamless inter-agent communication with standardized interfaces, authentication, capabilities negotiation, and streaming support.

**Repository:** https://github.com/google/a2a-python

**License:** Apache 2.0

---

## Repository Structure

```
a2a-python/
├── src/a2a/                          # Main SDK source code
│   ├── client/                       # A2A Client implementation
│   │   ├── client.py                # Core A2AClient and A2ACardResolver
│   │   ├── errors.py                # Client error types
│   │   └── helpers.py               # Helper utilities
│   ├── server/                       # A2A Server implementation
│   │   ├── apps/                    # HTTP server applications
│   │   │   ├── starlette_app.py     # Starlette-based HTTP server
│   │   │   └── http_app.py          # Base HTTP app interface
│   │   ├── request_handlers/        # Request handling logic
│   │   │   ├── jsonrpc_handler.py   # JSON-RPC protocol handler
│   │   │   ├── default_request_handler.py # Default request handler
│   │   │   └── response_helpers.py  # Response utilities
│   │   ├── agent_execution/         # Agent execution logic
│   │   │   ├── context.py           # Execution context
│   │   │   └── agent_executor.py    # Agent executor interface
│   │   ├── tasks/                   # Task management
│   │   │   ├── task_manager.py      # Task orchestration
│   │   │   ├── task_store.py        # Task persistence interface
│   │   │   ├── inmemory_task_store.py # In-memory task storage
│   │   │   ├── result_aggregator.py # Task result aggregation
│   │   │   ├── task_updater.py      # Task update handler
│   │   │   ├── push_notifier.py     # Push notification interface
│   │   │   └── inmemory_push_notifier.py # In-memory notifications
│   │   └── events/                  # Event handling
│   │       ├── event_queue.py       # Event queue implementation
│   │       ├── event_consumer.py    # Event consumer
│   │       ├── queue_manager.py     # Queue management interface
│   │       └── in_memory_queue_manager.py # In-memory queue manager
│   ├── types.py                     # Core types (Pydantic models)
│   │                                # Generated from spec.json
│   └── utils/                        # Utility modules
│       ├── helpers.py               # Helper functions
│       ├── telemetry.py             # OpenTelemetry tracing
│       ├── message.py               # Message utilities
│       ├── task.py                  # Task utilities
│       ├── artifact.py              # Artifact utilities
│       └── errors.py                # Error types
├── examples/                         # Example implementations
│   ├── helloworld/                  # Simple hello world agent
│   ├── langgraph/                   # LangGraph integration example
│   └── google_adk/                  # Google ADK integration examples
│       ├── calendar_agent/          # Calendar agent with authenticated tools
│       └── birthday_planner/        # Birthday planner agent
├── tests/                            # Test suite
│   ├── client/                      # Client tests
│   ├── server/                      # Server tests
│   │   ├── events/
│   │   ├── tasks/
│   │   └── request_handlers/
│   └── utils/                       # Utility tests
├── .github/                          # GitHub workflows and config
│   └── workflows/
│       ├── linter.yaml              # Code linting automation
│       ├── spelling.yaml            # Spell checking
│       ├── python-publish.yml       # PyPI publishing
│       └── stale.yaml               # Stale issue handling
└── pyproject.toml                    # Project configuration (uv, dependencies, metadata)
```

---

## Key Features Implemented

### 1. **Core A2A Protocol Support**
   - **Agent Card Resolution**: Dynamic agent capability discovery via standard endpoint (`/.well-known/agent.json`)
   - **Skill Definition**: Structured skill descriptors with examples, input/output modes
   - **Capabilities Negotiation**: Support for streaming, push notifications, state history
   - **Authentication**: Bearer token, Basic auth, and custom schemes support

### 2. **Client Library (`a2a.client`)**
   - **A2AClient**: Async HTTP client for communicating with A2A agents
   - **A2ACardResolver**: Agent capability discovery
   - Message sending (text/streaming)
   - Task management (create, get, cancel, monitor)
   - Push notification configuration

### 3. **Server Framework (`a2a.server`)**
   - **Starlette-based HTTP Server**: Production-ready web framework integration
   - **Request Handlers**: JSON-RPC protocol support with customizable handlers
   - **Agent Execution Context**: Isolation and management of agent execution
   - **Task Management**: In-memory task tracking with aggregation

### 4. **Event & Stream Support**
   - **Event Queue Management**: In-memory event queue with consumer pattern
   - **Server-Sent Events (SSE)**: Streaming responses with sse-starlette integration
   - **Push Notifications**: In-memory push notification system with config management

### 5. **Observability**
   - **OpenTelemetry Integration**: Distributed tracing with automatic span tracking
   - **Telemetry Module**: SpanKind, trace_class decorator for instrumentation
   - Coverage reporting via pytest-cov

### 6. **Type Safety**
   - **Pydantic v2 Models**: Strong typing for all A2A protocol messages
   - **Auto-generated Types**: Generated from `spec.json` via datamodel-codegen
   - **Type Hints**: Full Python type annotations throughout codebase
   - **MyPy Checking**: Static type checking in CI pipeline

### 7. **Examples & Templates**
   - **Hello World**: Minimal agent setup (streaming message support)
   - **LangGraph Integration**: Currency conversion agent using LangGraph
   - **Google ADK Integration**: Multi-agent orchestration with authenticated tools
   - **Calendar & Birthday Planner**: Real-world agent collaboration examples

---

## What's Been Done (Recent Work)

### Recent Commits (Last 10)
1. **MYPY fixes on Langraph example** (#41) - Type annotation corrections
2. **CI: Fix Linting/Formatting issues** (#38) - Code quality improvements
3. **feat: Add push notification support** (#9) - Push notification infrastructure
4. **test: add 14 unit tests** (#33) - Unit tests for helpers and telemetry
5. **Handle reusing queue on task events** (#32) - Task queue improvements
6. **feat: Updates to helper methods** (#29) - Developer experience improvements
7. **feat: Telemetry tracing** (#17) - OpenTelemetry integration
8. **Setup repo for publishing** (#30) - PyPI publishing pipeline
9. **Propagate agent exceptions** (#20) - Exception handling improvements
10. **Add `.git-blame-ignore-revs`** (#28) - Git history management

### What's Working Well

✅ **Solid Foundation:**
- Well-structured modular architecture (client/server separation)
- Clear abstraction layers (interfaces for task store, queue manager, request handler)
- Type-safe implementation with Pydantic v2

✅ **Developer Experience:**
- Multiple working examples demonstrating different use cases
- Helper utilities for common tasks (message creation, etc.)
- Clear agent card structure for capability advertisement

✅ **Production Readiness:**
- OpenTelemetry tracing built-in
- In-memory implementations suitable for testing
- HTTP server integration with Starlette
- Error handling and custom error types

✅ **Testing & Quality:**
- Test coverage reporting configured
- Linting and formatting automation
- Type checking with MyPy
- Spell checking in CI

### Known Issues & Limitations

⚠️ **Code Comments/TODOs:**
1. **`result_aggregator.py`**: "TODO: We should track all outstanding tasks to ensure they eventually complete."
   - Current implementation may not properly monitor long-running tasks

2. **`jsonrpc_handler.py`**: "TODO: Wrap in error handler to return error states"
   - Error response formatting could be more comprehensive

3. **`default_request_handler.py`**: Multiple TODOs regarding:
   - Need interface for managing agent execution manager
   - Non-blocking flow management
   - Disconnected cleanup task tracking

⚠️ **Limitations:**
- In-memory implementations not suitable for production (no persistence)
- Limited database/persistence layer options documented
- No built-in metrics/monitoring dashboard
- Authentication is basic (no OAuth2 flow examples)

⚠️ **Documentation Gaps:**
- Main README is minimal (brief setup instructions only)
- No API documentation beyond docstrings
- Limited architecture documentation
- Example README files exist but lack depth

---

## What's Next to Do

### High Priority

1. **Complete Project Documentation**
   - [ ] Expand main README with architecture overview
   - [ ] Create ARCHITECTURE.md with detailed system design
   - [ ] Document A2A protocol specification
   - [ ] Add API documentation/API reference guide
   - [ ] Create troubleshooting/FAQ guide

2. **Address Open TODOs in Code**
   - [ ] Implement outstanding task tracking in result_aggregator
   - [ ] Add comprehensive error handling to jsonrpc_handler
   - [ ] Create proper execution manager interface
   - [ ] Implement cleanup task tracking

3. **Persistence Layer**
   - [ ] Implement SQLite/PostgreSQL task store
   - [ ] Add event queue persistence options
   - [ ] Document persistence strategies

4. **Enhanced Examples**
   - [ ] Add authentication examples (Bearer token, custom schemes)
   - [ ] Create multi-agent orchestration tutorial
   - [ ] Add error handling best practices example
   - [ ] Document integration with external tools

### Medium Priority

5. **Production Readiness**
   - [ ] Add connection pooling to client
   - [ ] Implement request retry logic with backoff
   - [ ] Add rate limiting support
   - [ ] Performance benchmarking/optimization

6. **Testing Expansion**
   - [ ] Integration tests with real HTTP server
   - [ ] End-to-end examples with multiple agents
   - [ ] Load testing harness
   - [ ] Chaos engineering tests

7. **Developer Tools**
   - [ ] CLI tool for agent discovery/testing
   - [ ] Agent debugging utilities
   - [ ] Performance profiling helpers
   - [ ] Migration guides for version upgrades

### Lower Priority

8. **Advanced Features**
   - [ ] GraphQL API support alongside JSON-RPC
   - [ ] WebSocket support for persistent connections
   - [ ] Circuit breaker pattern for resilience
   - [ ] Dynamic agent discovery/registry
   - [ ] Agent versioning strategies

9. **Ecosystem**
   - [ ] Official integrations (OpenAI, Anthropic APIs)
   - [ ] Community contributed agents/tools
   - [ ] Agent marketplace/catalog
   - [ ] Agent monitoring dashboards

---

## Technology Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| **Language** | Python | 3.13+ |
| **Web Framework** | Starlette | 0.46.2+ |
| **HTTP Client** | httpx + httpx-sse | 0.28.1+, 0.4.0+ |
| **Type Validation** | Pydantic | 2.11.3+ |
| **Observability** | OpenTelemetry | 1.33.0+ |
| **Testing** | pytest, pytest-asyncio, pytest-cov | 8.3.5+, 0.26.0+, 6.1.1+ |
| **Linting** | ruff | 0.11.6+ |
| **Type Checking** | mypy | 1.15.0+ |
| **Build/Dependency** | uv | Latest |

---

## Development Setup

```bash
# Install dependencies (Python 3.13+ required)
pip install .

# Install with dev dependencies
pip install -e ".[dev]"

# Run tests
pytest tests/

# Run linting
ruff check src/
ruff format src/

# Run type checking
mypy src/

# Format code
nox -s format
```

---

## Testing Status

**Test Files:** 9 files
- `tests/client/test_client.py`
- `tests/server/events/test_event_queue.py`
- `tests/server/events/test_event_consumer.py`
- `tests/server/tasks/test_inmemory_task_store.py`
- `tests/server/tasks/test_task_manager.py`
- `tests/server/request_handlers/test_jsonrpc_handler.py`
- `tests/utils/test_helpers.py`
- `tests/utils/test_telemetry.py`
- `tests/test_types.py`

**Test Coverage:** pytest configured with coverage reporting
- Target branches use coverage reporting
- Coverage XML reports generated for CI/CD

---

## Current Session Context

**Branch:** `claude/add-project-documentation-01HfTZajMrFfB83dnPiU4C74`

**Current Task:** Add comprehensive project documentation including:
1. This CLAUDE.md file with architecture overview
2. Detailed synopsis of project purpose and status
3. Documentation of what's worked and what hasn't
4. Roadmap for future development

---

## Contributing

This project follows Google's open source guidelines. All contributions require:
- Contributor License Agreement (CLA) signature
- Code review via pull request
- Passing all tests and linting checks
- Adherence to the Code of Conduct

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

---

## License & Attribution

Licensed under Apache License 2.0. Copyright 2025 Google LLC.

Project repository: https://github.com/google/a2a-python
Documentation: https://google.github.io/A2A/
