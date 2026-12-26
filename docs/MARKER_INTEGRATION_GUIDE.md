# Marker Integration Guide for DARPA Crawl

## Overview

This guide explains how to use Marker's lossless HTML extraction capabilities in DARPA Crawl.

## Installation

### 1. Update pyproject.toml

The Marker dependency has been added:


### 2. Environment Configuration

Required environment variables have been added to :


### 3. Run Setup Script



## Usage Examples

### Basic HTML Extraction



### Enhanced DARPA Catalog Scraper



### Processing Downloaded Documents



## Integration Pattern

### Two-Stage Process

Since Marker works with files, not URLs, use this pattern:



## Benefits

1. **Lossless Extraction**: No HTML→PDF conversion
2. **Structured Output**: UnifiedDocument with hierarchical blocks
3. **Rich Metadata**: Preserves all HTML attributes and structure
4. **Multiple Formats**: Also handles PDF, PPTX, XML, etc.

## Configuration Options

### HTML Provider Options



### Enable Claude Features (Optional)

To enable AI-powered enhancements:


## Troubleshooting

### Issue: ImportError for Marker
**Solution**: Run Defaulting to user installation because normal site-packages is not writeable
Obtaining file:/// to install with all dependencies

### Issue: Vertex AI credentials error
**Solution**: Ensure the service account file exists at the path in .env

### Issue: Marker features not working
**Solution**: Check that environment variables are set correctly

## Future Enhancements

1. **CSS Selectors**: Add DARPA-specific selectors to Marker config
2. **URL Support**: Extend Marker to fetch URLs directly
3. **Async Support**: Make Marker extraction async-compatible
4. **Custom Extractors**: Create DARPA-specific block extractors

## Architecture Decision

Using Marker for HTML extraction maintains proper separation of concerns:
- **Marker**: Handles all document processing
- **DARPA Crawl**: Focuses on opportunity discovery and evaluation
- **No Duplication**: Leverages existing Granger ecosystem tools
