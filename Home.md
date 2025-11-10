# React Rendering Patterns: A Deep Dive

## Welcome to the React Rendering Patterns Wiki

This wiki provides comprehensive, implementation-focused documentation on the three core React rendering patterns: **Static Site Generation (SSG)**, **Server-Side Rendering (SSR)**, and **React Server Components (RSC)**. Unlike framework-specific documentation, this resource explores these patterns from first principles, building implementations from scratch to reveal the underlying mechanics, trade-offs, and architectural decisions that modern frameworks abstract away.

### Who This Wiki Is For

This documentation targets intermediate to advanced React developers who want to understand rendering patterns at a deeper level. You should be comfortable with:

- Core React concepts (components, hooks, reconciliation)
- JavaScript module systems and bundling concepts
- HTTP fundamentals and network performance
- Node.js runtime environments

We assume you're not looking for React basics or tutorial-style content. Instead, we focus on the "why" and "how" behind rendering architectures, performance characteristics, and implementation details that matter when building production applications.

### How This Wiki Is Organized

Each pattern deep-dive follows a **layered approach** that progressively reveals complexity:

1. **Layer 1 (Overview)**: High-level mental models, when to use, trade-offs
2. **Layer 2 (How It Works)**: Request/build lifecycle, data flow, component rendering
3. **Layer 3 (Implementation Details)**: React APIs, code examples, optimization techniques
4. **Layer 4 (Edge Cases)**: Gotchas, debugging strategies, real-world problem solving

Concept pages (Hydration, Data Fetching, Streaming, Bundling) explore cross-cutting concerns that apply across patterns, while advanced topics (Hybrid Architectures, Performance, Deployment) cover production implementation strategies.

### Why Learn Rendering Patterns Without Frameworks?

Modern frameworks like Next.js, Remix, and Gatsby provide excellent abstractions, but understanding the underlying patterns offers critical advantages:

- **Better debugging**: When things break, you understand what's happening under the hood
- **Informed decisions**: You can evaluate framework features and trade-offs intelligently
- **Custom solutions**: You can implement tailored rendering strategies for unique requirements
- **Performance optimization**: You know which levers to pull for specific performance characteristics
- **Framework migration**: You can transfer knowledge across different framework ecosystems

This repository includes working implementations in `/ssg` and `/ssr` directories, demonstrating these patterns without framework magic. These implementations serve as reference code for the concepts discussed throughout the wiki.

---

## Decision Framework: Choosing Your Rendering Pattern

Selecting the right rendering pattern depends on your content characteristics, performance requirements, and infrastructure constraints. Use this decision framework to guide your choice.

### Quick Decision Flowchart

```
Start: What are your data requirements?

    Data rarely changes (hours/days)
        Use SSG
            Need occasional updates? ' Consider SSG + ISR

    Data changes frequently (seconds/minutes)
        Is it user-specific data?
            Yes ' Use SSR
                Need zero JS for data? ' Consider RSC
            No ' Use SSG + client-side fetching

    Data is real-time or personalized per request
        Use SSR or RSC
            Want minimal client JS? ' RSC
        Need full control? ' SSR
```

### Pattern Comparison Table

| Characteristic                | SSG                            | SSR                                    | RSC                                     |
| ----------------------------- | ------------------------------ | -------------------------------------- | --------------------------------------- |
| **Rendering Timing**          | Build time                     | Request time                           | Request time                            |
| **Time to First Byte (TTFB)** | ~10-50ms (CDN)                 | ~200-800ms (server)                    | ~200-800ms (server)                     |
| **Data Freshness**            | Stale until rebuild            | Real-time                              | Real-time                               |
| **Server Requirements**       | None (static hosting)          | Node.js runtime                        | Node.js runtime                         |
| **Client JS Bundle**          | Full React + app               | Full React + app                       | Minimal (client components only)        |
| **Hydration Required**        | Yes                            | Yes                                    | Partial (client boundaries only)        |
| **SEO**                       | Excellent                      | Excellent                              | Excellent                               |
| **Infrastructure Cost**       | Very low (CDN only)            | Medium (servers + scaling)             | Medium (servers + scaling)              |
| **Personalization**           | Client-side only               | Full server control                    | Full server control                     |
| **When to Use**               | Content sites, docs, marketing | Dynamic dashboards, authenticated apps | Data-heavy UIs, minimal client JS needs |

### Decision Criteria Deep Dive

**Choose SSG when:**

- Content updates infrequently (blog posts, documentation, marketing pages)
- You can rebuild on content changes (via webhooks or scheduled builds)
- You want maximum performance and minimal infrastructure cost
- You don't need request-time personalization
- SEO is critical and you want guaranteed fast page loads

**Choose SSR when:**

- Content is user-specific or changes frequently
- You need server-side authentication and authorization
- You require real-time data in the initial HTML
- You can manage server infrastructure and scaling
- You want full control over the rendering process

**Choose RSC when:**

- You want to minimize client-side JavaScript bundles
- You have data-heavy UIs with lots of static content
- You need direct server resource access (databases, file system)
- You're willing to adopt newer tooling and mental models
- You want to colocate data fetching with components on the server

**Consider Hybrid Architectures when:**

- Different routes have different requirements (static marketing + dynamic app)
- You want to incrementally migrate between patterns
- You need the benefits of multiple patterns in one application

---

## Pattern Deep Dives

Explore each rendering pattern in detail, from high-level concepts to implementation specifics.

### [[SSG Deep Dive]]

Learn how Static Site Generation works by pre-rendering pages at build time. Covers build pipelines, React tree traversal, hydration mechanics, incremental static regeneration (ISR), and optimization techniques for handling thousands of pages efficiently.

**Key Topics:**

- Build-time rendering with `renderToString` and `renderToStaticMarkup`
- Hydration payload strategies and asset fingerprinting
- Handling stale data with webhook-driven rebuilds
- Dynamic route pre-generation and fallback modes
- Build time optimization for large sites

### [[SSR Deep Dive]]

Understand Server-Side Rendering by generating HTML per request. Covers request lifecycles, streaming with `renderToPipeableStream`, selective hydration, server-side data fetching, and TTFB optimization strategies.

**Key Topics:**

- Request-time rendering and streaming mechanics
- Server-side data fetching and caching layers
- Streaming with Suspense and progressive enhancement
- Memory leak prevention and cold start optimization
- Hydration mismatch debugging and resolution

### [[RSC Deep Dive]]

Master React Server Components, the newest rendering paradigm. Covers component tree serialization, the Flight protocol, server/client boundaries, server actions, and how RSC reduces client bundle sizes while maintaining interactivity.

**Key Topics:**

- Server vs client component boundaries and `'use client'` directive
- RSC wire protocol (Flight) and payload serialization
- Async server components with direct database access
- Bundler integration and module graph splitting
- Props serialization constraints and debugging strategies

---

## Core Concepts

These cross-cutting concepts apply across all rendering patterns and are essential for understanding modern React architectures.

### [[Hydration]]

Deep dive into the process of "rehydrating" server-rendered HTML on the client. Covers React's reconciliation during hydration, common mismatch causes (timestamps, random data), selective hydration with React 18, and progressive enhancement strategies.

### [[Data Fetching]]

Comprehensive guide to data fetching strategies across SSG (build-time), SSR (request-time), and RSC (server component). Covers waterfall problems, parallel fetching, caching strategies, request deduplication, and the trade-offs of different approaches.

### [[Streaming and Suspense]]

Explore HTTP streaming and React Suspense integration. Covers `renderToPipeableStream` mechanics, chunk boundaries, selective hydration coordination, error handling mid-stream, and performance implications of streaming architectures.

### [[Bundling and Code Splitting]]

Understand how bundlers (webpack, Vite, esbuild) handle different rendering patterns. Covers server vs client bundles, code splitting strategies, RSC's three-bundle architecture, tree shaking, and bundle size optimization.

---

## Advanced Topics

Production-ready strategies for combining patterns, optimizing performance, and deploying at scale.

### [[Hybrid Architectures]]

Learn how to combine SSG, SSR, and RSC in a single application. Covers per-route pattern selection, incremental migration strategies, shared component architectures, and real-world examples of SSG + SSR, SSG + ISR, and SSR + RSC hybrids.

### [[Performance Optimization]]

Comprehensive performance strategies for each pattern. Covers Core Web Vitals (LCP, FID/INP, CLS, TTFB), pattern-specific optimizations, monitoring and measurement approaches, real user monitoring (RUM) setup, and debugging performance issues.

### [[Deployment Patterns]]

Production deployment strategies for SSG (static hosts, CDN configuration), SSR (Node.js servers, serverless, scaling), and RSC (edge vs origin). Covers build pipelines, CI/CD integration, multi-region distribution, and infrastructure considerations.

---

## Code Examples

This repository includes working implementations that demonstrate these patterns without framework abstractions:

### `/ssg` - Static Site Generation Implementation

A from-scratch SSG implementation showing:

- Build-time React rendering with `renderToString`
- Static HTML generation and asset output
- Client-side hydration setup
- Basic routing and data embedding

**Run the example:**

```bash
cd ssg
npm install
npm run build  # Generates static files in build/
```

### `/ssr` - Server-Side Rendering Implementation

A minimal SSR implementation demonstrating:

- Express server with React rendering per request
- `renderToPipeableStream` for streaming HTML
- Client-side hydration coordination
- Request-time data fetching patterns

**Run the example:**

```bash
cd ssr
npm install
npm start      # Starts server on http://localhost:3000
```

### `/rsc` - React Server Components (Planned)

Future implementation planned to demonstrate:

- Server component rendering and Flight protocol
- Client component boundaries
- Server actions and mutations
- Minimal bundler integration

---

## Contributing

This wiki is a living document that evolves as React's rendering patterns mature and new techniques emerge. Contributions are welcome in several forms:

### Improve Existing Content

- Fix technical inaccuracies or outdated information
- Add code examples or diagrams for clarity
- Expand sections that need more detail
- Improve writing clarity and organization

### Suggest New Topics

- Request coverage of specific edge cases or scenarios
- Propose new advanced topics or concept deep-dives
- Share real-world problems and solutions

### Submit Code Examples

- Contribute improved implementations in `/ssg`, `/ssr`, or `/rsc`
- Add test cases demonstrating patterns
- Create minimal reproductions of discussed concepts

### How to Contribute

1. **For wiki content**: File issues or pull requests against the main repository
2. **For code examples**: Submit PRs with clear explanations and test coverage
3. **For corrections**: Open issues with specific page references and suggested changes

**Guidelines:**

- Maintain technical depth appropriate for intermediate/advanced developers
- Include code examples for complex concepts
- Link to authoritative sources (React docs, RFCs, specifications)
- Avoid framework-specific details unless comparing approaches
- Test code examples to ensure they work as documented

---

## Additional Resources

**Official React Documentation:**

- [React Server Components RFC](https://github.com/reactjs/rfcs/blob/main/text/0188-server-components.md)
- [React 18 Working Group](https://github.com/reactwg/react-18)
- [React API Reference](https://react.dev/reference/react)

**Related Reading:**

- [MDN: HTTP Streaming](https://developer.mozilla.org/en-US/docs/Web/API/Streams_API)
- [Web.dev: Core Web Vitals](https://web.dev/vitals/)
- [Patterns.dev: Rendering Patterns](https://www.patterns.dev/posts/rendering-patterns)

---

## See Also

**Core Pattern Deep Dives:**
- [[SSG Deep Dive]] - Static Site Generation implementation details
- [[SSR Deep Dive]] - Server-Side Rendering architecture
- [[RSC Deep Dive]] - React Server Components exploration

**Cross-Cutting Concepts:**
- [[Hydration]] - Understanding the hydration process
- [[Data Fetching]] - Data fetching strategies across patterns
- [[Streaming and Suspense]] - Progressive rendering techniques
- [[Bundling and Code Splitting]] - Optimizing bundle delivery

**Advanced Topics:**
- [[Hybrid Architectures]] - Combining multiple patterns
- [[Performance Optimization]] - Core Web Vitals and optimization
- [[Deployment Patterns]] - Production deployment strategies

---

**Last Updated:** November 2025
**Maintained by:** Dharma & other Community contributors
**License:** MIT
