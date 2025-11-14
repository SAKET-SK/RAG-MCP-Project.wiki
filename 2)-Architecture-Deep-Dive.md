### 2.1) High Level Architecture

```
┌──────────────────────────────────────────────────────────┐
│                    Presentation Layer                    │
│  ┌────────────────────────────────────────────────────┐  │
│  │           Streamlit Web Interface                  │  │
│  │  • Chat UI  • Analytics  • System Details          │  │
│  └────────────────────────────────────────────────────┘  │
└───────────────────────┬──────────────────────────────────┘
                        │ HTTP/WebSocket
┌───────────────────────▼──────────────────────────────────┐
│                   Application Layer                      │
│  ┌────────────────────────────────────────────────────┐  │
│  │          Orchestrator (orchestrator.py)            │  │
│  │  ┌──────────────────────────────────────────────┐  │  │
│  │  │   Groq LLM (llama-3.3-70b-versatile)         │  │  │
│  │  │   • Query Understanding                      │  │  │
│  │  │   • Tool Selection (Function Calling)        │  │  │
│  │  │   • Response Generation                      │  │  │
│  │  └──────────────────────────────────────────────┘  │  │
│  │                                                    │  │
│  │  ┌──────────────────────────────────────────────┐  │  │
│  │  │   Tool Registry (9 tools)                    │  │  │
│  │  │   • Database tools (4)                       │  │  │
│  │  │   • Filesystem tools (3)                     │  │  │
│  │  │   • RAG tools (2)                            │  │  │
│  │  └──────────────────────────────────────────────┘  │  │
│  └────────────────────────────────────────────────────┘  │
└───────────────────────┬──────────────────────────────────┘
                        │ Async Python
┌───────────────────────▼─────────────────────────────────┐
│                      MCP Layer                          │
│  ┌────────────┐  ┌─────────────┐  ┌──────────────────┐  │
│  │ Database   │  │ Filesystem  │  │  RAG Server      │  │
│  │  Server    │  │   Server    │  │                  │  │
│  │            │  │             │  │  ┌────────────┐  │  │
│  │  async     │  │   async     │  │  │ LangChain  │  │  │
│  │  methods   │  │   methods   │  │  │  Pipeline  │  │  │
│  └──────┬─────┘  └──────┬──────┘  │  └─────┬──────┘  │  │
│         │               │         │        │         │  │
└─────────┼───────────────┼─────────┼────────┼────────────┘
          │               │         │        │
┌─────────▼──────┐ ┌─────▼──────┐   │  ┌─────▼────────┐
│    SQLite      │ │ Text Files │   │  │  ChromaDB    │
│  employees.db  │ │  .txt      │   │  │ Vector Store │
│                │ │            │   │  │  + Groq LLM  │
└────────────────┘ └────────────┘   └──┴──────────────┘
     Data Layer                         Data Layer
```

### 2.2) Component Interaction Flow

```
User Query: "Who works in Engineering?"
    │
    ▼
[Streamlit UI]
    │ Captures input
    ▼
[process_query()]
    │ Creates asyncio loop
    ▼
[Orchestrator.process_query()]
    │
    ├─> [System Prompt] → LLM Context
    │
    ├─> [User Message] → Conversation History
    │
    ├─> [Groq LLM Call #1] → Tool Selection
    │       │
    │       └─> Returns: tool_calls = [
    │               {name: "get_employees_by_department",
    │                args: {"department": "Engineering"}}
    │           ]
    │
    ├─> [_execute_tool()]
    │       │
    │       └─> Routes to: db_server.get_employees_by_department()
    │               │
    │               └─> SQLite Query: SELECT * FROM employees WHERE department='Engineering'
    │                       │
    │                       └─> Returns: [{id: 1, name: "John"...}, ...]
    │
    ├─> [Add tool result to history]
    │
    ├─> [Groq LLM Call #2] → Generate natural response
    │       │
    │       └─> Returns: "The following employees work in Engineering: John Doe..."
    │
    └─> [Return formatted response]
            │
            ▼
[Streamlit displays response + tool badges]
```