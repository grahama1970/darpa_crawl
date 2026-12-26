# ArangoDB Integration for DARPA Crawl

## Overview

DARPA Crawl now supports ArangoDB as a backend database when running as part of the Granger ecosystem. This provides:

- **Graph-based storage** for opportunities, proposals, and their relationships
- **Integration with Granger's memory bank** for cross-module knowledge sharing
- **Advanced search capabilities** including semantic and hybrid search
- **Automatic capability extraction** and relationship mapping

## ✅ Integration Status

**ArangoDB integration is fully functional as of 2025-06-02**
- Fixed ImportError for OpportunityInDB class
- Added missing methods: `get_opportunity_count`, `get_proposal_count`, `get_opportunity_by_notice_id`, `store_proposal`
- Resolved unique constraint violations with proper field mapping
- All integration tests passing

## Architecture

### Database Selection

The system automatically selects the appropriate database backend:

1. **ArangoDB** (when in Granger ecosystem):
   - Detects  environment variable
   - Detects Granger-related paths in working directory
   - Detects ArangoDB configuration in environment

2. **SQLite with BM25** (standalone mode):
   - Default when no Granger indicators are found
   - Provides full-text search with BM25 ranking
   - No external dependencies required

### Collections and Relationships

When using ArangoDB, DARPA Crawl creates the following structure:

#### Document Collections
-  - DARPA funding opportunities
-  - Generated proposals
-  - Proposal evaluations (Gemini scores)
-  - Required technical capabilities
-  - Granger module alignments

#### Edge Collections
-  - Links opportunities to proposals
-  - Links opportunities to required capabilities
-  - Links Granger modules to capabilities
-  - Links proposals to evaluations
-  - Links opportunities to Granger modules

### Graph Structure



## Configuration

### Environment Variables



### Automatic Detection

The system detects Granger environment by checking:
1.  environment variable
2. Working directory containing Granger paths
3. ArangoDB configuration in environment

## Usage

### Basic Usage (Auto-detection)



### Force Specific Backend



### Granger-Specific Features

When using ArangoDB backend, additional features are available:



## Integration with Other Granger Modules

### Memory Bank Integration

Opportunities are automatically stored in Granger's memory system:



### Cross-Module Queries

Other Granger modules can query DARPA opportunities:



## Fallback Behavior

If ArangoDB is not available or connection fails:
1. System automatically falls back to SQLite
2. Warning is logged but operation continues
3. Core functionality remains available
4. Graph features are unavailable

## Testing

### Check Backend Selection



### Verify ArangoDB Connection

{"error":true,"errorNum":11,"errorMessage":"not authorized to execute this request","code":401}

## Benefits of ArangoDB Integration

1. **Unified Knowledge Graph**: All DARPA opportunities become part of Granger's knowledge graph
2. **Cross-Module Intelligence**: Other modules can discover relevant opportunities
3. **Relationship Tracking**: Track which modules align with which opportunities
4. **Historical Learning**: Learn from past proposals and evaluations
5. **Semantic Search**: Find opportunities by meaning, not just keywords

## Migration from SQLite

Existing SQLite data can be migrated to ArangoDB:



## Troubleshooting

### ArangoDB Not Detected
- Ensure  is set
- Check ArangoDB is running: 
- Verify credentials in environment

### Import Errors
- Install Granger dependencies: Defaulting to user installation because normal site-packages is not writeable
Obtaining file:///
- Ensure python-arango is installed

### Fallback to SQLite
- Check logs for specific connection errors
- Verify ArangoDB database exists
- Check network connectivity to ArangoDB
