# DARPA Crawl Integration Architecture

## Hub-and-Spoke Design

DARPA Crawl follows the Granger hub-and-spoke pattern where:

- **HUB**: `claude-module-communicator` orchestrates all inter-module communication
- **SPOKES**: Individual modules (including `darpa_crawl`) provide specific capabilities

## Key Design Principles

### 1. No Logic Duplication

DARPA Crawl does NOT implement:
- ❌ Capability analysis (uses `granger_capability_analyzer` via hub)
- ❌ LLM calls (uses `external_llm` module via hub)  
- ❌ Research gathering (uses `arxiv-mcp-server` and `youtube_transcripts` via hub)
- ❌ RL algorithms (uses `rl_commons` via hub)

DARPA Crawl ONLY implements:
- ✅ SAM.gov API integration
- ✅ DARPA catalog web scraping
- ✅ Opportunity database management
- ✅ Proposal workflow orchestration

### 2. Communication Flow

```
User Request
    ↓
claude-module-communicator (HUB)
    ↓
darpa_crawl (SPOKE)
    ↓
Delegates to other spokes via HUB:
    - granger_capability_analyzer
    - external_llm (Claude/Gemini)
    - research modules
    - rl_commons
```

### 3. Module Registration

```python
# In claude-module-communicator
from darpa_crawl.darpa_module import DARPACrawlModule

comm = ModuleCommunicator()
darpa_module = DARPACrawlModule(comm.registry)
comm.register_module("darpa_crawl", darpa_module)
```

## API Endpoints

### DARPA Crawl Actions

1. **search_opportunities**
   - Searches SAM.gov and DARPA catalog
   - Returns list of opportunities
   - Stores in local database

2. **analyze_alignment**  
   - Gets opportunity from database
   - Requests capability analysis via hub
   - Returns alignment score and details

3. **generate_proposal**
   - Orchestrates multi-module workflow:
     - Get capabilities (via hub)
     - Gather research (via hub)
     - Generate content (via hub)
     - Evaluate with Gemini (via hub)
   - Stores final proposal

4. **get_status**
   - Returns module statistics
   - No external dependencies

## Message Format

### Incoming Messages
```python
{
    "target": "darpa_crawl",
    "action": "search_opportunities",
    "keywords": ["AI", "verification"],
    "source": "all",
    "limit": 10
}
```

### Outgoing Messages (to hub)
```python
{
    "target": "external_llm",
    "action": "generate_proposal",
    "model": "claude-3-opus-20240229",
    "opportunity": {...},
    "capabilities": {...},
    "research": {...}
}
```

## RL Integration

DARPA Crawl uses RL Commons for:

1. **Opportunity Selection**
   - State: Opportunity features + Granger capabilities
   - Action: Skip / Analyze / Generate Proposal
   - Reward: Alignment × Gemini score

2. **Proposal Strategy**
   - Multi-objective optimization
   - Balances score, time, and confidence
   - Learns from outcomes

3. **Interaction Quality**
   - Evaluates complete workflows
   - Optimizes module coordination
   - Improves over time

## Testing Integration

### Unit Tests
```bash
cd darpa_crawl
pytest tests/test_darpa_module.py
```

### Integration Tests
```bash
cd claude-module-communicator
python tests/integration_scenarios/darpa_crawl_scenario.py
```

### CLI Testing
```bash
# Via claude-module-communicator
claude-comm send darpa_crawl external_llm '{"action": "search_opportunities"}'

# Direct darpa-cli (for standalone features only)
darpa-cli search --keywords "AI verification"
```

## Benefits of Hub-and-Spoke

1. **No Duplication**: Each capability implemented once
2. **Easy Updates**: Update capability analyzer benefits all modules
3. **Consistent APIs**: All LLM calls go through same interface
4. **Central Logging**: Hub tracks all interactions
5. **RL Optimization**: Learn optimal routing patterns
6. **Modular Testing**: Test each spoke independently

## Common Pitfalls to Avoid

- ❌ Don't make direct LLM API calls - use external_llm module
- ❌ Don't analyze code/docs directly - use capability analyzer
- ❌ Don't implement custom RL - use rl_commons
- ❌ Don't duplicate research logic - use research modules

## Future Enhancements

1. **Event-Driven Updates**
   - Hub broadcasts new opportunities
   - Modules subscribe to relevant events

2. **Capability Negotiation**
   - Modules advertise capabilities
   - Hub finds best module for each task

3. **Load Balancing**
   - Multiple instances of modules
   - Hub distributes work optimally

4. **Fault Tolerance**
   - Fallback modules for critical functions
   - Graceful degradation
