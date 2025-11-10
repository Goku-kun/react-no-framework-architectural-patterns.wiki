# Bundling and Code Splitting - Deep Dive

A comprehensive technical exploration of JavaScript bundling and code splitting strategies across React rendering patterns, from fundamental bundler operations to RSC's complex three-bundle architecture.

---

## Table of Contents

- [Bundling Fundamentals](#bundling-fundamentals)
- [Code Splitting Strategies](#code-splitting-strategies)
- [SSG Bundling](#ssg-bundling)
- [SSR Bundling](#ssr-bundling)
- [RSC Bundling Complexity](#rsc-bundling-complexity)
- [Bundle Size Optimization](#bundle-size-optimization)
- [Loading Performance](#loading-performance)

---

## Bundling Fundamentals

Bundling transforms modular JavaScript applicationswhere code is organized across hundreds or thousands of filesinto optimized bundles suitable for browser delivery. Bundlers resolve module dependencies, apply transformations, eliminate dead code, and generate output files that browsers can efficiently download and execute.

Modern React applications typically import modules using ES6 syntax (`import React from 'react'`) or CommonJS (`const React = require('react')`). Browsers historically couldn't process these module systems directly, requiring bundlers to transform modular code into browser-compatible formats. Even with native ES modules support, bundlers remain essential for optimization: reducing file count, enabling code splitting, applying transformations (JSX ’ JS, TypeScript ’ JavaScript), and minimizing bundle size through tree shaking and minification.

**Bundler Comparison**: The JavaScript ecosystem offers several bundlers with different performance characteristics and capabilities:

**Webpack** remains the most widely used bundler due to its maturity, extensive plugin ecosystem, and comprehensive feature set. Webpack can bundle any asset type (JS, CSS, images), supports complex code splitting configurations, and integrates deeply with frameworks. The trade-off is complexity: Webpack configuration can become arcane for advanced use cases, and build times can be slow for large projects (minutes for full rebuilds). Webpack excels at production optimization but can feel sluggish during development.

**Vite** prioritizes development experience by leveraging native ES modules during development and bundling only for production. Development servers start in milliseconds, and hot module replacement is near-instant. Vite uses esbuild for dependency pre-bundling (extremely fast) and Rollup for production builds (excellent optimization). Vite is increasingly popular for new projects, though its plugin ecosystem is smaller than Webpack's. The dev/prod difference means occasional "works in dev, breaks in prod" scenarios.

**Turbopack** (Webpack's Rust-based successor) and **esbuild** focus on speed through native implementations. Esbuild, written in Go, bundles 10-100x faster than JavaScript-based bundlers, making it ideal for development builds or simple production bundles. However, esbuild has limited transformation capabilities compared to Webpack, making it less suitable as a standalone production bundler. Turbopack aims to provide Webpack's capabilities with Rust's speed but remains in development.

**Rollup** excels at library bundling with excellent tree shaking and ES module output. It's commonly used for npm packages where bundle size and module format matter. Rollup's configuration is simpler than Webpack's, but it lacks some features needed for applications (like hot module replacement).

**Development vs Production Bundling**: Development bundles prioritize fast rebuilds and source maps for debugging, while production bundles prioritize minimal size and optimal runtime performance:

```js
// Development config (Webpack)
module.exports = {
  mode: 'development',
  devtool: 'eval-source-map', // Fast, detailed source maps
  optimization: {
    minimize: false, // No minification for readable debugging
    splitChunks: false // Single bundle for simplicity
  },
  cache: {
    type: 'filesystem' // Cache for fast rebuilds
  }
}

// Production config
module.exports = {
  mode: 'production',
  devtool: 'source-map', // Slower to generate, better for error tracking
  optimization: {
    minimize: true, // Minify for size reduction
    minimizer: [new TerserPlugin()],
    splitChunks: {
      chunks: 'all', // Aggressive code splitting
      cacheGroups: {
        vendor: {
          test: /[\\/]node_modules[\\/]/,
          name: 'vendors',
          priority: 10
        }
      }
    }
  }
}
```

Development builds trade size for speed (1MB bundle building in 500ms), while production builds trade speed for size (200KB bundle building in 5 seconds).

**Source Maps**: Source maps connect minified production code back to original source for debugging. They're essential for production error tracking but add significant build time and file size. The `devtool` option controls source map generation:

- `'eval'`: Fastest, rebuilds in milliseconds, but poor quality mapping
- `'source-map'`: Slowest, separate .map files, highest quality
- `'inline-source-map'`: Embeds map in bundle, convenient but large
- `'hidden-source-map'`: Generates maps without referencing them, for error tracking services

Production builds typically use `'source-map'` and upload maps to error tracking services without deploying them publicly, keeping bundle sizes down while maintaining debugging capabilities.

Understanding bundler fundamentalshow they resolve modules, apply transformations, and optimize outputis essential for diagnosing build issues, optimizing bundle sizes, and configuring frameworks correctly. The bundler sits at the foundation of the entire development and deployment pipeline, making its configuration critical to application performance.

## Code Splitting Strategies

Code splitting divides application code into multiple bundles loaded on-demand, reducing initial JavaScript payloads and improving Time To Interactive by deferring non-critical code until needed. React and modern bundlers provide several strategies for implementing code splitting.

**Route-Based Splitting** divides bundles by application routes, the most common and effective splitting strategy:

```jsx
import { lazy, Suspense } from 'react'
import { BrowserRouter, Routes, Route } from 'react-router-dom'

// Code split by route
const Home = lazy(() => import('./pages/Home'))
const About = lazy(() => import('./pages/About'))
const Dashboard = lazy(() => import('./pages/Dashboard'))

function App() {
  return (
    <BrowserRouter>
      <Suspense fallback={<PageLoader />}>
        <Routes>
          <Route path="/" element={<Home />} />
          <Route path="/about" element={<About />} />
          <Route path="/dashboard" element={<Dashboard />} />
        </Routes>
      </Suspense>
    </BrowserRouter>
  )
}
```

Each route becomes a separate bundle:
- `home.chunk.js` (loaded when visiting `/`)
- `about.chunk.js` (loaded when visiting `/about`)
- `dashboard.chunk.js` (loaded when visiting `/dashboard`)

Users only download the bundle for the route they visit, drastically reducing initial load. A homepage visitor doesn't download dashboard code, saving hundreds of kilobytes.

**Component-Based Splitting** defers large components until needed:

```jsx
import { lazy, Suspense } from 'react'

// Split heavy components
const CommentsList = lazy(() => import('./CommentsList'))
const VideoPlayer = lazy(() => import('./VideoPlayer'))
const ChartComponent = lazy(() => import('./ChartComponent'))

function BlogPost({ post }) {
  const [showComments, setShowComments] = useState(false)

  return (
    <article>
      <h1>{post.title}</h1>
      <div>{post.content}</div>

      {/* Comments bundle loads only when user clicks to show them */}
      <button onClick={() => setShowComments(true)}>Show Comments</button>

      {showComments && (
        <Suspense fallback={<CommentsLoader />}>
          <CommentsList postId={post.id} />
        </Suspense>
      )}
    </article>
  )
}
```

The `CommentsList` bundle downloads only when users click "Show Comments", not on initial page load. This is particularly effective for below-the-fold components, modal dialogs, or features used by a minority of users.

**Vendor Splitting** separates third-party libraries from application code:

```js
// Webpack config
module.exports = {
  optimization: {
    splitChunks: {
      cacheGroups: {
        vendor: {
          test: /[\\/]node_modules[\\/]/,
          name: 'vendors',
          chunks: 'all'
        },
        common: {
          minChunks: 2,
          priority: -10,
          reuseExistingChunk: true
        }
      }
    }
  }
}
```

This creates:
- `vendors.js` - React, React DOM, routing libraries (changes infrequently)
- `main.js` - Application code (changes frequently)

Separating vendors enables long-term caching. When you deploy new application code, users reuse cached vendor bundles instead of re-downloading React and libraries. This optimization is particularly effective for large applications with substantial dependency trees.

**Manual Chunk Definition** provides explicit control over bundle boundaries:

```js
// Vite config
export default {
  build: {
    rollupOptions: {
      output: {
        manualChunks: {
          'react-vendor': ['react', 'react-dom', 'react-router-dom'],
          'ui-library': ['@mui/material', '@mui/icons-material'],
          'chart-library': ['recharts', 'd3'],
        }
      }
    }
  }
}
```

This explicitly defines which modules go into which bundles, useful for:
- Grouping related libraries (UI components together)
- Isolating large dependencies (charting libraries)
- Optimizing caching (rarely-changing vs frequently-changing code)

**Dynamic Imports** enable runtime code splitting:

```jsx
function AdminPanel() {
  const [analytics, setAnalytics] = useState(null)

  const loadAnalytics = async () => {
    // Dynamically import at runtime
    const module = await import('./analytics')
    setAnalytics(module.default)
  }

  return (
    <div>
      <button onClick={loadAnalytics}>Load Analytics</button>
      {analytics && <analytics.Dashboard />}
    </div>
  )
}
```

The analytics module doesn't download until the user clicks the button. This is powerful for admin features, rarely-used tools, or A/B tested components that may not be shown to all users.

**Prefetching and Preloading**: Optimize code splitting with resource hints:

```jsx
// Prefetch: Load during idle time (low priority)
const Dashboard = lazy(() => import(/* webpackPrefetch: true */ './Dashboard'))

// Preload: Load in parallel with parent (high priority)
const CriticalComponent = lazy(() => import(/* webpackPreload: true */ './Critical'))
```

Prefetch downloads bundles during browser idle time, ensuring they're ready when needed without blocking critical resources. Preload downloads immediately, useful for above-the-fold lazy components that will definitely be needed soon.

**Bundle Size Impact**:

```
Before code splitting:
- main.js: 1.2MB (React + app code + all routes)
- Initial load: 1.2MB

After route-based splitting:
- vendors.js: 400KB (React, router)
- home.js: 150KB
- dashboard.js: 300KB
- admin.js: 350KB
- Initial load: 550KB (vendors + home)

Savings: 650KB (54% reduction in initial load)
```

Code splitting is one of the highest-impact performance optimizations, directly reducing parse and execution time by decreasing JavaScript payload. Combined with route-based splitting and vendor separation, most applications can cut initial bundle sizes by 50-70%.

## SSG Bundling

Static Site Generation bundling creates optimized JavaScript bundles at build time that ship alongside pre-rendered HTML files. The bundling strategy focuses on aggressive caching through content hashing and minimal runtime overhead since all rendering happened during the build.

**Build-Time Bundle Generation**: SSG frameworks bundle JavaScript during the build phase, producing static assets:

```bash
# Build process
npm run build

# Output
dist/
  index.html
  about.html
  blog/
    post-1.html
    post-2.html
  _assets/
    main-abc123.js      # Content-hashed filename
    vendors-def456.js
    home-ghi789.js
    blog-jkl012.js
    styles-mno345.css
```

Each HTML file references the specific JavaScript bundles it needs via `<script>` tags. The content hashes (abc123, def456) change only when file contents change, enabling infinite caching.

**Hydration Bundles**: SSG HTML is static, but React must hydrate to add interactivity:

```html
<!-- Generated index.html -->
<!DOCTYPE html>
<html>
<head>
  <title>My Site</title>
  <link rel="stylesheet" href="/_assets/styles-mno345.css">
</head>
<body>
  <div id="root">
    <!-- Pre-rendered HTML content here -->
    <h1>Welcome</h1>
    <p>This was rendered at build time</p>
  </div>

  <!-- Hydration bundles -->
  <script src="/_assets/vendors-def456.js"></script>
  <script src="/_assets/main-abc123.js"></script>
</body>
</html>
```

When users visit the page:
1. Browser downloads HTML (pre-rendered, displays immediately)
2. Browser downloads JavaScript bundles (vendors + main)
3. React hydrates, attaching event handlers and making page interactive

The faster bundles download and execute, the faster the page becomes interactive (TTI). SSG bundling optimizes this by:

**Asset Fingerprinting**: Content hashes in filenames enable aggressive caching:

```js
// Webpack config for SSG
module.exports = {
  output: {
    filename: '[name]-[contenthash:8].js',
    chunkFilename: '[name]-[contenthash:8].chunk.js',
    path: path.resolve(__dirname, 'dist/_assets')
  }
}
```

Content hash changes only when file content changes. This allows CDNs to cache files forever:

```
Cache-Control: public, max-age=31536000, immutable
```

When you rebuild, changed files get new hashes and new URLs, automatically invalidating stale content. Unchanged files keep their URLs, remaining cached.

**Route-Based Chunking**: Different pages load different bundles:

```jsx
// Next.js SSG
export default function HomePage() {
  return <h1>Home</h1>
}

// Generates home-specific bundle
export async function getStaticProps() {
  return { props: { data: await fetchHomeData() } }
}

// Different route, different bundle
export default function AboutPage() {
  return <h1>About</h1>
}
```

Next.js automatically code splits by route:
- `pages/index.js` ’ `pages/index-abc123.js` (home bundle)
- `pages/about.js` ’ `pages/about-def456.js` (about bundle)

Visitors to the homepage don't download the about bundle and vice versa.

**Service Worker Integration**: SSG benefits from service worker caching:

```js
// service-worker.js
const CACHE_NAME = 'ssg-v1'
const urlsToCache = [
  '/',
  '/_assets/vendors-def456.js',
  '/_assets/main-abc123.js',
  '/_assets/styles-mno345.css'
]

self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME)
      .then(cache => cache.addAll(urlsToCache))
  )
})

self.addEventListener('fetch', (event) => {
  event.respondWith(
    caches.match(event.request)
      .then(response => response || fetch(event.request))
  )
})
```

Service workers cache bundles locally, making subsequent visits instant. Combined with SSG's pre-rendered HTML, this creates nearly-native app performance.

**Build-Time Bundle Analysis**: Analyze bundle sizes during build:

```bash
# Install analyzer
npm install --save-dev webpack-bundle-analyzer

# Run build with analyzer
npm run build

# Opens visualization showing:
# - Bundle sizes
# - Module composition
# - Largest dependencies
```

This visualization reveals optimization opportunities: removing unused libraries, splitting large dependencies, or lazy loading heavy components.

SSG bundling optimizes for long-term caching and minimal runtime overhead. The bundles generated at build time serve billions of requests without rebuilding, making aggressive optimization (longer build times for smaller bundles) a worthwhile trade-off.

## SSR Bundling

Server-Side Rendering requires two separate bundle configurations: a server bundle executing in Node.js to render HTML, and a client bundle delivering to browsers for hydration. This dual-bundling complexity is SSR's primary configuration challenge.

**Server vs Client Bundles**: The fundamental architectural requirement is separate bundles for different environments:

```js
// webpack.server.js - Server bundle config
module.exports = {
  target: 'node', // Compile for Node.js
  entry: './src/server/index.js',
  output: {
    path: path.resolve(__dirname, 'dist/server'),
    filename: 'server.js',
    libraryTarget: 'commonjs2' // CommonJS for Node.js
  },
  externals: [nodeExternals()], // Don't bundle node_modules
  module: {
    rules: [
      { test: /\.jsx?$/, use: 'babel-loader' },
      { test: /\.css$/, use: 'null-loader' } // Ignore CSS on server
    ]
  }
}

// webpack.client.js - Client bundle config
module.exports = {
  target: 'web', // Compile for browsers
  entry: './src/client/index.js',
  output: {
    path: path.resolve(__dirname, 'dist/client'),
    filename: '[name]-[contenthash].js',
    publicPath: '/_assets/'
  },
  optimization: {
    splitChunks: { chunks: 'all' } // Code splitting for client
  },
  module: {
    rules: [
      { test: /\.jsx?$/, use: 'babel-loader' },
      { test: /\.css$/, use: ['style-loader', 'css-loader'] } // Process CSS
    ]
  }
}
```

**Why Two Bundles**:

Server bundles:
- Execute in Node.js (no window, document, or browser APIs)
- Don't need node_modules bundled (Node.js resolves them)
- Ignore CSS (no DOM to apply styles to)
- Output CommonJS modules

Client bundles:
- Execute in browsers (have window, document, etc.)
- Need all code bundled (browsers can't resolve node_modules)
- Process CSS (browsers need styles)
- Output ES modules or IIFE

**Externals Configuration**: Server bundles typically exclude node_modules:

```js
const nodeExternals = require('webpack-node-externals')

module.exports = {
  target: 'node',
  externals: [nodeExternals()], // Exclude all node_modules

  // Or selectively include
  externals: [
    nodeExternals({
      allowlist: [/^@my-org/] // Bundle packages from @my-org scope
    })
  ]
}
```

This prevents bundling hundreds of megabytes of dependencies into the server bundle. Node.js can require them directly from node_modules, so bundling is unnecessary and wasteful.

**Shared Code Handling**: Some code runs in both environments:

```jsx
// components/BlogPost.jsx - runs server AND client

// This code must work in both environments
function BlogPost({ post }) {
  // Can't use window or document directly
  // Can't use Node.js APIs like fs directly

  return (
    <article>
      <h1>{post.title}</h1>
      <div>{post.content}</div>
    </article>
  )
}

export default BlogPost
```

Shared components must avoid environment-specific APIs. Use guards when necessary:

```jsx
function Component() {
  const isClient = typeof window !== 'undefined'

  useEffect(() => {
    // Runs only on client (useEffect doesn't run on server)
    console.log(window.innerWidth)
  }, [])

  return <div>Content</div>
}
```

**Module Federation**: Advanced SSR setups can use Module Federation to share code between micro-frontends:

```js
// Module Federation config
module.exports = {
  plugins: [
    new ModuleFederationPlugin({
      name: 'app1',
      filename: 'remoteEntry.js',
      exposes: {
        './Button': './src/components/Button'
      },
      shared: {
        react: { singleton: true },
        'react-dom': { singleton: true }
      }
    })
  ]
}
```

This allows multiple SSR applications to share components at runtime, reducing duplicate code across micro-frontends. Each app bundles independently but loads shared components from other apps dynamically.

**Build Coordination**: Building SSR apps requires coordinating server and client builds:

```json
{
  "scripts": {
    "build:server": "webpack --config webpack.server.js",
    "build:client": "webpack --config webpack.client.js",
    "build": "npm run build:server && npm run build:client",
    "dev:server": "webpack --config webpack.server.js --watch",
    "dev:client": "webpack --config webpack.client.js --watch"
  }
}
```

Development often runs both builds in parallel watch mode. Production runs them sequentially or in parallel, ensuring both bundles are ready before deployment.

**Asset Manifest**: The server needs to know which client bundles to load:

```js
// Build generates manifest
{
  "main.js": "/_assets/main-abc123.js",
  "vendors.js": "/_assets/vendors-def456.js",
  "home.js": "/_assets/home-ghi789.js"
}

// Server reads manifest to inject correct scripts
const manifest = require('./dist/client/asset-manifest.json')

function renderHTML(component) {
  const html = renderToString(component)

  return `
    <!DOCTYPE html>
    <html>
      <body>
        <div id="root">${html}</div>
        <script src="${manifest['vendors.js']}"></script>
        <script src="${manifest['main.js']}"></script>
      </body>
    </html>
  `
}
```

This ensures the server injects correct content-hashed filenames into HTML, maintaining cache busting without hardcoding paths.

SSR bundling complexity stems from supporting two radically different execution environments. Frameworks like Next.js and Remix abstract this configuration, but understanding the underlying dual-bundle architecture helps debug issues and customize builds for specific requirements.

## RSC Bundling Complexity

React Server Components introduce unprecedented bundling complexity by requiring three separate bundle configurations: server components (Node.js), client components (browser), and shared code (both environments). Additionally, the bundler must track component boundaries, generate module reference manifests, and handle the Flight protocol serialization.

**Three-Bundle Architecture**: RSC applications generate three distinct bundles:

1. **Server Bundle**: Server components and their dependencies
2. **Client Bundle**: Client components and their dependencies
3. **Shared Bundle**: Code used by both (utilities, constants, types)

```
src/
  components/
    ServerComponent.jsx       ’ Server bundle
    ClientComponent.jsx       ’ Client bundle
    utils.js                  ’ Shared bundle (if used by both)
```

This division is more complex than SSR's two bundles because the boundary between server and client cuts through the component tree rather than separating server rendering from client hydration.

**Client Component Boundaries**: The `'use client'` directive marks client boundaries:

```jsx
// ServerComponent.jsx (no directive = server component)
import ClientButton from './ClientButton'

async function ServerComponent() {
  const data = await db.query('SELECT * FROM posts')

  return (
    <div>
      <h1>Posts</h1>
      {data.map(post => (
        <article key={post.id}>
          <h2>{post.title}</h2>
          {/* Client component embedded in server component */}
          <ClientButton postId={post.id} />
        </article>
      ))}
    </div>
  )
}

// ClientButton.jsx (must have 'use client' at top)
'use client'

import { useState } from 'react'

export default function ClientButton({ postId }) {
  const [liked, setLiked] = useState(false)

  return (
    <button onClick={() => setLiked(true)}>
      {liked ? 'Liked!' : 'Like'}
    </button>
  )
}
```

**Bundler's Job**: The bundler must:

1. **Detect boundaries**: Scan for `'use client'` directives
2. **Split module graph**: Separate server and client dependencies
3. **Generate references**: Create module IDs for client components
4. **Create manifests**: Map module IDs to bundle chunks

**Module Reference Manifests**: When the server component imports a client component, it doesn't bundle the component code. Instead, it imports a reference:

```js
// What the server bundle sees
import ClientButton from './ClientButton' // Module reference, not actual code

// The reference is a special object
{
  $$typeof: Symbol.for('react.client.reference'),
  $$id: './src/ClientButton.jsx',
  $$async: false
}

// Server serializes this reference in Flight protocol
M1:{"id":"./src/ClientButton.jsx","chunks":["client-abc123"],"name":"default"}
```

The client receives this reference and resolves it to the actual component from its bundle.

**Bundler Implementation Example** (conceptual Webpack plugin):

```js
class RSCPlugin {
  apply(compiler) {
    compiler.hooks.compilation.tap('RSCPlugin', (compilation) => {
      compilation.hooks.buildModule.tap('RSCPlugin', (module) => {
        // Check if module has 'use client' directive
        const source = module.originalSource()
        const isClientComponent = source.includes("'use client'")

        if (isClientComponent) {
          // Mark module as client boundary
          module.buildInfo.rscType = 'client'

          // Generate module reference for server
          const reference = {
            id: module.resource,
            chunks: [], // Will be filled later with chunk names
            name: 'default'
          }

          // Create reference module for server bundle
          createReferenceModule(module, reference)
        }
      })
    })
  }
}
```

This plugin detects client components and creates reference modules for the server bundle while ensuring the actual component code only goes into the client bundle.

**Barrel File Problems**: Barrel files (index.js re-exporting many modules) cause severe bundling issues in RSC:

```js
// components/index.js - barrel file
export { ServerComponent } from './ServerComponent'
export { ClientComponent } from './ClientComponent'
export { AnotherServer } from './AnotherServer'
export { AnotherClient } from './AnotherClient'

// Usage
import { ServerComponent } from './components' // Server component
```

The problem: When a server component imports from the barrel file, the bundler must include the entire barrel file in the server bundle, which includes references to client components. This pulls client component code into the server bundle incorrectly, or creates circular dependencies.

**Solution**: Avoid barrel files in RSC apps, or use explicit imports:

```js
// Instead of barrel files
import { ServerComponent } from './components/ServerComponent'
import { ClientComponent } from './components/ClientComponent'
```

Some bundlers (like Next.js's) have special handling for barrel files, but it's fragile and best avoided.

**Shared Dependencies**: Libraries used by both server and client components must be carefully handled:

```js
// utils.js - shared utility
export function formatDate(date) {
  return new Intl.DateTimeFormat('en-US').format(date)
}

// ServerComponent.jsx
import { formatDate } from './utils'

// ClientComponent.jsx
'use client'
import { formatDate } from './utils'
```

The bundler must:
1. Include `utils.js` in both server and client bundles (it's needed by both)
2. Ensure the code is compatible with both environments (no window in server, no fs in client)
3. Avoid duplicating too much code (if many utilities are shared, bundle size increases)

**Bundle Size Comparison**:

```
Traditional SSR app:
- Server bundle: 2MB (all components + Node.js code)
- Client bundle: 800KB (all components + React)

RSC app with same functionality:
- Server bundle: 1.5MB (server components + Node.js code)
- Client bundle: 200KB (only client components + React runtime)
- Shared bundle: 100KB (utilities used by both)

Client JavaScript reduction: 75% (800KB ’ 200KB)
```

The dramatic client bundle reduction is RSC's primary benefit, but it comes at the cost of significantly more complex bundling configuration. Most developers rely on frameworks (Next.js, Remix) that abstract this complexity, but understanding the underlying architecture helps debug issues with dependencies, module resolution, and bundle optimization.

**Flight Protocol and Bundling**: The bundler must also coordinate with the Flight protocol:

```js
// Server serializes components to Flight format
J0:["$","div",null,{"children":[
  ["$","h1",null,{"children":"Title"}],
  ["$","@1",null,{"postId":"123"}]  // @1 references ClientButton
]}]

// Reference to client component
M1:{"id":"./ClientButton.jsx","chunks":["client-abc123"],"name":"default"}

// Client receives Flight stream, resolves references
// Loads client-abc123.js chunk
// Reconstructs tree with actual ClientButton component
```

The bundler generates the module reference IDs (M1) and chunk mappings that the Flight protocol uses. This requires tight integration between the React renderer and bundler, explaining why RSC is primarily available through framework integrations rather than standalone.

RSC bundling represents the cutting edge of build tool complexity in React applications. The architecture enables dramatic performance improvements through client bundle reduction but requires sophisticated bundler support that's still maturing as of 2025.

## Bundle Size Optimization

Bundle size directly impacts loading performance, parse time, and execution time. Every kilobyte of JavaScript must be downloaded, parsed, compiled, and executedoptimizing bundle size is among the highest-leverage performance improvements.

**Tree Shaking**: Eliminate unused code through static analysis:

```js
// library.js
export function usedFunction() {
  return 'used'
}

export function unusedFunction() {
  return 'unused'
}

// app.js
import { usedFunction } from './library'

console.log(usedFunction())

// After tree shaking, bundler removes unusedFunction entirely
// Final bundle only includes usedFunction
```

Tree shaking requires ES modules (not CommonJS). Ensure libraries use ES module builds:

```js
// package.json
{
  "main": "./dist/cjs/index.js",    // CommonJS (can't tree shake)
  "module": "./dist/esm/index.js",  // ES modules (can tree shake)
  "sideEffects": false               // No side effects, safe to tree shake
}
```

**Minification**: Compress code by removing whitespace, shortening variable names, and applying other transformations:

```js
// Before minification (readable)
function calculateTotal(items) {
  let total = 0
  for (const item of items) {
    total += item.price * item.quantity
  }
  return total
}

// After minification (unreadable but smaller)
function c(i){let t=0;for(const e of i)t+=e.price*e.quantity;return t}
```

Modern minifiers (Terser, esbuild) apply advanced optimizations like dead code elimination, constant folding, and mangling. Production builds should always minify:

```js
// Webpack production config
module.exports = {
  mode: 'production',
  optimization: {
    minimize: true,
    minimizer: [
      new TerserPlugin({
        terserOptions: {
          compress: {
            drop_console: true, // Remove console.logs
            dead_code: true,
            unused: true
          },
          mangle: {
            safari10: true // Fix Safari 10 bug
          }
        }
      })
    ]
  }
}
```

**Bundle Analysis**: Visualize bundle composition to identify optimization opportunities:

```bash
# Webpack Bundle Analyzer
npm install --save-dev webpack-bundle-analyzer

# Add to webpack config
const BundleAnalyzerPlugin = require('webpack-bundle-analyzer').BundleAnalyzerPlugin

module.exports = {
  plugins: [
    new BundleAnalyzerPlugin({
      analyzerMode: 'static',
      openAnalyzer: false,
      reportFilename: 'bundle-report.html'
    })
  ]
}

# Run build
npm run build

# Open bundle-report.html
```

The visualization shows:
- Largest dependencies (candidates for replacement or lazy loading)
- Duplicate code (opportunities for deduplication)
- Unused dependencies (should be removed)

**Common Optimizations**:

1. **Replace large libraries with smaller alternatives**:

```js
// Before: moment.js (300KB)
import moment from 'moment'
const date = moment().format('YYYY-MM-DD')

// After: date-fns (11KB for used functions)
import { format } from 'date-fns'
const date = format(new Date(), 'yyyy-MM-dd')

// Savings: 289KB
```

2. **Import only what you need**:

```js
// WRONG: Imports entire lodash (500KB)
import _ from 'lodash'
const result = _.debounce(fn, 100)

// RIGHT: Imports only debounce (5KB)
import debounce from 'lodash/debounce'
const result = debounce(fn, 100)

// Savings: 495KB
```

3. **Lazy load below-the-fold or optional features**:

```jsx
// Heavy chart library - lazy load
const ChartComponent = lazy(() => import('./ChartComponent'))

function Dashboard() {
  return (
    <div>
      <Summary /> {/* Load immediately */}

      <Suspense fallback={<ChartSkeleton />}>
        <ChartComponent /> {/* Load only when visible */}
      </Suspense>
    </div>
  )
}
```

4. **Remove development-only code**:

```js
// Use process.env.NODE_ENV to remove dev code
if (process.env.NODE_ENV === 'development') {
  console.log('Debug info:', data)
}

// In production builds, bundler removes this entire block
```

5. **Compress with Brotli**:

```js
// Express server
const compression = require('compression')
const express = require('express')

const app = express()

app.use(compression({
  level: 6,
  threshold: 10 * 1024, // Compress responses larger than 10KB
  filter: (req, res) => {
    if (req.headers['x-no-compression']) return false
    return compression.filter(req, res)
  }
}))
```

Brotli compression reduces bundle sizes by 70-80%:
- 200KB bundle ’ 40KB compressed (80% reduction)

**Performance Budget**: Set limits to prevent regressions:

```json
{
  "bundlesize": [
    {
      "path": "./dist/main-*.js",
      "maxSize": "200KB"
    },
    {
      "path": "./dist/vendors-*.js",
      "maxSize": "400KB"
    }
  ]
}
```

CI fails builds exceeding these limits, forcing optimization before deployment.

**Impact Measurement**:

```
Before optimization:
- Total JavaScript: 1.2MB
- Parse time: 1200ms (mobile)
- TTI: 4500ms

After optimization:
- Total JavaScript: 300KB
- Parse time: 300ms (mobile)
- TTI: 2000ms

Improvement: 75% bundle size reduction, 55% TTI improvement
```

Bundle size optimization delivers compounding benefits: smaller downloads are faster, less code to parse is faster, and less code to execute is faster. Every optimization improves three performance metrics simultaneously.

## Loading Performance

Bundle loading performance encompasses how quickly JavaScript downloads, parses, and executes. Optimizing this pipeline requires strategies beyond bundle size reduction, including preloading, caching, and prioritization.

**Preloading Critical Bundles**: Use `<link rel="preload">` to prioritize critical JavaScript:

```html
<head>
  <!-- Preload critical bundles -->
  <link rel="preload" as="script" href="/vendors-abc123.js">
  <link rel="preload" as="script" href="/main-def456.js">

  <!-- Preload critical CSS -->
  <link rel="preload" as="style" href="/styles-ghi789.css">
</head>
```

Preload tells the browser to fetch these resources immediately with high priority, even before the parser encounters `<script>` tags. This parallelizes downloads, reducing total loading time.

**Module Preload**: For ES modules, use module preload:

```html
<link rel="modulepreload" href="/app.js">

<script type="module" src="/app.js"></script>
```

Module preload prefetches the module and its dependencies, resolving the entire module graph before execution.

**Prefetching Future Routes**: Prefetch bundles for routes users might navigate to:

```jsx
function Navigation() {
  return (
    <nav>
      <Link
        to="/dashboard"
        onMouseEnter={() => {
          // Prefetch dashboard bundle on hover
          import('./pages/Dashboard')
        }}
      >
        Dashboard
      </Link>
    </nav>
  )
}
```

By the time users click, the bundle has already downloaded, making navigation feel instant.

**Priority Hints**: Control resource loading priority:

```html
<script src="/analytics.js" fetchpriority="low"></script>
<script src="/main.js" fetchpriority="high"></script>
```

Low-priority resources download after high-priority ones, ensuring critical bundles load first.

**HTTP/2 Server Push**: Server pushes bundles before the browser requests them:

```js
// Node.js HTTP/2 server
const http2 = require('http2')
const fs = require('fs')

const server = http2.createSecureServer({
  key: fs.readFileSync('key.pem'),
  cert: fs.readFileSync('cert.pem')
})

server.on('stream', (stream, headers) => {
  if (headers[':path'] === '/') {
    // Push critical bundles
    stream.pushStream({ ':path': '/vendors.js' }, (err, pushStream) => {
      pushStream.respondWithFile('./dist/vendors.js')
    })

    stream.pushStream({ ':path': '/main.js' }, (err, pushStream) => {
      pushStream.respondWithFile('./dist/main.js')
    })

    // Respond with HTML
    stream.respondWithFile('./dist/index.html')
  }
})
```

The browser receives bundled pushes along with the HTML, eliminating round-trips. However, server push can waste bandwidth if resources are already cached, so use carefully.

**Resource Hints**: Guide browser resource loading:

```html
<!-- DNS prefetch: Resolve domain early -->
<link rel="dns-prefetch" href="https://api.example.com">

<!-- Preconnect: Resolve DNS + establish connection -->
<link rel="preconnect" href="https://cdn.example.com">

<!-- Prefetch: Low-priority fetch during idle -->
<link rel="prefetch" href="/dashboard-chunk.js">

<!-- Preload: High-priority fetch immediately -->
<link rel="preload" as="script" href="/main.js">
```

Each hint serves different use cases:
- **dns-prefetch**: External API domains
- **preconnect**: CDNs or external resources definitely needed
- **prefetch**: Future navigations (low priority)
- **preload**: Current page critical resources (high priority)

**Cache Strategies**: Leverage browser caching:

```js
// Express server
app.use('/assets', express.static('dist/assets', {
  maxAge: '1y',
  immutable: true
}))

// Sets headers
Cache-Control: public, max-age=31536000, immutable
```

Content-hashed filenames enable infinite caching. First load downloads bundles, subsequent loads serve from cache (0ms).

**Service Workers for Aggressive Caching**:

```js
// service-worker.js
const CACHE_NAME = 'app-v1'

self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME).then(cache => {
      return cache.addAll([
        '/',
        '/vendors-abc123.js',
        '/main-def456.js',
        '/styles-ghi789.css'
      ])
    })
  )
})

self.addEventListener('fetch', (event) => {
  event.respondWith(
    caches.match(event.request).then(response => {
      // Return cached response if available, otherwise fetch
      return response || fetch(event.request)
    })
  )
})
```

Service workers cache bundles locally, making repeat visits instant (no network requests).

**Bundle Loading Timeline Optimization**:

```
Unoptimized:
0ms   500ms   1000ms  1500ms  2000ms
|-----|-------|-------|-------|-------|
 HTML   Parse   Vendor DL     Main DL
        HTML    Parse  Exec    Parse Exec

Optimized (preload + cache):
0ms   500ms
|-----|
 HTML + Bundles (parallel DL)
        Parse + Exec (all cached next visit)
```

Combining preloading, caching, and prioritization collapses serial operations into parallel ones, dramatically improving loading performance.

**Measuring Impact**:

```js
// Measure bundle loading
performance.mark('bundle-start')

import('./heavy-bundle').then(() => {
  performance.mark('bundle-end')
  performance.measure('bundle-load', 'bundle-start', 'bundle-end')

  const measure = performance.getEntriesByName('bundle-load')[0]
  console.log('Bundle loaded in:', measure.duration, 'ms')
})
```

Track bundle loading times in production to identify slow bundles or regions, guiding optimization efforts.

Loading performance optimization is about coordination: ensuring critical resources load first, non-critical resources defer, and the browser maximally parallelizes work. Combined with bundle size optimization, these strategies can reduce TTI from 4-5 seconds to under 2 seconds, transforming user experience.

---

## See Also

- [[SSG Deep Dive]] - Static site bundling and asset generation
- [[SSR Deep Dive]] - Dual-bundle server/client configuration
- [[RSC Deep Dive]] - Three-bundle architecture and Flight protocol
- [[Code Splitting]] - Route and component-based splitting strategies
- [[Performance Optimization]] - Measuring and improving bundle performance
- [[Hydration]] - How bundles hydrate server-rendered HTML
