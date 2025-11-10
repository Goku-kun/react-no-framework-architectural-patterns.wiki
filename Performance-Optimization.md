# Performance Optimization

Performance optimization in React rendering patterns requires understanding the distinct characteristics of SSG, SSR, and RSC, each introducing different bottlenecks and optimization opportunities. This guide explores pattern-specific techniques, measurement strategies, and debugging approaches for production systems.

---

## Table of Contents

- [Core Web Vitals](#core-web-vitals)
- [SSG Performance Optimization](#ssg-performance-optimization)
- [SSR Performance Optimization](#ssr-performance-optimization)
- [RSC Performance Optimization](#rsc-performance-optimization)
- [Monitoring and Measurement](#monitoring-and-measurement)
- [Debugging Performance Issues](#debugging-performance-issues)

---

## Core Web Vitals

Google's Core Web Vitals provide standardized metrics for measuring user experience across rendering patterns. Understanding how each pattern affects these metrics guides optimization priorities.

**Largest Contentful Paint (LCP)**

LCP measures how quickly the largest visible element renders. Target: under 2.5 seconds. Each pattern approaches LCP differently:

- **SSG**: Excels at LCP because static HTML contains fully-rendered content. The largest element appears as soon as HTML parses, typically 500ms-1.5s depending on asset sizes. Optimization focuses on image delivery, critical CSS inlining, and CDN performance.

- **SSR**: LCP depends on Time To First Byte (TTFB) plus parsing time. If TTFB is 600ms and parsing takes 400ms, LCP lands around 1s. Streaming improves perceived LCP by showing content progressively, but the largest element might not stream in the first chunk. Optimize by streaming critical content first.

- **RSC**: LCP can suffer if Server Components containing the largest element resolve slowly. The Flight payload must arrive and render before LCP occurs. Parallel data fetching and Suspense boundaries ensure the LCP element doesn't wait for unrelated data.

**Interaction to Next Paint (INP)**

INP replaced First Input Delay (FID), measuring responsiveness to user interactions. Target: under 200ms. Rendering patterns affect INP through hydration and JavaScript execution:

- **SSG/SSR**: Heavy hydration bundles block interactivity. A 500kb JavaScript bundle taking 1.5s to parse and execute creates terrible INP. Optimization requires code splitting, lazy loading non-critical components, and reducing bundle sizes.

- **RSC**: Dramatically improves INP by eliminating Server Component code from client bundles. Hydration only processes Client Components, often reducing JavaScript by 50-70%. This translates to faster parse/execute times and better INP scores.

**Cumulative Layout Shift (CLS)**

CLS measures visual stability during page load. Target: under 0.1. Layout shifts occur when elements move after initial render:

- **SSG/SSR**: Both pre-render HTML with accurate dimensions, but images without explicit width/height attributes cause shifts when they load. Reserve space for images, ads, and dynamically-loaded content:

```javascript
// Good: Prevents layout shift
<img
  src="/hero.jpg"
  width={1200}
  height={600}
  alt="Hero image"
/>

// Bad: Causes layout shift when image loads
<img src="/hero.jpg" alt="Hero image" />
```

- **RSC**: Can introduce CLS if Client Components render differently than their server-rendered placeholders. Ensure Suspense fallbacks match final content dimensions.

**Time To First Byte (TTFB)**

TTFB measures server response time before any content arrives. Target: under 600ms. This metric varies wildly by pattern:

- **SSG**: TTFB typically 10-50ms from CDN edge nodes, essentially network latency. Optimization is CDN selection and geographic distribution.

- **SSR**: TTFB includes server processing time (rendering React trees, data fetching). Slow database queries or API calls directly harm TTFB. Target server processing under 200ms, leaving 400ms for network latency.

- **RSC**: Similar to SSR but can be faster if Server Components parallelize data fetching better than traditional SSR data loaders.

**First Contentful Paint (FCP)**

FCP measures when any content first appears. Target: under 1.8s. SSG and SSR both achieve fast FCP if HTML streams quickly. Optimize by inlining critical CSS and minimizing render-blocking JavaScript:

```html
<!-- Critical CSS inlined in <head> -->
<style>
  /* Above-the-fold styles only */
  header { background: #000; color: #fff; }
  .hero { min-height: 400px; }
</style>

<!-- Defer non-critical CSS -->
<link rel="stylesheet" href="/styles.css" media="print" onload="this.media='all'">
```

---

## SSG Performance Optimization

Static Site Generation's performance characteristics center on build time optimization and asset delivery, with runtime performance primarily about client-side bundle sizes and hydration.

**Build Time Optimization**

Large sites with thousands of pages face multi-hour builds without optimization. Parallelization is critical:

```javascript
// build.js - Parallel page rendering
import { cpus } from 'os'
import { Worker } from 'worker_threads'

async function buildPages(pages) {
  const workers = cpus().length
  const chunks = chunkArray(pages, Math.ceil(pages.length / workers))

  await Promise.all(
    chunks.map(chunk =>
      new Promise((resolve, reject) => {
        const worker = new Worker('./render-worker.js')
        worker.postMessage(chunk)
        worker.on('message', resolve)
        worker.on('error', reject)
      })
    )
  )
}

// render-worker.js
import { renderToStaticMarkup } from 'react-dom/server'
import { parentPort } from 'worker_threads'

parentPort.on('message', async (pages) => {
  for (const page of pages) {
    const html = renderToStaticMarkup(<Page {...page.props} />)
    await writeFile(`dist/${page.path}.html`, html)
  }
  parentPort.postMessage('done')
})
```

Incremental builds skip unchanged pages, reducing rebuild times from hours to minutes:

```javascript
// Cached build system
const cache = new Map()

async function buildPage(page) {
  const contentHash = hashContent(page.data)

  if (cache.has(page.path) && cache.get(page.path) === contentHash) {
    console.log(`Skipping ${page.path} (unchanged)`)
    return
  }

  const html = renderToStaticMarkup(<Page {...page.data} />)
  await writeFile(`dist/${page.path}.html`, html)
  cache.set(page.path, contentHash)
}
```

**Asset Optimization**

Image optimization at build time reduces payload sizes without runtime costs:

```javascript
// Image optimization during build
import sharp from 'sharp'

async function optimizeImages() {
  const images = await glob('public/images/**/*.{jpg,png}')

  await Promise.all(
    images.map(async img => {
      await sharp(img)
        .resize(1920, 1080, { fit: 'inside', withoutEnlargement: true })
        .webp({ quality: 80 })
        .toFile(img.replace(/\.(jpg|png)$/, '.webp'))
    })
  )
}
```

**Critical CSS Extraction**

Inline only above-the-fold styles, defer the rest:

```javascript
import { PurgeCSS } from 'purgecss'

async function extractCriticalCSS(html, cssFiles) {
  const purgeCSSResult = await new PurgeCSS().purge({
    content: [{ raw: html, extension: 'html' }],
    css: cssFiles,
  })

  return purgeCSSResult[0].css // Inline this CSS
}

// In build process
const html = renderToStaticMarkup(<Page />)
const criticalCSS = await extractCriticalCSS(html, ['styles/main.css'])

const finalHTML = `
<!DOCTYPE html>
<html>
  <head>
    <style>${criticalCSS}</style>
    <link rel="preload" href="/styles.css" as="style" onload="this.onload=null;this.rel='stylesheet'">
  </head>
  <body>${html}</body>
</html>
`
```

**Prefetching Strategies**

Prefetch likely navigation targets during idle time:

```javascript
// Prefetch visible links on idle
function prefetchVisibleLinks() {
  if ('requestIdleCallback' in window) {
    requestIdleCallback(() => {
      const links = document.querySelectorAll('a[href^="/"]')
      links.forEach(link => {
        if (isInViewport(link)) {
          const prefetchLink = document.createElement('link')
          prefetchLink.rel = 'prefetch'
          prefetchLink.href = link.href
          document.head.appendChild(prefetchLink)
        }
      })
    })
  }
}
```

**CDN Configuration**

Maximize cache hit rates with proper headers:

```javascript
// Cloudflare Workers edge caching
export default {
  async fetch(request) {
    const cache = caches.default
    let response = await cache.match(request)

    if (!response) {
      response = await fetch(request)
      response = new Response(response.body, response)
      response.headers.set('Cache-Control', 'public, max-age=31536000, immutable')
      response.headers.set('CDN-Cache-Control', 'max-age=31536000')
      await cache.put(request, response.clone())
    }

    return response
  }
}
```

---

## SSR Performance Optimization

Server-Side Rendering optimization focuses on reducing Time To First Byte through faster server processing, efficient data fetching, and aggressive caching.

**TTFB Reduction**

TTFB is SSR's critical metric. Every millisecond spent on the server delays content delivery:

```javascript
// Parallel data fetching reduces TTFB
export async function getServerSideProps({ params }) {
  const start = Date.now()

  // Bad: Sequential fetching (600ms total)
  // const user = await fetchUser(params.id) // 200ms
  // const posts = await fetchPosts(params.id) // 400ms

  // Good: Parallel fetching (400ms total)
  const [user, posts] = await Promise.all([
    fetchUser(params.id),
    fetchPosts(params.id)
  ])

  console.log(`Data fetching: ${Date.now() - start}ms`)

  return { props: { user, posts } }
}
```

**Server-Side Caching**

Cache rendered HTML or data at multiple layers:

```javascript
import Redis from 'ioredis'
const redis = new Redis()

export async function getServerSideProps({ req, params }) {
  const cacheKey = `page:${params.id}:${req.cookies.userId}`

  // Check cache first
  const cached = await redis.get(cacheKey)
  if (cached) {
    return { props: JSON.parse(cached) }
  }

  // Fetch data on cache miss
  const data = await fetchPageData(params.id, req.cookies.userId)

  // Cache for 60 seconds
  await redis.setex(cacheKey, 60, JSON.stringify(data))

  return { props: data }
}
```

**Streaming for Perceived Performance**

Stream HTML chunks as they're ready, improving perceived performance even if total time is unchanged:

```javascript
import { renderToPipeableStream } from 'react-dom/server'

app.get('/page', async (req, res) => {
  const { pipe } = renderToPipeableStream(<App />, {
    onShellReady() {
      res.setHeader('Content-Type', 'text/html')
      pipe(res)
    },
    onError(error) {
      console.error(error)
      res.status(500).send('Error')
    }
  })
})
```

**Edge Rendering**

Deploy SSR to edge locations to reduce geographic latency:

```javascript
// Vercel Edge Functions
export const config = { runtime: 'edge' }

export default async function handler(request) {
  const { searchParams } = new URL(request.url)
  const userId = searchParams.get('userId')

  // Fetch from nearby database replica
  const data = await fetch(`https://db-${getRegion()}.example.com/users/${userId}`)

  // Render at edge
  const html = renderToString(<Page data={await data.json()} />)

  return new Response(html, {
    headers: { 'Content-Type': 'text/html' }
  })
}
```

**Selective Hydration**

React 18's selective hydration improves Time To Interactive by prioritizing user interactions:

```javascript
import { hydrateRoot } from 'react-dom/client'
import { Suspense } from 'react'

// Server: Stream with Suspense boundaries
<div>
  <Header />
  <Suspense fallback={<Loading />}>
    <HeavyComponent />
  </Suspense>
  <Suspense fallback={<Loading />}>
    <AnotherHeavyComponent />
  </Suspense>
</div>

// Client: Hydration prioritizes user interactions
hydrateRoot(document.getElementById('root'), <App />)
// If user clicks on HeavyComponent before full hydration,
// React prioritizes hydrating that component first
```

---

## RSC Performance Optimization

React Server Components optimization centers on minimizing client bundles, eliminating waterfalls, and balancing server/client rendering.

**Client Bundle Minimization**

The primary RSC benefit is reduced JavaScript. Maximize this by keeping components on the server:

```javascript
// Before: 150kb markdown library sent to client
'use client'
import ReactMarkdown from 'react-markdown' // Heavy dependency

export function Article({ content }) {
  return <ReactMarkdown>{content}</ReactMarkdown>
}

// After: 0kb sent to client (Server Component)
import ReactMarkdown from 'react-markdown'

export async function Article({ slug }) {
  const content = await fetchArticle(slug)
  return <ReactMarkdown>{content}</ReactMarkdown>
}
```

Analyze bundle impact with `@next/bundle-analyzer`:

```javascript
// next.config.js
const withBundleAnalyzer = require('@next/bundle-analyzer')({
  enabled: process.env.ANALYZE === 'true'
})

module.exports = withBundleAnalyzer({
  // config
})

// Terminal: npm run build ANALYZE=true
```

**Avoiding Data Fetching Waterfalls**

RSC enables parallel data fetching, but waterfalls still occur if components fetch sequentially:

```javascript
// Bad: Waterfall pattern (800ms total)
async function Page() {
  const user = await fetchUser() // 200ms
  return <Posts userId={user.id} /> // Waits for user
}

async function Posts({ userId }) {
  const posts = await fetchPosts(userId) // 600ms
  return <PostList posts={posts} />
}

// Good: Parallel fetching (600ms total)
async function Page() {
  const userPromise = fetchUser()
  return (
    <>
      <UserInfo promise={userPromise} />
      <Posts promise={userPromise.then(u => fetchPosts(u.id))} />
    </>
  )
}
```

Use React's `use()` hook to unwrap promises in components:

```javascript
import { use } from 'react'

async function Page() {
  const dataPromise = Promise.all([
    fetchUser(),
    fetchPosts()
  ])

  return <Content promise={dataPromise} />
}

function Content({ promise }) {
  const [user, posts] = use(promise)
  return (
    <>
      <h1>{user.name}</h1>
      <PostList posts={posts} />
    </>
  )
}
```

**Server/Client Balance**

Too many Server Components create large RSC payloads; too many Client Components send unnecessary JavaScript. Balance based on component needs:

```javascript
// Server Component for data fetching
async function ProductPage({ id }) {
  const product = await fetchProduct(id)

  return (
    <div>
      <ProductInfo product={product} /> {/* Server Component */}
      <AddToCart productId={id} /> {/* Client Component - needs interactivity */}
      <Reviews productId={id} /> {/* Server Component - can be async */}
    </div>
  )
}
```

**RSC Payload Size**

Monitor Flight payload sizes; excessively large payloads slow network transfer:

```javascript
// Middleware to log RSC payload sizes
export async function middleware(request) {
  const response = await fetch(request)

  if (request.headers.get('RSC') === '1') {
    const size = response.headers.get('Content-Length')
    console.log(`RSC payload size: ${size} bytes`)

    if (size > 100000) {
      console.warn(`Large RSC payload detected for ${request.url}`)
    }
  }

  return response
}
```

---

## Monitoring and Measurement

Production performance monitoring requires Real User Monitoring (RUM) to capture actual user experiences, supplemented by synthetic monitoring for proactive detection.

**Real User Monitoring Setup**

Collect Core Web Vitals from real users:

```javascript
// web-vitals tracking
import { onCLS, onFID, onLCP, onFCP, onTTFB } from 'web-vitals'

function sendToAnalytics({ name, value, id }) {
  // Send to analytics endpoint
  fetch('/api/analytics', {
    method: 'POST',
    body: JSON.stringify({ metric: name, value, id }),
    headers: { 'Content-Type': 'application/json' }
  })
}

onCLS(sendToAnalytics)
onFID(sendToAnalytics)
onLCP(sendToAnalytics)
onFCP(sendToAnalytics)
onTTFB(sendToAnalytics)
```

Track pattern-specific metrics:

```javascript
// SSG: Hydration timing
const hydrateStart = performance.now()
hydrateRoot(document.getElementById('root'), <App />)
const hydrateEnd = performance.now()

sendMetric('hydration_time', hydrateEnd - hydrateStart)

// SSR: TTFB breakdown
performance.getEntriesByType('navigation').forEach(nav => {
  sendMetric('ttfb', nav.responseStart - nav.requestStart)
  sendMetric('server_processing', nav.responseStart - nav.fetchStart)
})

// RSC: Flight payload size
const observer = new PerformanceObserver(list => {
  list.getEntries().forEach(entry => {
    if (entry.name.includes('/_flight/')) {
      sendMetric('rsc_payload_size', entry.transferSize)
    }
  })
})
observer.observe({ entryTypes: ['resource'] })
```

**Synthetic Monitoring**

Run automated Lighthouse audits on deploy:

```javascript
// lighthouse-ci.js
import { startFlow } from 'lighthouse'
import puppeteer from 'puppeteer'

async function runLighthouse(url) {
  const browser = await puppeteer.launch()
  const page = await browser.newPage()

  const flow = await startFlow(page, { name: 'Performance test' })

  await flow.navigate(url)
  await flow.snapshot()

  const report = await flow.generateReport()
  const scores = flow.getFlowResult().steps[0].lhr.categories

  console.log('Performance:', scores.performance.score * 100)
  console.log('LCP:', scores.performance.auditRefs.find(a => a.id === 'largest-contentful-paint'))

  await browser.close()
}
```

**Performance Budgets**

Enforce performance constraints in CI:

```javascript
// performance-budget.json
{
  "timings": {
    "ttfb": 600,
    "fcp": 1800,
    "lcp": 2500
  },
  "sizes": {
    "total": 500000,
    "javascript": 200000,
    "css": 50000
  }
}

// Check in CI
const metrics = await runLighthouse(deploymentURL)

if (metrics.lcp > budget.timings.lcp) {
  throw new Error(`LCP ${metrics.lcp}ms exceeds budget ${budget.timings.lcp}ms`)
}
```

**Server-Side Metrics**

Track SSR/RSC server performance:

```javascript
// Express middleware for SSR metrics
app.use((req, res, next) => {
  const start = process.hrtime.bigint()

  res.on('finish', () => {
    const end = process.hrtime.bigint()
    const duration = Number(end - start) / 1_000_000 // Convert to ms

    // Log P95, P99 percentiles
    metrics.histogram('ssr.render_time', duration, {
      route: req.path
    })
  })

  next()
})
```

---

## Debugging Performance Issues

Performance problems manifest differently across rendering patterns, requiring pattern-specific debugging approaches.

**Chrome DevTools for SSG/SSR**

The Performance tab reveals rendering bottlenecks:

1. **Record page load**: Open DevTools ’ Performance ’ Record ’ Reload page ’ Stop
2. **Analyze Main thread**: Look for long tasks (yellow/red bars). Tasks over 50ms are problematic.
3. **Identify hydration cost**: Search for "Hydrate" in the flame graph. Long hydration indicates oversized bundles.

```javascript
// Add performance marks for debugging
performance.mark('hydration-start')
hydrateRoot(document.getElementById('root'), <App />)
performance.mark('hydration-end')

performance.measure('hydration', 'hydration-start', 'hydration-end')

const measure = performance.getEntriesByName('hydration')[0]
console.log(`Hydration took ${measure.duration}ms`)
```

**React DevTools Profiler**

Profile component render times to find slow components:

```javascript
import { Profiler } from 'react'

function onRenderCallback(
  id, phase, actualDuration, baseDuration, startTime, commitTime
) {
  console.log(`${id} (${phase}) took ${actualDuration}ms`)

  if (actualDuration > 16) { // Longer than one frame
    console.warn(`Slow render detected in ${id}`)
  }
}

export default function App() {
  return (
    <Profiler id="App" onRender={onRenderCallback}>
      <YourComponents />
    </Profiler>
  )
}
```

**Network Waterfall Analysis**

Identify request waterfalls causing delays:

1. Open DevTools ’ Network tab
2. Reload page and observe request sequence
3. Look for dependent requests: JS ’ API call ’ More JS
4. Optimize by prefetching or parallelizing

```javascript
// Preload critical API data
<link rel="preload" as="fetch" href="/api/critical-data" crossorigin>

// Prefetch likely navigation targets
<link rel="prefetch" href="/next-page">
```

**SSR Server-Side Profiling**

Use Node.js profiler to find server-side bottlenecks:

```bash
# Generate CPU profile
node --prof server.js

# Process profile
node --prof-process isolate-0x*.log > profile.txt
```

Or use `clinic.js` for visual profiling:

```bash
npm install -g clinic
clinic doctor -- node server.js
# Load test the server
# Ctrl+C to generate report
```

**Identifying Memory Leaks in SSR**

Memory leaks in SSR cause gradual slowdown and crashes:

```javascript
// Monitor memory usage
setInterval(() => {
  const used = process.memoryUsage()
  console.log(`Heap used: ${used.heapUsed / 1024 / 1024} MB`)

  if (used.heapUsed > 500 * 1024 * 1024) { // 500MB threshold
    console.warn('High memory usage detected')
  }
}, 60000)
```

Take heap snapshots to identify leaks:

```javascript
const v8 = require('v8')
const fs = require('fs')

app.get('/debug/heap-snapshot', (req, res) => {
  const snapshot = v8.writeHeapSnapshot()
  res.json({ snapshot })
})
```

Load snapshots in Chrome DevTools ’ Memory ’ Load to analyze retained objects.

**Bundle Analysis**

Identify large dependencies inflating bundles:

```bash
# Webpack Bundle Analyzer
npm install --save-dev webpack-bundle-analyzer

# Add to webpack config
const BundleAnalyzerPlugin = require('webpack-bundle-analyzer').BundleAnalyzerPlugin

module.exports = {
  plugins: [
    new BundleAnalyzerPlugin()
  ]
}

# Run build
npm run build
# Opens visualization in browser
```

Replace large dependencies with lighter alternatives:

- `moment.js` (288kb) ’ `date-fns` (13kb)
- `lodash` (full, 71kb) ’ `lodash-es` (tree-shakeable)
- Heavy UI libraries ’ Headless UI + Tailwind

---

## See Also

**Pattern Deep Dives:**
- [[SSG Deep Dive]] - Static Site Generation performance characteristics
- [[SSR Deep Dive]] - Server-Side Rendering optimization
- [[RSC Deep Dive]] - React Server Components bundle reduction

**Related Concepts:**
- [[Hydration]] - Hydration performance and selective hydration
- [[Streaming and Suspense]] - Progressive rendering for better perceived performance
- [[Bundling and Code Splitting]] - Bundle optimization techniques
- [[Deployment Patterns]] - CDN and edge deployment for performance
- [[Hybrid Architectures]] - Combining patterns for optimal performance
