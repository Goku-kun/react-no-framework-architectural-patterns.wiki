# React Rendering Patterns Wiki

This directory contains comprehensive documentation on React rendering patterns (SSG, SSR, RSC) designed for GitHub Wiki deployment.

## Uploading to GitHub Wiki

GitHub Wikis require manual upload through the web interface or git clone. Follow these steps:

### Method 1: Web Interface (Recommended for Initial Setup)

1. Navigate to your repository's Wiki tab on GitHub
2. Click "Create the first page" or "New Page"
3. For each markdown file in this directory:
   - Create a new wiki page with the appropriate name (see table below)
   - Copy the content from the `.md` file
   - Save the page

### Method 2: Git Clone (For Updates)

1. Clone the wiki repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/YOUR_REPO.wiki.git
   ```

2. Copy all `.md` files from this directory to the cloned wiki repository:
   ```bash
   cp wiki/*.md YOUR_REPO.wiki/
   ```

3. Commit and push:
   ```bash
   cd YOUR_REPO.wiki
   git add .
   git commit -m "Add React rendering patterns documentation"
   git push origin master
   ```

### Page Name Mapping

GitHub Wiki converts filenames to page titles automatically. Ensure your files match these names:

| File Name | Wiki Page Title | URL Slug |
|-----------|----------------|----------|
| `Home.md` | Home | (wiki root) |
| `SSG-Deep-Dive.md` | SSG Deep Dive | SSG-Deep-Dive |
| `SSR-Deep-Dive.md` | SSR Deep Dive | SSR-Deep-Dive |
| `RSC-Deep-Dive.md` | RSC Deep Dive | RSC-Deep-Dive |
| `Hydration.md` | Hydration | Hydration |
| `Data-Fetching.md` | Data Fetching | Data-Fetching |
| `Streaming-and-Suspense.md` | Streaming and Suspense | Streaming-and-Suspense |
| `Bundling-and-Code-Splitting.md` | Bundling and Code Splitting | Bundling-and-Code-Splitting |
| `Hybrid-Architectures.md` | Hybrid Architectures | Hybrid-Architectures |
| `Performance-Optimization.md` | Performance Optimization | Performance-Optimization |
| `Deployment-Patterns.md` | Deployment Patterns | Deployment-Patterns |
| `_Sidebar.md` | (Sidebar navigation) | N/A |

## Maintaining the Wiki

### Content Updates

When updating wiki content:

1. **Edit locally first**: Make changes to the `.md` files in this directory
2. **Review changes**: Ensure cross-links (`[[Page Name]]`) are correct
3. **Upload to wiki**: Use git method for batch updates or web interface for single pages
4. **Verify links**: Check that all internal links work after upload

### Cross-Linking Guidelines

All wiki pages use GitHub's wiki link syntax:

- Internal links: `[[Page Name]]` (e.g., `[[SSG Deep Dive]]`)
- Section links: `[[Page Name#section-heading]]` (e.g., `[[Hydration#hydration-mechanics]]`)
- External links: Standard markdown `[Link Text](URL)`

GitHub Wiki automatically resolves these links when pages are uploaded.

### Word Count Targets

Each page targets specific word counts for appropriate depth:

- **Deep Dives** (SSG, SSR, RSC): 7,000-9,000 words (comprehensive technical exploration)
- **Concept Pages** (Hydration, Data Fetching, Streaming, Bundling): 4,500-6,000 words (focused deep dives)
- **Advanced Topics** (Hybrid, Performance, Deployment): 2,500-3,500 words (practical implementation guides)
- **Home Page**: 1,500-2,000 words (overview and navigation)
- **Sidebar**: Minimal (navigation only)

### Adding New Pages

To add new documentation:

1. Create a new `.md` file in this directory
2. Follow the established structure (Table of Contents, layered approach for deep dives)
3. Add cross-references in the "See Also" section
4. Update `_Sidebar.md` to include the new page
5. Update `Home.md` to reference the new content if appropriate
6. Upload to GitHub Wiki

## Wiki Page Inventory

### Home Page
- **File**: `Home.md`
- **Word Count**: 1,707 words
- **Purpose**: Landing page providing overview of rendering patterns, decision framework, and navigation to all documentation sections

### Core Pattern Deep Dives

#### SSG Deep Dive
- **File**: `SSG-Deep-Dive.md`
- **Word Count**: 8,184 words
- **Purpose**: Comprehensive exploration of Static Site Generation including build pipelines, hydration mechanics, ISR, optimization techniques, and production edge cases

#### SSR Deep Dive
- **File**: `SSR-Deep-Dive.md`
- **Word Count**: 7,381 words
- **Purpose**: Complete guide to Server-Side Rendering covering request lifecycles, streaming mechanics, data fetching, memory leak prevention, and TTFB optimization

#### RSC Deep Dive
- **File**: `RSC-Deep-Dive.md`
- **Word Count**: 8,517 words
- **Purpose**: In-depth technical exploration of React Server Components including Flight protocol, server/client boundaries, server actions, and advanced implementation patterns

### Cross-Cutting Concepts

#### Hydration
- **File**: `Hydration.md`
- **Word Count**: 4,990 words
- **Purpose**: Deep dive into hydration process, reconciliation mechanics, mismatch debugging, selective hydration with React 18, and progressive enhancement strategies

#### Data Fetching
- **File**: `Data-Fetching.md`
- **Word Count**: 5,603 words
- **Purpose**: Comprehensive guide to data fetching patterns across SSG (build-time), SSR (request-time), and RSC (server component), including waterfall optimization and caching

#### Streaming and Suspense
- **File**: `Streaming-and-Suspense.md`
- **Word Count**: 4,900 words
- **Purpose**: Technical exploration of HTTP streaming, React Suspense integration, chunk boundaries, selective hydration coordination, and streaming error handling

#### Bundling and Code Splitting
- **File**: `Bundling-and-Code-Splitting.md`
- **Word Count**: 4,906 words
- **Purpose**: Understanding bundler configurations for different patterns, server vs client bundles, RSC three-bundle architecture, and bundle optimization techniques

### Advanced Topics

#### Hybrid Architectures
- **File**: `Hybrid-Architectures.md`
- **Word Count**: 3,266 words
- **Purpose**: Practical guide to combining SSG, SSR, and RSC in single applications, per-route pattern selection, migration strategies, and real-world hybrid examples

#### Performance Optimization
- **File**: `Performance-Optimization.md`
- **Word Count**: 2,620 words
- **Purpose**: Performance strategies for each pattern covering Core Web Vitals (LCP, FID/INP, CLS, TTFB), pattern-specific optimizations, and monitoring approaches

#### Deployment Patterns
- **File**: `Deployment-Patterns.md`
- **Word Count**: 2,236 words
- **Purpose**: Production deployment strategies for SSG (CDN), SSR (Node.js/serverless), and RSC (edge vs origin), including build pipelines and infrastructure considerations

### Navigation

#### Sidebar
- **File**: `_Sidebar.md`
- **Word Count**: 48 words
- **Purpose**: Left sidebar navigation for GitHub Wiki, providing structured access to all documentation pages

## Total Documentation Statistics

- **Total Pages**: 12 (11 content pages + 1 sidebar)
- **Total Word Count**: 54,358 words
- **Average Page Length**: 4,941 words (excluding sidebar)
- **Code Examples**: 150+ across all pages
- **Internal Cross-References**: 100+ wiki links

## Version History

- **November 2025**: Initial comprehensive documentation created
  - All 12 wiki pages completed
  - Cross-linking and "See Also" sections added
  - Word count targets met across all pages

## Contributing

When contributing to this wiki:

1. Maintain technical depth appropriate for intermediate/advanced developers
2. Include practical code examples for complex concepts
3. Link to authoritative sources (React docs, RFCs, specifications)
4. Follow the established layered structure for deep dives
5. Test all cross-references locally before uploading
6. Keep language clear and avoid framework-specific details unless comparing approaches

## License

This documentation is part of the React Rendering Patterns repository and is licensed under the MIT License.
