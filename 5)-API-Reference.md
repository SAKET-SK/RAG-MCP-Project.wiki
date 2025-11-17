### 5.1 Orchestrator API

```
CollegeAssistantOrchestrator.__init__(groq_api_key: str)
```

Initialize the orchestrator.

Parameters:
- groq_api_key (str): Groq API key for LLM access

Raises:
- ValueError: If API key is invalid
- ConnectionError: If cannot connect to Groq

Example:

```
pythonorchestrator = CollegeAssistantOrchestrator(
    groq_api_key="gsk_..."
)
```

async process_query(user_query: str, verbose: bool = True) -> str
Process a natural language query.

Parameters:
- user_query (str): User's question
- verbose (bool): Print debug info

Returns:
- str: Natural language response

Example:

```
pythonresponse = await orchestrator.process_query(
    "Who works in Engineering?"
)
```

### 5.2 Database Server API

async get_employee(employee_id: int) -> Dict
Get employee by ID.

Returns:

```
python{
    "id": 1,
    "name": "John Doe",
    "email": "john@company.com",
    "department": "Engineering",
    "position": "Senior Engineer",
    "hire_date": "2020-01-15",
    "salary": 95000
}
```

async search_employees(name: str) -> Dict
Search employees by name.

Returns:

```
python{
    "employees": [...],
    "count": 2
}
```

### 5.3 RAG Server API

search_policies(query: str, use_cache: bool = True) -> Dict
Search policy documents.

Returns:

```
python{
    "answer": "The casual leave policy allows...",
    "sources": ["Leave-Policy.pdf"],
    "tool": "search_policies"
}
```