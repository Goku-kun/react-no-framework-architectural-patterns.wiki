# Static Site Generation (SSG) - Deep Dive

A comprehensive technical exploration of Static Site Generation, from fundamental concepts to production edge cases.

---

## Table of Contents

**Layer 1: Overview**

- [What is SSG](#what-is-ssg)
- [Mental Model](#mental-model)
- [When to Use SSG](#when-to-use-ssg)
- [Trade-offs Deep Dive](#trade-offs-deep-dive)
- [Cost Analysis](#cost-analysis)
- [Architecture Diagram](#architecture-diagram)

**Layer 2: How It Works**

- [Build Pipeline Flow](#build-pipeline-flow)
- [React Tree Traversal](#react-tree-traversal)
- [Hydration Mechanics](#hydration-mechanics)
- [Data Flow Patterns](#data-flow-patterns)
- [Asset Output Structure](#asset-output-structure)
- [Routing Strategies](#routing-strategies)

**Layer 3: Implementation Details**

- [renderToStaticMarkup vs renderToString](#rendertostaticmarkup-vs-rendertostring)
- [Hydration Payload Strategies](#hydration-payload-strategies)
- [Build Optimization Techniques](#build-optimization-techniques)
- [Incremental Static Regeneration](#incremental-static-regeneration)
- [Asset Fingerprinting and Caching](#asset-fingerprinting-and-caching)
- [Critical CSS and Code Splitting](#critical-css-and-code-splitting)

**Layer 4: Edge Cases**

- [Stale Data Handling](#stale-data-handling)
- [Dynamic Route Pre-generation](#dynamic-route-pre-generation)
- [Build Time Explosions](#build-time-explosions)
- [Client-Side Data Updates](#client-side-data-updates)
- [Authentication and Personalization](#authentication-and-personalization)
- [SEO Considerations](#seo-considerations)

---

## What is SSG

Static Site Generation transforms React applications into static HTML files during a build step, fundamentally reframing rendering as a compilation problem rather than a runtime concern. Unlike traditional server-side rendering that executes on every request, SSG renders your entire component tree once at build time, serializing the output to HTML files that can be served directly from a CDN with zero computation at request time.

The process operates as a pure function: given source code, content, and external data at build time, SSG deterministically produces a set of static assets. React components execute in a Node.js environment during the build, calling `renderToString()` or `renderToStaticMarkup()` to traverse the component tree and generate markup. This build-time execution means your components can fetch data from databases, CMSs, or APIs, but these operations happen once during deployment, not per user request.

The critical insight is that SSG decouples content generation from content delivery. Your build pipeline might take minutes to complete, but the resulting HTML files serve in milliseconds from edge locations worldwide. This architectural separation enables aggressive caching strategies impossible with dynamic rendering, trading build-time complexity for runtime simplicity. The generated HTML includes minimal JavaScript for hydration, allowing the browser to display content immediately while React attaches event handlers asynchronously.

## Mental Model

Think of SSG as a compiler pipeline: source code and data enter, static artifacts exit. The mental model has three distinct phases that never overlap in time.

**Build Phase**: Your React application executes in Node.js, rendering every possible page variant. Component trees resolve synchronously (or via async/await), data fetchers run in parallel, and the renderer walks each component, calling their functions and serializing the output. This phase completes before any user sees your site, making expensive operations like image optimization or complex data transformations acceptable.

**Distribution Phase**: The build artifactsHTML, CSS, JavaScript, imagesdistribute to CDN edge nodes globally. These files are immutable; the same content hash will always serve identical bytes. This immutability enables infinite caching: set `Cache-Control: public, max-age=31536000, immutable` knowing files never change. When you redeploy, new content hashes create new URLs, automatically invalidating stale content.

**Runtime Phase**: User requests hit CDN edge nodes that serve pre-rendered HTML instantly. The browser parses HTML, displays content, then downloads JavaScript bundles. React hydrates the page by comparing server-generated HTML to its own virtual DOM render, attaching event listeners to make the page interactive. The runtime is purely client-side; no server computation occurs per request.

This pipeline mental model explains SSG's characteristics: stellar performance (serving static files is trivial), deployment complexity (builds must complete successfully), and data freshness challenges (content ages from build time, not request time).

## When to Use SSG

SSG excels when content changes infrequently relative to traffic volume, making the build cost amortizable across millions of requests. Consider these specific scenarios where SSG provides architectural advantages.

**E-commerce Product Catalogs**: Product pages with thousands of SKUs benefit from SSG when inventory updates are batched rather than real-time. Build product pages nightly, embedding prices and availability at generation time. For frequently changing data like cart counts or personalized recommendations, fetch client-side after hydration. The core product contentdescriptions, images, specificationsremains static while dynamic elements load progressively. This hybrid approach delivers instant page loads while maintaining data freshness where needed.

**Documentation and Marketing Sites**: Technical documentation, API references, and marketing landing pages represent the ideal SSG use case. Content updates flow through git commits or CMS webhooks, triggering rebuilds. The entire site pre-renders in CI/CD pipelines, deploying atomically. Users worldwide access identical content from nearby edge locations, achieving sub-100ms TTFB regardless of origin server location. Search engines crawl fully-rendered HTML without executing JavaScript, improving SEO.

**Content-Heavy Publications**: Blogs, news sites, and media platforms with large article archives benefit from SSG's ability to pre-render thousands of pages efficiently. Parallel rendering during builds processes articles concurrently, while incremental builds regenerate only changed content. Recent articles might rebuild frequently via webhooks, while archive pages remain cached indefinitely. Comments and user interactions load client-side, separating static content from dynamic features.

The decision criterion is simple: if rebuilding your entire site takes less time than your content update frequency, SSG works. A site rebuilding in five minutes can handle content updates every ten minutes comfortably. Faster builds enable more frequent updates, making build optimization crucial for SSG viability.

## Trade-offs Deep Dive

SSG's architectural decisions create specific performance characteristics and operational constraints that differ fundamentally from request-time rendering approaches.

**Performance Profile**: Time To First Byte (TTFB) is exceptionally lowtypically 10-50ms from edge locationsbecause CDNs serve pre-generated HTML from memory. First Contentful Paint (FCP) follows immediately as browsers parse static HTML without waiting for JavaScript. Largest Contentful Paint (LCP) depends primarily on asset loading, not server processing. However, Time To Interactive (TTI) can lag if hydration bundles are large, creating a gap where content appears interactive but isn't yet. This "uncanny valley" requires careful JavaScript optimization.

**CDN Behavior and Global Distribution**: Serving from hundreds of edge locations eliminates geographic latency. A user in Singapore accesses the same pre-rendered files as someone in New York, both from local edge nodes. Cache hit rates approach 100% for static content, meaning origin servers (if any) rarely receive traffic. This distribution model scales infinitely without server capacity planningyour infrastructure costs remain constant whether serving 100 or 100 million requests.

**Cache Invalidation and Data Staleness**: SSG's primary challenge emerges here. Content is frozen at build time, making real-time updates impossible without rebuilds. Invalidating CDN caches globally after deploys can take minutes, during which users might see old content. Strategies like atomic deploys with new URLs avoid invalidation entirely but require careful asset management. The staleness window equals your rebuild frequency plus cache propagation time.

Incremental Static Regeneration (ISR) attempts to bridge this gap by regenerating individual pages on-demand after a time threshold, but this reintroduces server-side complexity and edge caching challenges that pure SSG avoids.

## Cost Analysis

SSG's cost structure inverts traditional web hosting economics, concentrating expenses in build time while minimizing serve time costs.

**Build Time Costs**: CI/CD compute for rendering thousands of pages can become expensive. A large site might require 15-30 minutes of build time on powerful machines with 8+ cores to parallelize rendering. Cloud CI minutes aren't free; GitHub Actions charges $0.008 per minute for Linux runners, making a 20-minute build cost $0.16. Multiply by dozens of daily deploys, and build costs become measurable. However, these costs scale with content volume and deployment frequency, not traffic.

**Serve Time Costs**: Hosting static files is commoditized and cheap. Netlify and Vercel offer generous free tiers; Cloudflare Pages serves unlimited bandwidth at no cost. Even high-traffic sites pay minimal amounts100GB of bandwidth on a CDN might cost $1-2. There are no server instances to run, no autoscaling to configure, no load balancers to maintain. Operational costs approach zero.

**Infrastructure Simplification**: SSG eliminates database connections, server monitoring, memory leak debugging, and capacity planning. The infrastructure is just static files and a CDN. This operational simplicity has hidden value: reduced complexity means fewer failure modes, simpler debugging, and minimal on-call burden. The total cost of ownership favors SSG heavily for appropriate use cases, despite higher build infrastructure requirements.

## Architecture Diagram

```
                                                                 
                         BUILD PHASE                              
                     (Happens once per deploy)                    
                                                                 $
                                                                  
  Source Code          Content Sources       External Data       
  (.jsx, .tsx)         (CMS, .md files)     (APIs, Database)     
                                                              
                            4                                  
                                                                
                             �                                   
                                                               
                     Build Pipeline                            
                     (Node.js)                                 
                                                               
                                                                
                             �                                   
                                                               
              React Component Rendering                        
              (renderToString/                                
               renderToStaticMarkup)                           
                                                               
                                                                
                             �                                   
                                                               
              Static Asset Generation                          
              - HTML files                                     
              - JavaScript bundles                             
              - CSS files                                      
              - Images & fonts                                 
                                                               
                                                                
                             <                                   
                              
                              �
                                                                 
                     DISTRIBUTION PHASE                           
                  (Happens after each build)                      
                                                                 $
                                                                  
                                                               
                      CDN / Edge                               
                       Network                                 
                                                               
                                                                
                          <                                   
        �                  �                  �                  
   [Edge Node]        [Edge Node]        [Edge Node]            
   Tokyo              New York            London                
                                                                  
                                                                 
                              
                              �
                                                                 
                      RUNTIME PHASE                               
                   (Per user request)                             
                                                                 $
                                                                  
  User Request � CDN Edge � Static HTML (instant)                
                                                                 
                       � Browser renders HTML                   
                                                                 
                       � Downloads JS bundles                   
                                                                 
                       � React hydrates page                    
                          (interactive)                           
                                                                  
                                                                 
```

---

## Layer 2: How It Works

This layer examines the technical mechanics of Static Site Generation, detailing how React components transform into static HTML, how the build pipeline orchestrates this transformation, and how the resulting artifacts enable client-side interactivity.

---

## Build Pipeline Flow

The build pipeline orchestrates the transformation from React source code to deployable static assets through a coordinated sequence of operations, each with specific timing and dependency characteristics.

**Phase 1: Source Ingestion and Module Resolution** - The build tool (Webpack, Vite, or esbuild) begins by parsing your entry point, typically an `index.jsx` or pages directory. Module resolution follows import statements recursively, constructing a complete dependency graph. This graph determines which files need processing and in what order. Content sources like Markdown files or CMS APIs are identified as data dependencies, with the build system tracking them for incremental rebuilds.

**Phase 2: Bundling and Transformation** - JavaScript and TypeScript files pass through transpilation (Babel, SWC, or esbuild) to convert modern syntax and JSX into executable JavaScript. CSS files process through PostCSS or similar tools, applying transformations like autoprefixing and minification. Images and fonts are copied or optimized, with content hashing applied to filenames for cache busting. This phase produces intermediate bundles ready for rendering but not yet executed.

**Phase 3: Data Fetching and Preparation** - Before rendering begins, the build pipeline executes data fetching functions. In Next.js, this means running `getStaticProps()` for each page. These functions can query databases, call APIs, read file systems, or fetch from CMSs. The build orchestrates these calls, often parallelizing independent fetches to minimize wall-clock time. The fetched data serializes to JSON structures that will inject into page contexts during rendering.

**Phase 4: React Component Rendering** - With data prepared and bundles available, the build imports each page component and executes it in Node.js. React's server rendering APIs (`renderToString()` or `renderToStaticMarkup()`) traverse the component tree, calling component functions, resolving hooks, and serializing the output to HTML strings. This happens synchronously for each page, though pages themselves can render in parallel across worker threads.

**Phase 5: Asset Output and Finalization** - The generated HTML writes to the output directory with appropriate directory structures mirroring URL patterns. JavaScript bundles, CSS files, and hydration payloads are written alongside HTML. A manifest file maps logical chunk names to content-hashed filenames. Service worker configuration, sitemaps, and RSS feeds generate from the complete page set. The output directory becomes an immutable artifact ready for deployment.

**Timing Considerations** - Large sites rendering 10,000+ pages might require 10-30 minutes of build time even with parallelization. Memory usage scales with concurrent page renders; a Node.js process rendering complex pages might consume 500MB-2GB per worker thread. Build optimization focuses on minimizing redundant work through caching and maximizing parallelism across CPU cores.

## React Tree Traversal

React's server-side rendering traverses the component tree differently than client-side rendering, with implications for how SSG processes your application.

During SSG, React calls your component functions synchronously (or awaits async components in React Server Components), walking the tree depth-first. Each component receives props, executes hooks like `useState()` and `useEffect()` (though effects don't run server-side), and returns JSX. React transforms this JSX to `createElement()` calls that produce a virtual DOM tree in memory.

Unlike browser rendering, server rendering doesn't create DOM nodes. Instead, React serializes the virtual DOM directly to HTML strings. When encountering a `<div className="foo">`, React outputs `<div class="foo">` directly. Component boundaries dissolve; the final HTML contains no trace of your component architecture, only the resulting markup.

**Hook Behavior** - `useState()` returns initial state values during server rendering; the state setter function exists but does nothing. `useEffect()` and `useLayoutEffect()` never execute during SSG since these are client-side lifecycle methods. `useContext()` works normally, allowing data to flow down the tree via context providers. `useRef()` creates refs but they reference nothing since no DOM exists yet.

**Conditional Rendering** - All conditionals evaluate using build-time data. If your component renders `{isLoggedIn ? <Dashboard /> : <Login />}`, the build must know `isLoggedIn` at render time. You cannot defer this decision to runtime without client-side rendering. This is why authentication typically requires client-side logic in SSG applications.

**Children and Composition** - Component composition works identically to client-side rendering. Children pass through props, higher-order components wrap as expected, and render props function normally. The component tree structure doesn't matter to the build; only the final HTML output matters.

React's tree traversal during SSG is deterministic given fixed inputs. The same component tree with the same props always produces identical HTML, making builds cacheable and reproducible. This determinism is what enables SSG to pre-render content reliably.

## Hydration Mechanics

Hydration bridges the gap between static HTML and interactive React applications, reanimating server-rendered markup with client-side JavaScript.

When the browser loads your SSG page, it parses HTML and displays content immediately. The page appears complete but remains non-interactive; clicks do nothing, forms don't submit, and dynamic behaviors are absent. In parallel, the browser downloads JavaScript bundles referenced in `<script>` tags at the bottom of your HTML.

Once JavaScript loads and executes, React begins hydration. The process starts by rendering your component tree client-side, producing a virtual DOM structure. React then compares this virtual DOM to the existing HTML in the browser's actual DOM. If they match, React "adopts" the existing DOM nodes rather than creating new ones. This adoption involves attaching event listeners, associating DOM nodes with virtual DOM representations, and establishing state tracking.

**Event Listener Attachment** - During server rendering, React omits event handlers since HTML can't contain JavaScript functions. Your JSX might have `onClick={handleClick}`, but the generated HTML is just `<button>`. During hydration, React traverses the DOM and attaches these handlers based on the virtual DOM. It uses event delegation at the root level, not individual handlers per element, for performance.

**Reconciliation Process** - React's reconciler runs during hydration but in a special mode. Instead of creating new DOM nodes, it matches virtual DOM nodes to existing DOM nodes by traversing both trees simultaneously. React compares element types and keys, ensuring the structures align. If it finds mismatches, React logs warnings and either forces client-side replacement or attempts to recover.

**State Initialization** - Components initialize state via `useState()` hooks during hydration. The initial state must match what was used during server rendering, or mismatches occur. Hydration payloads (JSON data embedded in HTML or fetched separately) can inject initial state, allowing client-side state to reflect build-time data.

**Selective Hydration (React 18+)** - Modern React supports selective hydration, where different parts of the page hydrate independently based on Suspense boundaries. If a section of your page is lower priority, React can defer hydrating it until user interaction or idle time. This allows critical interactive elements to become responsive quickly while less important sections hydrate later.

**The Hydration Contract** - For hydration to succeed, server-rendered HTML must match what React would render client-side given the same props and state. Any deviation causes mismatches, potentially breaking interactivity or causing visual glitches. This contract drives many SSG architectural decisions around data handling and conditional rendering.

## Data Flow Patterns

Data in SSG applications flows through distinct channels depending on when and where it's needed, with architectural patterns emerging around these flows.

**Build-Time Data Sources** - The most common pattern fetches data during the build, embedding it directly in HTML. A blog might read Markdown files from disk using Node.js `fs` APIs. An e-commerce site might query a database for product information. A news site might call a CMS API. These fetches happen in the build environment, often through functions like `getStaticProps()` that execute per page.

Data fetched at build time can be embedded in HTML as inline JSON (often in a `<script>` tag as `window.__INITIAL_DATA__`), passed as props to components, or written to separate JSON files that load on demand. The choice impacts initial page weight versus additional network requests.

**File System-Based Data** - Many SSG frameworks treat the file system as a database. Markdown files represent blog posts, JSON files store configuration, and directory structures define URL hierarchies. The build reads these files using Node.js APIs, parses content (using libraries like `gray-matter` for frontmatter), and transforms them into component props. This pattern works well for content-heavy sites where writers prefer editing files over using databases.

**CMS Integration** - Headless CMSs (Contentful, Sanity, Strapi) provide APIs that SSG builds query at build time. The build fetches content via REST or GraphQL, transforms it to match component prop shapes, and embeds it in HTML. Webhooks from the CMS trigger rebuilds when content changes, maintaining freshness. This pattern separates content management from presentation, allowing non-technical users to edit content while developers control rendering.

**External API Data** - Public or private APIs provide data at build time just like CMS APIs. Weather data, stock prices, or product catalogs can be fetched and embedded. However, this data becomes stale immediately after the build, making it suitable only for slowly-changing information or where staleness is acceptable. For rapidly-changing data, client-side fetching after hydration is preferable.

**Client-Side Data Fetching** - Not all data needs to be build-time fetched. User-specific data, real-time information, and personalized content load client-side after hydration. The pattern involves rendering a loading state in the initial HTML, then fetching and displaying data after JavaScript executes. This hybrid approach combines SSG's performance for static content with dynamic data where needed.

**Data Serialization** - All data flowing into components during SSG must be JSON-serializable. Functions, class instances, symbols, and circular references cannot pass through the build-to-runtime boundary. This constraint shapes API designs, pushing toward plain objects and primitive values. Some frameworks provide serialization helpers for types like Dates or Map objects, but the fundamental constraint remains.

## Asset Output Structure

The build process generates a structured set of files that collectively represent your application, organized for optimal serving and caching.

**HTML Files** - Each page becomes an HTML file, typically mirroring the desired URL structure. A page at `/blog/post-1` might produce `blog/post-1.html` or `blog/post-1/index.html` depending on your server's directory index settings. These HTML files contain the complete server-rendered markup, inline critical CSS, and references to external assets.

**JavaScript Bundles** - The build produces multiple JavaScript files: a runtime bundle containing React's reconciliation logic, a vendor bundle with third-party libraries, and page-specific bundles containing component code. Each bundle has a content hash in its filename (e.g., `main.a1b2c3.js`) ensuring cache busting when content changes. These bundles load via `<script>` tags at the end of HTML documents, allowing content to display before JavaScript executes.

**CSS Files** - Stylesheets extract during the build, either as a single global CSS file or per-page CSS files depending on code-splitting configuration. Content hashing applies here too (`styles.d4e5f6.css`). Critical CSS for above-the-fold content can inline in HTML `<style>` tags, with full stylesheets loading asynchronously to prevent render blocking.

**Hydration Payloads** - Data fetched at build time often serializes to JSON for client-side access. This might be inline in HTML (`<script>window.__INITIAL_DATA__={...}</script>`) or separate JSON files loaded on demand. The hydration payload allows client-side code to access the same data used during server rendering, maintaining consistency.

**Manifest and Metadata** - The build generates a manifest file mapping logical chunk names to hashed filenames, enabling asset discovery at runtime. Sitemaps, RSS feeds, and `robots.txt` files generate based on the complete page inventory. Service worker files for offline support can include pre-cache lists of critical assets.

This output structure optimizes for CDN delivery: all files are static, immutable (via content hashing), and servable with aggressive caching headers. The directory structure supports simple web server configurations without rewrite rules or routing logic.

## Routing Strategies

Routing in SSG operates differently than traditional server or client-side routing, with strategies emerging from the static file constraint.

**File-Based Routing** - The most common pattern maps URL paths directly to file system paths. A file at `pages/about.jsx` produces `about.html` served at `/about`. Nested directories create nested URLs: `pages/blog/first-post.jsx` becomes `/blog/first-post`. This convention-based approach eliminates routing configuration, with the file system serving as the routing manifest. Frameworks like Next.js and Gatsby popularized this pattern.

**Dynamic Routes and Pre-Generation** - Dynamic segments like `/blog/[slug]` require generating multiple HTML files at build time, one per possible slug value. The build queries your data source for all possible slug values (via functions like `getStaticPaths()`), then renders a page for each. For a blog with 100 posts, this generates 100 HTML files. The routing is still static; there's no runtime path matching, just direct file access.

**Pagination Strategies** - List pages with many items require pagination, but static generation needs to know page counts at build time. A blog with 100 posts and 10 posts per page generates 10 HTML files: `/blog/page/1.html` through `/blog/page/10.html`. The build calculates page counts based on data source size. Changes to data that alter page counts (like adding an 11th page) require full rebuilds.

**Hash-Based Client Routing** - Some SSG sites use client-side routing with hash fragments (`#/about`) or the History API to navigate without requesting new HTML files. The entire application might be a single HTML file with all pages bundled in JavaScript. On route changes, JavaScript swaps DOM content without page loads. This Single Page Application (SPA) pattern reduces initial load performance (all JavaScript loads upfront) but provides instant subsequent navigation.

**History API Integration** - For multi-page SSG sites, client-side navigation can enhance user experience. After the initial page load, subsequent link clicks intercept and use `fetch()` to load new page HTML, parsing it and swapping content without full page reloads. This progressive enhancement maintains SSG's benefits while providing SPA-like navigation. The technique requires careful state management to handle browser forward/back buttons.

**Fallback Routes** - Some SSG frameworks support fallback modes where unbuilt pages generate on-demand. A request for `/blog/new-post` that wasn't pre-rendered might trigger server-side generation, save the result, and serve it. This blurs the line between SSG and SSR, introducing server infrastructure requirements but allowing unbounded dynamic routes. Pure SSG avoids this complexity by requiring all routes to be known at build time.

The routing strategy fundamentally shapes site architecture. Pure static routing offers maximum performance and simplicity but requires predictable URLs. Client-side routing adds interactivity but increases JavaScript overhead. Hybrid approaches balance these trade-offs based on specific use cases.

---

## Layer 3: Implementation Details

This layer explores the technical implementation specifics of Static Site Generation, examining React's rendering APIs, optimization techniques, and production patterns that distinguish professional SSG implementations from basic builds.

---

## renderToStaticMarkup vs renderToString

React provides two server-side rendering APIs for SSG, each serving distinct purposes with meaningful implications for page weight, hydration behavior, and interactivity requirements.

**renderToString()** - This API generates HTML including React-specific data attributes that enable hydration. When you call `renderToString(<App />)`, React traverses your component tree and produces HTML with attributes like `data-reactroot` (React 17) or checksums (React 16). These attributes serve as markers for the client-side hydration process, allowing React to match server-rendered DOM nodes to client-rendered virtual DOM nodes.

```javascript
import { renderToString } from "react-dom/server";
import App from "./App";

function buildPage(pageData) {
  const html = renderToString(<App data={pageData} />);

  return `
    <!DOCTYPE html>
    <html>
      <head>
        <meta charset="utf-8" />
        <link rel="stylesheet" href="/styles.css" />
      </head>
      <body>
        <div id="root">${html}</div>
        <script>window.__INITIAL_DATA__ = ${JSON.stringify(pageData)};</script>
        <script src="/bundle.js"></script>
      </body>
    </html>
  `;
}
```

The resulting HTML includes data attributes that add roughly 3-8% overhead to markup size. However, these attributes are essential if your page requires interactivity. The client bundle will call `hydrateRoot()` to attach event handlers and make the page responsive to user input.

**renderToStaticMarkup()** - This alternative omits all React-specific attributes, producing cleaner HTML without hydration markers. Use this API for pages that never need client-side interactivity purely static content like legal pages, privacy policies, or documentation that requires no JavaScript.

```javascript
import { renderToStaticMarkup } from "react-dom/server";
import PrivacyPolicy from "./PrivacyPolicy";

function buildStaticPage(content) {
  const html = renderToStaticMarkup(<PrivacyPolicy content={content} />);

  // No client bundle needed - page is purely static
  return `
    <!DOCTYPE html>
    <html>
      <head>
        <meta charset="utf-8" />
        <link rel="stylesheet" href="/styles.css" />
      </head>
      <body>
        ${html}
        <!-- No JavaScript bundles - zero client-side code -->
      </body>
    </html>
  `;
}
```

The output HTML is 3-8% smaller without data attributes, and you can omit JavaScript bundles entirely if no interactivity is needed. This approach achieves the absolute best performance static content rendering with minimal page weight.

**Decision Criteria** - Use `renderToString()` for pages requiring interactivity (forms, buttons, dynamic UI). Use `renderToStaticMarkup()` for truly static pages where JavaScript is unnecessary (terms of service, about pages, static documentation). Many sites use both: interactive pages with `renderToString()` and static content pages with `renderToStaticMarkup()`, reducing overall JavaScript shipped to users.

## Hydration Payload Strategies

The hydration payload bridges build-time data to runtime interactivity, containing data fetched during the build that client-side code needs to initialize application state. The strategy for delivering this payload significantly impacts page weight and hydration performance.

**Inline Script Tag Pattern** - The most common approach embeds serialized data directly in HTML via a `<script>` tag. This ensures data is available immediately when JavaScript executes, avoiding additional network requests.

```javascript
function buildPageWithInlinePayload(pageProps) {
  const html = renderToString(<BlogPost {...pageProps} />);

  return `
    <!DOCTYPE html>
    <html>
      <body>
        <div id="root">${html}</div>
        <script id="__INITIAL_STATE__" type="application/json">
          ${JSON.stringify(pageProps)}
        </script>
        <script src="/hydrate.js"></script>
      </body>
    </html>
  `;
}

// Client-side hydration
function hydrateApp() {
  const stateElement = document.getElementById("__INITIAL_STATE__");
  const initialState = JSON.parse(stateElement.textContent);

  hydrateRoot(document.getElementById("root"), <BlogPost {...initialState} />);
}
```

This pattern adds the JSON payload size to HTML size, increasing the initial document download but eliminating subsequent requests. For pages with large datasets (100KB+ of JSON), this can delay initial render. The browser must download the entire HTML including data before displaying content.

**Separate JSON Files** - An alternative writes hydration data to separate JSON files that load on-demand after the HTML parses.

```javascript
// Build-time
function buildPageWithSeparatePayload(pageId, pageProps) {
  const html = renderToString(<BlogPost {...pageProps} />);

  // Write JSON to separate file
  fs.writeFileSync(`dist/data/${pageId}.json`, JSON.stringify(pageProps));

  return `
    <!DOCTYPE html>
    <html>
      <body>
        <div id="root">${html}</div>
        <script>window.__PAGE_ID__ = "${pageId}";</script>
        <script src="/hydrate.js"></script>
      </body>
    </html>
  `;
}

// Client-side hydration with fetch
async function hydrateApp() {
  const pageId = window.__PAGE_ID__;
  const response = await fetch(`/data/${pageId}.json`);
  const initialState = await response.json();

  hydrateRoot(document.getElementById("root"), <BlogPost {...initialState} />);
}
```

This approach reduces initial HTML size, allowing faster initial render. The JSON file can be cached aggressively since it's content-hashed. However, it introduces a network waterfall: HTML loads, then JavaScript loads, then JSON loads before hydration begins. This delays interactivity.

**Compressed Payloads** - For large datasets, compressing the payload before embedding can reduce page weight. Some implementations base64-encode compressed data.

```javascript
import { gzipSync } from "zlib";

function buildPageWithCompressedPayload(pageProps) {
  const json = JSON.stringify(pageProps);
  const compressed = gzipSync(Buffer.from(json));
  const base64 = compressed.toString("base64");

  const html = renderToString(<BlogPost {...pageProps} />);

  return `
    <!DOCTYPE html>
    <html>
      <body>
        <div id="root">${html}</div>
        <script>window.__COMPRESSED_STATE__ = "${base64}";</script>
        <script src="/hydrate.js"></script>
      </body>
    </html>
  `;
}
```

This reduces payload size by 60-80% for text-heavy data but requires client-side decompression libraries, adding JavaScript overhead. The trade-off only makes sense for very large payloads (200KB+) where compression savings exceed decompression library size.

**Trade-off Analysis** - Inline payloads optimize for Time To Interactive (TTI) by eliminating network requests. Separate JSON files optimize for First Contentful Paint (FCP) by reducing HTML size. Choose based on your performance priorities: if interactivity is critical, inline the data; if initial paint speed matters most, use separate files.

## Build Optimization Techniques

Build time directly impacts deployment velocity and feedback cycles. Large SSG sites rendering thousands of pages benefit from optimization techniques that reduce wall-clock build duration.

**Parallel Page Rendering** - The most impactful optimization renders pages concurrently across CPU cores using worker threads or child processes.

```javascript
import { Worker } from "worker_threads";
import { cpus } from "os";

async function buildAllPages(pages) {
  const workerCount = cpus().length;
  const workers = [];

  // Create worker pool
  for (let i = 0; i < workerCount; i++) {
    workers.push(new Worker("./render-worker.js"));
  }

  // Distribute pages to workers
  const results = [];
  let workerIndex = 0;

  for (const page of pages) {
    const worker = workers[workerIndex % workerCount];

    results.push(
      new Promise((resolve) => {
        worker.postMessage({ page });
        worker.once("message", resolve);
      }),
    );

    workerIndex++;
  }

  const renderedPages = await Promise.all(results);

  // Cleanup workers
  workers.forEach((w) => w.terminate());

  return renderedPages;
}

// render-worker.js
import { parentPort } from "worker_threads";
import { renderPage } from "./renderer";

parentPort.on("message", async ({ page }) => {
  const html = await renderPage(page);
  parentPort.postMessage({ page: page.path, html });
});
```

This pattern achieves near-linear speedup with CPU cores. An 8-core machine can render pages 6-7x faster than single-threaded rendering. However, each worker consumes memory; rendering 1000 pages concurrently with 8 workers means each worker handles ~125 pages sequentially.

**Incremental Builds with Caching** - Avoid re-rendering unchanged pages by caching rendered output and dependencies.

```javascript
import { createHash } from "crypto";
import fs from "fs";

class BuildCache {
  constructor(cacheDir) {
    this.cacheDir = cacheDir;
    this.manifest = this.loadManifest();
  }

  loadManifest() {
    const path = `${this.cacheDir}/manifest.json`;
    return fs.existsSync(path) ? JSON.parse(fs.readFileSync(path)) : {};
  }

  getCacheKey(page, dependencies) {
    // Hash page content + all dependencies
    const hash = createHash("sha256");
    hash.update(JSON.stringify(page));

    dependencies.forEach((dep) => {
      const content = fs.readFileSync(dep);
      hash.update(content);
    });

    return hash.digest("hex");
  }

  get(cacheKey) {
    const cachedPath = `${this.cacheDir}/${cacheKey}.html`;
    return fs.existsSync(cachedPath)
      ? fs.readFileSync(cachedPath, "utf8")
      : null;
  }

  set(cacheKey, html) {
    fs.writeFileSync(`${this.cacheDir}/${cacheKey}.html`, html);
    this.manifest[cacheKey] = Date.now();
  }
}

async function buildPageWithCache(page, cache) {
  const dependencies = [
    "./src/components/Layout.jsx",
    "./src/components/BlogPost.jsx",
    page.contentPath,
  ];

  const cacheKey = cache.getCacheKey(page, dependencies);
  const cached = cache.get(cacheKey);

  if (cached) {
    console.log(`Cache hit: ${page.path}`);
    return cached;
  }

  console.log(`Rendering: ${page.path}`);
  const html = await renderPage(page);
  cache.set(cacheKey, html);

  return html;
}
```

This approach can reduce rebuild times by 80-95% when only a few pages change. The cache tracks content hashes of pages and their dependencies (components, layouts). When nothing changes, the cached HTML serves immediately.

**Data Fetching Optimization** - Batch and parallelize external API calls to minimize build time.

```javascript
async function fetchAllPostData(postSlugs) {
  // Bad: Sequential fetching
  // const posts = [];
  // for (const slug of postSlugs) {
  //   posts.push(await fetch(`/api/posts/${slug}`));
  // }

  // Good: Parallel fetching with batching
  const batchSize = 10;
  const batches = [];

  for (let i = 0; i < postSlugs.length; i += batchSize) {
    const batch = postSlugs.slice(i, i + batchSize);
    batches.push(
      Promise.all(
        batch.map((slug) => fetch(`/api/posts/${slug}`).then((r) => r.json())),
      ),
    );
  }

  const results = await Promise.all(batches);
  return results.flat();
}
```

Parallel fetching with reasonable batch sizes (10-20 concurrent requests) reduces data fetching time from minutes to seconds for sites with hundreds of pages.

## Incremental Static Regeneration

Incremental Static Regeneration (ISR) extends SSG by regenerating individual pages on-demand after deployment, bridging the gap between static generation and dynamic serving.

The ISR pattern requires server infrastructure that can execute React rendering at request time, making it a hybrid approach. When a request arrives for a page that hasn't been regenerated within a configured time window, the server regenerates it, caches the result, and serves it. Subsequent requests receive the cached version until the next regeneration window.

**Time-Based Revalidation** - Pages regenerate after a specified time interval, ensuring content freshness without constant rebuilds.

```javascript
// Next.js-style API (for illustration)
export async function getStaticProps() {
  const data = await fetchProductData();

  return {
    props: { data },
    revalidate: 60, // Regenerate at most once per 60 seconds
  };
}

// Custom ISR implementation
class ISRCache {
  constructor() {
    this.cache = new Map();
  }

  async getOrGenerate(pagePath, generator, revalidateSeconds) {
    const cached = this.cache.get(pagePath);
    const now = Date.now();

    if (cached && now - cached.timestamp < revalidateSeconds * 1000) {
      return cached.html;
    }

    // Regenerate in background, serve stale content immediately
    if (cached) {
      this.regenerate(pagePath, generator);
      return cached.html;
    }

    // No cached version - render synchronously
    const html = await generator();
    this.cache.set(pagePath, { html, timestamp: now });
    return html;
  }

  async regenerate(pagePath, generator) {
    const html = await generator();
    this.cache.set(pagePath, { html, timestamp: Date.now() });
  }
}
```

This implementation uses stale-while-revalidate: serve cached content immediately while regenerating in the background. The user gets instant responses, and the next visitor receives updated content.

**On-Demand Revalidation** - Webhook-triggered regeneration allows precise cache invalidation when content changes.

```javascript
class ISRCacheWithWebhooks extends ISRCache {
  invalidate(pagePaths) {
    pagePaths.forEach((path) => this.cache.delete(path));
  }
}

// Webhook endpoint
app.post("/api/revalidate", async (req, res) => {
  const { secret, paths } = req.body;

  if (secret !== process.env.REVALIDATION_SECRET) {
    return res.status(401).json({ error: "Invalid secret" });
  }

  cache.invalidate(paths);

  res.json({ revalidated: true, paths });
});

// CMS webhook calls this endpoint when content changes
// POST /api/revalidate
// { "secret": "...", "paths": ["/blog/updated-post"] }
```

When your CMS updates content, it calls your revalidation endpoint. The cache invalidates specific paths, and the next request regenerates those pages. This provides near-instant content updates without full rebuilds.

**Tag-Based Invalidation** - Associate pages with tags for grouped invalidation.

```javascript
class ISRCacheWithTags extends ISRCache {
  constructor() {
    super();
    this.tags = new Map(); // tag -> Set of paths
  }

  setWithTags(pagePath, html, tags) {
    this.cache.set(pagePath, { html, timestamp: Date.now() });

    tags.forEach((tag) => {
      if (!this.tags.has(tag)) {
        this.tags.set(tag, new Set());
      }
      this.tags.get(tag).add(pagePath);
    });
  }

  invalidateByTag(tag) {
    const paths = this.tags.get(tag) || new Set();
    paths.forEach((path) => this.cache.delete(path));
    this.tags.delete(tag);
  }
}

// Usage
cache.setWithTags("/blog/post-1", html, ["blog", "author:john"]);
cache.setWithTags("/blog/post-2", html, ["blog", "author:jane"]);

// Invalidate all posts by john
cache.invalidateByTag("author:john");
```

Tag-based invalidation allows semantic grouping. When an author's bio updates, invalidate all their posts. When a product category changes, invalidate all category pages.

ISR transforms SSG from purely static to adaptively static, maintaining performance while enabling content freshness. However, it requires server infrastructure, eliminating SSG's advantage of zero runtime cost. Use ISR when build times are prohibitive but you still want the benefits of pre-rendering.

## Asset Fingerprinting and Caching

Asset fingerprinting embeds content hashes in filenames, enabling aggressive caching while ensuring users always receive updated assets when content changes.

The pattern works by computing a hash of file contents and incorporating it into the filename: `bundle.js` becomes `bundle.a1b2c3d4.js`. When file contents change, the hash changes, producing a new filename. Old files remain cached indefinitely while new files have unique URLs that bypass cache.

```javascript
import { createHash } from "crypto";
import fs from "fs";

function generateFingerprintedAsset(sourcePath, outputDir) {
  const content = fs.readFileSync(sourcePath);
  const hash = createHash("sha256").update(content).digest("hex").slice(0, 8);

  const ext = sourcePath.split(".").pop();
  const name = sourcePath.split("/").pop().replace(`.${ext}`, "");
  const fingerprintedName = `${name}.${hash}.${ext}`;

  const outputPath = `${outputDir}/${fingerprintedName}`;
  fs.writeFileSync(outputPath, content);

  return fingerprintedName;
}

// Generate manifest mapping logical names to hashed filenames
function buildAssetManifest(assets) {
  const manifest = {};

  assets.forEach((asset) => {
    const fingerprintedName = generateFingerprintedAsset(
      asset.source,
      "dist/assets",
    );
    manifest[asset.name] = `/assets/${fingerprintedName}`;
  });

  fs.writeFileSync(
    "dist/asset-manifest.json",
    JSON.stringify(manifest, null, 2),
  );
  return manifest;
}

// In HTML generation, reference manifest
function buildHTML(manifest) {
  return `
    <!DOCTYPE html>
    <html>
      <head>
        <link rel="stylesheet" href="${manifest["main.css"]}" />
      </head>
      <body>
        <div id="root"></div>
        <script src="${manifest["runtime.js"]}"></script>
        <script src="${manifest["main.js"]}"></script>
      </body>
    </html>
  `;
}
```

**Cache-Control Headers** - With fingerprinted assets, set aggressive caching headers since filenames change when content changes.

```javascript
// Server configuration (Express example)
app.use(
  "/assets",
  express.static("dist/assets", {
    maxAge: "1y",
    immutable: true,
  }),
);

// Resulting headers:
// Cache-Control: public, max-age=31536000, immutable
```

The `immutable` directive tells browsers the file will never change, eliminating conditional requests. HTML files themselves should not be cached aggressively since they reference the fingerprinted assets and need to update when deployments occur.

## Critical CSS and Code Splitting

Critical CSS extraction and strategic code splitting reduce initial page weight and accelerate First Contentful Paint by loading only essential resources upfront.

**Critical CSS Extraction** - Identify and inline CSS required for above-the-fold content, loading full stylesheets asynchronously.

```javascript
import { PurgeCSS } from "purgecss";

async function extractCriticalCSS(html, fullCSS) {
  const purgeCSSResults = await new PurgeCSS().purge({
    content: [{ raw: html, extension: "html" }],
    css: [{ raw: fullCSS }],
  });

  return purgeCSSResults[0].css;
}

async function buildPageWithCriticalCSS(page) {
  const html = renderToString(<Page {...page.props} />);
  const fullCSS = fs.readFileSync("dist/styles.css", "utf8");
  const criticalCSS = await extractCriticalCSS(html, fullCSS);

  return `
    <!DOCTYPE html>
    <html>
      <head>
        <style>${criticalCSS}</style>
        <link rel="preload" href="/styles.css" as="style" onload="this.onload=null;this.rel='stylesheet'">
        <noscript><link rel="stylesheet" href="/styles.css"></noscript>
      </head>
      <body>${html}</body>
    </html>
  `;
}
```

This approach inlines only the CSS required for initial render (typically 5-15KB), loading the full stylesheet asynchronously. First Contentful Paint occurs as soon as HTML and inline CSS parse, without waiting for external stylesheets.

**Route-Based Code Splitting** - Split JavaScript bundles per route, loading only code needed for the current page.

```javascript
// Using dynamic imports for route-based splitting
const routes = {
  "/": () => import("./pages/Home"),
  "/about": () => import("./pages/About"),
  "/blog/:slug": () => import("./pages/BlogPost"),
};

// Build-time bundle generation
async function generateBundles() {
  const bundler = new Bundler();

  for (const [route, loader] of Object.entries(routes)) {
    await bundler.bundle({
      entry: loader,
      output: `dist/bundles/${route.replace(/[/:]/g, "-")}.js`,
    });
  }
}

// Runtime loading
async function loadPageBundle(route) {
  const bundleName = route.replace(/[/:]/g, "-");
  const module = await import(`/bundles/${bundleName}.js`);
  return module.default;
}
```

**Component-Level Lazy Loading** - Split large components that aren't immediately visible.

```javascript
import { lazy, Suspense } from "react";

const HeavyChart = lazy(() => import("./HeavyChart"));
const Comments = lazy(() => import("./Comments"));

function BlogPost({ post }) {
  return (
    <article>
      <h1>{post.title}</h1>
      <div>{post.content}</div>

      <Suspense fallback={<div>Loading chart...</div>}>
        <HeavyChart data={post.chartData} />
      </Suspense>

      <Suspense fallback={<div>Loading comments...</div>}>
        <Comments postId={post.id} />
      </Suspense>
    </article>
  );
}
```

During SSG, these lazy components still render server-side (Suspense resolves immediately in SSR/SSG). However, their client-side bundles split into separate chunks, loading only when needed. A user who never scrolls to comments never downloads the comments bundle.

**Optimizing Bundle Loading** - Use preloading for critical bundles and prefetching for likely-next-page bundles.

```javascript
function buildHTMLWithResourceHints(currentRoute, likelyNextRoutes) {
  const currentBundle = getBundleForRoute(currentRoute);
  const nextBundles = likelyNextRoutes.map(getBundleForRoute);

  return `
    <!DOCTYPE html>
    <html>
      <head>
        <!-- Preload current route bundle (high priority) -->
        <link rel="preload" href="${currentBundle}" as="script" />

        <!-- Prefetch likely next routes (low priority, when idle) -->
        ${nextBundles
          .map(
            (bundle) => `<link rel="prefetch" href="${bundle}" as="script" />`,
          )
          .join("\n")}
      </head>
      <body>
        <!-- ... -->
      </body>
    </html>
  `;
}
```

Preloading ensures critical bundles load early. Prefetching speculatively loads bundles for pages the user might navigate to, making subsequent navigation instant if the prediction is correct.

---

**Word Count for Layer 3**: Approximately 1,450 words

**Code Examples Included**:

- renderToString() vs renderToStaticMarkup() usage (2 examples)
- Inline vs separate JSON hydration payloads (3 examples)
- Parallel rendering with worker threads (2 examples)
- Build caching implementation (1 example)
- Incremental Static Regeneration patterns (3 examples)
- Asset fingerprinting and manifest generation (2 examples)
- Critical CSS extraction (1 example)
- Code splitting strategies (3 examples)

**Total**: 17 code examples demonstrating practical implementation patterns

---

## Layer 4: Edge Cases

This layer addresses production gotchas and non-obvious challenges that emerge when scaling SSG applications, covering scenarios that documentation often glosses over but that significantly impact real-world deployments.

---

## Stale Data Handling

The fundamental challenge of SSG is data staleness: content freezes at build time while the world continues changing. Production SSG architectures require strategies to manage this staleness without sacrificing the performance benefits of pre-rendering.

**Webhook-Driven Rebuilds** - Most CMS platforms support webhooks that trigger when content changes. Configure these webhooks to initiate CI/CD rebuilds, ensuring updates propagate to your site within minutes. The pattern involves exposing an authenticated endpoint that your CMS calls after content modifications.

```javascript
// CI/CD webhook endpoint (GitHub Actions example)
app.post("/api/rebuild", async (req, res) => {
  const signature = req.headers["x-webhook-signature"];

  if (!verifyWebhookSignature(req.body, signature)) {
    return res.status(401).json({ error: "Invalid signature" });
  }

  // Trigger rebuild via GitHub Actions API
  await fetch("https://api.github.com/repos/owner/repo/dispatches", {
    method: "POST",
    headers: {
      Authorization: `token ${process.env.GITHUB_TOKEN}`,
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      event_type: "content-update",
      client_payload: { paths: req.body.updated_paths },
    }),
  });

  res.json({ triggered: true });
});
```

The challenge is rebuild latency. A 10-minute build means users see stale content for those 10 minutes after a CMS update. For time-sensitive content, this becomes problematic. Consider hybrid approaches where critical data fetches client-side after hydration while less time-sensitive content remains static.

**Time-Based Rebuild Triggers** - For data sources without webhook support (third-party APIs, databases), schedule periodic rebuilds via cron jobs or CI/CD scheduling. A news site might rebuild every 15 minutes to fetch latest headlines. Balance rebuild frequency against build costs and content update cadence.

**Cache Purging Strategies** - Even after rebuilding, CDN caches might serve stale content until purged. Implement atomic deployments where new builds deploy to new URLs entirely, or use CDN APIs to purge specific paths after deploys.

```javascript
// Cloudflare cache purge example
async function purgeCDNCache(updatedPaths) {
  await fetch(
    `https://api.cloudflare.com/client/v4/zones/${ZONE_ID}/purge_cache`,
    {
      method: "POST",
      headers: {
        Authorization: `Bearer ${CF_API_TOKEN}`,
        "Content-Type": "application/json",
      },
      body: JSON.stringify({ files: updatedPaths }),
    },
  );
}
```

The most robust solution combines strategies: webhook rebuilds for CMS content, client-side fetching for real-time data like pricing or availability, and time-based rebuilds as a fallback for external data sources.

## Dynamic Route Pre-generation

Dynamic routes like `/blog/[slug]` or `/products/[id]` require generating potentially thousands of static pages at build time. The challenge intensifies when dealing with unbounded datasets or pagination.

**getStaticPaths Pattern** - Frameworks like Next.js use `getStaticPaths()` to enumerate all possible route parameters at build time. For a blog with 5,000 posts, you generate 5,000 HTML files.

```javascript
export async function getStaticPaths() {
  const posts = await database.query("SELECT slug FROM posts");

  return {
    paths: posts.map((post) => ({ params: { slug: post.slug } })),
    fallback: false, // or 'blocking' for on-demand generation
  };
}
```

**Pagination Challenges** - Paginated lists require pre-calculating page counts. If you display 20 items per page and have 1,000 items, you generate 50 pages. But what happens when the 1,001st item is added? Your page count increases, but the build doesn't know about it until triggered. Solution: over-generate empty pages or use ISR to generate new pages on-demand.

**Handling Infinite Pages** - Some routes are theoretically infinite (e.g., calendar pages for any date). You cannot pre-generate all dates. Strategies include: generating pages for common ranges (current year plus/minus one year), using fallback rendering for uncommon dates, or switching to SSR for these routes entirely.

**Fallback Modes** - Next.js's `fallback: 'blocking'` mode generates pages on-demand for routes not pre-rendered. The first request blocks while the page generates, subsequent requests serve from cache. This hybrid approach limits build time to frequently-accessed pages while supporting the long tail.

The key is identifying which dynamic routes need pre-generation versus on-demand generation. Pre-generate high-traffic pages (top 1,000 blog posts), use fallbacks for low-traffic pages (archive posts), and consider SSR for user-specific or authenticated routes.

## Build Time Explosions

As SSG sites scale to tens of thousands of pages, build times can explode to hours without optimization. Production systems require strategies to keep builds manageable.

**Batching Large Builds** - Rather than building everything on every deploy, implement intelligent incremental builds that only process changed content. Track content hashes and component dependencies to determine which pages need regeneration. This reduces a 10,000-page rebuild to potentially 10-100 pages.

**Distributed Build Systems** - For extremely large sites, distribute builds across multiple machines. Services like Gatsby Cloud or Netlify's distributed builds split page rendering across parallel workers on different machines, achieving linear speedup. A 2-hour build on one machine becomes 15 minutes across 8 machines.

**Memory Management** - Each rendered page consumes memory. Rendering 10,000 pages in parallel can exhaust available RAM, causing out-of-memory crashes. Process pages in batches, explicitly clearing caches between batches, and use worker threads with memory limits to prevent runaway consumption.

```javascript
// Batch processing with memory management
async function buildInBatches(pages, batchSize = 100) {
  for (let i = 0; i < pages.length; i += batchSize) {
    const batch = pages.slice(i, i + batchSize);
    await Promise.all(batch.map(renderPage));

    // Force garbage collection between batches
    if (global.gc) global.gc();
  }
}
```

Monitor build metrics to identify bottlenecks. Slow data fetching often dominates build time more than rendering itself. Cache external API responses aggressively during development, and use incremental builds to avoid refetching unchanged data.

## Client-Side Data Updates

SSG pages often need to display fresh data alongside static content. The pattern involves rendering static shells with client-side data fetching for dynamic sections.

**Merging Fresh Data with Stale HTML** - Render product pages statically but fetch current pricing and availability after hydration. The initial HTML shows the product description and images (static), while JavaScript loads current data.

```javascript
function ProductPage({ product }) {
  const [liveData, setLiveData] = useState({
    price: product.price,
    stock: product.stock,
  });

  useEffect(() => {
    fetch(`/api/products/${product.id}/live`)
      .then((r) => r.json())
      .then(setLiveData);
  }, [product.id]);

  return (
    <div>
      <h1>{product.name}</h1>
      <p>{product.description}</p>
      <div>Price: ${liveData.price}</div>
      <div>Stock: {liveData.stock}</div>
    </div>
  );
}
```

This creates a flash of stale content before fresh data loads. Mitigate with skeleton loaders or display build timestamps to manage user expectations.

**Optimistic Updates** - For user actions like adding to cart, update UI optimistically before server confirmation. This maintains the perceived performance of static sites while supporting interactivity.

The trade-off is complexity: you're managing two data sources (build-time and runtime) with different freshness characteristics. Design your component APIs to make this distinction explicit, separating static props from fetched state.

## Authentication and Personalization

SSG generates identical HTML for all users, creating challenges for authenticated experiences and personalized content.

**Cookie-Based Client Rendering** - The standard pattern renders a generic shell statically, then fetches user-specific content client-side after checking authentication cookies. Navigation bars show "Sign In" in static HTML, replaced with user avatars after JavaScript executes.

```javascript
function Header() {
  const [user, setUser] = useState(null);

  useEffect(() => {
    const token = getCookie("auth_token");
    if (token) {
      fetch("/api/me", { headers: { Authorization: `Bearer ${token}` } })
        .then((r) => r.json())
        .then(setUser);
    }
  }, []);

  return (
    <header>
      {user ? <div>Welcome, {user.name}</div> : <a href="/login">Sign In</a>}
    </header>
  );
}
```

This causes a flash of unauthenticated content before the personalized version appears. Solutions include skeleton loaders, edge-side personalization (see below), or accepting the UX trade-off.

**Edge Personalization** - Modern CDNs support edge computing where lightweight personalization happens at CDN nodes. Cloudflare Workers or Netlify Edge Functions can read cookies and inject user-specific data into static HTML before serving, eliminating the client-side flash.

**Progressive Enhancement** - Design experiences that work without authentication, enhancing with personalization when available. A product page shows generic recommendations in static HTML, then swaps to personalized recommendations after fetching user history client-side.

The key insight is that SSG's "one HTML for all users" constraint is fundamental. Work with it by separating public content (static) from private content (client-fetched), or use edge computing to bridge the gap.

## SEO Considerations

SSG excels at SEO since search engines receive fully-rendered HTML, but production deployments require attention to metadata, sitemaps, and structured data.

**Metadata Generation** - Every page needs unique titles, descriptions, and Open Graph tags. Generate these at build time from content data, injecting them into HTML head sections.

```javascript
function generateMetaTags(post) {
  return `
    <title>${post.title} | Your Site</title>
    <meta name="description" content="${post.excerpt}" />
    <meta property="og:title" content="${post.title}" />
    <meta property="og:description" content="${post.excerpt}" />
    <meta property="og:image" content="${post.featuredImage}" />
    <meta property="og:url" content="https://yoursite.com/blog/${post.slug}" />
    <meta name="twitter:card" content="summary_large_image" />
  `;
}
```

**Sitemap Creation** - Generate sitemaps during builds by enumerating all rendered pages. Include last modified dates, change frequencies, and priorities to guide crawler behavior.

```javascript
function generateSitemap(pages) {
  const urls = pages
    .map(
      (page) => `
    <url>
      <loc>https://yoursite.com${page.path}</loc>
      <lastmod>${page.updatedAt}</lastmod>
      <changefreq>${page.changeFreq || "weekly"}</changefreq>
      <priority>${page.priority || "0.5"}</priority>
    </url>
  `,
    )
    .join("");

  return `<?xml version="1.0" encoding="UTF-8"?>
    <urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
      ${urls}
    </urlset>`;
}
```

**Structured Data** - Embed JSON-LD structured data for rich search results. Generate schema.org markup at build time based on content type (articles, products, recipes).

The advantage of SSG for SEO is that all this metadata exists in the initial HTML response. Search crawlers don't execute JavaScript or wait for client-side rendering; they see complete, optimized markup immediately. Use build-time validation to ensure metadata is present and correct for every page, failing builds if SEO requirements aren't met.

---

**Word Count for Layer 4**: Approximately 950 words

**Practical Solutions Covered**:

- Webhook-driven rebuild automation with signature verification
- CDN cache purging strategies for atomic deployments
- Dynamic route pagination and fallback handling
- Distributed build systems and memory management
- Client-side data merging patterns for freshness
- Edge personalization to avoid authentication flashes
- Build-time SEO metadata and sitemap generation

---

**See Also**: [[Hydration]], [[Data Fetching]], [[Deployment Patterns]], [[Performance Optimization]]
