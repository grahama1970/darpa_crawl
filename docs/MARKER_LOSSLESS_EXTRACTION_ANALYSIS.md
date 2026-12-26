# Marker Lossless Extraction Analysis for DARPA Crawl

## Marker Current Capabilities

### Native Providers (Lossless Extraction)

1. **NativeHTMLProvider** (`html_native.py`)
   - Direct HTML parsing with BeautifulSoup
   - Preserves structure, metadata, and semantics
   - CSS selector support
   - Form field extraction
   - Table structure preservation
   - Code block detection with language hints
   - Hierarchical heading structure
   - NO PDF conversion - truly lossless

2. **NativeXMLProvider** (`xml_native.py`)
   - XML parsing with lxml/ElementTree
   - Namespace preservation
   - XPath query support
   - Security options (defusedxml)
   - Table detection heuristics
   - Attribute extraction

3. **NativePPTXProvider** (`pptx_native.py`)
   - Direct PPTX extraction using python-pptx
   - Slide structure preservation
   - Speaker notes extraction
   - Animation metadata
   - Embedded objects
   - Table and image extraction

## How This Works for DARPA Crawl

### For Static HTML Files
```python
from marker.core.providers.html_native import NativeHTMLProvider

# Process downloaded DARPA HTML files
provider = NativeHTMLProvider(config={
    "content_selectors": [
        "div.opportunity",
        "article.project",
        "section.funding"
    ]
})
document = provider.extract_document("darpa_page.html")
```

### For Live Web Scraping
The native HTML provider works with **files**, not URLs. For DARPA Crawl live scraping:

**Option 1: Two-Stage Process**
```python
# Stage 1: Download with existing scraper
async with aiohttp.ClientSession() as session:
    async with session.get(url) as response:
        html_content = await response.text()
        
# Stage 2: Process with Marker
with tempfile.NamedTemporaryFile(suffix=".html") as f:
    f.write(html_content.encode())
    f.flush()
    document = provider.extract_document(f.name)
```

**Option 2: Enhance Marker HTML Provider**
Add URL fetching capability to NativeHTMLProvider:
```python
def extract_from_url(self, url: str) -> UnifiedDocument:
    """Fetch and extract from URL"""
    # Use playwright or requests to fetch
    html_content = self._fetch_url(url)
    
    # Save to temp file and process
    with tempfile.NamedTemporaryFile(suffix=".html") as f:
        f.write(html_content.encode())
        f.flush()
        return self.extract_document(f.name)
```

## Benefits for DARPA Crawl

### 1. **Lossless Extraction** ✓
- No HTML→PDF→extraction lossy conversion
- Preserves all HTML structure and metadata
- Better for web content

### 2. **Structured Output** ✓
- UnifiedDocument format
- Hierarchical block structure
- Metadata preservation
- Easy to convert to Opportunity objects

### 3. **Flexibility** ✓
- CSS selectors for targeted extraction
- Form field detection (useful for submission forms)
- Table extraction (funding tables)

### 4. **Integration Path** ✓
```python
# darpa_catalog.py enhancement
from marker.core.providers.html_native import NativeHTMLProvider

class EnhancedDARPACatalogScraper:
    def __init__(self):
        self.html_provider = NativeHTMLProvider(config={
            "content_selectors": DARPA_SELECTORS
        })
    
    async def scrape_projects(self):
        # Fetch HTML
        html = await self._fetch_html(self.base_url)
        
        # Extract with Marker
        doc = self._extract_with_marker(html)
        
        # Convert to opportunities
        return self._convert_to_opportunities(doc)
```

## Comparison with MCP-Doc-Retriever Approach

| Feature | Marker Native | MCP-Doc-Retriever |
|---------|--------------|-------------------|
| HTML Parsing | BeautifulSoup | BeautifulSoup |
| JS Rendering | No | Playwright |
| URL Fetching | No (file-based) | Yes |
| Output Format | UnifiedDocument | Markdown |
| CSS Selectors | In development | Yes |
| Integration | Native to Granger | External |

## Recommendation

**Use Marker NativeHTMLProvider** for DARPA Crawl because:

1. **Already in Granger ecosystem** - No external dependencies
2. **Lossless extraction** - Perfect for web content
3. **Structured output** - UnifiedDocument is rich format
4. **Extensible** - Can add URL fetching if needed

**Implementation Steps:**

1. Use existing aiohttp for fetching (keep async pattern)
2. Pass HTML to Marker for extraction
3. Convert UnifiedDocument blocks to Opportunity objects
4. Benefit from Marker improvements automatically

**Future Enhancement:**
- Add Playwright support to Marker for JS-heavy sites
- Implement URL fetching in NativeHTMLProvider
- Add DARPA-specific extractors

## Conclusion

Marker lossless HTML extraction is **perfect** for DARPA Crawl:
- No need for mcp-doc-retriever HTML extractor
- Better integration with Granger ecosystem
- Structured output format
- Future-proof as Marker improves
