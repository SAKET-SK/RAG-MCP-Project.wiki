### 3.1 Orchestrator (orchestrator.py)

Purpose: Central coordinator that routes queries to appropriate MCP servers
Class: CollegeAssistantOrchestrator

Key Methods:

```
def __init__(self, groq_api_key: str)
```

Above method:
* Initializes Groq client
* Instantiates all 3 MCP servers
* Builds tool registry (9 tools)
* Initializes conversation history

```
async def process_query(self, user_query: str, verbose: bool = True) -> str
```

Input: Natural language query

Process:
* Add query to conversation history
* Call LLM to select tools (function calling)
* Execute selected tools via MCP servers
* Call LLM again to generate response
* Return formatted answer


Output: Natural language response

```
async def _execute_tool(self, tool_name: str, arguments: Dict) -> Dict
```

* Routes tool calls to appropriate MCP server
* Handles errors gracefully
* Returns structured data

Tool Registry Structure:

```
{
    "type": "function",
    "function": {
        "name": "tool_name",
        "description": "What this tool does",
        "parameters": {
            "type": "object",
            "properties": {
                "param_name": {
                    "type": "string/integer",
                    "description": "Parameter description"
                }
            },
            "required": ["param_name"]
        }
    }
}
```

### 3.2 Database Server (mcp_servers/database_server.py)
Purpose: Manage employee data in SQLite database
Class: DatabaseServer

Tools Provided:

* get_employee(employee_id) - Get specific employee
* search_employees(name) - Search by name
* get_employees_by_department(department) - Filter by department
* get_all_employees() - List all employees

Database Schema:

```
CREATE TABLE employees (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    email TEXT UNIQUE NOT NULL,
    department TEXT NOT NULL,
    position TEXT NOT NULL,
    hire_date TEXT NOT NULL,
    salary INTEGER NOT NULL
);
```

Implementation details:

* Uses aiosqlite for async operations
* Connection pooling for performance
* Parameterized queries for SQL injection prevention
* LIKE queries for fuzzy name matching

### 3.3 Filesystem Server (mcp_servers/filesystem_server.py)
Purpose: Manage text-based announcements
Class: FilesystemServer

Tools Provided:

* list_announcements() - List all .txt files
* read_announcement(filename) - Read specific file
* search_announcements(keyword) - Keyword search

Data Structure:

```
data/announcements/
├── holiday_2024.txt
├── policy_update.txt
├── team_event.txt
└── secret_party.txt
```

Implementation Details:

* Async file I/O with aiofiles
* Case-insensitive keyword search
* Metadata tracking (filename, size, modified date)
* UTF-8 encoding support

### 3.4 RAG Server (mcp_servers/rag_server.py)
Purpose: Semantic search over policy documents
Class: RAGServer

Tools Provided:

* search_policies(query) - Semantic document search
* list_policies() - List available PDFs

RAG Pipeline:

```
PDF Documents
    ↓
[PyPDFLoader] → Extract text by page
    ↓
[RecursiveCharacterTextSplitter] → Chunk (1000 chars, 200 overlap)
    ↓
[HuggingFaceEmbeddings] → Create vectors (all-MiniLM-L6-v2)
    ↓
[ChromaDB] → Store vectors with metadata
    ↓
[Similarity Search] → MMR retrieval (k=1)
    ↓
[RetrievalQA Chain] → Generate answer with Groq LLM
```

Key Parameters:

* Embedding Model: sentence-transformers/all-MiniLM-L6-v2
* Vector Dimension: 384
* Chunk Size: 1000 characters
* Chunk Overlap: 200 characters
* Retrieval Type: MMR (Maximal Marginal Relevance)
* Top K: 1 (most relevant chunk)

Cache System:

* MD5 hash of queries for cache keys
* In-memory cache for repeat queries
* Reduces API calls and latency