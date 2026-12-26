# Hub-and-Spoke Architecture for Granger Ecosystem

## Architecture Overview

```
                           ┌─────────────────────────┐
                           │  Claude Module          │
                           │  Communicator (HUB)     │
                           │                         │
                           │  • Message Routing      │
                           │  • Module Registry      │
                           │  • Error Handling      │
                           │  • Async Orchestration │
                           └────────────┬────────────┘
                                        │
                ┌───────────────────────┼───────────────────────┐
                │                       │                       │
        ┌───────▼────────┐     ┌───────▼────────┐     ┌───────▼────────┐
        │  DARPA Crawl   │     │    SPARTA      │     │    Marker      │
        │                │     │                │     │                │
        │ • Opportunities│     │ • Space Data   │     │ • PDF → MD     │
        │ • Proposals    │     │ • CVE Analysis │     │ • Extraction   │
        │ • Evaluation   │     │ • Cyber Intel  │     │ • Validation   │
        └───────┬────────┘     └───────┬────────┘     └───────┬────────┘
                │                       │                       │
                └───────────────────────┼───────────────────────┘
                                        │
                              ┌─────────▼─────────┐
                              │    ArangoDB       │
                              │  (Shared State)   │
                              │                   │
                              │ • Graph Storage   │
                              │ • Relationships   │
                              │ • Memory Bank     │
                              └───────────────────┘
```

## Communication Flow

### 1. Direct Module Communication (Through Hub)

```
Module A → Hub → Module B
   ↓        ↓        ↓
Request  Routing  Process
   ↓        ↓        ↓
   ←────────←────────
         Response
```

Example:
```python
# DARPA Crawl wants research papers from ArXiv
request = {
    "target_module": "arxiv_mcp",
    "action": "search_papers",
    "keywords": ["formal verification", "AI safety"],
    "from_module": "darpa_crawl"
}

# Hub routes to ArXiv module
# ArXiv processes and returns results
# Hub returns response to DARPA Crawl
```

### 2. Broadcast Communication

```
Module A → Hub → [Module B, Module C, Module D]
   ↓        ↓              ↓
Request  Broadcast   Process All
   ↓        ↓              ↓
   ←────────←──────────────
      Aggregated Response
```

Example:
```python
# Find all modules that can process PDFs
request = {
    "action": "broadcast",
    "query": "can_process_pdf",
    "from_module": "user_request"
}

# Hub broadcasts to all modules
# Marker, SPARTA (for space docs), YouTube (for transcripts) respond
# Hub aggregates capabilities
```

### 3. Pipeline Communication

```
Module A → Module B → Module C → Result
    ↓          ↓          ↓        ↓
  Data    Transform   Enhance   Final
```

Example:
```python
# PDF → Markdown → Analysis → Proposal
pipeline = {
    "steps": [
        {"module": "marker", "action": "convert_pdf"},
        {"module": "claude_max_proxy", "action": "analyze_content"},
        {"module": "darpa_crawl", "action": "generate_proposal"}
    ],
    "initial_data": {"pdf_path": "/path/to/rfp.pdf"}
}
```

## Module Categories

### 1. Data Source Modules
```
┌─────────────────┐
│  Data Sources   │
├─────────────────┤
│ • SPARTA        │ → Space/Cyber data
│ • ArXiv MCP     │ → Research papers
│ • YouTube       │ → Video transcripts
│ • DARPA Crawl   │ → Funding opportunities
└─────────────────┘
```

### 2. Processing Modules
```
┌─────────────────┐
│   Processors    │
├─────────────────┤
│ • Marker        │ → Document conversion
│ • Claude Proxy  │ → LLM operations
│ • RL Commons    │ → Decision making
│ • Test Reporter │ → Analysis/reporting
└─────────────────┘
```

### 3. Utility Modules
```
┌─────────────────┐
│    Utilities    │
├─────────────────┤
│ • ArangoDB      │ → Database operations
│ • Aider Daemon  │ → Code assistance
│ • MCP Screenshot│ → Visual capture
│ • Chat          │ → User interface
└─────────────────┘
```

## Data Flow Patterns

### 1. Fan-Out Pattern
```
                Hub
                 │
    ┌────────────┼────────────┐
    ▼            ▼            ▼
Module A     Module B     Module C
(Process)    (Process)    (Process)
```

Use when: Multiple modules need to process the same data independently

### 2. Aggregation Pattern
```
Module A     Module B     Module C
    │            │            │
    └────────────┼────────────┘
                 ▼
                Hub
            (Aggregate)
                 │
                 ▼
              Result
```

Use when: Combining results from multiple sources

### 3. Sequential Pattern
```
Module A → Module B → Module C → Result
```

Use when: Each step depends on the previous result

## Database Architecture

### Shared Collections
```
┌─────────────────────────────────┐
│       Shared Collections        │
├─────────────────────────────────┤
│ granger_documents               │ → All processed docs
│ granger_entities                │ → Extracted entities
│ granger_relationships           │ → Module connections
│ granger_capabilities            │ → Module capabilities
│ granger_metrics                 │ → Performance data
└─────────────────────────────────┘
```

### Module-Specific Collections
```
┌─────────────────────────────────┐
│    Module Collections           │
├─────────────────────────────────┤
│ darpa_opportunities             │
│ darpa_proposals                 │
│ sparta_vulnerabilities          │
│ sparta_assets                   │
│ marker_extractions              │
│ marker_validations              │
│ arxiv_papers                    │
│ youtube_transcripts             │
└─────────────────────────────────┘
```

### Graph Relationships
```
Opportunities ←──requires──→ Capabilities
     ↓                            ↑
  targets                    provides
     ↓                            ↑
 Proposals                   Modules
     ↓                            ↑
evaluated_by                aligns_with
     ↓                            ↑
Evaluations ←──references──→ Research
```

## Error Handling Flow

```
Module Error → Local Handler → Hub Handler → Error Response
      ↓             ↓              ↓              ↓
   Capture       Attempt       Fallback      Notify User
               Recovery       Strategy
```

### Error Propagation
```python
# Level 1: Module handles internally
try:
    result = await process()
except SpecificError:
    result = await fallback_process()

# Level 2: Module reports to hub
except CriticalError as e:
    return {
        "success": False,
        "error": str(e),
        "error_type": "critical",
        "requires_intervention": True
    }

# Level 3: Hub handles module failure
if not module_response["success"]:
    # Try alternate module
    alternate = self.find_alternate_module(capability)
    if alternate:
        return await alternate.process(request)
```

## Async Execution Model

### Concurrent Processing
```
         Hub Controller
              │
    ┌─────────┴─────────┐
    │   Event Loop      │
    ├───────────────────┤
    │ Task 1 (Module A) │ ← Concurrent
    │ Task 2 (Module B) │ ← Execution
    │ Task 3 (Module C) │ ←
    └───────────────────┘
```

### Request Handling
```python
async def handle_request(self, request):
    # Non-blocking module dispatch
    tasks = []
    
    for module_name in request.get("modules", []):
        module = self.get_module(module_name)
        task = asyncio.create_task(
            module.process(request)
        )
        tasks.append(task)
    
    # Wait for all to complete
    results = await asyncio.gather(*tasks)
    return self.aggregate_results(results)
```

## Security Model

### Module Isolation
```
┌─────────────────┐     ┌─────────────────┐
│    Module A     │     │    Module B     │
│  ┌───────────┐  │     │  ┌───────────┐  │
│  │ Sandbox   │  │     │  │ Sandbox   │  │
│  │ • API Keys│  │     │  │ • API Keys│  │
│  │ • Secrets │  │     │  │ • Secrets │  │
│  └───────────┘  │     │  └───────────┘  │
└─────────────────┘     └─────────────────┘
         ↓                       ↓
         └───────────┬───────────┘
                     │
                    Hub
              (No secrets stored)
```

### Permission Model
```python
# Module capabilities define permissions
capabilities = {
    "read_opportunities": ["darpa_crawl", "admin"],
    "write_proposals": ["darpa_crawl", "admin"],
    "access_llm": ["all_modules"],
    "modify_database": ["admin"]
}
```

## Deployment Architecture

### Development
```
Local Machine
├── Hub (localhost:8000)
├── Module A (localhost:8001)
├── Module B (localhost:8002)
└── ArangoDB (localhost:8529)
```

### Production
```
Kubernetes Cluster
├── Hub Pod (Replicated)
│   ├── Load Balancer
│   └── Service Mesh
├── Module Pods
│   ├── Auto-scaling
│   └── Health Checks
└── ArangoDB Cluster
    ├── Coordinators
    └── DB Servers
```

## Module Lifecycle

### Startup Sequence
```
1. Hub Initialization
   ↓
2. Module Discovery
   ↓
3. Module Registration
   ↓
4. Capability Announcement
   ↓
5. Health Check
   ↓
6. Ready for Requests
```

### Shutdown Sequence
```
1. Stop Accepting Requests
   ↓
2. Complete Active Tasks
   ↓
3. Save State
   ↓
4. Close Connections
   ↓
5. Deregister from Hub
   ↓
6. Cleanup Resources
```

## Performance Considerations

### Caching Strategy
```
Request → Cache Check → Cache Hit → Return
   ↓         ↓            ↓
   ↓      Cache Miss      ↓
   ↓         ↓            ↓
   └─────→ Process → Store in Cache
```

### Load Balancing
```
     Hub Load Balancer
           │
    ┌──────┼──────┐
    ▼      ▼      ▼
Module   Module  Module
Inst. 1  Inst. 2 Inst. 3
```

## Best Practices

### 1. Module Design
- Keep modules focused on single responsibility
- Make operations idempotent where possible
- Implement health checks
- Use structured logging

### 2. Communication
- Always include module name in responses
- Use consistent error formats
- Include request IDs for tracing
- Implement timeouts

### 3. Data Management
- Use module-specific collection prefixes
- Store relationships in graph edges
- Cache frequently accessed data
- Clean up old data regularly

### 4. Error Handling
- Fail gracefully with fallbacks
- Provide detailed error messages
- Log errors with context
- Monitor error rates

## Monitoring and Observability

### Metrics to Track
```
┌──────────────────────────┐
│     Module Metrics       │
├──────────────────────────┤
│ • Request Rate           │
│ • Response Time          │
│ • Error Rate             │
│ • Active Connections     │
│ • Memory Usage           │
│ • CPU Usage              │
└──────────────────────────┘
```

### Logging Strategy
```
Module → Structured Logs → Log Aggregator → Dashboard
   ↓           ↓               ↓              ↓
Context    JSON Format    Elasticsearch   Kibana
```

### Tracing Requests
```
Request ID: 123
├── Hub Received: 10:00:00.000
├── Route to Module A: 10:00:00.010
├── Module A Processing: 10:00:00.020
├── Module A Response: 10:00:01.520
├── Route to Module B: 10:00:01.530
├── Module B Processing: 10:00:01.540
├── Module B Response: 10:00:02.140
└── Hub Response: 10:00:02.150
    Total: 2.15 seconds
```

## Future Enhancements

### 1. Module Hot Reload
- Deploy new versions without downtime
- Gradual rollout with canary testing
- Automatic rollback on errors

### 2. Multi-Region Support
- Geographic distribution
- Data replication
- Regional failover

### 3. Advanced Orchestration
- Complex workflow definitions
- Conditional execution paths
- Parallel pipeline branches

### 4. Machine Learning Integration
- Model serving as modules
- A/B testing frameworks
- Automated optimization