# React Server Components (RSC) - Deep Dive

A comprehensive technical exploration of React Server Components, from fundamental architecture to bleeding-edge implementation patterns and production considerations.

---

## Table of Contents

**Layer 1: Overview**

- [What are React Server Components](#what-are-react-server-components)
- [Why RSC Exists](#why-rsc-exists)
- [When to Use RSC](#when-to-use-rsc)
- [Trade-offs](#trade-offs)

**Layer 2: How It Works**

- [Component Tree Serialization](#component-tree-serialization)
- [RSC Wire Protocol (Flight)](#rsc-wire-protocol-flight)
- [Network Waterfall](#network-waterfall)
- [Server Actions](#server-actions)
- [Selective Hydration and Composition](#selective-hydration-and-composition)

**Layer 3: Implementation Details**

- [Server Component API](#server-component-api)
- [Client Component Boundaries](#client-component-boundaries)
- [RSC Payload Format](#rsc-payload-format)
- [Bundler Integration](#bundler-integration)
- [Flight Protocol Internals](#flight-protocol-internals)
- [Server Actions Implementation](#server-actions-implementation)
- [Client Router Integration](#client-router-integration)

**Layer 4: Edge Cases**

- [Props Serialization](#props-serialization)
- [State Management Across Boundaries](#state-management-across-boundaries)
- [Third-Party Library Compatibility](#third-party-library-compatibility)
- [Error Handling Across Boundaries](#error-handling-across-boundaries)
- [Debugging RSC](#debugging-rsc)
- [Performance Pitfalls](#performance-pitfalls)
- [Caching RSC Payloads](#caching-rsc-payloads)

---

## What are React Server Components

React Server Components represent a fundamental architectural shift in React applications, introducing a new component paradigm where components execute exclusively on the server, never shipping their code to the client. Unlike traditional server-side rendering where components execute on the server once to produce HTML then re-execute on the client for hydration, server components execute only on the server, streaming their rendered output as a serialized data structure to the client where React reconstructs the UI without re-executing component code.

The architecture creates a strict boundary between server components (default) and client components (marked with `'use client'`). Server components can directly access server-side resources: query databases, read file systems, call internal APIs, and use Node.js-only modules without these dependencies entering client bundles. They render to a special intermediate format called the "Flight payload" that describes the component tree structure, rendered content, and references to client components. The client receives this payload, deserializes it, and constructs the React tree by replacing client component references with their actual implementations.

This server-first architecture inverts traditional React's client-centric model. Instead of shipping entire component trees to the client and fetching data through effects or loaders, server components execute on the server with zero-latency access to data sources, producing a pre-computed UI description. Client components still exist for interactivity, but they become islands of client-side behavior in a sea of server-rendered components. The component tree can nest arbitrarily: server components can render client components which can render server components as children, creating flexible composition patterns.

The critical distinction from SSR is that server components never hydrate. There's no client-side re-execution to match server output. The server sends a UI description, not HTML that requires reconciliation. This eliminates hydration mismatches for server components and dramatically reduces JavaScript shipped to users. A page might render 100 components server-side but hydrate only 5 client components where interactivity is needed, slashing bundle sizes from megabytes to kilobytes.

## Why RSC Exists

React Server Components address three fundamental problems that have plagued React applications since inception: bundle size bloat, network waterfalls, and the impedance mismatch between server data access and client rendering.

**Bundle Size Reduction** - Traditional React applications ship entire component trees to the client regardless of whether components need interactivity. A blog post component importing Markdown parsing libraries, syntax highlighting, and date formatting utilities bundles all these dependencies even though the rendering is purely static. Server components eliminate this by keeping server-only dependencies on the server. A server component can import a 500KB Markdown library, render content server-side, and send only the resulting UI description. The client never receives the library code, reducing bundle sizes by 60-80% in typical applications. This benefits users on slow networks or low-powered devices disproportionately, making applications accessible to broader audiences.

**Data Locality** - Client-side data fetching introduces round-trips: browser requests page, downloads JavaScript, executes code, fetches data from APIs, which query databases or external services. Each hop adds latency. Server components collapse this chain by executing directly adjacent to data sources. A component can query a PostgreSQL database with sub-millisecond latency instead of 50-200ms API round-trips. The eliminated network hops transform waterfall diagrams from stepped sequences to flat parallel operations. This architectural advantage becomes pronounced in data-intensive applications like dashboards or admin panels where dozens of data sources feed a single page.

**Zero-Client-JS Components** - Server components can render complex UI requiring zero client-side JavaScript. An entire blog post, documentation page, or product description renders server-side with no hydration overhead. The client receives UI descriptions it efficiently reconstructs without executing component logic. This creates a progressive enhancement model: core content works with JavaScript disabled, while interactive features (comments, forms, animations) progressively enhance the experience. This separation clarifies mental models: components needing interactivity explicitly declare `'use client'`, while everything else remains server-only by default. The architecture naturally guides developers toward minimal client JavaScript.

The React team designed RSC to enable "thin clients": applications where the client runtime is minimal, focusing on coordination and interactivity, while heavy computation, data fetching, and business logic execute server-side. This inverts the thick-client SPA model that has dominated modern web development, returning to server-centric architectures but with React's component model preserved.

## When to Use RSC

React Server Components excel in scenarios where the application requires significant data fetching, complex server-side logic, or benefits from reduced client bundle sizes, but still demands the component-driven architecture and user experience of React applications.

**Data-Heavy UIs** - Dashboards aggregating data from multiple sources, admin panels displaying complex reports, or analytics interfaces rendering dozens of charts benefit dramatically from RSC. Each component can directly query its data source server-side, eliminating the cascade of client-side fetches that plague traditional React SPAs. A dashboard with 20 widgets fetching different metrics transforms from 20 sequential API calls to 20 parallel database queries on the server, collapsing 2-3 seconds of waterfall loading into 100-200ms of parallel fetching. The rendered widgets stream to the client as serialized UI descriptions, not raw data requiring client-side computation.

**Reducing Client JavaScript** - Applications where bundle size directly impacts business metrics (e-commerce conversion rates, content engagement, mobile app performance) benefit from RSC's dramatic JavaScript reduction. A news site rendering articles can keep all article rendering logic server-side, shipping only the minimal JavaScript for comments, sharing buttons, and analytics. The core reading experience works with zero JavaScript, while interactive features enhance progressively. This matters profoundly for international audiences on 2G/3G networks where every kilobyte of JavaScript translates to seconds of load time.

**Backend Integration Needs** - Applications requiring complex server-side logic, authentication, or integration with internal services benefit from server components' direct access to server resources. A component can check user permissions, query internal microservices, read from Redis caches, or call legacy SOAP APIs without exposing these integrations to clients. The component logic remains colocated with UI rendering while executing in the security boundary of your server. This eliminates entire categories of security vulnerabilities where sensitive logic or API keys might leak to client bundles.

**Selective Interactivity** - Applications with large static content areas punctuated by interactive features (forms, modals, rich editors) map naturally to RSC's model. The static content renders as server components with zero client cost, while interactive regions use client components. A product page might render descriptions, reviews, and specifications as server components, with only the "Add to Cart" button and image carousel as client components. This granular interactivity control is impossible in traditional React without complex code-splitting configurations.

The decision criterion centers on the ratio of static-to-interactive content and the importance of bundle size and data fetching performance. Applications with primarily static content benefit most; highly interactive applications (design tools, games, real-time collaboration) gain less and may find RSC's constraints burdensome.

## Trade-offs

React Server Components introduce architectural constraints and operational complexity in exchange for bundle size reduction and data fetching improvements, creating trade-offs that fundamentally shape application design.

**Tooling Complexity** - RSC requires sophisticated bundler integration to split server and client component graphs, generating separate bundles and module reference manifests. This complexity exceeds SSR's already-complex dual-bundling requirements. The tooling must track which components are server vs client, ensure imports don't cross boundaries inappropriately, and generate manifests mapping client component references to bundle chunks. As of 2025, this complexity means RSC is primarily accessible through frameworks (Next.js, Remix) that abstract the bundling configuration. Building custom RSC implementations requires deep webpack/vite expertise and significant infrastructure investment.

**Mental Model Shifts** - Server and client components have fundamentally different capabilities and lifecycle characteristics. Server components can be async functions, access server-only APIs, and use server-only imports, but cannot use state, effects, or browser APIs. Client components support interactivity but cannot directly access server resources. Developers must internalize when to use each, how data flows between them, and what constraints apply. This cognitive overhead exceeds traditional React where all components share consistent capabilities. The learning curve is steep, particularly for developers accustomed to SPAs where every component has identical capabilities.

**Deployment Requirements** - RSC applications require server infrastructure that can execute React rendering at request time, similar to SSR but with additional complexity. Unlike SSG's static deployment or SSR's relatively simple server setup, RSC demands bundler integration, module graph management, and Flight protocol handling. Deployment targets must support streaming responses and maintain server-side state across requests. This eliminates purely static hosting and introduces operational complexity: server monitoring, scaling, cold start optimization, and error handling across server/client boundaries.

**Framework Dependencies** - The complexity of RSC implementation means most applications will depend on frameworks providing RSC abstractions. This creates coupling to framework choices and update cycles. As the RSC specification evolves (it remains experimental as of 2025), breaking changes in frameworks or React itself may require application rewrites. This dependency risk is higher than traditional React where applications can use React directly without framework intermediation. The trade-off buys developer ergonomics and productivity but at the cost of framework lock-in.

The fundamental trade-off is complexity for performance and bundle size. Applications with performance-sensitive requirements, large teams that can absorb the learning curve, and tolerance for bleeding-edge technology adoption benefit from RSC. Smaller teams, simpler applications, or those requiring maximum stability may find SSR or SSG more appropriate.

---

## Layer 2: How It Works

This layer examines the technical mechanics of React Server Components, detailing how component trees serialize to the Flight protocol, how server and client coordinate through network boundaries, and how server actions enable mutations in the server-first architecture.

---

## Component Tree Serialization

React Server Components serialize component trees to a structured format that can traverse the network, preserving React's composition model while enabling server-side rendering without client-side re-execution.

When a server component renders, React walks the component tree executing component functions and resolving JSX. For server components, React fully evaluates the component's output, recursively rendering child components until reaching either primitive elements (div, span) or client component boundaries. At client component boundaries, React doesn't execute the client component; instead, it emits a reference to the client component along with the props to pass to it. This reference includes the module path and export name, allowing the client to locate the actual component implementation in its bundle.

The serialization process produces a stream of JSON-like chunks describing the tree structure. These chunks contain rendered output for server components and references with props for client components. For a server component rendering `<ClientButton onClick={handleClick}>Click me</ClientButton>`, the serialization emits a reference to ClientButton's module, the props object (excluding non-serializable values like functions), and the children ("Click me"). The client receives these chunks, locates ClientButton in its bundle, and renders it with the provided props.

This serialization enables React to split rendering across server and client boundaries while maintaining composition semantics. Parent server components can pass children to client components, which render those children without knowing they're server-rendered. The children might themselves contain client components, creating arbitrarily nested server-client-server compositions. React manages this complexity through the serialization format, tracking component ownership and rendering order.

The critical insight is that server components render to data, not HTML. Unlike SSR which produces HTML strings that browsers parse, RSC produces structured component descriptions that React consumes. This structure preserves React's reconciliation model, allowing client-side React to treat server-rendered chunks identically to locally-rendered components. Updates can stream from the server, replacing subtrees without full page reloads, enabling dynamic server-driven UIs impossible in traditional SSR.

## RSC Wire Protocol (Flight)

The Flight protocol defines the serialization format for React Server Components, encoding component trees as streamable JSON-like chunks that clients incrementally parse and reconstruct into React elements.

**JSON-like Format** - Flight uses a JSON-based format with extensions for types that JSON cannot represent. The format consists of rows (lines) where each row is a JSON array representing a chunk. Chunks can represent modules, components, elements, or data. For example:

```
M1:{"id":"./ClientButton.js","chunks":["client.js"],"name":"default"}
J0:["$","div",null,{"className":"container","children":[...]}]
```

Line `M1` declares a client component module reference, mapping the ID "1" to the ClientButton module. Line `J0` represents a JSX element (the `$` marker indicates JSX) with type "div", null key, and props containing className and children. These rows stream to the client as rendering progresses, allowing incremental reconstruction.

**Component References** - Client components appear in the payload as references rather than rendered output. A reference like `["$","@1",null,{"text":"Click"}]` indicates a client component at reference ID "1" with props `{text: "Click"}`. The client resolves this by looking up module "1" in its manifest, importing the component, and rendering it with the provided props. This indirection keeps client component code out of the server bundle while preserving the component tree structure.

**Streaming Chunks** - Flight payloads stream incrementally as the server renders. The server doesn't buffer the entire tree before sending; it emits chunks as components complete. This streaming enables progressive rendering where the client can begin reconstructing the tree before the server finishes. A large page might stream its header immediately, then body sections as they complete, similar to SSR streaming but at the component level rather than HTML level.

**Promise Resolution** - Async server components introduce promises into the payload. When a server component awaits data, React emits a promise reference that resolves later. The payload might contain:

```
P1:{"status":"pending"}
// Later, when data arrives:
P1:{"status":"resolved","value":[...]}
```

The client tracks these promises, initially rendering fallbacks or suspense boundaries, then updating when promises resolve. This enables server components to have async data dependencies without blocking initial streaming.

The Flight protocol is React's serialization innovation, enabling server components to feel like normal React components to the client while executing exclusively server-side. It's the wire format that makes the RSC model possible.

## Network Waterfall

Understanding the network request flow in RSC applications reveals how server and client coordinate, where latency accumulates, and how the architecture improves or worsens performance compared to traditional approaches.

**Phase 1: Initial HTML Request** - The user navigates to a URL, sending an HTTP request to the server. The server performs routing, determines the page component, and begins rendering. Unlike pure SSR which renders to HTML, RSC servers often render a minimal HTML shell containing the root div and script tags for client bundles. This shell streams immediately, achieving fast TTFB (50-100ms). The shell includes references to client bundle scripts and the inline or referenced Flight payload.

**Phase 2: RSC Payload Fetch** - The client downloads the Flight payload, either inlined in the initial HTML response or fetched separately as JSON. This payload contains the serialized component tree from the server. For initial page loads, this is often inlined to avoid additional round-trips. For client-side navigation (SPA-style transitions), the client fetches fresh Flight payloads via fetch requests to the server. This payload download adds 100-300ms depending on size and network conditions.

**Phase 3: Client Bundle Loading** - In parallel with payload fetching, the browser downloads client component bundles referenced in the HTML shell. These bundles contain the actual client component implementations. Code splitting ensures only necessary client components load for the current page. This phase overlaps with payload fetching, minimizing waterfall impact. Bundle loading takes 100-500ms depending on bundle size and network speed.

**Phase 4: Hydration of Client Components** - Once both the Flight payload and client bundles are available, React reconstructs the component tree. Server component portions render directly from the payload without hydration. Client component portions hydrate by rendering with the props from the payload and attaching event listeners. This selective hydration is faster than traditional full-page hydration since only client components hydrate. Hydration completes in 50-150ms for typical pages.

**Comparison to SSR** - RSC's waterfall differs from SSR. SSR sends HTML immediately (TTFB ~200-500ms including rendering), then clients download bundles and fully hydrate (adding 200-400ms). RSC sends shell HTML immediately (TTFB ~50-100ms), streams Flight payload, downloads only necessary client bundles, and hydrates only client components. The total time to interactive is often similar, but RSC's streaming and selective hydration make the experience feel faster by displaying content sooner with less JavaScript execution.

**Optimization Opportunities** - The waterfall benefits from inlining Flight payloads in initial HTML to eliminate round-trips, aggressive code splitting of client components to minimize bundle size, and streaming server component rendering to reduce payload generation time. The architecture naturally avoids traditional React's problem of client-side data fetching waterfalls by moving data fetching to the server where it executes in parallel.

## Server Actions

Server Actions provide a mechanism for client components to trigger server-side mutations and data updates, completing the RSC architecture by enabling write operations that complement server components' read-optimized design.

Server Actions are async functions defined in server components or marked with `'use server'` directives that can be called from client components. When a client component calls a server action, React serializes the function arguments, sends them to the server via POST request, executes the server-side function, and returns the result. This enables client components to trigger database mutations, update caches, or perform server-side computations without defining explicit API routes.

**Form Submissions** - The primary use case for server actions is progressive enhancement of form submissions. A form can specify a server action as its action attribute, allowing it to submit even without JavaScript. With JavaScript, React intercepts the submission, calls the server action with form data, and handles the response client-side for optimistic updates or error handling.

```javascript
// Server Component
async function submitComment(formData) {
  'use server';
  const comment = formData.get('comment');
  await db.insert('comments', { text: comment, postId: 123 });
  revalidatePath('/post/123');
}

// Client Component
'use client';
function CommentForm() {
  return (
    <form action={submitComment}>
      <textarea name="comment" />
      <button type="submit">Post Comment</button>
    </form>
  );
}
```

Without JavaScript, submitting the form sends a POST request to the server which executes the action and returns a full page reload. With JavaScript, React captures the submit event, serializes form data, calls the server action, and handles the response client-side, providing instant feedback.

**Mutations** - Server actions enable mutations that update server state and trigger re-renders. A client component can call a server action to update a database record, then the server re-renders affected server components and streams updated Flight payloads to the client. This creates a mutation model where clients trigger server-side changes that propagate back as updated UI descriptions.

```javascript
async function toggleLike(postId) {
  'use server';
  const liked = await db.toggle('likes', postId);
  revalidatePath(`/post/${postId}`);
  return liked;
}

// Client component calls it:
const handleLike = async () => {
  const newState = await toggleLike(postId);
  // Server re-renders and streams updated UI
};
```

**Revalidation Triggers** - Server actions commonly trigger cache revalidation via framework-provided functions like `revalidatePath()` or `revalidateTag()`. These functions invalidate cached server component renderings, forcing fresh renders on next access. This provides fine-grained cache control where specific mutations invalidate specific cached content, maintaining performance while ensuring freshness.

Server Actions complete RSC's architecture by providing a write path complementing server components' optimized read path, enabling full CRUD applications without explicit API layer definitions.

## Selective Hydration and Composition

React Server Components enable selective hydration where only client components require hydration, dramatically reducing JavaScript execution and time-to-interactive compared to traditional SSR.

**Only Client Components Hydrate** - In traditional SSR, the entire component tree renders server-side to HTML, then the entire tree re-executes client-side to hydrate. Every component runs twice. In RSC, server components never execute client-side. The client receives server component output as serialized data, reconstructing the UI without re-executing component code. Only client components hydrate, executing their initialization logic and attaching event handlers. A page with 100 components where 5 are client components executes 100 components server-side and 5 client-side, versus 100 server-side and 100 client-side in traditional SSR.

This selective hydration reduces client-side JavaScript execution by 80-95% in typical applications. The browser spends less time executing JavaScript, freeing CPU for other tasks and reducing power consumption on mobile devices. Users on low-powered devices experience dramatically faster time-to-interactive since hydration completes in milliseconds instead of hundreds of milliseconds.

**Composition Patterns** - RSC's composition model allows nesting server and client components arbitrarily. Server components can render client components as direct children, passing other server components as children props. This enables "client component islands" where interactivity exists within a server-rendered tree.

```javascript
// Server Component
async function Page() {
  const data = await fetchData();
  return (
    <div>
      <ServerHeader />
      <ClientInteractiveWidget>
        <ServerContent data={data} />
      </ClientInteractiveWidget>
      <ServerFooter />
    </div>
  );
}
```

The `ClientInteractiveWidget` hydrates and provides interactivity, while `ServerContent` passed as children remains server-rendered. The client component controls when and how children render, but the children themselves don't hydrate. This composition enables complex interactive patterns (tabs, accordions, modals) where the chrome is client-rendered but content is server-rendered.

**Server-to-Client Data Flow** - Data flows from server to client components via props. Server components can fetch data and pass it to client components, which receive it as serialized props. This one-way data flow from server to client is fundamental; client components cannot pass callback functions or stateful data back to server components since server components don't exist at runtime client-side. The architecture enforces unidirectional data flow, simplifying mental models.

Selective hydration and flexible composition are RSC's key enabling features, allowing applications to minimize client JavaScript while preserving React's component model and composition patterns.

---

## Layer 3: Implementation Details

This layer explores the technical implementation specifics of React Server Components, examining APIs, bundler configurations, protocol internals, and integration patterns that distinguish production RSC implementations from conceptual understanding.

---

## Server Component API

Server components use React's standard component API with extensions enabling async components and direct server-side resource access.

**Async Components** - Server components can be async functions that await promises before returning JSX. This is React's primary innovation for server components, enabling natural expression of data dependencies.

```javascript
async function BlogPost({ slug }) {
  // Direct database query in component
  const post = await db.query(
    'SELECT * FROM posts WHERE slug = $1',
    [slug]
  );

  if (!post) {
    return <NotFound />;
  }

  return (
    <article>
      <h1>{post.title}</h1>
      <time>{post.publishedAt}</time>
      <div dangerouslySetInnerHTML={{ __html: post.content }} />
    </article>
  );
}
```

The async component suspends rendering until the database query completes, then continues with the resolved data. React handles the async coordination, streaming the component's output when ready. This eliminates the need for separate data loaders or effects; data fetching colocates with rendering.

**Direct Database Access** - Server components execute in Node.js with access to all server-side resources. They can import database clients, read environment variables, access the file system, and use Node.js-only APIs.

```javascript
import { readFile } from 'fs/promises';
import postgres from 'postgres';

const sql = postgres(process.env.DATABASE_URL);

async function DocumentationPage({ slug }) {
  // Read from file system
  const markdown = await readFile(`./docs/${slug}.md`, 'utf-8');

  // Query database for metadata
  const metadata = await sql`
    SELECT views, last_updated FROM pages WHERE slug = ${slug}
  `;

  return (
    <div>
      <Markdown content={markdown} />
      <Footer views={metadata.views} updated={metadata.last_updated} />
    </div>
  );
}
```

This direct access eliminates API layers between rendering and data sources, reducing latency and code complexity. The component owns its data dependencies, making them explicit and colocated.

**Node.js API Usage** - Server components can import and use Node.js-only modules without these imports affecting client bundles. A component can use `crypto` for hashing, `zlib` for compression, or `child_process` for executing system commands, knowing these never ship to clients.

```javascript
import { createHash } from 'crypto';
import { promisify } from 'util';
import { exec as execCallback } from 'child_process';

const exec = promisify(execCallback);

async function SystemStatus() {
  const { stdout: uptime } = await exec('uptime');
  const hash = createHash('sha256').update(uptime).digest('hex');

  return (
    <div>
      <pre>{uptime}</pre>
      <small>Hash: {hash}</small>
    </div>
  );
}
```

The architecture guarantees that server component imports never enter client bundles, enabling free use of server-only dependencies.

## Client Component Boundaries

Client components require explicit declaration via the `'use client'` directive, creating boundaries where the bundler splits server and client code graphs.

**'use client' Directive** - Files beginning with `'use client'` mark all exports as client components. This directive signals the bundler to include the file in the client bundle and treat its imports as client-side dependencies.

```javascript
'use client';

import { useState } from 'react';
import { motion } from 'framer-motion';

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <motion.button
      onClick={() => setCount(count + 1)}
      whileHover={{ scale: 1.1 }}
    >
      Count: {count}
    </motion.button>
  );
}
```

The directive ensures React, Framer Motion, and Counter's implementation bundle for the client. Without it, the bundler would assume this is a server component and not include it in the client bundle.

**Bundler Transformations** - When the bundler encounters a client component imported in a server component, it replaces the import with a module reference. Instead of bundling the client component into the server bundle, it emits a reference that maps to the client bundle.

```javascript
// Server component source:
import Counter from './Counter'; // Counter has 'use client'

// Compiled server bundle:
const Counter = Symbol.for('react.client.reference');
Counter.$$typeof = Symbol.for('react.client.reference');
Counter.$$id = './Counter.js#default';
```

The server bundle contains a reference placeholder, not Counter's implementation. When rendering, React emits this reference in the Flight payload. The client receives the reference and resolves it to the actual Counter component from the client bundle.

**Boundary Detection** - The bundler builds two separate module graphs: one for server components (including server-only dependencies) and one for client components (including client-only dependencies). Files with `'use client'` root the client graph. Any server component importing a client component creates a boundary; the server graph references the client graph without including it.

This splitting is complex, requiring the bundler to:
1. Track which files have `'use client'`
2. Build separate graphs for server and client
3. Generate manifests mapping client component references to bundle chunks
4. Ensure server-only imports never enter client bundles
5. Handle shared dependencies (React, utilities) appropriately

Frameworks like Next.js abstract this complexity, but custom implementations require deep bundler integration.

## RSC Payload Format

The Flight protocol serializes component trees to a streaming JSON-like format that encodes React elements, client component references, and primitive values.

**Serialization Format** - The payload consists of newline-delimited JSON rows. Each row is an array starting with a row ID and type marker, followed by type-specific data.

```
0:["$","div",null,{"className":"container","children":"Hello"}]
1:["$","@2",null,{"count":5}]
2:{"id":"./Counter.js","chunks":["client1.js"],"name":"default"}
```

Row `0` is a JSX element (`$` marker) with type "div", null key, and props. Row `1` is a client component reference (`@` marker) pointing to module ID "2" with props. Row `2` is a module definition mapping ID "2" to the Counter component.

**Component References** - Client components serialize as references with the format `["$","@ID",key,props]` where ID maps to a module definition. The module definition contains:
- `id`: The module path
- `chunks`: Array of bundle chunk filenames containing the component
- `name`: The export name (default, named export)

```
M2:{"id":"./components/Counter.js","chunks":["client1.js","chunk-abc123.js"],"name":"default"}
J1:["$","@2",null,{"initialCount":0}]
```

The client uses this information to dynamically import the correct bundle chunk and extract the component.

**Module IDs** - Module IDs are generated by the bundler during compilation, creating a manifest mapping IDs to bundle chunks. This manifest is available to both server and client, allowing the server to emit IDs and the client to resolve them to actual modules.

```javascript
// Client-side manifest
const manifest = {
  './Counter.js#default': {
    id: '@2',
    chunks: ['client1.js', 'chunk-abc123.js'],
    name: 'default'
  }
};

// Client resolution
async function loadClientComponent(reference) {
  const info = manifest[reference.$$id];
  await Promise.all(info.chunks.map(chunk => import(chunk)));
  const module = await import(info.id);
  return module[info.name];
}
```

**Data Crossing Boundaries** - Props passed to client components must be serializable. The Flight protocol supports:
- Primitives (string, number, boolean, null)
- Arrays and plain objects
- Dates (serialized as ISO strings)
- Promises (serialized as pending/resolved references)
- Server component elements (as nested serialization)

Unsupported types include functions, class instances, symbols, and cyclical references. Attempting to pass these results in errors or omission from serialization.

```javascript
// Valid:
<ClientComponent data={{ name: 'John', age: 30 }} />

// Invalid:
<ClientComponent onClick={() => console.log('click')} /> // Functions not serializable
```

The payload format's design enables streaming (rows emit as rendering progresses) and incremental parsing (clients can parse and process rows as they arrive without waiting for completion).

## Bundler Integration

RSC requires sophisticated bundler configuration to generate separate server and client bundles, track component boundaries, and produce module reference manifests.

Bundlers must solve several problems:
1. **Module Graph Splitting**: Build two separate graphs rooted at server and client entry points
2. **Boundary Detection**: Identify `'use client'` directives and treat those files as client-only
3. **Reference Generation**: Replace client component imports in server code with references
4. **Manifest Creation**: Generate mappings from component references to bundle chunks
5. **Shared Dependencies**: Handle dependencies used by both server and client (React, utilities)

**Webpack RSC Plugin** - Webpack supports RSC through custom plugins that hook into the compilation process.

```javascript
// webpack.config.js
module.exports = {
  target: 'node',
  entry: './server.js',
  plugins: [
    new ReactFlightWebpackPlugin({
      isServer: true,
      clientManifest: './client-manifest.json'
    })
  ],
  module: {
    rules: [
      {
        test: /\.js$/,
        use: {
          loader: 'babel-loader',
          options: {
            plugins: ['react-server-components']
          }
        }
      }
    ]
  }
};
```

The plugin scans for `'use client'` directives, generates module references for client components, and outputs a manifest mapping references to chunks.

**Vite RSC Support** - Vite's plugin architecture enables RSC through plugins that intercept module resolution and transformation.

```javascript
// vite.config.js
import react from '@vitejs/plugin-react';
import rsc from '@vitejs/plugin-react-server-components';

export default {
  plugins: [
    react(),
    rsc({
      isServer: true
    })
  ],
  ssr: {
    target: 'node',
    noExternal: ['react', 'react-dom']
  }
};
```

**Module Graph Splitting** - The bundler builds two parallel graphs: server graph includes all server components and their dependencies, client graph includes all client components. The graphs share common dependencies (React runtime) but diverge at component boundaries.

```
Server Graph:
  App.server.js
    Layout.server.js
    Header.server.js
    Counter.client.js (reference only)
    Footer.server.js

Client Graph:
  client.js
    Counter.client.js
        react, framer-motion
```

The server graph contains a reference placeholder for Counter, while the client graph contains Counter's full implementation. This splitting is critical to preventing client code from leaking into server bundles and vice versa.

**Barrel File Problems** - Barrel files (index.js exporting multiple modules) cause issues in RSC. If a barrel file mixes server and client components, the bundler must split it, but JavaScript's static imports make this difficult.

```javascript
// components/index.js (barrel file)
export { ServerComponent } from './ServerComponent';
export { ClientComponent } from './ClientComponent'; // has 'use client'

// Usage:
import { ServerComponent, ClientComponent } from './components';
```

The bundler must analyze the barrel file, detect that ClientComponent is client-only, and split the import. This becomes complex with re-exports and dynamic imports. Best practice: avoid barrel files mixing server and client components, or use explicit imports.

Bundler integration is RSC's most complex aspect, explaining why frameworks provide abstractions. Custom implementations require substantial bundler expertise.

## Flight Protocol Internals

The Flight protocol's streaming architecture enables progressive component tree transmission, with optimizations for chunk efficiency and promise handling.

**Chunk Format** - Each chunk is a JSON array starting with a row ID (number or string) followed by type-specific data. Chunk types include:
- `["$","elementType",key,props]` - JSX element
- `["$","@refID",key,props]` - Client component reference
- `{id, chunks, name}` - Module definition
- `P[id]:{"status":"pending"}` - Promise placeholder
- `P[id]:{"status":"resolved","value":...}` - Promise resolution

The streaming format allows incremental parsing: clients can process each line as it arrives without buffering the full response.

```
J0:["$","div",null,{"children":[["$","@1",null,{"text":"Hello"}]]}]
M1:{"id":"./Button.js","chunks":["client.js"],"name":"Button"}
```

The client parses line 0, sees a div with children including a client component reference to ID 1, then parses line 1 to resolve the reference.

**Promise Streaming** - Async server components introduce promises into the payload. React emits promise placeholders, then updates them when promises resolve.

```
P1:{"status":"pending"}
// ... other chunks ...
P1:{"status":"resolved","value":["$","div",null,{"children":"Data loaded"}]}
```

The client tracks promise ID 1, initially rendering a suspense fallback, then replacing it with the resolved value when the update arrives. This enables streaming of async data dependencies without blocking the entire tree.

**Progressive Updates** - The Flight protocol supports updates after initial rendering. A client can keep a connection open, receiving new chunks that update parts of the tree. This enables real-time server-driven UI updates without WebSocket complexity.

```
// Initial render
J0:["$","div",null,{"children":"Initial"}]

// Later update (sent over same connection)
J0:["$","div",null,{"children":"Updated"}]
```

The client sees the second J0 chunk, replacing the previous value with the updated tree. This pattern enables server-pushed updates, collaborative editing, or live data dashboards.

**Optimizations** - The protocol optimizes for minimal payload size and efficient parsing:
- Reuses module references across the payload (define once, reference many times)
- Omits null/undefined values from props
- Uses compact JSON encoding without whitespace
- Streams chunks immediately without buffering

These optimizations keep payloads small and enable progressive parsing, critical for performance.

## Server Actions Implementation

Server Actions serialize function calls from client to server, execute server-side logic, and return results, implementing a type-safe RPC mechanism over HTTP.

**Request Handling** - When a client calls a server action, React serializes the function arguments (using the same Flight serialization format) and sends a POST request to a server endpoint. The request includes:
- Action ID (identifies which server function to call)
- Arguments (serialized form data or JSON)
- RSC state (current Flight payload for revalidation)

```javascript
// Client-side action invocation
async function handleSubmit(formData) {
  const response = await fetch('/rsc-actions', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'rsc-action': actionId
    },
    body: JSON.stringify({
      args: [formData]
    })
  });

  const result = await response.json();
  return result;
}
```

The server receives the request, deserializes arguments, looks up the action function, executes it, and returns the result.

**Form Data Parsing** - Server actions commonly handle FormData from form submissions. The server parses form data, converting it to a format the action function expects.

```javascript
// Server action definition
async function createPost(formData) {
  'use server';

  const title = formData.get('title');
  const content = formData.get('content');
  const tags = formData.getAll('tags');

  await db.insert('posts', {
    title,
    content,
    tags
  });

  revalidatePath('/posts');
}

// Client component
<form action={createPost}>
  <input name="title" />
  <textarea name="content" />
  <input name="tags" />
  <button type="submit">Create Post</button>
</form>
```

React's server action runtime automatically parses form submissions, passing FormData to the action function.

**Revalidation Triggers** - Server actions commonly trigger revalidation, invalidating cached server component renderings. Frameworks provide revalidation APIs:

```javascript
import { revalidatePath, revalidateTag } from 'next/cache';

async function updateUser(userId, data) {
  'use server';

  await db.update('users', { id: userId }, data);

  // Revalidate specific paths
  revalidatePath(`/users/${userId}`);
  revalidatePath('/users');

  // Or revalidate by tag
  revalidateTag('user-list');
}
```

After revalidation, subsequent requests for affected paths re-render server components, fetching fresh data. This provides fine-grained cache control without manual cache key management.

**Return Values** - Server actions can return serializable values that the client receives. This enables form submission feedback, optimistic updates, or computed results.

```javascript
async function calculateTax(amount, region) {
  'use server';

  const taxRate = await getTaxRate(region);
  const tax = amount * taxRate;

  return { tax, total: amount + tax };
}

// Client usage
const result = await calculateTax(100, 'CA');
console.log(`Tax: $${result.tax}, Total: $${result.total}`);
```

The return value serializes through Flight protocol, supporting primitives, objects, arrays, and promises.

## Client Router Integration

RSC integrates with client-side routing to enable SPA-style navigation that fetches fresh server component renders without full page reloads.

**Navigation Handling** - When users navigate via client-side routing (clicking Link components), the router intercepts navigation and fetches a fresh Flight payload for the target page.

```javascript
// Client-side router implementation
async function navigate(url) {
  // Fetch Flight payload for new URL
  const response = await fetch(url, {
    headers: {
      'rsc': '1',
      'accept': 'text/x-component'
    }
  });

  const payload = await response.text();

  // Parse Flight payload
  const tree = await parseFlightPayload(payload);

  // Update React tree
  root.render(tree);
}
```

The server returns a Flight payload instead of full HTML, containing only the component tree for the new page. The client parses this payload and updates the React tree, preserving client component state and avoiding full page reloads.

**Prefetching** - Routers prefetch Flight payloads for likely-next pages, making navigation instant when predictions are correct.

```javascript
<Link href="/dashboard" prefetch>
  Dashboard
</Link>

// Router implementation
function prefetchRoute(url) {
  fetch(url, { headers: { 'rsc': '1' } })
    .then(r => r.text())
    .then(payload => cache.set(url, payload));
}
```

When the user hovers over the link, the router prefetches the dashboard payload and caches it. Clicking the link uses the cached payload, rendering instantly.

**Cache Management** - Client routers cache Flight payloads to avoid re-fetching unchanged pages. Cache strategies include:
- LRU cache with size limits
- Time-based expiration (stale after 5 minutes)
- Revalidation on focus/visibility changes
- Manual invalidation via router APIs

```javascript
class RSCCache {
  constructor(maxSize = 50) {
    this.cache = new Map();
    this.maxSize = maxSize;
  }

  set(url, payload, ttl = 300000) {
    if (this.cache.size >= this.maxSize) {
      const firstKey = this.cache.keys().next().value;
      this.cache.delete(firstKey);
    }

    this.cache.set(url, {
      payload,
      timestamp: Date.now(),
      ttl
    });
  }

  get(url) {
    const cached = this.cache.get(url);
    if (!cached) return null;

    if (Date.now() - cached.timestamp > cached.ttl) {
      this.cache.delete(url);
      return null;
    }

    return cached.payload;
  }
}
```

Effective cache management balances freshness (short TTLs) with performance (cache hits reduce server load).

---

## Layer 4: Edge Cases

This layer addresses production gotchas, debugging challenges, and performance pitfalls that emerge when deploying RSC applications at scale, covering scenarios documentation rarely discusses but that significantly impact real-world implementations.

---

## Props Serialization

Data passing from server to client components must be serializable, creating constraints that fundamentally shape API design and component interfaces.

**Serializable Data Only** - The Flight protocol serializes props using a JSON-like format, supporting primitives (strings, numbers, booleans, null), arrays, plain objects, and Dates. Complex types fail silently or error during serialization.

```javascript
// Valid props:
<ClientComponent
  name="John"
  age={30}
  tags={['react', 'rsc']}
  metadata={{ created: new Date() }}
/>

// Invalid props:
<ClientComponent
  onClick={() => console.log('click')} // Functions not serializable
  instance={new CustomClass()} // Class instances fail
  ref={myRef} // Refs don't serialize
  symbol={Symbol('key')} // Symbols omitted
/>
```

Passing functions, class instances, or symbols results in errors or silent omission. The constraint is fundamental: data must survive JSON serialization to cross the server-client boundary.

**No Functions** - The inability to pass functions from server to client components eliminates callback patterns common in React. A server component cannot pass an onClick handler to a client component. Instead, use server actions for server-side effects or lift state to client components.

```javascript
// BAD: Cannot pass function
async function ServerComponent() {
  const handleClick = () => console.log('clicked');
  return <ClientButton onClick={handleClick} />; // Error!
}

// GOOD: Use server action
async function ServerComponent() {
  async function handleClick() {
    'use server';
    console.log('clicked');
  }
  return <ClientButton action={handleClick} />;
}

// Or lift to client
'use client';
function ClientWrapper() {
  const handleClick = () => console.log('clicked');
  return <ClientButton onClick={handleClick} />;
}
```

**No Class Instances** - Passing class instances fails because classes don't serialize meaningfully. Convert instances to plain objects before passing to client components.

```javascript
// BAD: Class instance
class User {
  constructor(name, email) {
    this.name = name;
    this.email = email;
  }
  greet() {
    return `Hello, ${this.name}`;
  }
}

async function ServerComponent() {
  const user = new User('John', 'john@example.com');
  return <ClientProfile user={user} />; // Methods lost in serialization
}

// GOOD: Plain object
async function ServerComponent() {
  const user = new User('John', 'john@example.com');
  const userData = {
    name: user.name,
    email: user.email,
    greeting: user.greet()
  };
  return <ClientProfile user={userData} />;
}
```

**Workarounds** - For complex types, serialize to JSON-compatible shapes before passing as props. Dates serialize to ISO strings automatically; parse them client-side if needed. For functions, use server actions or event handler props defined client-side.

The serialization constraint enforces clean separation between server and client concerns, pushing developers toward data-centric interfaces.

## State Management Across Boundaries

State in RSC applications must carefully consider where it lives: server components have no runtime state, while client components use standard React state hooks.

**Where State Can Live** - Client components can use useState, useReducer, and other state hooks normally. Server components cannot use state hooks since they execute once per render, not continuously. State requiring interactivity must live in client components.

```javascript
// Client component with state
'use client';
function Counter({ initialCount }) {
  const [count, setCount] = useState(initialCount);
  return (
    <button onClick={() => setCount(count + 1)}>
      Count: {count}
    </button>
  );
}

// Server component passes initial state
async function ServerComponent() {
  const count = await db.getCount();
  return <Counter initialCount={count} />;
}
```

The server provides initial state, the client maintains runtime state. Updates to count remain client-side; persisting requires server actions.

**Lifting State to Client** - When multiple client components need shared state, lift the state to a common client component ancestor.

```javascript
'use client';
function Dashboard() {
  const [filter, setFilter] = useState('all');

  return (
    <div>
      <FilterBar filter={filter} onFilterChange={setFilter} />
      <DataTable filter={filter} />
    </div>
  );
}
```

The Dashboard client component owns filter state, passing it to child components. Server components inside DataTable can receive filter as props.

**Patterns for Sharing State** - For global client state (theme, user preferences), use React Context from a client component wrapping the app.

```javascript
'use client';
import { createContext, useState } from 'react';

export const ThemeContext = createContext();

export function ThemeProvider({ children }) {
  const [theme, setTheme] = useState('light');

  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

// Usage in root server component
function RootLayout({ children }) {
  return (
    <ThemeProvider>
      {children}
    </ThemeProvider>
  );
}
```

Server components can be children of ThemeProvider, while client components access theme via useContext.

**Server State** - For state persisted server-side (database, session), use server actions to update it and revalidation to trigger re-renders.

```javascript
'use client';
function Settings({ currentSettings }) {
  return (
    <form action={updateSettings}>
      <input name="theme" defaultValue={currentSettings.theme} />
      <button type="submit">Save</button>
    </form>
  );
}

async function updateSettings(formData) {
  'use server';
  const theme = formData.get('theme');
  await db.updateSettings({ theme });
  revalidatePath('/settings');
}
```

Submitting the form calls the server action, updates the database, and revalidates the page, causing a fresh server render with updated settings.

## Third-Party Library Compatibility

Not all React libraries work with server components due to dependencies on browser APIs, global state, or lifecycle assumptions.

**Determining Compatibility** - Libraries using browser-only APIs (window, document, localStorage) or client-only hooks (useEffect, useLayoutEffect) cannot run in server components. Check library code or documentation for:
- Browser API usage
- Singleton patterns (global state)
- DOM manipulation
- useEffect dependencies

Safe for server components:
- Utility libraries (lodash, date-fns)
- Node.js-compatible libraries (zod, ramda)
- Pure data transformation libraries

Require client components:
- UI libraries (Framer Motion, React Spring)
- Data fetching libraries (React Query, SWR)
- Libraries using useEffect (analytics, tracking)

```javascript
// Server component - utility library OK
import { format } from 'date-fns';

async function ServerComponent() {
  const date = await getDate();
  return <div>{format(date, 'PPP')}</div>;
}

// Client component required - UI library
'use client';
import { motion } from 'framer-motion';

function ClientComponent() {
  return <motion.div animate={{ x: 100 }}>Animated</motion.div>;
}
```

**Workaround Patterns** - If a library requires client-side but you want server-rendered content, wrap it in a client component boundary.

```javascript
// Client wrapper
'use client';
import Chart from 'react-chartjs-2';

export function ClientChart({ data }) {
  return <Chart data={data} />;
}

// Server component uses wrapper
async function ServerDashboard() {
  const data = await fetchChartData();
  return (
    <div>
      <h1>Dashboard</h1>
      <ClientChart data={data} />
    </div>
  );
}
```

The server fetches data and passes it to the client chart component, keeping data fetching server-side while rendering client-side.

## Error Handling Across Boundaries

Errors in server components and client components require different handling strategies due to their distinct execution contexts.

**Server Errors vs Client Errors** - Errors thrown in server components occur during rendering on the server. They don't reach the client as JavaScript errors; instead, they prevent rendering or stream error boundaries. Client component errors occur during client-side execution and behave as traditional React errors.

```javascript
// Server component error
async function ServerComponent() {
  const data = await fetchData();
  if (!data) {
    throw new Error('Data not found'); // Caught on server
  }
  return <div>{data.title}</div>;
}

// Client component error
'use client';
function ClientComponent() {
  const [count, setCount] = useState(() => {
    if (Math.random() > 0.5) {
      throw new Error('Random error'); // Caught by error boundary
    }
    return 0;
  });
}
```

**Error Boundaries** - Use error boundaries to catch errors in both server and client components.

```javascript
'use client';
class ErrorBoundary extends React.Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false };
  }

  static getDerivedStateFromError(error) {
    return { hasError: true };
  }

  componentDidCatch(error, errorInfo) {
    console.error('Error caught:', error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return this.props.fallback;
    }

    return this.props.children;
  }
}

// Usage
function Layout({ children }) {
  return (
    <ErrorBoundary fallback={<ErrorPage />}>
      {children}
    </ErrorBoundary>
  );
}
```

Error boundaries catch errors in server components during streaming and client components during execution, rendering fallback UI.

**Handling Server Action Errors** - Server actions can throw errors that clients must handle.

```javascript
async function submitForm(formData) {
  'use server';
  const result = await processFormData(formData);
  if (!result.success) {
    throw new Error(result.error);
  }
  return result.data;
}

'use client';
function Form() {
  const [error, setError] = useState(null);

  async function handleSubmit(formData) {
    try {
      await submitForm(formData);
    } catch (e) {
      setError(e.message);
    }
  }

  return (
    <form action={handleSubmit}>
      {error && <div className="error">{error}</div>}
      {/* form fields */}
    </form>
  );
}
```

The client component wraps the server action call in try-catch, handling errors with local state.

## Debugging RSC

Debugging RSC applications requires understanding the server-client split and using tools that bridge both environments.

**DevTools Limitations** - React DevTools show the client-side component tree, but server components appear as opaque elements. You cannot inspect server component props or state since they don't exist client-side. Only client components fully integrate with DevTools.

To debug server components:
- Use server-side console.log() which outputs to server logs
- Add temporary client component wrappers to inspect props
- Use error boundaries to catch server errors

```javascript
// Debugging server component
async function ServerComponent({ id }) {
  console.log('ServerComponent rendering with id:', id); // Shows in server logs
  const data = await fetchData(id);
  console.log('Fetched data:', data);

  // Wrap in client component to inspect in DevTools
  return <DebugWrapper data={data}><Content data={data} /></DebugWrapper>;
}

'use client';
function DebugWrapper({ data, children }) {
  console.log('Data visible in browser console:', data);
  return children;
}
```

**Inspecting Wire Format** - To debug Flight payloads, inspect network requests with "rsc" or "text/x-component" content types. The response contains the serialized component tree.

```javascript
// Browser DevTools > Network > Response tab
J0:["$","div",null,{"children":"Hello"}]
M1:{"id":"./Button.js","chunks":["client.js"],"name":"default"}
```

This shows what the server sent and how components serialized.

**Logging Strategies** - Use structured logging on the server to track rendering flow.

```javascript
import { logger } from './logger';

async function ServerComponent({ userId }) {
  logger.info('Rendering ServerComponent', { userId });

  try {
    const user = await fetchUser(userId);
    logger.info('Fetched user', { userId, userName: user.name });
    return <Profile user={user} />;
  } catch (error) {
    logger.error('Error fetching user', { userId, error });
    throw error;
  }
}
```

Logs provide visibility into server-side execution that DevTools cannot show.

**Common Issues** - Frequent debugging scenarios:
- Client component not hydrating: Check for 'use client' directive
- Props showing as undefined: Verify serialization (no functions/classes)
- Server action not working: Check action ID mapping and fetch headers
- Unexpected re-renders: Inspect cache revalidation triggers

## Performance Pitfalls

RSC introduces performance characteristics requiring different optimization strategies than traditional React.

**Over-Fetching Data** - Server components make data fetching easy, leading to over-fetching. A component that queries for all user data when only name is needed wastes time and bandwidth.

```javascript
// BAD: Over-fetching
async function UserGreeting({ userId }) {
  const user = await db.query('SELECT * FROM users WHERE id = $1', [userId]);
  return <h1>Hello, {user.name}</h1>;
}

// GOOD: Fetch only needed data
async function UserGreeting({ userId }) {
  const user = await db.query('SELECT name FROM users WHERE id = $1', [userId]);
  return <h1>Hello, {user.name}</h1>;
}
```

Select only required columns and filter data server-side, not client-side.

**N+1 Query Problems** - Rendering lists with async components can trigger N+1 query problems if each item fetches independently.

```javascript
// BAD: N+1 queries
async function UserList({ userIds }) {
  return (
    <ul>
      {userIds.map(id => <UserListItem key={id} userId={id} />)}
    </ul>
  );
}

async function UserListItem({ userId }) {
  const user = await fetchUser(userId); // N queries!
  return <li>{user.name}</li>;
}

// GOOD: Batch fetch
async function UserList({ userIds }) {
  const users = await db.query('SELECT * FROM users WHERE id = ANY($1)', [userIds]);
  return (
    <ul>
      {users.map(user => <UserListItem key={user.id} user={user} />)}
    </ul>
  );
}

function UserListItem({ user }) {
  return <li>{user.name}</li>;
}
```

Batch data fetching at the parent level, passing data as props to children.

**Missing Parallel Fetching Opportunities** - Sequential awaits in server components serialize data fetching unnecessarily.

```javascript
// BAD: Sequential (300ms total)
async function Dashboard({ userId }) {
  const user = await fetchUser(userId);        // 100ms
  const posts = await fetchPosts(userId);      // 100ms
  const comments = await fetchComments(userId); // 100ms
  return <div>{/* render */}</div>;
}

// GOOD: Parallel (100ms total)
async function Dashboard({ userId }) {
  const [user, posts, comments] = await Promise.all([
    fetchUser(userId),
    fetchPosts(userId),
    fetchComments(userId)
  ]);
  return <div>{/* render */}</div>;
}
```

Use Promise.all() to fetch independent data in parallel.

**Solutions** - Optimize by:
- Selecting only required data
- Batching queries for lists
- Parallelizing independent fetches
- Caching frequently-accessed data
- Using database query optimization (indexes, joins)

## Caching RSC Payloads

RSC payloads can be cached to reduce server load and improve performance, but caching strategies must account for data freshness and personalization.

**Caching Strategies** - Cache Flight payloads based on URL and cache tags, similar to SSR HTML caching.

```javascript
// CDN-level caching
app.get('/blog/:slug', async (req, res) => {
  res.setHeader('Cache-Control', 'public, s-maxage=60, stale-while-revalidate=300');
  res.setHeader('Surrogate-Key', `blog post-${req.params.slug}`);

  const payload = await renderToFlightPayload(<BlogPost slug={req.params.slug} />);
  res.send(payload);
});
```

Public pages cache at CDN edge for 60 seconds, serving stale content up to 300 seconds while revalidating.

**Invalidation** - Invalidate caches when content changes using surrogate keys or path-based purging.

```javascript
async function updatePost(postId) {
  'use server';
  await db.updatePost(postId);

  // Purge CDN cache
  await cdnAPI.purge({ surrogateKey: `post-${postId}` });

  // Or framework revalidation
  revalidatePath(`/blog/${postId}`);
}
```

**Consistency** - Cached RSC payloads can become stale, showing outdated data. Balance cache TTLs with freshness requirements. Critical data (inventory, pricing) should have short TTLs or no caching; less critical data (article content, user profiles) can cache longer.

For authenticated requests, avoid CDN caching entirely, using application-level caching instead:

```javascript
const cache = new Map();

async function getCachedPayload(userId, key, ttl = 30000) {
  const cacheKey = `${userId}:${key}`;
  const cached = cache.get(cacheKey);

  if (cached && Date.now() - cached.timestamp < ttl) {
    return cached.payload;
  }

  const payload = await renderUserPayload(userId);
  cache.set(cacheKey, { payload, timestamp: Date.now() });
  return payload;
}
```

Per-user caching reduces rendering load while maintaining personalization.

---

**See Also**: [[SSR Deep Dive]], [[Hydration]], [[Data Fetching]], [[Streaming and Suspense]], [[Bundling and Code Splitting]], [[Performance Optimization]]
