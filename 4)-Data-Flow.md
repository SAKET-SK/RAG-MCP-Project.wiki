### 4.1 Query Processing Flow

```
sequenceDiagram
    participant U as User
    participant S as Streamlit UI
    participant O as Orchestrator
    participant L as Groq LLM
    participant M as MCP Server
    participant D as Data Source

    U->>S: Enter query
    S->>O: process_query(query)
    O->>L: LLM Call #1 (tool selection)
    L->>O: tool_calls list
    O->>M: execute_tool(name, args)
    M->>D: Query data
    D->>M: Return data
    M->>O: Formatted result
    O->>L: LLM Call #2 (generate response)
    L->>O: Natural language answer
    O->>S: Final response
    S->>U: Display answer
```

### 4.2 Error Handling Flow

```
Query Received
    │
    ├─> [Validation]
    │       │
    │       ├─> Invalid Input → Return error message
    │       └─> Valid → Continue
    │
    ├─> [LLM Tool Selection]
    │       │
    │       ├─> API Error → Retry with exponential backoff
    │       ├─> No tools selected → Direct response
    │       └─> Tools selected → Continue
    │
    ├─> [Tool Execution]
    │       │
    │       ├─> Tool Error → Return error dict
    │       ├─> Data Not Found → Return empty result
    │       └─> Success → Continue
    │
    └─> [Response Generation]
            │
            ├─> LLM Error → Retry or fallback response
            └─> Success → Return to user
```