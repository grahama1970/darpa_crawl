# DARPA Crawl Integration Issues

## Critical Issues Preventing Hub Integration

### 1. Database Adapter Needed

Create adapter methods in `database_factory.py`:
```python
class DatabaseAdapter:
    def store_opportunity(self, opp):
        return self.db.add_opportunity(opp)
    
    def get_opportunity_by_notice_id(self, notice_id):
        # Need to implement this
        pass
    
    def store_proposal(self, opp_id, proposal):
        return self.db.add_proposal(opp_id, proposal)
    
    def get_opportunity_count(self):
        # Need to implement this
        pass
    
    def get_proposal_count(self):
        # Need to implement this
        pass
```

### 2. Fix MCP Server Imports

All imports in `mcp/server.py` need to be updated:
- `from ..database_factory` → `from ..core.database.database_factory`
- `from ..scrapers.sam_gov` → `from ..core.scrapers.sam_gov`
- etc.

### 3. Implement Missing CLI Commands

Add to `cli/app.py`:
- `grade` command for proposal evaluation
- `poll` command with `--start` flag
- `info` command with `--capabilities` flag

### 4. Fix Scraper Method Signatures

Update `SAMGovScraper.search_opportunities()` to accept:
- `keywords` parameter (list)
- Return format expected by module

### 5. Fix LLM Integration

Either:
- Fix `llm_call` provider imports
- Switch to using `litellm` directly
- Remove provider-specific code

## Testing Requirements

Before integration:
1. Test each component in isolation
2. Verify all database operations
3. Test CLI commands individually
4. Verify MCP server can start
5. Test with mock data before live APIs

## Quick Fix Script

```bash
# Fix imports
find src -name "*.py" -exec sed -i 's/from \.\.database_factory/from ..core.database.database_factory/g' {} \;
find src -name "*.py" -exec sed -i 's/from \.\.scrapers/from ..core.scrapers/g' {} \;

# Add database adapter methods
# Add missing CLI commands
# Fix scraper signatures
```