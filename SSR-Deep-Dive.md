# Server-Side Rendering (SSR) - Deep Dive

A comprehensive technical exploration of Server-Side Rendering, from fundamental architecture to production edge cases.

---

## Table of Contents

**Layer 1: Overview**
- [What is SSR](#what-is-ssr)
- [Server Architecture Requirements](#server-architecture-requirements)
- [When to Use SSR](#when-to-use-ssr)
- [Trade-offs Analysis](#trade-offs-analysis)
- [SSG vs SSR Comparison](#ssg-vs-ssr-comparison)

**Layer 2: How It Works**
- [Request Lifecycle](#request-lifecycle)
- [Server-Side Data Fetching](#server-side-data-fetching)
- [Streaming Mechanics](#streaming-mechanics)
- [Client Hydration](#client-hydration)
- [Caching Layers](#caching-layers)

**Layer 3: Implementation Details**
- [renderToPipeableStream API](#rendertopipeablestream-api)
- [renderToReadableStream](#rendertoreadablestream)
- [Data Fetching Patterns](#data-fetching-patterns)
- [Server-Side State Management](#server-side-state-management)
- [Streaming with Suspense](#streaming-with-suspense)
- [Server Routing](#server-routing)
- [Asset Bundling for SSR](#asset-bundling-for-ssr)

**Layer 4: Edge Cases**
- [Memory Leaks](#memory-leaks)
- [Cold Start Optimization](#cold-start-optimization)
- [TTFB Optimization](#ttfb-optimization)
- [Error Boundaries and Streaming](#error-boundaries-and-streaming)
- [Hydration Mismatches](#hydration-mismatches)
- [Cache Invalidation Strategies](#cache-invalidation-strategies)

---

## What is SSR

Server-Side Rendering executes React applications on a server for each incoming request, generating fresh HTML dynamically at request time rather than build time. Unlike Static Site Generation where rendering happens once during deployment, SSR treats every HTTP request as a rendering opportunity, allowing your application to respond to request-specific context like cookies, headers, URL parameters, and real-time database state.

The fundamental architecture requires a Node.js server capable of importing your React components, executing them to produce HTML, and streaming that HTML to the client. This server-side execution happens in the same JavaScript runtime as your development environment, meaning React components can access Node.js APIs, query databases directly, read environment variables, and perform authentication checks before rendering begins. The generated HTML includes your application's initial state, allowing browsers to display content immediately while JavaScript bundles download and hydrate.

SSR bridges the performance characteristics of static HTML delivery with the dynamic capabilities of client-side applications. Users receive fully-rendered HTML on the initial request, eliminating the blank-screen problem of pure client-side rendering, while maintaining the ability to serve personalized, authenticated, or real-time content that static generation cannot provide. The server bears the computational cost of rendering, transforming React's virtual DOM operations into HTML string concatenation, then ships that pre-rendered markup to clients who can see content before JavaScript executes.

The critical distinction from SSG is timing: SSR rendering happens at request time, making every request a fresh rendering opportunity. This enables per-user personalization, authentication-aware UI, and real-time data integration at the cost of server resources and increased Time To First Byte. The architecture assumes server availability and computational capacity, making it fundamentally different from SSG's "render once, serve infinitely" model.

## Server Architecture Requirements

SSR demands a persistent Node.js runtime environment capable of executing React rendering for concurrent requests, introducing infrastructure requirements absent from static site deployments.

**Node.js Runtime** - Your server must run Node.js (version 18+ recommended) since React's server rendering APIs are Node-specific. This runtime executes your React components, transforming JSX to HTML strings. The server process must remain running continuously, handling requests as they arrive. This differs from serverless functions that cold-start per request, though serverless SSR is possible with performance trade-offs.

**Memory Requirements** - Each concurrent render consumes memory. A complex React application might require 50-200MB per render operation. If your server handles 10 concurrent requests, expect 500MB-2GB of working memory plus Node.js overhead. Memory leaks become critical issues in SSR since the process runs continuously; a leak that accumulates 10MB per request will crash your server after 1,000 requests. Production deployments require monitoring heap usage and establishing restart strategies.

**CPU Considerations** - Rendering React components is CPU-intensive. Each request traverses your component tree, executes hooks, calls functions, and serializes output to strings. A page rendering 1,000 components might take 20-100ms of CPU time. Multiply this across concurrent requests, and CPU becomes the bottleneck. Horizontal scaling distributes rendering across multiple server instances, while vertical scaling provides more cores per instance.

**Scaling Strategies** - SSR scales horizontally by adding server instances behind a load balancer. Each instance handles a subset of traffic, with load balancers distributing requests via round-robin or least-connections algorithms. Container orchestration (Kubernetes, ECS) automates instance scaling based on CPU/memory metrics. The stateless nature of SSR (each request is independent) makes horizontal scaling straightforward, unlike stateful applications requiring session affinity.

## When to Use SSR

SSR excels in scenarios where content must be personalized, authenticated, or reflect real-time data, making the per-request rendering cost justifiable through user experience improvements and technical requirements.

**Personalized Content Per User** - E-commerce dashboards displaying "Your Orders" or social feeds showing "Following" posts require user-specific data that varies per request. SSR allows server-side authentication checks and database queries to fetch user data before rendering, delivering personalized HTML immediately. The browser receives a fully-rendered page showing the user's specific content, not a loading spinner while JavaScript fetches data. This eliminates the flash of unauthenticated content common in SSG.

**Real-Time Data Requirements** - Financial dashboards, live sports scores, inventory availability, and auction bids represent data changing faster than any rebuild frequency. SSR fetches current values at request time, ensuring users see up-to-date information in the initial HTML. A stock ticker page renders with current prices, not yesterday's build-time prices. The trade-off is server load; every page view triggers fresh data fetching and rendering, but users receive accurate information.

**Authenticated Experiences** - Applications behind authentication benefit significantly from SSR. The server validates authentication cookies, checks permissions, and renders appropriate UI before sending HTML. Unauthorized users see login pages, authorized users see their dashboards, all in the initial HTML. Client-side rendered apps must download JavaScript, check auth, then conditionally render, creating poor UX. SSR eliminates this multi-stage loading.

**SEO with Dynamic Data** - E-commerce product pages requiring current pricing and availability for search engines benefit from SSR. Crawlers receive fully-rendered HTML including up-to-date information. Unlike SSG where prices might be hours old, SSR ensures crawlers index current data. Dynamic blog homepages featuring recent posts similarly benefit, as the homepage reflects the latest content for every crawler visit without requiring rebuilds.

The decision framework is simple: if your content varies per user or changes more frequently than you can rebuild, SSR provides architectural advantages. If content is public and changes infrequently, SSG remains preferable due to lower infrastructure costs and superior performance.

## Trade-offs Analysis

SSR's request-time rendering model creates a distinct performance and operational profile compared to static generation, with advantages and constraints that fundamentally shape application architecture.

**TTFB Implications** - Time To First Byte suffers in SSR compared to SSG. Where static sites serve pre-generated HTML in 10-50ms, SSR must execute rendering first. A typical SSR page might have 200-500ms TTFB: 50ms for routing and data fetching, 100-200ms for React rendering, 50ms for streaming initialization, plus network latency. This delay is irreducible since work happens per request. However, this TTFB delivers personalized, current content that SSG cannot provide. Optimization focuses on minimizing rendering time through caching and efficient data fetching.

**Server Costs and Scaling** - SSR requires running server infrastructure continuously, unlike SSG's static file hosting. A production SSR deployment might run 3-10 server instances at $50-200/month each, plus load balancers and monitoring. As traffic scales, server costs scale linearly until caching reduces rendering frequency. Compare this to SSG's near-zero hosting costs (Cloudflare Pages, Netlify free tiers). The cost justification comes from SSR's capabilities: personalization, real-time data, and dynamic content that static generation cannot deliver.

**Operational Complexity** - SSR introduces operational concerns absent from static sites: server health monitoring, memory leak detection, deployment strategies with zero downtime, database connection pooling, secret management, and error tracking. Your infrastructure must handle server crashes, scale based on traffic patterns, and maintain low latency globally through edge deployments or regional servers. Static sites eliminate these concerns entirely serving files requires minimal operations. The complexity trade-off buys you dynamic capabilities.

**Data Freshness Benefits** - SSR's primary advantage is data freshness. Every request fetches current data from databases or APIs, ensuring users see accurate information. A news site displays articles published seconds ago. An e-commerce site shows real inventory. A dashboard shows live metrics. This freshness is impossible in SSG without frequent rebuilds or client-side fetching. The cost is server load, but the benefit is accuracy and currency of information.

The trade-offs revolve around when you pay costs: SSG pays at build time (long builds, stale data), SSR pays at request time (server costs, TTFB). Choose based on whether your application prioritizes performance with eventual consistency (SSG) or moderate performance with strong consistency (SSR).

## SSG vs SSR Comparison

Understanding when to choose SSG versus SSR requires examining their fundamental architectural differences and the use cases where each excels.

**Rendering Timing** - SSG renders once at build time; SSR renders per request. This single distinction cascades into all other differences. SSG amortizes rendering cost across millions of requests; SSR pays rendering cost per request. SSG serves stale content determined at build time; SSR serves fresh content determined at request time.

**Data Freshness** - SSG content is frozen at build time, aging until the next rebuild. A blog post published at 2 PM appears only after the next scheduled build. SSR content reflects the database state at request time, making newly published content visible immediately. For applications where staleness is unacceptable (dashboards, real-time data), SSR is necessary. For content that changes infrequently (documentation, marketing pages), SSG's staleness is acceptable.

**Personalization** - SSG generates identical HTML for all users, requiring client-side JavaScript for personalization. SSR generates user-specific HTML server-side using authentication cookies and user data. A user dashboard in SSG shows a loading spinner then fetches data; in SSR it shows your data immediately.

**Performance Characteristics** - SSG achieves 10-50ms TTFB by serving pre-generated files from CDNs. SSR typically delivers 200-500ms TTFB due to rendering time. First Contentful Paint (FCP) favors SSG since content arrives immediately. Time To Interactive (TTI) is similar once JavaScript loads and hydrates. For pure performance, SSG wins; for personalized performance, SSR's TTFB is acceptable given the dynamic content delivered.

**Infrastructure Costs** - SSG hosting is essentially free (Cloudflare Pages, Netlify free tiers) since serving static files costs nothing. SSR requires server instances, load balancers, and monitoring at $200-2000+/month depending on scale. The cost difference is substantial, making SSG preferable for budget-conscious projects unless dynamic features justify the expense.

**Decision Matrix**: Use SSG for public content that changes infrequently (documentation, blogs, marketing sites). Use SSR for authenticated experiences, personalized content, real-time data, or when data changes faster than you can rebuild. Use hybrid approaches (SSG for marketing pages, SSR for dashboards) to optimize for both performance and capability.

---

## Layer 2: How It Works

This layer examines the technical mechanics of Server-Side Rendering, detailing the request lifecycle, data fetching patterns, streaming behavior, and caching strategies that enable SSR to deliver dynamic, personalized content.

---

## Request Lifecycle

Understanding the complete SSR request lifecycle from DNS resolution to client hydration reveals the architectural components and timing characteristics that define server-rendered applications.

**Phase 1: DNS Resolution and Load Balancing** - A user navigates to your application, triggering DNS resolution to translate the domain to IP addresses. For globally-distributed SSR applications, geo-DNS returns IPs of servers closest to the user. The request routes to a load balancer (AWS ALB, nginx, Cloudflare Load Balancing) that distributes traffic across multiple application server instances based on health checks and load distribution algorithms. This phase typically completes in 20-100ms depending on geographic distance and DNS caching.

**Phase 2: Application Server Routing** - The request arrives at a Node.js application server running your SSR application. The routing layer (Express, Fastify, or framework-specific routers) matches the URL path to a route handler. This handler determines which React component tree to render and what data fetching operations are required. Route-level middleware executes here: authentication validation, request logging, security headers, and context preparation. This phase completes in 5-20ms for simple routing, longer if middleware performs database lookups.

**Phase 3: Data Fetching** - Before rendering begins, the route handler executes data fetching operations. This might involve querying databases for user profiles, calling internal APIs for product data, or fetching from external services. These operations often run in parallel to minimize latency. A dashboard might simultaneously query user preferences, recent activity, and notifications. This phase dominates TTFB in many applications, taking 50-300ms depending on database proximity and query complexity. Caching layers (Redis, in-memory) can reduce this to 5-50ms for frequently-accessed data.

**Phase 4: React Component Rendering** - With data prepared, the server imports the target React component and renders it using `renderToPipeableStream()` or `renderToString()`. React traverses the component tree, executing component functions, resolving hooks, and serializing JSX to HTML strings. Suspense boundaries determine streaming behavior: the "shell" renders immediately, while suspended content streams later. This phase takes 50-200ms for complex pages with hundreds of components, less for simpler pages. Memory consumption peaks during rendering as React builds the virtual DOM in memory before serializing.

**Phase 5: HTML Streaming to Client** - As rendering completes (or as chunks become available with streaming), the server begins sending HTML to the client over the HTTP connection. The initial response includes headers (`Content-Type: text/html`, caching directives), followed by HTML chunks. Modern SSR uses HTTP chunked transfer encoding, allowing the server to send partial responses before rendering completes. The browser receives the shell HTML first, displaying basic page structure, then additional chunks containing suspended content arrive progressively. This phase overlaps with rendering when streaming.

**Phase 6: Client-Side Bundle Loading** - The HTML includes `<script>` tags referencing JavaScript bundles. The browser downloads these bundles in parallel with receiving HTML. Once downloaded, the browser executes bundle code, initializing React on the client side. This phase takes 100-500ms depending on bundle size and network speed. Code splitting reduces this by loading only necessary bundles for the current page.

**Phase 7: React Hydration** - The final phase attaches interactivity to server-rendered HTML. React renders the component tree client-side, comparing its output to the existing DOM. If they match, React adopts the existing nodes and attaches event listeners. The page transitions from static display to fully interactive. Hydration typically completes in 50-200ms depending on tree complexity. Selective hydration (React 18+) staggers this process, making critical sections interactive first.

The entire lifecycle from request initiation to full interactivity spans 500ms-2s typically: 200-500ms TTFB, 100-500ms bundle loading, 50-200ms hydration. Optimization focuses on reducing phases 3-5 (data fetching and rendering) through caching and efficient queries.

## Server-Side Data Fetching

Data fetching in SSR happens on the server before rendering begins, with patterns and constraints distinct from client-side fetching or build-time fetching in SSG.

**Database Queries Per Request** - SSR allows direct database access from route handlers or React components. A user profile page might query a PostgreSQL database for user data, recent posts, and follower counts. These queries execute on the server with direct database connections, avoiding the latency of client-to-API-to-database round trips. Query results pass as props to React components, which render the data directly into HTML.

The critical consideration is query performance. A query taking 200ms adds 200ms to TTFB. SSR architectures emphasize efficient queries with proper indexing, connection pooling to reuse database connections across requests, and query result caching to avoid repeated identical queries. A production SSR application might cache user profile queries for 60 seconds, accepting slight staleness for dramatic performance improvements.

**API Calls from Server** - SSR servers often aggregate data from multiple services. A product page might call an inventory service, pricing service, and recommendation service before rendering. These calls happen server-side where latency to internal services is minimal (sub-10ms within the same data center). The pattern involves parallel fetching to minimize waterfall delays.

```javascript
async function fetchProductPageData(productId) {
  const [product, inventory, recommendations] = await Promise.all([
    fetch(`http://products-api/products/${productId}`),
    fetch(`http://inventory-api/stock/${productId}`),
    fetch(`http://recommendations-api/related/${productId}`)
  ]);

  return {
    product: await product.json(),
    inventory: await inventory.json(),
    recommendations: await recommendations.json()
  };
}
```

Parallel fetching collapses multiple 50ms API calls into a single 50ms wait, not 150ms sequential calls.

**Request Context Usage** - SSR data fetching accesses request-specific context: cookies for authentication, headers for language preferences, URL parameters for filtering. This context determines what data to fetch. An authenticated request fetches user-specific data; an unauthenticated request fetches public defaults.

```javascript
async function fetchDashboardData(req) {
  const userId = req.cookies.user_id;
  if (!userId) {
    return { user: null, orders: [] };
  }

  const [user, orders] = await Promise.all([
    db.query('SELECT * FROM users WHERE id = $1', [userId]),
    db.query('SELECT * FROM orders WHERE user_id = $1 LIMIT 10', [userId])
  ]);

  return { user: user.rows[0], orders: orders.rows };
}
```

This pattern enables personalization impossible in SSG where request context is unavailable at build time.

**Authentication and Authorization** - SSR enables server-side auth checks before rendering. The server validates JWT tokens, checks session cookies, or queries auth services before deciding what UI to render. Unauthorized users receive 401 responses or login redirects; authorized users receive rendered dashboards.

The advantage over client-side auth is security and UX. Sensitive data never reaches the client for unauthorized users (client-side auth must trust the client). Users see appropriate UI immediately in the initial HTML, not a flash of unauthenticated content followed by a redirect.

## Streaming Mechanics

Streaming SSR sends HTML to clients progressively as rendering completes, improving perceived performance by displaying content incrementally rather than waiting for full rendering.

**How Chunks are Sent** - Traditional SSR buffers complete HTML before sending, making TTFB equal to full render time. Streaming SSR sends HTML chunks as they become available. The server starts the HTTP response immediately, sends the HTML shell (head section, opening body tag, top-level layout), then continues sending content as components render. The browser receives and processes chunks incrementally, displaying content as it arrives.

HTTP chunked transfer encoding enables this: the server sends multiple chunks over a single connection, each chunk containing a fragment of HTML. The final chunk includes a terminator indicating completion. The browser doesn't wait for all chunks; it parses and renders incrementally.

**Browser Progressive Rendering** - Modern browsers render HTML progressively. As chunks arrive, the browser's HTML parser processes them, builds the DOM, and triggers layout and paint. Users see page structure from the shell chunk immediately (logos, navigation, layout), then see content sections appear as their chunks arrive. This creates the perception of faster loading even if total time is identical to buffered rendering.

**Streaming APIs** - React 18's `renderToPipeableStream()` API (Node.js) and `renderToReadableStream()` (Web Streams) enable streaming. These APIs return streams that emit HTML chunks as rendering progresses. Suspense boundaries define chunk boundaries: the shell renders synchronously, while suspended subtrees render asynchronously and stream separately.

```javascript
import { renderToPipeableStream } from 'react-dom/server';

app.get('*', (req, res) => {
  const { pipe } = renderToPipeableStream(<App />, {
    onShellReady() {
      res.setHeader('Content-Type', 'text/html');
      pipe(res);
    }
  });
});
```

This code sends the shell as soon as it's ready, not waiting for the entire tree. Suspended content streams later.

**Chunk Boundaries** - Suspense boundaries determine where React splits chunks. A page with `<Suspense fallback={<Spinner />}>` around a slow component will stream the fallback immediately, then replace it with actual content when rendering completes. This allows critical content (navigation, hero sections) to stream first while deferred content (comments, related items) streams later.

Strategic boundary placement optimizes perceived performance. Place boundaries around data-dependent sections that might be slow (database queries, external API calls), ensuring the shell displays quickly while those sections load. Avoid too many boundaries (overhead per boundary) or too few (large chunks delay display).

## Client Hydration

Hydration in SSR reuses server-rendered HTML, attaching React's runtime and event handlers to make the page interactive without re-rendering the DOM.

**Matching Server HTML** - React's client-side rendering produces a virtual DOM tree, which it compares to the server-rendered HTML in the browser's actual DOM. React traverses both trees simultaneously, matching virtual nodes to DOM nodes by element type, props, and keys. If structures align, React adopts the existing DOM nodes, associating them with the virtual DOM for future updates.

This matching process is strict: any mismatch (extra element, different text content, changed attributes) causes warnings and potentially forces client-side re-rendering. SSR applications must ensure server and client render identically given the same props.

**Event Attachment** - Server-rendered HTML omits event handlers since HTML cannot contain JavaScript functions. During hydration, React attaches event listeners based on the component tree. It uses event delegation at the document root, capturing events and dispatching to appropriate handlers. This approach minimizes listener count (one listener per event type, not per element).

**State Reconciliation** - Components initialize state via `useState()` hooks during hydration. For hydration to succeed, initial state must match what the server used during rendering. This typically involves serializing server-side state into HTML (as JSON in a `<script>` tag) and reading it client-side before hydration.

```javascript
// Server
const initialState = { user: await fetchUser(req) };
const html = renderToString(<App initialState={initialState} />);
const page = `
  <html>
    <body>
      <div id="root">${html}</div>
      <script>window.__INITIAL_STATE__ = ${JSON.stringify(initialState)}</script>
      <script src="/bundle.js"></script>
    </body>
  </html>
`;

// Client
const initialState = window.__INITIAL_STATE__;
hydrateRoot(document.getElementById('root'), <App initialState={initialState} />);
```

This pattern ensures client and server start with identical state, preventing mismatches.

**Hydration Timing** - Hydration begins after JavaScript bundles download and execute. The timing depends on bundle size and network speed. Large bundles delay hydration, extending the period where the page displays but remains non-interactive. Code splitting and compression reduce bundle size, accelerating hydration.

React 18's selective hydration allows prioritizing which sections hydrate first. If a user clicks a button before hydration completes, React prioritizes hydrating that section immediately. This makes pages feel interactive sooner even if full hydration is incomplete.

## Caching Layers

SSR caching strategies trade data freshness for reduced server load, with multiple layers providing different latency and staleness characteristics.

**CDN Edge Caching** - Place a CDN in front of your SSR servers to cache rendered HTML at edge locations. Configure `Cache-Control` headers to specify cache duration. Public pages (blog posts, product pages) might cache for 60 seconds, serving stale content briefly while reducing server load by 90%+. Authenticated pages typically cannot cache at the CDN level since they vary per user.

```javascript
app.get('/blog/:slug', async (req, res) => {
  res.setHeader('Cache-Control', 'public, s-maxage=60, stale-while-revalidate=300');
  const post = await fetchPost(req.params.slug);
  const html = await renderToString(<BlogPost post={post} />);
  res.send(html);
});
```

`s-maxage=60` caches at the CDN for 60 seconds; `stale-while-revalidate=300` allows serving stale content up to 300 seconds while fetching fresh content in the background.

**Application-Level Caching** - Cache rendered HTML or partial HTML fragments in memory (Node.js Map, LRU cache) or distributed cache (Redis). A product page might cache for 30 seconds, keyed by product ID. Subsequent requests for the same product serve from cache without rendering.

```javascript
const cache = new Map();

async function getCachedPage(key, render, ttl) {
  const cached = cache.get(key);
  if (cached && Date.now() - cached.timestamp < ttl) {
    return cached.html;
  }

  const html = await render();
  cache.set(key, { html, timestamp: Date.now() });
  return html;
}

app.get('/products/:id', async (req, res) => {
  const html = await getCachedPage(
    `product:${req.params.id}`,
    () => renderProductPage(req.params.id),
    30000 // 30 seconds
  );
  res.send(html);
});
```

This reduces rendering load dramatically for frequently-accessed pages.

**Database Query Caching** - Cache query results in Redis or memory to avoid repeated identical database queries. User profile queries, product details, and category lists are prime candidates. Set TTLs based on update frequency: user profiles might cache for 60 seconds, product inventory for 10 seconds.

**Cache Strategies Per Layer** - Use tiered caching: short TTLs at the application layer (10-30s) for tight control, longer TTLs at the CDN layer (60-300s) for broader reach. Invalidate caches on content updates via cache purging or version keys. The goal is balancing freshness (short TTLs) with reduced load (longer TTLs).

Authenticated requests typically bypass CDN caching but benefit from application and database caching. Public content caches at all layers for maximum efficiency.

---

## Layer 3: Implementation Details

This layer explores the technical implementation specifics of Server-Side Rendering, examining React's streaming APIs, data fetching patterns, state management approaches, and bundling configurations that distinguish production SSR implementations.

---

## renderToPipeableStream API

React 18's `renderToPipeableStream()` API is the primary method for streaming SSR in Node.js environments, offering fine-grained control over when and how HTML streams to clients.

**API Usage and Parameters** - The API accepts a React element and an options object configuring streaming behavior and callbacks. The returned object contains a `pipe()` method for connecting to Node.js streams.

```javascript
import { renderToPipeableStream } from 'react-dom/server';

app.get('*', (req, res) => {
  const { pipe, abort } = renderToPipeableStream(
    <App url={req.url} />,
    {
      bootstrapScripts: ['/client.js'],
      onShellReady() {
        res.statusCode = 200;
        res.setHeader('Content-Type', 'text/html');
        pipe(res);
      },
      onShellError(error) {
        res.statusCode = 500;
        res.setHeader('Content-Type', 'text/html');
        res.send('<h1>Server Error</h1>');
      },
      onAllReady() {
        // All content including Suspense boundaries ready
        // Use this for crawlers/bots that don't support streaming
      },
      onError(error) {
        console.error('Render error:', error);
      }
    }
  );

  // Abort rendering after timeout
  setTimeout(() => abort(), 10000);
});
```

**Chunk Boundaries with Suspense** - Suspense boundaries define streaming chunk boundaries. React renders everything outside Suspense synchronously as the "shell," then streams Suspense content asynchronously as it resolves.

```javascript
function App() {
  return (
    <html>
      <head>
        <title>My App</title>
      </head>
      <body>
        <Navigation /> {/* Shell - renders immediately */}

        <Suspense fallback={<Spinner />}>
          <UserProfile /> {/* Streams after data loads */}
        </Suspense>

        <Suspense fallback={<LoadingComments />}>
          <Comments /> {/* Streams independently */}
        </Suspense>

        <Footer /> {/* Shell - renders immediately */}
      </body>
    </html>
  );
}

async function UserProfile() {
  const user = await fetchUser(); // Suspends until resolved
  return <div>Welcome, {user.name}</div>;
}
```

The shell (Navigation, Footer, Suspense fallbacks) streams immediately. UserProfile and Comments stream as their data resolves, replacing their fallbacks. This creates progressive page loading without client-side fetching.

**Error Handling During Streaming** - Errors can occur after streaming begins, making error handling complex. `onShellError` catches errors during shell rendering before streaming starts; `onError` catches errors in Suspense boundaries after streaming begins.

```javascript
function ProblematicComponent() {
  throw new Error('Oops');
}

function App() {
  return (
    <html>
      <body>
        <Suspense fallback={<div>Loading...</div>}>
          <ErrorBoundary fallback={<div>Error occurred</div>}>
            <ProblematicComponent />
          </ErrorBoundary>
        </Suspense>
      </body>
    </html>
  );
}
```

Errors within Suspense boundaries caught by ErrorBoundary components stream the fallback UI instead of crashing the entire response. Errors outside Suspense boundaries trigger `onShellError`, allowing you to send error pages.

**Shell vs Content Rendering** - The "shell" is everything React can render synchronously without waiting for Suspense boundaries. This typically includes layout, navigation, and Suspense fallbacks. Rendering the shell quickly and streaming it immediately via `onShellReady()` ensures fast TTFB. Content within Suspense boundaries renders asynchronously, streaming as chunks complete.

```javascript
renderToPipeableStream(<App />, {
  onShellReady() {
    // Shell ready in ~50ms - send immediately for fast TTFB
    pipe(res);
  },
  onAllReady() {
    // All Suspense boundaries resolved - might be 500ms later
    // Use this for bots/crawlers needing complete HTML
    if (isCrawler(req)) {
      pipe(res);
    }
  }
});
```

This dual-callback approach lets you optimize for users (stream early via `onShellReady`) and crawlers (wait for complete HTML via `onAllReady`).

## renderToReadableStream

`renderToReadableStream()` provides Web Streams API-based streaming for environments supporting this standard (Deno, Cloudflare Workers, modern browsers), offering a platform-agnostic alternative to `renderToPipeableStream()`.

```javascript
// Cloudflare Workers / Web Streams environment
import { renderToReadableStream } from 'react-dom/server';

export default {
  async fetch(request) {
    const stream = await renderToReadableStream(<App />, {
      bootstrapScripts: ['/client.js'],
      onError(error) {
        console.error('Render error:', error);
      }
    });

    return new Response(stream, {
      status: 200,
      headers: { 'Content-Type': 'text/html' }
    });
  }
};
```

The API is similar to `renderToPipeableStream()` but returns a Web Streams `ReadableStream` instead of providing a `pipe()` method. This stream interfaces directly with Web-standard Response objects, making it ideal for edge environments.

**Key Differences from renderToPipeableStream**:
- Returns a Promise resolving to ReadableStream (async API)
- Uses Web Streams standard, not Node.js streams
- No `onShellReady()` callback; stream begins when promise resolves
- Designed for edge runtimes with limited Node.js compatibility

The choice between APIs depends on your deployment environment: use `renderToPipeableStream()` for traditional Node.js servers, `renderToReadableStream()` for edge computing platforms.

## Data Fetching Patterns

SSR enables multiple data fetching patterns, each with distinct performance characteristics and complexity trade-offs.

**Async Components (React Server Components Style)** - React components can be async functions that await data before rendering. This pattern naturally expresses data dependencies.

```javascript
async function ProductPage({ productId }) {
  // Fetch directly in component
  const product = await db.query(
    'SELECT * FROM products WHERE id = $1',
    [productId]
  );

  return (
    <div>
      <h1>{product.name}</h1>
      <p>{product.description}</p>
      <span>${product.price}</span>
    </div>
  );
}

// Usage with Suspense
function App() {
  return (
    <Suspense fallback={<div>Loading...</div>}>
      <ProductPage productId="123" />
    </Suspense>
  );
}
```

This pattern is clean and colocates data fetching with rendering. However, it requires Suspense boundaries and React Server Components support (or custom implementations).

**Data Loaders Pattern** - Route handlers fetch data before rendering, passing it as props. This separates fetching from rendering, allowing parallel fetches.

```javascript
async function productLoader(req) {
  const { productId } = req.params;

  const [product, reviews, recommendations] = await Promise.all([
    fetchProduct(productId),
    fetchReviews(productId),
    fetchRecommendations(productId)
  ]);

  return { product, reviews, recommendations };
}

app.get('/products/:productId', async (req, res) => {
  const data = await productLoader(req);
  const html = await renderToString(<ProductPage {...data} />);
  res.send(html);
});
```

This pattern enables parallel fetching and clear separation of concerns. Data loading is independent of React rendering, simplifying testing and reuse.

**Context Providers for Request Data** - Pass request-specific data (authentication, locale, theme) to components via Context, avoiding prop drilling.

```javascript
const RequestContext = createContext();

function App({ url, user, locale }) {
  return (
    <RequestContext.Provider value={{ user, locale }}>
      <Router url={url}>
        <Routes />
      </Router>
    </RequestContext.Provider>
  );
}

function UserGreeting() {
  const { user, locale } = useContext(RequestContext);
  return <h1>{locale === 'es' ? `Hola, ${user.name}` : `Hello, ${user.name}`}</h1>;
}

// Server
app.get('*', async (req, res) => {
  const user = await authenticateUser(req);
  const locale = req.headers['accept-language'];
  const html = await renderToString(<App url={req.url} user={user} locale={locale} />);
  res.send(html);
});
```

This pattern avoids passing request data through every component as props, keeping component APIs clean.

## Server-Side State Management

State management in SSR requires careful handling to avoid cross-request contamination and memory leaks.

**Request-Scoped Stores** - Never use global state in SSR since the same server instance handles multiple concurrent requests. Global state would leak between users. Instead, create request-scoped stores passed through Context.

```javascript
// BAD: Global store leaks between requests
const globalStore = createStore({ user: null });

// GOOD: Request-scoped store
function createRequestStore(initialState) {
  return createStore(initialState);
}

app.get('*', async (req, res) => {
  const user = await authenticateUser(req);
  const store = createRequestStore({ user }); // Unique per request

  const html = await renderToString(
    <StoreProvider store={store}>
      <App />
    </StoreProvider>
  );

  res.send(html);
});
```

Each request gets its own store instance, preventing cross-request contamination.

**Avoiding Global State Pitfalls** - Be vigilant about module-level state that persists across requests. Caches, counters, and singleton patterns can cause subtle bugs.

```javascript
// BAD: Module-level cache shared across requests
let cache = {};

function getUser(id) {
  if (!cache[id]) {
    cache[id] = fetchUser(id);
  }
  return cache[id]; // User A might see User B's data!
}

// GOOD: Request-scoped cache
app.get('*', async (req, res) => {
  const requestCache = {}; // Unique per request

  function getUser(id) {
    if (!requestCache[id]) {
      requestCache[id] = fetchUser(id);
    }
    return requestCache[id];
  }

  // Use getUser within this request
});
```

**Per-Request Context** - Use AsyncLocalStorage (Node.js) to maintain request context throughout the call stack without explicit passing.

```javascript
import { AsyncLocalStorage } from 'async_hooks';

const requestContext = new AsyncLocalStorage();

app.get('*', async (req, res) => {
  const context = {
    user: await authenticateUser(req),
    requestId: generateId()
  };

  requestContext.run(context, async () => {
    const html = await renderToString(<App />);
    res.send(html);
  });
});

// Access context anywhere in call stack
function logWithContext(message) {
  const { requestId } = requestContext.getStore();
  console.log(`[${requestId}] ${message}`);
}
```

This pattern provides request isolation without manual context passing, useful for logging, tracing, and authentication.

## Streaming with Suspense

Suspense boundaries in SSR enable progressive HTML streaming, displaying content incrementally as data resolves.

**How Suspense Boundaries Work in SSR** - When React encounters a Suspense boundary during rendering, it renders the fallback immediately as part of the shell. The suspended content renders asynchronously; once resolved, React streams replacement HTML that JavaScript on the client swaps in.

```javascript
function App() {
  return (
    <html>
      <body>
        <h1>My Dashboard</h1>

        <Suspense fallback={<SkeletonProfile />}>
          <AsyncUserProfile />
        </Suspense>

        <Suspense fallback={<SkeletonPosts />}>
          <AsyncRecentPosts />
        </Suspense>
      </body>
    </html>
  );
}

async function AsyncUserProfile() {
  const user = await fetchUser(); // Async data fetch
  return <div className="profile">Welcome, {user.name}</div>;
}
```

The initial stream contains:
```html
<h1>My Dashboard</h1>
<div id="suspense-1"><!-- Skeleton --></div>
<div id="suspense-2"><!-- Skeleton --></div>
```

Later streams contain replacement content:
```html
<template id="suspense-1-content"><div class="profile">Welcome, John</div></template>
<script>swapContent('suspense-1', 'suspense-1-content')</script>
```

**Fallback Rendering** - Fallbacks should be lightweight skeleton loaders or spinners that render quickly. Avoid complex fallbacks that slow shell rendering.

```javascript
function SkeletonProfile() {
  return (
    <div className="skeleton">
      <div className="skeleton-avatar" />
      <div className="skeleton-text" />
    </div>
  );
}
```

**Chunk Prioritization** - React doesn't guarantee streaming order. Multiple Suspense boundaries resolve independently; whichever resolves first streams first. You cannot force ordering via Suspense alone. For sequential dependencies, nest Suspense boundaries or use promises.

```javascript
// Parallel: both resolve independently
<Suspense fallback={<LoadingA />}><ComponentA /></Suspense>
<Suspense fallback={<LoadingB />}><ComponentB /></Suspense>

// Sequential: B waits for A
<Suspense fallback={<LoadingA />}>
  <ComponentA />
  <Suspense fallback={<LoadingB />}>
    <ComponentB />
  </Suspense>
</Suspense>
```

**Progressive Enhancement** - Suspense streaming requires JavaScript to swap content. Ensure fallbacks provide meaningful content for no-JS scenarios, or accept that Suspense-heavy pages require JavaScript.

## Server Routing

SSR routing matches URLs to React components server-side, determining what to render before streaming begins.

**Route Matching** - A routing layer (Express, React Router on server) maps URL paths to route handlers. These handlers determine which component tree to render and what data to fetch.

```javascript
import { matchPath } from 'react-router-dom';

const routes = [
  { path: '/', component: HomePage },
  { path: '/products/:id', component: ProductPage },
  { path: '/blog/:slug', component: BlogPost }
];

app.get('*', async (req, res) => {
  const matched = routes.find(route => matchPath(route.path, req.url));

  if (!matched) {
    res.status(404).send('Not Found');
    return;
  }

  const Component = matched.component;
  const html = await renderToString(<Component />);
  res.send(html);
});
```

**Parameter Extraction** - Extract route parameters for data fetching before rendering.

```javascript
app.get('/products/:id', async (req, res) => {
  const { id } = req.params;
  const product = await fetchProduct(id);
  const html = await renderToString(<ProductPage product={product} />);
  res.send(html);
});
```

**Middleware Integration** - SSR routing integrates with middleware for authentication, logging, and validation.

```javascript
app.get('/dashboard',
  authenticateMiddleware,
  async (req, res) => {
    const user = req.user; // Set by middleware
    const data = await fetchDashboardData(user.id);
    const html = await renderToString(<Dashboard user={user} data={data} />);
    res.send(html);
  }
);
```

This allows clean separation of concerns: middleware handles cross-cutting concerns, route handlers focus on rendering.

## Asset Bundling for SSR

SSR requires two bundles: one for the server to render components, one for the client to hydrate. Configuring bundlers to produce both is non-trivial.

**Server Bundle vs Client Bundle** - The server bundle runs in Node.js, rendering React to HTML. It needs all components but no browser-specific code (no DOM APIs, no browser globals). The client bundle runs in browsers, hydrating HTML and making pages interactive. It needs all components plus React's client runtime.

```javascript
// webpack.server.js
module.exports = {
  target: 'node',
  entry: './src/server.js',
  output: {
    path: 'dist/server',
    filename: 'server.bundle.js'
  },
  externals: [nodeExternals()], // Exclude node_modules from bundle
  module: {
    rules: [
      { test: /\.jsx?$/, use: 'babel-loader' }
    ]
  }
};

// webpack.client.js
module.exports = {
  target: 'web',
  entry: './src/client.js',
  output: {
    path: 'dist/client',
    filename: 'client.bundle.js'
  },
  module: {
    rules: [
      { test: /\.jsx?$/, use: 'babel-loader' },
      { test: /\.css$/, use: ['style-loader', 'css-loader'] }
    ]
  }
};
```

**Externals Configuration** - The server bundle should externalize Node.js built-ins and node_modules dependencies, loading them at runtime rather than bundling. This reduces bundle size and build time.

```javascript
import nodeExternals from 'webpack-node-externals';

module.exports = {
  target: 'node',
  externals: [
    nodeExternals({
      allowlist: [/\.css$/, /\.(png|jpg|gif|svg)$/] // Bundle assets
    })
  ]
};
```

**Shared Code Handling** - Components shared between server and client bundles must avoid platform-specific code or guard it behind environment checks.

```javascript
// BAD: Uses window without guard
function Component() {
  const width = window.innerWidth; // Crashes on server
  return <div>Width: {width}</div>;
}

// GOOD: Guards browser APIs
function Component() {
  const [width, setWidth] = useState(0);

  useEffect(() => {
    setWidth(window.innerWidth); // Only runs client-side
  }, []);

  return <div>Width: {width}</div>;
}
```

**Module Federation** - For micro-frontends, Module Federation allows sharing components between independently deployed SSR applications, reducing bundle duplication.

The complexity of dual bundling is SSR's primary development challenge. Frameworks like Next.js abstract this, but custom SSR requires careful webpack/vite configuration.

---

## Layer 4: Edge Cases

This layer addresses production gotchas and operational challenges that emerge when running SSR at scale, covering scenarios that impact reliability, performance, and user experience.

---

## Memory Leaks

Memory leaks in SSR are critical issues since server processes run continuously. A small leak accumulates over thousands of requests, eventually crashing the server.

**Event Emitter Leaks** - Registering event listeners without cleanup causes leaks. In client-side React, component unmounts clean up. In SSR, there's no unmount; the rendering completes and should release everything.

```javascript
// BAD: Event listener leaks
function Component() {
  const emitter = new EventEmitter();
  emitter.on('data', handleData); // Never removed
  return <div>Content</div>;
}

// GOOD: No lingering listeners
function Component() {
  // SSR components shouldn't create persistent event emitters
  // If necessary, ensure cleanup
  return <div>Content</div>;
}
```

**Global State Problems** - Accumulating data in module-level variables causes leaks.

```javascript
// BAD: Cache grows unbounded
const cache = {};

function getUser(id) {
  if (!cache[id]) {
    cache[id] = fetchUser(id);
  }
  return cache[id]; // Cache grows forever
}

// GOOD: LRU cache with size limit
import LRU from 'lru-cache';

const cache = new LRU({ max: 500 }); // Max 500 entries

function getUser(id) {
  if (!cache.has(id)) {
    cache.set(id, fetchUser(id));
  }
  return cache.get(id);
}
```

**Unclosed Connections** - Database connections, HTTP clients, or file handles opened during rendering must close.

```javascript
// BAD: Connection leak
async function fetchData() {
  const client = await pool.connect();
  const result = await client.query('SELECT * FROM users');
  return result.rows; // Connection never released!
}

// GOOD: Ensure release
async function fetchData() {
  const client = await pool.connect();
  try {
    const result = await client.query('SELECT * FROM users');
    return result.rows;
  } finally {
    client.release(); // Always release
  }
}
```

**Debugging Approaches** - Monitor heap usage over time. Gradual growth indicates leaks. Use heap snapshots (Chrome DevTools, Node.js `--inspect`) to identify retained objects. Production monitoring should alert on memory growth patterns.

```javascript
// Periodic heap monitoring
setInterval(() => {
  const usage = process.memoryUsage();
  console.log(`Heap: ${usage.heapUsed / 1024 / 1024} MB`);

  if (usage.heapUsed > 500 * 1024 * 1024) { // 500MB
    console.warn('High memory usage detected');
  }
}, 60000); // Every minute
```

Implement automatic restarts when memory exceeds thresholds as a safeguard against leaks.

## Cold Start Optimization

Serverless SSR suffers from cold starts where functions initialize from scratch, adding 500ms-3s latency. Optimization focuses on reducing initialization time.

**Bundle Size Reduction** - Smaller bundles load faster. Use code splitting, tree shaking, and eliminate unnecessary dependencies.

```javascript
// BAD: Imports entire lodash
import _ from 'lodash';

// GOOD: Import specific functions
import debounce from 'lodash/debounce';
```

Analyze bundle size with `webpack-bundle-analyzer` and eliminate bloat.

**Lazy Loading Server Code** - Delay importing heavy dependencies until needed.

```javascript
// BAD: Import at top level (increases cold start)
import heavyLibrary from 'heavy-library';

app.get('/special-route', async (req, res) => {
  const result = heavyLibrary.process(req.data);
  res.send(result);
});

// GOOD: Dynamic import (only loads when route is hit)
app.get('/special-route', async (req, res) => {
  const { default: heavyLibrary } = await import('heavy-library');
  const result = heavyLibrary.process(req.data);
  res.send(result);
});
```

**Warm-Up Strategies** - For AWS Lambda, schedule periodic invocations to keep functions warm. Use provisioned concurrency for critical functions to eliminate cold starts entirely.

```javascript
// CloudWatch Events rule invoking Lambda every 5 minutes
// Keeps instances warm during business hours
```

Cold starts are inherent to serverless; if they're unacceptable, use always-on containers (Fargate, Kubernetes) instead.

## TTFB Optimization

Time To First Byte is SSR's primary performance metric. Reducing TTFB involves optimizing every phase of the request lifecycle.

**Parallel Data Fetching** - Fetch all required data simultaneously, not sequentially.

```javascript
// BAD: Sequential (300ms total)
const user = await fetchUser(userId);        // 100ms
const posts = await fetchPosts(userId);      // 100ms
const comments = await fetchComments(userId); // 100ms

// GOOD: Parallel (100ms total)
const [user, posts, comments] = await Promise.all([
  fetchUser(userId),
  fetchPosts(userId),
  fetchComments(userId)
]);
```

**Streaming Early** - Use `renderToPipeableStream()` with `onShellReady()` to send HTML as soon as the shell renders, not waiting for Suspense boundaries.

```javascript
renderToPipeableStream(<App />, {
  onShellReady() {
    // Send shell immediately (~50ms)
    pipe(res);
  }
});
```

**Cache Warming** - Pre-populate caches with frequently-accessed data during server initialization.

```javascript
// On server startup
async function warmCaches() {
  const popularProducts = await fetchPopularProducts();
  popularProducts.forEach(product => {
    cache.set(`product:${product.id}`, product);
  });
}
```

**Edge Rendering** - Deploy SSR to edge locations (Cloudflare Workers, Vercel Edge Functions) close to users, reducing network latency.

The goal is sub-200ms TTFB: 50ms data fetching (via caching), 100ms rendering, 50ms network latency.

## Error Boundaries and Streaming

Errors during streaming require special handling since the response has already started sending.

**Mid-Stream Errors** - Once the shell streams, HTTP status codes cannot change. Errors in Suspense boundaries must be handled gracefully.

```javascript
function App() {
  return (
    <Suspense fallback={<Loading />}>
      <ErrorBoundary fallback={<ErrorMessage />}>
        <ProblematicComponent />
      </ErrorBoundary>
    </Suspense>
  );
}
```

If `ProblematicComponent` throws, the ErrorBoundary catches it and renders the fallback. The response remains 200 OK even though a component failed. This is expected behavior; the shell rendered successfully, only a fragment failed.

**Graceful Degradation** - Design fallback UIs that communicate errors clearly without destroying page usability.

```javascript
function ErrorMessage({ error }) {
  return (
    <div className="error-container">
      <h3>Unable to load this section</h3>
      <p>Please try refreshing the page</p>
      {process.env.NODE_ENV === 'development' && (
        <pre>{error.stack}</pre>
      )}
    </div>
  );
}
```

**Partial Delivery** - Streaming allows partial page delivery even if parts fail. The shell and successful Suspense boundaries display; failed sections show errors. This is better than full-page errors that SSG or buffered SSR would trigger.

## Hydration Mismatches

Hydration mismatches occur when server-rendered HTML differs from client-rendered output, causing React to log warnings or force re-renders.

**Clock/Time Differences** - Server and client clocks differ, causing timestamp mismatches.

```javascript
// BAD: Time mismatch
function Component() {
  return <div>Current time: {new Date().toISOString()}</div>;
  // Server: 2024-01-01T10:00:00Z
  // Client:  2024-01-01T10:00:03Z (3 seconds later)
}

// GOOD: Suppress hydration for time-dependent content
function Component() {
  const [time, setTime] = useState('');

  useEffect(() => {
    setTime(new Date().toISOString());
  }, []);

  return <div>Current time: {time || 'Loading...'}</div>;
}
```

**Random Data Issues** - Random IDs, Math.random(), or UUID generation cause mismatches.

```javascript
// BAD: Random mismatch
function Component() {
  const id = Math.random(); // Different on server and client
  return <div id={id}>Content</div>;
}

// GOOD: Deterministic IDs
let idCounter = 0;
function Component() {
  const [id] = useState(() => idCounter++);
  return <div id={id}>Content</div>;
}
```

**Browser Extensions** - Ad blockers and extensions modify DOM, causing mismatches. Suppress hydration warnings for unavoidable external modifications.

```javascript
// Suppress hydration warnings for specific elements
<div suppressHydrationWarning={true}>
  {typeof window !== 'undefined' ? clientOnlyContent : serverContent}
</div>
```

**Debugging and Fixes** - React logs detailed mismatch warnings in development. Read them carefully; they indicate which element mismatched and often why. Fix by ensuring server and client render identically or suppressing warnings for intentional differences.

## Cache Invalidation Strategies

Caching SSR responses improves performance but requires invalidation strategies to avoid serving stale content.

**Surrogate Keys** - Tag cached responses with keys identifying related content. Purge all responses with a key when that content updates.

```javascript
app.get('/blog/:slug', async (req, res) => {
  const post = await fetchPost(req.params.slug);

  res.setHeader('Cache-Control', 'public, s-maxage=3600');
  res.setHeader('Surrogate-Key', `blog post-${post.id} author-${post.authorId}`);

  const html = await renderToString(<BlogPost post={post} />);
  res.send(html);
});

// When author updates, purge all their posts
function onAuthorUpdate(authorId) {
  cdnAPI.purge({ surrogateKey: `author-${authorId}` });
}
```

**Cache Tags** - Similar to surrogate keys but more granular. Associate responses with multiple tags for flexible invalidation.

**Stale-While-Revalidate** - Serve cached content while fetching fresh content in the background.

```javascript
res.setHeader('Cache-Control', 'public, max-age=60, stale-while-revalidate=300');
```

This allows serving stale content up to 300 seconds past expiration while the CDN fetches updated content, ensuring fast responses even during cache misses.

**Purging Strategies** - Implement webhook endpoints that CDNs or CMS platforms call when content changes, triggering selective cache purges.

```javascript
app.post('/api/purge', async (req, res) => {
  const { paths, tags } = req.body;

  if (paths) await cdnAPI.purge({ files: paths });
  if (tags) await cdnAPI.purge({ tags });

  res.json({ purged: true });
});
```

Effective caching is SSR's key to scalability. Without caching, every request renders fresh; with caching, popular pages render once per cache TTL, reducing server load by 10-100x.

---

**See Also**: [[SSG Deep Dive]], [[Hydration]], [[Data Fetching]], [[Streaming and Suspense]], [[Performance Optimization]], [[Deployment Patterns]]
