# DARPA CRAWL CONTEXT — CLAUDE.md

> **Inherits standards from global and workspace CLAUDE.md files with overrides below.**

## Project Context
**Purpose:** DARPA dataset collection and processing for autonomous funding acquisition  
**Type:** Processing Spoke  
**Status:** Development

## Project-Specific Overrides

### Special Dependencies
```toml
# DARPA Crawl requires research and proposal generation tools
requests = "^2.31.0"
beautifulsoup4 = "^4.12.0"
feedparser = "^6.0.0"
scholarly = "^1.7.0"
python-docx = "^1.1.0"
```

### Environment Variables
```bash
# .env additions for DARPA Crawl
DARPA_DATA_DIR=/home/graham/workspace/data/darpa
PROPOSAL_OUTPUT_DIR=/home/graham/workspace/data/proposals
ARXIV_API_ENDPOINT=http://export.arxiv.org/api/query
YOUTUBE_RESEARCH_ENABLED=true
ENABLE_RL_OPTIMIZATION=true
```

### Special Considerations
- **Research Integration:** Connects to ArXiv and YouTube for supporting research
- **Proposal Generation:** Automated proposal writing based on opportunity analysis
- **RL Optimization:** Uses reinforcement learning for proposal success prediction
- **Funding Tracking:** Monitors success rates for continuous improvement

---

## License

MIT License — see [LICENSE](LICENSE) for details.