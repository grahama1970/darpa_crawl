# DARPA Crawl Architecture Reorganization

## Summary of Changes

This document summarizes the reorganization to comply with the 3-layer architecture pattern.

### 1. Directory Structure (✅ Completed)

```
src/darpa_crawl/
├── core/                    # Pure business logic (Layer 1)
│   ├── scrapers/           # Web scraping functionality
│   │   ├── sam_gov.py
│   │   └── darpa_catalog.py
│   ├── database/           # Database operations
│   │   ├── database.py
│   │   ├── database_bm25.py
│   │   ├── database_factory.py
│   │   └── models.py
│   ├── analysis/           # Analysis and optimization
│   │   ├── granger_capability_analyzer.py
│   │   ├── granger_capability_analyzer_enhanced.py
│   │   ├── rl_optimizer.py
│   │   ├── rl_integration.py
│   │   └── research_integration.py
│   ├── proposals/          # Proposal generation
│   │   ├── proposal_generator.py
│   │   ├── proposal_generator_enhanced.py
│   │   └── proposal_generator_original.py
│   ├── darpa_module.py     # Claude-module-communicator integration
│   └── polling_system.py    # Async polling system
├── cli/                     # CLI interface (Layer 2)
│   ├── app.py              # Typer-based CLI application
│   ├── formatters.py       # Rich formatting functions
│   ├── validators.py       # Input validation
│   ├── schemas.py          # Pydantic models
│   └── slash_mcp_mixin.py  # Slash command generation
├── mcp/                     # MCP integration (Layer 3)
│   └── server.py           # MCP server implementation
├── config.py               # Configuration management
├── logger.py               # Logging setup
└── __init__.py             # Package initialization
```

### 2. Hub-and-Spoke Integration (✅ Completed)

- **NO duplication** of logic from companion projects
- Uses `claude-module-communicator` as the hub
- DARPA Crawl acts as a spoke module
- All LLM calls go through `external_llm` module
- Capability analysis delegates to existing modules
- RL optimization uses `rl_commons`

### 3. Typer CLI with Slash Commands (✅ Completed)

The new CLI (`cli/app.py`) provides:
- Clean, agent-friendly interface
- Rich formatting for better readability
- Slash command generation via `slash_mcp_mixin`
- Comprehensive validation
- Pydantic schemas for data structures

Commands:
- `darpa-cli search` - Find opportunities
- `darpa-cli analyze` - Analyze alignment
- `darpa-cli generate` - Generate proposals
- `darpa-cli status` - System status
- `darpa-cli poll` - Manage polling
- `darpa-cli validate` - Validate setup
- `darpa-cli generate-claude` - Generate slash commands
- `darpa-cli generate-mcp-config` - Generate MCP config

### 4. Test Organization (✅ Completed)

Tests mirror the source structure:
```
tests/
├── darpa_crawl/
│   ├── core/
│   │   ├── scrapers/
│   │   ├── database/
│   │   ├── analysis/
│   │   └── proposals/
│   ├── cli/
│   └── mcp/
└── integration/
    └── test_integration.py
```

### 5. Key Design Patterns

#### Core Layer
- Pure business logic
- No UI dependencies
- Independently testable
- Minimal external dependencies

#### CLI Layer
- Typer for command handling
- Rich for formatting
- Comprehensive validation
- Clear error messages

#### MCP Layer
- FastMCP integration
- JSON schema definitions
- Tool exposure for Claude

### 6. Integration Points

1. **claude-module-communicator**
   - `DARPACrawlModule` for hub registration
   - Integration scenario in CMC tests

2. **Shared Documentation**
   - `/home/graham/workspace/shared_claude_docs/project_interactions/darpa_crawl_interactions.md`

3. **RL Commons**
   - `DARPACrawlRLAgent` for optimization
   - Opportunity selection
   - Proposal strategy optimization

### 7. Benefits of Reorganization

1. **Clear Separation of Concerns**
   - Business logic isolated in core/
   - UI logic in cli/
   - Integration logic in mcp/

2. **No Logic Duplication**
   - Leverages existing modules
   - Consistent patterns across projects

3. **Easy Testing**
   - Each layer independently testable
   - Clear test organization

4. **Agent-Friendly CLI**
   - Typer provides clear help text
   - Rich formatting improves readability
   - Slash commands for Claude integration

5. **Maintainability**
   - Clear import paths
   - Logical file organization
   - Consistent patterns
