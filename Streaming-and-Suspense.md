# Streaming and Suspense - Deep Dive

A comprehensive technical exploration of streaming server rendering and React Suspense, from HTTP chunked encoding to selective hydration and production optimization strategies.

---

## Table of Contents

- [Streaming Fundamentals](#streaming-fundamentals)
- [Suspense Mechanics](#suspense-mechanics)
- [Streaming in SSR](#streaming-in-ssr)
- [RSC and Streaming](#rsc-and-streaming)
- [Chunk Boundaries and Optimization](#chunk-boundaries-and-optimization)
- [Error Handling During Streaming](#error-handling-during-streaming)
- [Performance Considerations](#performance-considerations)

---

## Streaming Fundamentals

Streaming fundamentally changes how servers deliver HTML to browsers by sending content incrementally as it becomes available rather than waiting for complete page generation before transmission. This approach leverages HTTP/1.1 chunked transfer encoding to send data in sequential chunks, allowing browsers to parse and display content progressively while the server continues generating remaining content.

Traditional server rendering follows a synchronous pattern: the server receives a request, fetches all required data, renders the complete component tree, serializes the entire HTML document, then sends the complete response. During this process, which might take 200-500ms, the browser waits with a blank screen. The user sees nothing until the full HTML arrives, creating poor perceived performance despite eventually fast rendering.

Streaming inverts this model. The server begins sending HTML immediatelytypically within 20-50msstarting with the document shell containing `<html>`, `<head>`, and opening `<body>` tags. As the server renders components and their data becomes available, it streams additional chunks of HTML. The browser receives these chunks sequentially, parsing and displaying content as each chunk arrives. Users see the page scaffold almost instantly, with content filling in progressively as it streams from the server.

The browser's HTML parser is designed for streaming. It doesn't wait for complete documents before rendering; it processes bytes as they arrive, building the DOM tree incrementally. When a chunk containing `<h1>My Page</h1>` arrives, the browser immediately parses and displays it. Subsequent chunks containing article content, sidebars, or comments append to the DOM as they arrive, creating a waterfall of content appearing on screen rather than a single flash from blank to complete.

HTTP chunked transfer encoding makes streaming possible. When a server sets `Transfer-Encoding: chunked`, it can send the response body in multiple chunks without knowing the total content length upfront. Each chunk has a size prefix, allowing the client to parse chunk boundaries:

```
HTTP/1.1 200 OK
Transfer-Encoding: chunked
Content-Type: text/html

1A
<html><head><title>
15
My Streaming Page
E
</title></head>
12
<body><h1>
C
Hello World
10
</h1><div>
...more chunks...
0
(empty chunk signals end)
```

The browser receives and processes each chunk independently. This protocol-level support for incremental transmission enables the streaming architecture.

Streaming delivers measurable performance improvements. Time To First Byte (TTFB) drops from 300ms to 50ms because the server sends the shell immediately without waiting for data fetching. First Contentful Paint (FCP) improves similarlyusers see content within 100-200ms instead of 300-500ms. Total page load time may not decrease (the server still does the same work), but perceived performance improves dramatically because users see progress immediately rather than waiting blindly.

The trade-off is complexity. Streaming requires careful coordination between server rendering, data fetching, and client hydration. Errors during streaming require special handling since HTTP headers have already been sent. But for user-facing applications where perceived performance matters, streaming is essential for modern React architectures.

## Suspense Mechanics

React Suspense provides the primitive that enables streaming by allowing components to "suspend" rendering while waiting for asynchronous operations, showing fallback content until the async work completes. Understanding Suspense's internal mechanics is critical for effective streaming architectures.

At its core, Suspense works through a clever exception-based mechanism. When a component attempts to read data that isn't ready yet (typically by calling `use()` on a pending Promise or reading from a Suspense-aware data source), that component throws the Promise as an exception. React's rendering engine catches this thrown Promise, stops rendering that component subtree, and instead renders the nearest parent `<Suspense>` boundary's fallback:

```jsx
function BlogPost({ postPromise }) {
  const post = use(postPromise) // If Promise is pending, throws it

  return (
    <article>
      <h1>{post.title}</h1>
      <div>{post.content}</div>
    </article>
  )
}

function Page() {
  const postPromise = fetchPost('my-slug')

  return (
    <Suspense fallback={<PostSkeleton />}>
      <BlogPost postPromise={postPromise} />
    </Suspense>
  )
}

// Rendering flow:
// 1. React tries to render <BlogPost>
// 2. BlogPost calls use(postPromise)
// 3. Promise is pending ’ throws Promise
// 4. React catches Promise, renders <PostSkeleton>
// 5. Promise resolves ’ React retries rendering <BlogPost>
// 6. Now use(postPromise) returns data ’ renders actual content
```

The thrown Promise acts as a signal to React that rendering cannot proceed yet. React attaches a `.then()` handler to the Promise that triggers a re-render when it resolves. This retry mechanism allows React to resume rendering the suspended component once data is available.

**Suspense Boundaries** define granularity of fallback rendering. Each `<Suspense>` boundary is independenta suspended component affects only its nearest parent Suspense boundary, not the entire tree:

```jsx
function Dashboard() {
  return (
    <div>
      <Header /> {/* Renders immediately */}

      <Suspense fallback={<Skeleton />}>
        <UserProfile /> {/* Suspends - shows Skeleton */}
      </Suspense>

      <Suspense fallback={<Skeleton />}>
        <ActivityFeed /> {/* Suspends independently - shows Skeleton */}
      </Suspense>

      <Footer /> {/* Renders immediately */}
    </div>
  )
}
```

If `UserProfile` suspends, only its Suspense boundary shows a fallback. `ActivityFeed` and `Footer` continue rendering independently. This isolation enables progressive rendering where different page sections load at their own pace.

**Nested Suspense Boundaries** create hierarchical fallback strategies:

```jsx
function BlogPost() {
  return (
    <article>
      <Suspense fallback={<PostSkeleton />}>
        <PostContent />

        {/* Nested boundary for comments */}
        <Suspense fallback={<CommentsSkeleton />}>
          <Comments />
        </Suspense>
      </Suspense>
    </article>
  )
}

// Rendering scenarios:
// 1. PostContent suspends: Shows PostSkeleton (includes CommentsSkeleton)
// 2. PostContent ready, Comments suspend: Shows PostContent + CommentsSkeleton
// 3. Both ready: Shows complete content
```

The outer boundary catches suspensions from both `PostContent` and `Comments`, while the inner boundary catches only `Comments`. This creates layered loading states where high-priority content can display while lower-priority sections continue loading.

**Error Boundaries** integrate with Suspense to handle failures:

```jsx
import { ErrorBoundary } from 'react-error-boundary'

function Page() {
  return (
    <ErrorBoundary fallback={<ErrorMessage />}>
      <Suspense fallback={<Loading />}>
        <AsyncContent />
      </Suspense>
    </ErrorBoundary>
  )
}

// If AsyncContent throws an error (not a Promise), ErrorBoundary catches it
// If AsyncContent throws a Promise, Suspense catches it
```

Errors (rejected Promises or thrown errors after suspension) propagate to Error Boundaries, while pending Promises propagate to Suspense boundaries. This separation ensures data loading failures show error UIs instead of stuck loading states.

**Suspense and Transitions** (React 18+) coordinate Suspense with user interactions:

```jsx
import { useTransition } from 'react'

function SearchPage() {
  const [query, setQuery] = useState('')
  const [isPending, startTransition] = useTransition()

  const handleSearch = (newQuery) => {
    startTransition(() => {
      setQuery(newQuery) // This might trigger Suspense
    })
  }

  return (
    <div>
      <input onChange={(e) => handleSearch(e.target.value)} />

      {isPending && <LoadingSpinner />}

      <Suspense fallback={<ResultsSkeleton />}>
        <SearchResults query={query} />
      </Suspense>
    </div>
  )
}
```

`startTransition` marks the state update as low-priority. If `SearchResults` suspends, React keeps showing the previous content plus a loading indicator (`isPending`) instead of immediately showing the Suspense fallback. This prevents jarring UI transitions where content disappears and is replaced by skeletons during navigation.

Suspense fundamentally changes React's rendering model from synchronous single-pass to asynchronous multi-pass with explicit fallback handling. This enables streaming architectures where rendering can progress incrementally as data becomes available.

## Streaming in SSR

Streaming Server-Side Rendering combines HTTP streaming with React Suspense to send HTML incrementally, dramatically improving Time To First Byte and perceived performance compared to traditional buffered SSR.

React 18 introduced `renderToPipeableStream()` (for Node.js) and `renderToReadableStream()` (for Web Streams API), replacing the legacy `renderToString()` which buffered the entire HTML in memory before sending. These streaming APIs integrate with Suspense boundaries to determine chunk boundaries:

```jsx
import { renderToPipeableStream } from 'react-dom/server'

function handleRequest(req, res) {
  const { pipe, abort } = renderToPipeableStream(<App />, {
    bootstrapScripts: ['/client.js'], // Scripts to load client bundle

    onShellReady() {
      // Shell ready - start streaming immediately
      res.statusCode = 200
      res.setHeader('Content-Type', 'text/html')
      pipe(res) // Begin streaming
    },

    onShellError(error) {
      // Error before shell completes - send error page
      res.statusCode = 500
      res.send('<h1>Server Error</h1>')
    },

    onAllReady() {
      // All content ready (streaming complete)
      // Useful for static rendering or crawlers
    },

    onError(error) {
      // Log errors during streaming
      console.error('Streaming error:', error)
    }
  })

  // Abort after timeout
  setTimeout(() => abort(), 10000)
}
```

**The Shell** consists of everything above the first Suspense boundary. React renders this synchronously and waits for it to complete before calling `onShellReady()`. The shell typically includes:

- Document structure (`<html>`, `<head>`, `<body>`)
- Critical CSS and meta tags
- Navigation and header
- Suspense fallbacks for async content

Once the shell is ready (typically 20-50ms), the server begins streaming. The browser receives and displays the shell immediately, showing the page structure with loading skeletons.

**Suspense Content** renders asynchronously and streams after the shell. When a Suspense boundary's content becomes ready, React generates HTML for it and injects it into the stream along with inline JavaScript to replace the fallback:

```html
<!-- Initial shell sent immediately -->
<div id="root">
  <header>My Site</header>
  <div id="suspense-1">
    <div class="skeleton">Loading...</div>
  </div>
</div>

<!-- Later, when async content ready, stream this: -->
<div hidden id="content-1">
  <article>
    <h1>Blog Post Title</h1>
    <p>Content here...</p>
  </article>
</div>
<script>
  // Replace fallback with real content
  document.getElementById('suspense-1').innerHTML =
    document.getElementById('content-1').innerHTML
</script>
```

This streaming injection allows the browser to incrementally update the DOM as content arrives from the server, creating the progressive rendering effect.

**Complete Example with Multiple Suspense Boundaries**:

```jsx
function App() {
  return (
    <html>
      <head>
        <title>My App</title>
        <link rel="stylesheet" href="/styles.css" />
      </head>
      <body>
        <Header /> {/* Part of shell - renders synchronously */}

        <main>
          {/* Each Suspense boundary streams independently */}
          <Suspense fallback={<PostSkeleton />}>
            <BlogPost id="123" />
          </Suspense>

          <Suspense fallback={<CommentsSkeleton />}>
            <Comments postId="123" />
          </Suspense>

          <Suspense fallback={<SidebarSkeleton />}>
            <Sidebar />
          </Suspense>
        </main>

        <Footer /> {/* Part of shell */}
      </body>
    </html>
  )
}

async function BlogPost({ id }) {
  const post = await fetchPost(id) // 200ms
  return <article>{post.content}</article>
}

async function Comments({ postId }) {
  const comments = await fetchComments(postId) // 300ms
  return <CommentsList comments={comments} />
}

async function Sidebar() {
  const data = await fetchSidebarData() // 150ms
  return <aside>{data.content}</aside>
}
```

**Streaming Timeline**:

```
0ms: Request arrives
20ms: Shell ready (Header, fallbacks, Footer)
      ’ Server sends shell, browser displays page structure

150ms: Sidebar data ready
       ’ Server streams Sidebar HTML + injection script
       ’ Browser replaces SidebarSkeleton with actual Sidebar

200ms: BlogPost data ready
       ’ Server streams BlogPost HTML + injection script
       ’ Browser replaces PostSkeleton with actual post

300ms: Comments data ready
       ’ Server streams Comments HTML + injection script
       ’ Browser replaces CommentsSkeleton with actual comments
```

Users see the shell at 20ms, then content fills in progressively. Compare this to traditional SSR:

```
Traditional SSR Timeline:
0ms: Request arrives
300ms: All data ready (must wait for slowest query)
      ’ Server sends complete HTML
      ’ Browser displays everything at once
```

Streaming SSR delivers content 280ms faster from the user's perspective (20ms vs 300ms for first content). Total time is similar, but perceived performance improves dramatically.

**Selective Hydration Integration**: Streaming SSR enables selective hydration where streamed Suspense boundaries hydrate independently as their HTML arrives:

```jsx
// Server streams BlogPost at 200ms
// Client receives HTML, immediately begins hydrating BlogPost
// Meanwhile, Comments still loading on server
// At 300ms, Comments stream arrives, client begins hydrating Comments
```

This progressive hydration means interactive components become usable as soon as their HTML arrives, not after all HTML completes. See [[Hydration#selective-hydration-react-18]] for details.

**Crawler Handling**: Search engine crawlers typically can't execute JavaScript to process streamed updates. Use `onAllReady()` for crawler-friendly rendering:

```jsx
const { pipe } = renderToPipeableStream(<App />, {
  onShellReady() {
    if (req.headers['user-agent'].includes('bot')) {
      // For bots, wait for complete content
      return
    }
    // For users, stream immediately
    pipe(res)
  },

  onAllReady() {
    if (req.headers['user-agent'].includes('bot')) {
      // Send complete HTML to crawlers
      pipe(res)
    }
  }
})
```

This ensures crawlers receive fully-rendered pages while users benefit from streaming.

Streaming SSR transforms SSR from a performance liability into a competitive advantage, delivering fast initial rendering while maintaining SSR's benefits of fresh data and SEO. The complexity is managing Suspense boundaries and handling streaming errors, but the performance gains justify the architectural investment.

## RSC and Streaming

React Server Components integrate deeply with streaming, serializing component output to the Flight protocol format and streaming it incrementally as components render and data resolves. This enables progressive rendering where client-side React reconstructs the UI as the server's output streams in.

Unlike traditional SSR which streams HTML, RSC streams a specialized data format describing the component tree structure, rendered content, and client component references. The client-side React runtime deserializes this stream, constructs the virtual DOM, and renders to actual DOM. This architecture enables server components to stream independently while client components hydrate selectively.

**Flight Protocol Streaming Format**: The Flight protocol uses a line-delimited JSON format where each line represents a chunk of the component tree:

```
M1:{"id":"./src/ClientButton.js","chunks":["client123"],"name":"default"}
S2:"pending"
J0:["$","div",null,{"children":[["$","h1",null,{"children":"Blog Post"}],["$","@1",null,{"postId":"123"}]]}]
S2:"resolved"
J2:{"title":"My Post","content":"..."}
```

Breaking down this format:

- `M1`: Module reference - tells client where to find `ClientButton` component
- `S2`: Suspense update - boundary 2's status changed
- `J0`: JSON chunk - serialized component tree structure
- `J2`: JSON data - resolved data for suspended boundary

The client deserializes each line as it arrives, progressively building the component tree. When a module reference arrives, the client loads that JavaScript bundle. When data chunks arrive, the client updates Suspense boundaries with resolved content.

**Streaming Server Components**:

```jsx
// Server Component with nested async components
async function BlogPage({ slug }) {
  const post = await db.posts.findOne({ where: { slug } })

  return (
    <article>
      <h1>{post.title}</h1>

      {/* These async components stream independently */}
      <Suspense fallback={<Skeleton />}>
        <AuthorBio authorId={post.authorId} />
      </Suspense>

      <Suspense fallback={<Skeleton />}>
        <RelatedPosts tags={post.tags} />
      </Suspense>

      {/* Client component reference */}
      <CommentForm postId={post.id} />
    </article>
  )
}

async function AuthorBio({ authorId }) {
  const author = await db.users.findOne({ where: { id: authorId } })
  return (
    <div>
      <img src={author.avatar} />
      <p>{author.bio}</p>
    </div>
  )
}

async function RelatedPosts({ tags }) {
  const posts = await db.posts.findMany({
    where: { tags: { some: { name: { in: tags } } } }
  })
  return (
    <ul>
      {posts.map(post => (
        <li key={post.id}><a href={`/blog/${post.slug}`}>{post.title}</a></li>
      ))}
    </ul>
  )
}

'use client'
function CommentForm({ postId }) {
  // Client component for interactivity
  return <form>...</form>
}
```

**Streaming Timeline**:

```
1. Client requests /blog/my-post
2. Server begins rendering BlogPage
3. Server fetches post data (50ms)
4. Server streams initial payload:
   - Post title and structure
   - Suspense fallbacks for AuthorBio and RelatedPosts
   - Module reference for CommentForm

5. Client receives initial payload:
   - Displays title immediately
   - Shows skeleton for AuthorBio and RelatedPosts
   - Begins loading CommentForm bundle

6. Server resolves AuthorBio (100ms total):
   - Streams author data chunk
   - Updates Suspense boundary

7. Client receives author chunk:
   - Replaces skeleton with author content

8. Server resolves RelatedPosts (150ms total):
   - Streams related posts chunk

9. Client receives related posts:
   - Replaces skeleton with post links

10. Client finishes loading CommentForm bundle:
    - Hydrates form, becomes interactive
```

The entire process is streaming: the server doesn't wait for all data before sending anything, and the client progressively updates as chunks arrive. The user sees title at 50ms, author at 100ms, related posts at 150ms, with interactivity following as bundles load.

**Client-Side Streaming Reconstruction**: The client maintains a streaming parser that processes Flight chunks:

```jsx
// Conceptual client-side streaming parser
const parser = new FlightStreamParser()

fetch('/rsc/blog/my-post')
  .then(response => {
    const reader = response.body.getReader()

    async function read() {
      const { done, value } = await reader.read()

      if (done) {
        parser.complete()
        return
      }

      // Parse chunk and update React tree
      parser.processChunk(value)

      // Continue reading
      read()
    }

    read()
  })
```

As chunks arrive, the parser updates the React virtual DOM tree, triggering re-renders that update the UI progressively. This streaming reconstruction is what enables the progressive content display.

**Nested Async Components**: Unlike traditional SSR where data fetching must complete before rendering children, RSC allows arbitrarily nested async components that stream independently:

```jsx
async function Page() {
  return (
    <Layout>
      <Suspense fallback={<Skeleton />}>
        <AsyncSection1 />
      </Suspense>

      <Suspense fallback={<Skeleton />}>
        <AsyncSection2>
          <Suspense fallback={<Skeleton />}>
            <DeepAsyncContent />
          </Suspense>
        </AsyncSection2>
      </Suspense>
    </Layout>
  )
}
```

Each async component fetches data independently, and React streams each component's output as it becomes available. This creates a cascading loading pattern where outer components display while inner components continue loading.

**Streaming and Caching**: RSC payloads can be cached and streamed from cache:

```jsx
async function getCachedPost(slug) {
  'use cache'

  const post = await db.posts.findOne({ where: { slug } })
  return post
}

async function BlogPage({ slug }) {
  const post = await getCachedPost(slug) // May stream from cache

  return <article>{post.content}</article>
}
```

When the cache hits, the entire RSC payload streams from cache, enabling sub-50ms TTFB even for complex pages. This combines streaming's progressive rendering with caching's speed.

RSC streaming differs from SSR streaming primarily in what's being streamed (Flight protocol vs HTML) and when hydration occurs (only client components vs everything). But both share the goal of progressive content delivery, trading complete-then-send for stream-as-ready architectures that dramatically improve perceived performance.

## Chunk Boundaries and Optimization

Strategically placing Suspense boundaries determines where the streaming rendering chunks, directly impacting perceived performance, loading patterns, and user experience. Optimal chunk boundaries balance granularity with coordination overhead.

**Granularity Trade-offs**: Fine-grained boundaries create many small chunks that stream independently, while coarse-grained boundaries create fewer large chunks:

```jsx
// Fine-grained: Every section suspends independently
function Dashboard() {
  return (
    <div>
      <Suspense fallback={<Skeleton />}><UserProfile /></Suspense>
      <Suspense fallback={<Skeleton />}><RecentActivity /></Suspense>
      <Suspense fallback={<Skeleton />}><Stats /></Suspense>
      <Suspense fallback={<Skeleton />}><Notifications /></Suspense>
      <Suspense fallback={<Skeleton />}><Settings /></Suspense>
    </div>
  )
}

// Coarse-grained: Entire dashboard suspends together
function Dashboard() {
  return (
    <Suspense fallback={<DashboardSkeleton />}>
      <div>
        <UserProfile />
        <RecentActivity />
        <Stats />
        <Notifications />
        <Settings />
      </div>
    </Suspense>
  )
}
```

**Fine-grained benefits**:
- Fastest sections display immediately
- User sees progressive loading
- Perceived performance improves

**Fine-grained costs**:
- More streaming overhead (more HTML injection scripts)
- Layout shifts as sections pop in
- Potentially jarring UX if too many skeletons

**Coarse-grained benefits**:
- Single cohesive loading state
- No layout shifts
- Simpler mental model

**Coarse-grained costs**:
- Must wait for slowest section
- All-or-nothing display
- Poor perceived performance if any section is slow

**Optimal Strategy**: Boundary placement should reflect content priority and data fetching characteristics:

```jsx
function BlogPost() {
  return (
    <article>
      {/* Critical content - no suspension, part of shell */}
      <h1>{post.title}</h1>
      <div>{post.content}</div>

      {/* Below-fold - suspend together since user hasn't scrolled yet */}
      <Suspense fallback={<CommentsSkeleton />}>
        <div>
          <CommentsList postId={post.id} />
          <RelatedPosts tags={post.tags} />
        </div>
      </Suspense>

      {/* Very slow or optional content - separate boundary */}
      <Suspense fallback={<AdSkeleton />}>
        <AdBlock />
      </Suspense>
    </article>
  )
}
```

This strategy ensures critical above-the-fold content renders in the shell (fast TTFB), while below-the-fold content suspends together (preventing excessive skeletons), and slow/optional content suspends separately (avoiding blocking important content).

**Critical Content Prioritization**: Mark critical boundaries for priority rendering:

```jsx
import { Suspense } from 'react'

function Page() {
  return (
    <div>
      {/* High priority - user needs this immediately */}
      <Suspense fallback={<HeroSkeleton />} priority="high">
        <HeroSection />
      </Suspense>

      {/* Low priority - can wait */}
      <Suspense fallback={<FooterSkeleton />} priority="low">
        <Footer />
      </Suspense>
    </div>
  )
}
```

While React doesn't officially support priority props on Suspense yet, the pattern demonstrates the architectural thinking: communicate content importance to the framework so it can optimize rendering order.

**Loading UI Patterns**: Well-designed fallbacks improve perceived performance:

```jsx
// GOOD: Skeleton matches content layout
function PostSkeleton() {
  return (
    <div className="animate-pulse">
      <div className="h-8 w-3/4 bg-gray-200 mb-4" /> {/* Title */}
      <div className="h-4 w-1/4 bg-gray-200 mb-8" /> {/* Author */}
      <div className="space-y-3">
        <div className="h-4 bg-gray-200" /> {/* Content lines */}
        <div className="h-4 bg-gray-200" />
        <div className="h-4 w-5/6 bg-gray-200" />
      </div>
    </div>
  )
}

// BAD: Generic spinner
function BadFallback() {
  return <div className="spinner">Loading...</div>
}
```

Skeletons that match content layout prevent jarring layout shifts when content loads. The skeleton occupies the same space as the real content, so when the swap happens, nothing moves.

**Measuring Boundary Impact**: Use performance monitoring to evaluate boundary effectiveness:

```jsx
function MeasuredSuspense({ name, fallback, children }) {
  useEffect(() => {
    const start = performance.now()

    return () => {
      const duration = performance.now() - start
      analytics.track('suspense_boundary_resolved', {
        name,
        duration
      })
    }
  }, [name])

  return <Suspense fallback={fallback}>{children}</Suspense>
}

// Usage
<MeasuredSuspense name="comments" fallback={<Skeleton />}>
  <Comments />
</MeasuredSuspense>
```

Tracking how long each boundary takes to resolve helps identify slow sections that should be isolated or optimized.

**Avoid Over-Suspending**: Not everything needs a Suspense boundary:

```jsx
// WRONG: Suspending static content
function Page() {
  return (
    <Suspense fallback={<Skeleton />}>
      <Header /> {/* Static, doesn't need suspension */}
    </Suspense>
  )
}

// RIGHT: Only suspend async content
function Page() {
  return (
    <div>
      <Header /> {/* Renders immediately */}

      <Suspense fallback={<Skeleton />}>
        <AsyncContent /> {/* Actually suspends */}
      </Suspense>
    </div>
  )
}
```

Unnecessary Suspense boundaries add overhead without benefit. Reserve them for truly async operations.

Optimal chunk boundaries emerge from understanding your content's priority hierarchy, data fetching characteristics, and user behavior patterns. Iterate based on real-world performance data to find the right balance for your application.

## Error Handling During Streaming

Error handling in streaming architectures introduces unique challenges: once the server begins streaming and sends HTTP headers, it cannot change the status code or redirect. Errors occurring mid-stream require graceful degradation strategies that maintain partial page functionality.

**Pre-Shell Errors**: Errors before `onShellReady()` allow clean error responses:

```jsx
const { pipe } = renderToPipeableStream(<App />, {
  onShellReady() {
    res.statusCode = 200
    res.setHeader('Content-Type', 'text/html')
    pipe(res)
  },

  onShellError(error) {
    // Error during shell render - haven't sent headers yet
    console.error('Shell error:', error)

    res.statusCode = 500
    res.setHeader('Content-Type', 'text/html')
    res.send('<html><body><h1>Server Error</h1></body></html>')
  }
})
```

Shell errors typically indicate critical problems (database down, authentication failure, misconfigured app). Since headers haven't been sent, the server can return proper error pages with appropriate status codes.

**Post-Shell Errors**: Once streaming begins, errors must be handled in-stream:

```jsx
const { pipe } = renderToPipeableStream(<App />, {
  onError(error) {
    // Error during streaming (after headers sent)
    console.error('Streaming error:', error)

    // Can't change status code, but can log/alert
    alerting.notify('SSR streaming error', error)
  }
})
```

The `onError` callback fires for errors after streaming starts, but the server cannot change the response status (it's already 200). The browser received partial content and will continue displaying it. This creates a degraded state where some content shows while other sections failed to load.

**Error Boundaries** catch component-level errors and render fallbacks:

```jsx
import { ErrorBoundary } from 'react-error-boundary'

function App() {
  return (
    <div>
      <Header /> {/* Always works */}

      <ErrorBoundary fallback={<SectionError />}>
        <Suspense fallback={<Skeleton />}>
          <MainContent /> {/* Might throw error */}
        </Suspense>
      </ErrorBoundary>

      <Footer /> {/* Always works */}
    </div>
  )
}

function SectionError({ error }) {
  return (
    <div className="error-state">
      <h2>Unable to load this section</h2>
      <button onClick={() => window.location.reload()}>Retry</button>
    </div>
  )
}
```

When `MainContent` throws an error during rendering, the Error Boundary catches it and renders `SectionError` instead. The header and footer continue working normallyonly the failed section shows an error state. This isolation prevents single failures from crashing the entire page.

**Retry Strategies**: Implement retry logic for transient failures:

```jsx
function ErrorBoundaryWithRetry({ children }) {
  const [hasError, setHasError] = useState(false)
  const [retryCount, setRetryCount] = useState(0)

  if (hasError && retryCount < 3) {
    // Automatic retry after delay
    setTimeout(() => {
      setHasError(false)
      setRetryCount(retryCount + 1)
    }, 2000)

    return <div>Retrying... ({retryCount}/3)</div>
  }

  if (hasError) {
    return <div>Failed after 3 attempts. <button onClick={() => setRetryCount(0)}>Try again</button></div>
  }

  return (
    <ErrorBoundary
      onError={() => setHasError(true)}
      fallback={<div>Error occurred</div>}
    >
      {children}
    </ErrorBoundary>
  )
}
```

This pattern automatically retries failed sections, useful for transient network errors or temporary database unavailability.

**Partial Success Handling**: Some operations may partially succeed:

```jsx
async function Dashboard() {
  try {
    const [profile, orders, recommendations] = await Promise.allSettled([
      fetchProfile(),
      fetchOrders(),
      fetchRecommendations()
    ])

    return (
      <div>
        {profile.status === 'fulfilled' ? (
          <ProfileSection data={profile.value} />
        ) : (
          <ProfileError error={profile.reason} />
        )}

        {orders.status === 'fulfilled' ? (
          <OrdersSection data={orders.value} />
        ) : (
          <OrdersError error={orders.reason} />
        )}

        {recommendations.status === 'fulfilled' ? (
          <RecsSection data={recommendations.value} />
        ) : (
          <RecsError error={recommendations.reason} />
        )}
      </div>
    )
  } catch (error) {
    // This only fires if the Promise.allSettled itself fails (rare)
    throw error
  }
}
```

Using `Promise.allSettled()` allows some sections to succeed while others fail, rendering partial content rather than failing entirely. This graceful degradation provides better UX than all-or-nothing loading.

**Client-Side Error Recovery**: Client-side errors during hydration require special handling:

```jsx
function App() {
  return (
    <ErrorBoundary
      fallback={<GlobalError />}
      onError={(error, errorInfo) => {
        // Log to error tracking service
        errorTracker.capture(error, { extra: errorInfo })

        // Optionally reload page if critical
        if (error.message.includes('ChunkLoadError')) {
          window.location.reload()
        }
      }}
    >
      <Suspense fallback={<Loading />}>
        <MainApp />
      </Suspense>
    </ErrorBoundary>
  )
}
```

Chunk load errors (failed JavaScript downloads) often resolve on page reload. Automatically reloading on these errors provides better UX than showing error screens.

Error handling in streaming requires layered strategies: prevent critical errors before streaming starts, isolate failures with Error Boundaries during streaming, implement retry logic for transient issues, and degrade gracefully by rendering partial success states. The goal is resiliencekeep showing as much content as possible even when parts fail.

## Performance Considerations

Streaming and Suspense introduce performance trade-offs that require careful measurement and optimization to ensure improvements in perceived performance translate to actual better user experiences.

**TTFB Improvements**: Streaming's primary benefit is reducing Time To First Byte by sending the shell immediately:

```
Traditional SSR:
TTFB = Data Fetching + Rendering + Serialization
     = 150ms + 80ms + 20ms = 250ms

Streaming SSR:
TTFB = Shell Rendering
     = 20ms

Improvement: 230ms faster TTFB
```

However, this improvement only matters if the shell contains meaningful content. An empty shell (just `<html><head><body>`) doesn't improve perceived performanceusers still see a blank screen. The shell must include visible structure:

```jsx
// GOOD: Meaningful shell
function App() {
  return (
    <html>
      <head><title>My App</title></head>
      <body>
        <header>
          <nav>
            <a href="/">Home</a>
            <a href="/about">About</a>
          </nav>
        </header>

        <main>
          <Suspense fallback={<ContentSkeleton />}>
            <AsyncContent />
          </Suspense>
        </main>

        <footer>© 2025 My App</footer>
      </body>
    </html>
  )
}

// BAD: Empty shell
function App() {
  return (
    <Suspense fallback={<FullPageSkeleton />}>
      <EntireApp />
    </Suspense>
  )
}
```

The good example's shell includes header and footer, providing immediate visual context. The bad example suspends everything, so the fast TTFB sends an empty pageno better than slow traditional SSR.

**LCP Impact**: Largest Contentful Paint depends on when the largest content element appears:

```
Scenario 1: Hero image in shell
LCP = TTFB + Image Load Time = 20ms + 300ms = 320ms

Scenario 2: Hero image suspended
LCP = Data Fetch Time + Image Load Time = 200ms + 300ms = 500ms
```

If critical above-the-fold content suspends, LCP worsens despite fast TTFB. Optimize by including critical content in the shell or loading it as fast as possible:

```jsx
function Homepage() {
  return (
    <div>
      {/* Critical hero - don't suspend, inline data */}
      <Hero data={INLINE_HERO_DATA} />

      {/* Below-fold - fine to suspend */}
      <Suspense fallback={<ArticlesSkeleton />}>
        <RecentArticles />
      </Suspense>
    </div>
  )
}
```

**Measuring Streaming Performance**: Use Server-Timing headers to measure chunk timing:

```jsx
const { pipe } = renderToPipeableStream(<App />, {
  onShellReady() {
    const shellTime = Date.now() - startTime

    res.setHeader('Server-Timing', `shell;dur=${shellTime}`)
    pipe(res)
  },

  onAllReady() {
    const totalTime = Date.now() - startTime

    // Can't modify headers after streaming starts
    // Log for internal monitoring
    console.log('Total render time:', totalTime)
  }
})
```

The Server-Timing header exposes shell render time in browser DevTools, allowing developers to see how fast the initial response streams.

**Client-Side Performance**: Streaming increases client-side work since the browser must process multiple chunks:

```jsx
// Many small chunks create overhead
<Suspense fallback={<S1 />}><A /></Suspense>
<Suspense fallback={<S2 />}><B /></Suspense>
<Suspense fallback={<S3 />}><C /></Suspense>
<Suspense fallback={<S4 />}><D /></Suspense>
// Each chunk: Parse HTML ’ Execute script ’ Update DOM ’ Repaint

// One large chunk is more efficient but slower to first content
<Suspense fallback={<Skeleton />}>
  <div>
    <A /><B /><C /><D />
  </div>
</Suspense>
```

Balance chunk granularity against processing overhead. Too many chunks create excessive DOM updates and repaints. Too few chunks delay content display. Profile with Chrome DevTools Performance tab to find the sweet spot.

**When Streaming Hurts**: Streaming adds overhead that can harm performance in some scenarios:

1. **Very Fast Data Fetching**: If all data loads in 50ms, traditional SSR (70ms TTFB) beats streaming (20ms TTFB + 30ms chunk + overhead). Streaming's benefit emerges when data fetching varies widely (50ms for some, 500ms for others).

2. **Small Pages**: For simple pages with minimal content, streaming overhead exceeds benefits. Traditional SSR is simpler and faster.

3. **High Server Load**: Streaming keeps connections open longer, consuming server resources. Under extreme load, buffered SSR that completes and closes connections quickly may be more efficient.

**Performance Budget Example**:

```
Goal: LCP < 2.5s, TTFB < 600ms

Strategy:
1. Shell TTFB: < 100ms (minimize shell complexity)
2. Critical content (hero, title): Stream within 200ms
3. Below-fold content: Stream within 1000ms
4. Tertiary content (comments, ads): Stream within 2000ms

Implementation:
- Include header/nav in shell (renders synchronously)
- Prioritize above-the-fold Suspense boundaries
- Lazy load below-fold sections
- Defer non-critical content with low-priority Suspense
```

Streaming and Suspense are powerful tools for improving perceived performance, but they require careful implementation to avoid introducing new performance problems. Measure actual user metrics (TTFB, FCP, LCP, TTI) before and after implementing streaming to validate improvements.

---

## See Also

- [[SSR Deep Dive]] - Streaming SSR implementation details
- [[RSC Deep Dive]] - Server Component streaming via Flight protocol
- [[Hydration]] - Selective hydration with streaming SSR
- [[Data Fetching]] - How data fetching integrates with Suspense
- [[Performance Optimization]] - Measuring and optimizing streaming performance
