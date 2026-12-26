# SPARTA Integration Guide for DARPA Crawl

## Overview

This guide explains how DARPA Crawl leverages SPARTA's sophisticated web downloading capabilities combined with Marker's document extraction.

## The Granger Module Pipeline



### Module Responsibilities

1. **SPARTA**: 
   - Web resource downloading
   - JavaScript rendering detection
   - Automatic fallback (wget → Playwright)
   - Resource deduplication

2. **Marker**:
   - Lossless document extraction
   - Structure preservation
   - Metadata extraction

3. **DARPA Crawl**:
   - Opportunity identification
   - Business logic
   - Proposal generation

## Installation

SPARTA has been added to pyproject.toml:


Install with:
Defaulting to user installation because normal site-packages is not writeable
Obtaining file:///

## Usage Examples

### Basic SPARTA + Marker Integration



### Using SPARTA's Downloader Directly



### Handling JavaScript-Heavy Pages

SPARTA automatically detects when JavaScript rendering is needed:



## Benefits of SPARTA Integration

### 1. Intelligent Downloading
- Tries wget first (fast)
- Falls back to Playwright for JS content
- Handles paywalls and errors gracefully

### 2. Resource Management
- Deduplication of downloads
- Proper file naming
- Automatic cleanup

### 3. Battle-Tested
- Used for downloading 1500+ security resources
- Handles PDFs, HTML, and special formats
- Production-ready error handling

## Architecture Benefits

### Separation of Concerns ✓
- Each module has a single responsibility
- Clean interfaces between modules
- Easy to test and maintain

### No Duplication ✓
- Reuses existing Granger capabilities
- Consistent behavior across projects
- Single point of maintenance

### Scalability ✓
- Can process multiple URLs concurrently
- Efficient resource usage
- Built-in retry mechanisms

## Configuration

### SPARTA Settings



### Marker Settings



## Error Handling

The integrated scraper handles errors gracefully:

1. **SPARTA fails** → Falls back to basic aiohttp
2. **Marker fails** → Falls back to BeautifulSoup
3. **Both fail** → Returns empty list with error logging

## Future Enhancements

1. **Custom DARPA Processors** for Marker
2. **Caching layer** for frequently accessed pages
3. **Parallel processing** of multiple opportunities
4. **Integration with** other Granger modules

## Summary

By using SPARTA + Marker, DARPA Crawl gets:
- Professional-grade web scraping
- Lossless content extraction
- Clean architecture
- No reinvented wheels

This is the Granger way: modules working together, each doing what it does best!
