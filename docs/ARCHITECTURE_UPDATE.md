# DARPA Crawl Architecture Update - Dual Database Support

## Overview

The DARPA Crawl module now supports two deployment modes with different database backends:

### 1. Standalone Mode (Default)
- **Database**: SQLite with BM25 full-text search
- **Use Case**: Single-user deployment, local development, testing
- **Advantages**: 
  - No external dependencies
  - Fast BM25 relevance ranking
  - Easy deployment
  - Efficient full-text search

### 2. Granger Integration Mode
- **Database**: ArangoDB
- **Use Case**: Full Granger ecosystem integration
- **Advantages**:
  - Knowledge graph capabilities
  - Shared memory with other Granger modules
  - Complex graph queries
  - Scalable for production

## Configuration

Set the database backend via environment variable:



## Implementation Details

### Database Factory Pattern



### Common Interface

All database implementations follow the same interface:



### SQLite BM25 Implementation

- Uses  library for relevance ranking
- NLTK for tokenization and stopword removal
- SQLite FTS5 as fallback search method
- Efficient for up to 100k opportunities

### ArangoDB Implementation (When Available)

- Graph-based storage for relationships
- AQL queries for complex searches
- Integration with Granger's knowledge graph
- Supports millions of documents

## Search Capabilities

### BM25 Search (SQLite)
- Statistical relevance ranking
- Handles synonyms and related terms
- Fast for keyword-based queries
- Good for finding similar opportunities

### Graph Search (ArangoDB)
- Traverse relationships between opportunities and research
- Find opportunities by technology connections
- Identify funding patterns
- Complex multi-hop queries

## Migration Path

Start with SQLite for development, migrate to ArangoDB for production:



## Performance Considerations

| Feature | SQLite/BM25 | ArangoDB |
|---------|-------------|----------|
| Setup Complexity | Low | Medium |
| Query Speed (< 10k docs) | Fast | Fast |
| Query Speed (> 100k docs) | Medium | Fast |
| Full-text Search | Excellent | Good |
| Graph Queries | Limited | Excellent |
| Scalability | Limited | High |
| Memory Usage | Low | Medium |

## Future Enhancements

1. **Hybrid Mode**: Use SQLite for full-text search, ArangoDB for relationships
2. **Caching Layer**: Redis for frequently accessed opportunities
3. **Search Federation**: Query multiple backends simultaneously
4. **ML-Enhanced Ranking**: Use embeddings for semantic search

## Testing Strategy

Run tests with different backends:



This dual database architecture ensures DARPA Crawl can run efficiently in both standalone and integrated Granger deployments.
