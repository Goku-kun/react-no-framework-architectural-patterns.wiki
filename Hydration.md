# Hydration - Deep Dive

A comprehensive technical exploration of hydration in React applications, from fundamental concepts to selective hydration strategies and cross-pattern implementation.

---

## Table of Contents

- [What is Hydration](#what-is-hydration)
- [Hydration Process Internals](#hydration-process-internals)
- [Hydration Mismatches](#hydration-mismatches)
- [Selective Hydration (React 18+)](#selective-hydration-react-18)
- [Progressive Enhancement](#progressive-enhancement)
- [Hydration Across Patterns](#hydration-across-patterns)

---

## What is Hydration

Hydration is React's process of transforming server-rendered static HTML into a fully interactive client-side application by attaching event handlers, initializing component state, and establishing the React runtime on the client. The term captures the metaphor of "bringing dead markup to life" by infusing it with JavaScript-driven interactivity. Without hydration, server-rendered HTML would remain a static document incapable of responding to user input, making it functionally identical to plain HTML files from the pre-SPA era.

The fundamental problem hydration solves is the disconnect between server rendering and client interactivity. When you render a React application on the server using `renderToString()` or `renderToPipeableStream()`, React executes your component tree and produces HTML markup representing the initial UI state. This markup ships to the browser, which parses and displays it immediately, providing fast First Contentful Paint. However, this HTML contains no JavaScript logic; buttons don't respond to clicks, forms don't validate inputs, and interactive components remain inert. The browser has content but no behavior.

Hydration bridges this gap by downloading JavaScript bundles containing your React components, initializing the React runtime on the client, and "re-running" component code to establish the virtual DOM tree. Critically, React doesn't re-render the entire UI from scratch, which would cause visible flashing and loss of server-rendered content. Instead, hydration performs a reconciliation pass: React renders components in memory, producing a virtual DOM tree, then walks the existing server-rendered DOM comparing it to the virtual tree. When structure and content match, React assumes the existing DOM nodes are valid and simply attaches event listeners and internal React fiber data structures to those nodes. This process transforms dead HTML into a living React application.

The dehydration/rehydration terminology comes from the concept that server rendering "dehydrates" a React application into HTML (removing the JavaScript behavior but preserving structure), while client-side hydration "rehydrates" it by restoring the JavaScript layer. The server-rendered HTML acts as a serialization format for the component tree's initial state, allowing the client to skip the initial render work since the pixels already exist on screen.

Hydration is necessary in any architecture where rendering happens server-side (SSG, SSR) but interactivity is required client-side, which encompasses virtually all modern React applications. Pure client-side SPAs bypass hydration entirely since they start with empty HTML shells, while server-only applications rendering final HTML without JavaScript also skip hydration since no interactivity exists to restore. Between these extremes lies the vast majority of React applications, which render once on the server for performance and SEO, then hydrate on the client for interactivity.

## Hydration Process Internals

Understanding how React performs hydration requires examining the detailed mechanics of the reconciliation algorithm's hydration mode, which differs fundamentally from normal rendering in several critical ways.

When the client-side React application initializes, `hydrateRoot()` (React 18+) or `hydrate()` (legacy) starts the hydration process. React creates a root fiber node and begins traversing your component tree, calling component functions and executing hooks to build the virtual DOM representation. This phase is identical to normal rendering: components run, hooks initialize state, effects schedule, and the virtual tree takes shape in memory. The difference emerges when React reaches the commit phase where virtual DOM synchronizes with actual DOM.

During hydration's commit phase, instead of creating new DOM nodes, React attempts to match the virtual tree to existing server-rendered DOM nodes. React walks the virtual tree and the real DOM tree simultaneously in parallel traversals. For each virtual element, React compares its type and key to the corresponding DOM node. If they match, React assumes the subtree is valid and attaches internal fiber data structures to the existing nodes without modifying them. This attachment process establishes the connection between React's internal representations and actual DOM elements, enabling future updates to manipulate the DOM efficiently.

Event listeners are perhaps the most critical piece of the hydration puzzle. Server-rendered HTML contains no event handlers since HTML attributes like `onclick` can only reference global functions, not component-scoped handlers. React's approach is event delegation: rather than attaching listeners to individual DOM nodes, React attaches a single listener for each event type to the document root (or shadow root). During hydration, React records which components have which event handlers in its fiber data structures. When events bubble to the root listener, React's synthetic event system consults these internal mappings to determine which component handlers to invoke. This delegation approach means even before hydration completes, no events are truly "lost" they're captured and replayed after hydration finishes.

React 18 introduced important hydration improvements through the `hydrateRoot` API. Unlike legacy `hydrate()` which blocked the main thread until completion, `hydrateRoot` uses concurrent rendering features to prioritize hydration of components the user is actively interacting with. If a user clicks a button before hydration completes, React elevates that component's hydration priority, ensuring the button becomes interactive as quickly as possible. This prioritization creates a fundamentally better user experience where perceived interactivity improves even if overall hydration time remains unchanged.

Hydration markers in the generated HTML help React during the matching process. React's rendering APIs inject special data attributes like `data-reactroot` on the root element to signal that the HTML was server-rendered. These markers help React understand boundaries and validate assumptions during reconciliation. In streaming SSR with Suspense boundaries, additional markers indicate where content was suspended and later filled in, allowing React to correctly handle asynchronously loaded content during hydration.

The process can be visualized as:

```
1. Server renders: Component tree ’ HTML string
   <div id="root"><button>Click me</button></div>

2. Browser receives HTML and displays it (non-interactive)

3. Client downloads JavaScript bundles

4. React initializes and calls hydrateRoot():
   - Executes component functions to build virtual DOM
   - Walks virtual tree alongside real DOM tree
   - Matches virtual elements to DOM nodes by type/key
   - Attaches React fiber data to matched nodes
   - Registers event handlers in internal mappings
   - Sets up effects and lifecycle hooks

5. Hydration completes: UI becomes fully interactive
```

The entire process typically takes 50-300ms depending on component complexity and bundle size. During this window, the page appears interactive but isn't yet, creating the problematic "uncanny valley" where users might click buttons that don't respond. This motivates techniques like skeleton screens to visually indicate loading, or progressive hydration to make critical components interactive first.

Here's a code example demonstrating the hydration process:

```jsx
// Server-side rendering (SSG or SSR)
import { renderToString } from 'react-dom/server'

function App() {
  return (
    <div>
      <h1>Hello World</h1>
      <button onClick={() => alert('Clicked!')}>Click Me</button>
    </div>
  )
}

// Server generates HTML
const html = renderToString(<App />)
// Output: <div><h1>Hello World</h1><button>Click Me</button></div>

// Client-side hydration
import { hydrateRoot } from 'react-dom/client'

// This re-executes App() to build virtual DOM,
// matches it to existing HTML, and attaches event listeners
hydrateRoot(document.getElementById('root'), <App />)

// Now the button's onClick handler is active
```

The React fiber architecture tracks hydration state through internal flags. Each fiber node has a `hydrating` flag during the hydration pass, which affects how updates are processed. Hydration is essentially a special case of the reconciliation algorithm where React assumes the DOM is correct and avoids mutations unless mismatches occur.

## Hydration Mismatches

Hydration mismatches represent one of the most common and frustrating issues in server-rendered React applications, occurring when the server-rendered HTML structure differs from what React expects to render on the client, causing React to abort optimized hydration and perform a full client-side render.

The fundamental cause is simple: server and client must render identical output for hydration to succeed. When React walks the virtual tree during hydration and encounters a mismatch the virtual element type doesn't match the DOM node type, or attributes differ React assumes the server-rendered HTML is invalid. React logs warnings to the console, abandons the hydration process for that subtree, destroys the existing DOM nodes, and performs a full client-side render to replace them. This fallback ensures correctness but eliminates hydration's performance benefits and causes visible content flashing.

**Time and Date Issues** are the most common mismatch source. Components rendering timestamps, formatted dates, or time-relative strings ("2 hours ago") will always mismatch unless explicitly synchronized:

```jsx
// This WILL cause hydration mismatch
function ServerTimestamp() {
  return <div>Generated at: {new Date().toISOString()}</div>
}

// Server renders: "Generated at: 2025-11-09T10:30:00.000Z"
// Client hydrates: "Generated at: 2025-11-09T10:30:02.157Z"  Mismatch!
```

The server renders at build time (SSG) or request time (SSR), while the client hydrates milliseconds to seconds later. Even identical code produces different outputs because `new Date()` returns different values. The solution is suppressHydrationWarning or synchronizing time sources:

```jsx
// Solution 1: Suppress warning and re-render
function ServerTimestamp() {
  const [timestamp, setTimestamp] = useState(null)

  useEffect(() => {
    setTimestamp(new Date().toISOString())
  }, [])

  return (
    <div suppressHydrationWarning>
      Generated at: {timestamp || 'Loading...'}
    </div>
  )
}

// Solution 2: Pass server time as prop
function ServerTimestamp({ serverTime }) {
  return <div>Generated at: {serverTime}</div>
}
```

**Random Values and UUIDs** create similar issues. Calling `Math.random()` or generating UUIDs during render produces different values on server and client:

```jsx
// WRONG: Causes mismatch
function RandomAvatar() {
  const avatarId = Math.random().toString(36)
  return <img src={`/avatars/${avatarId}.png`} />
}

// RIGHT: Generate once, pass as prop or derive from stable seed
function RandomAvatar({ userId }) {
  const avatarId = hashCode(userId) % 100
  return <img src={`/avatars/${avatarId}.png`} />
}
```

**Browser-Only APIs** like `window`, `localStorage`, or `navigator` don't exist during server rendering. Attempting to access them directly causes server-side errors, but even guarded access can cause mismatches:

```jsx
// Causes mismatch: server sees fallback, client sees actual value
function UserPreference() {
  const theme = typeof window !== 'undefined'
    ? localStorage.getItem('theme')
    : 'light'
  return <div className={theme}>Content</div>
}

// Solution: Use useEffect to read after hydration
function UserPreference() {
  const [theme, setTheme] = useState('light')

  useEffect(() => {
    setTheme(localStorage.getItem('theme') || 'light')
  }, [])

  return <div className={theme}>Content</div>
}
```

**Browser Extensions** can modify DOM structure between server render and client hydration. Ad blockers, password managers, and accessibility extensions inject elements or modify attributes, causing React to find unexpected DOM nodes. This is largely unavoidable; solutions include targeted `suppressHydrationWarning` or designing components that tolerate DOM modifications.

**Conditional Rendering with User Agent** creates mismatches when server and client detection disagree:

```jsx
// WRONG: Different detection results
function MobileDetection() {
  const isMobile = /mobile/i.test(navigator.userAgent)
  return isMobile ? <MobileView /> : <DesktopView />
}
```

User agent strings can differ between server (from HTTP headers) and client (from `navigator.userAgent`), or developers might incorrectly assume server has access to `navigator`. The solution is CSS-based responsive design or explicit prop passing from server-detected values.

**Whitespace and Text Node Differences** can cause subtle mismatches:

```jsx
// Mismatch if server minifies HTML differently than client expects
function Article({ children }) {
  return (
    <article>
      {children}
    </article>
  )
}

// Server might render: <article>Text</article>
// Client expects: <article>\n  Text\n</article>
```

React's hydration algorithm is forgiving about whitespace in most cases, but aggressive HTML minification can introduce mismatches. The solution is consistent whitespace handling or avoiding minification that removes significant whitespace.

**Debugging Hydration Mismatches** requires systematic approaches:

1. **Check browser console** for React's hydration warnings, which identify the mismatching component:
   ```
   Warning: Text content did not match. Server: "2025-11-09" Client: "2025-11-10"
   ```

2. **Use React DevTools** to inspect component props and state during hydration. The Profiler can show which components re-render after hydration.

3. **Add logging** to `useEffect` to see when components re-render after hydration:
   ```jsx
   useEffect(() => {
     console.log('Component hydrated and effect ran')
   }, [])
   ```

4. **Disable JavaScript temporarily** to view pure server-rendered HTML. Compare this to the client-rendered version.

5. **Use browser DevTools** to examine the initial HTML response in the Network tab, then compare to the DOM after hydration.

React 18 improved mismatch error messages significantly, showing exactly which element mismatched and what the difference was:

```
Uncaught Error: Text content does not match server-rendered HTML.
Server: "125 likes"
Client: "143 likes"
```

These detailed messages make debugging far easier than React 17's vague warnings.

The performance impact of hydration mismatches is severe. A mismatch forces client-side rendering of the entire mismatched subtree, negating SSR/SSG performance benefits and causing visible layout shifts. For large component trees, this can add hundreds of milliseconds to TTI. Prevention through careful architecture (avoid time/random/browser APIs in render) is far better than debugging after deployment.

## Selective Hydration (React 18+)

React 18 introduced selective hydration, a fundamental rethinking of how hydration works that enables streaming SSR, prioritizes user interactions, and eliminates the monolithic hydration blocking that plagued React 17 and earlier.

Traditional hydration was all-or-nothing: React downloaded all JavaScript bundles, parsed and executed all component code, then hydrated the entire tree top-to-bottom in a single synchronous pass. During this process (often 200-500ms), the main thread was blocked, the UI appeared frozen, and user interactions were ignored or queued. Pages with large component trees created terrible UX where content appeared instantly but became interactive only after a long pause.

Selective hydration breaks this monolith into independent chunks using React Suspense boundaries. Components wrapped in `<Suspense>` boundaries hydrate independently and asynchronously, allowing the page to become progressively interactive. Critical above-the-fold content can hydrate immediately while below-the-fold sections hydrate lazily, or even not at all until scrolled into view.

The mechanism depends on streaming SSR integration. When using `renderToPipeableStream()` with Suspense boundaries, React sends the page shell immediately, then streams in suspended content as it resolves. Each Suspense boundary becomes a hydration boundary:

```jsx
import { Suspense, lazy } from 'react'

const Comments = lazy(() => import('./Comments'))
const Sidebar = lazy(() => import('./Sidebar'))

function BlogPost({ post }) {
  return (
    <article>
      <h1>{post.title}</h1>
      <div>{post.content}</div>

      {/* Comments will hydrate independently */}
      <Suspense fallback={<CommentsSkeleton />}>
        <Comments postId={post.id} />
      </Suspense>

      {/* Sidebar hydrates independently */}
      <Suspense fallback={<SidebarSkeleton />}>
        <Sidebar />
      </Suspense>
    </article>
  )
}
```

When this page hydrates:

1. React hydrates the article shell immediately (title, content) making it interactive
2. Comments and Sidebar boundaries remain non-interactive initially
3. As JavaScript for Comments loads, that boundary hydrates independently
4. Sidebar hydrates when its code loads, without blocking Comments

The waterfall is eliminated. Previously, Sidebar's hydration blocked on Comments' hydration completing. Now they hydrate in parallel, and page interactivity emerges progressively.

**User Interaction Priority** is selective hydration's killer feature. If a user clicks a button inside a Suspense boundary before it hydrates, React detects the interaction and immediately prioritizes that boundary's hydration. The result is perceived instant responsiveness even though hydration wasn't complete:

```jsx
function Page() {
  return (
    <main>
      {/* User clicks the Share button before hydration completes */}
      <Suspense fallback={<div>Loading...</div>}>
        <ShareButton /> {/* React prioritizes hydrating this */}
      </Suspense>

      <Suspense fallback={<div>Loading...</div>}>
        <HeavyComponent /> {/* This can wait */}
      </Suspense>
    </main>
  )
}
```

The browser's native event capturing detects the click, React records which boundary received interaction, and immediately elevates that boundary in the hydration queue. This creates the illusion that the button was already interactive, transforming UX even when total hydration time doesn't change.

Here's a complete example demonstrating selective hydration:

```jsx
// Server: Streaming SSR with Suspense
import { renderToPipeableStream } from 'react-dom/server'

function App() {
  return (
    <html>
      <body>
        <header>
          <h1>My Site</h1>
        </header>

        <main>
          <Suspense fallback={<Skeleton />}>
            <HeavyContent /> {/* Streams later */}
          </Suspense>

          <Suspense fallback={<Skeleton />}>
            <AnalyticsDashboard /> {/* Streams independently */}
          </Suspense>
        </main>
      </body>
    </html>
  )
}

const { pipe } = renderToPipeableStream(<App />, {
  bootstrapScripts: ['/client.js'],
  onShellReady() {
    // Shell (header) sends immediately
    response.setHeader('Content-Type', 'text/html')
    pipe(response)
  }
})

// Client: Selective hydration
import { hydrateRoot } from 'react-dom/client'

hydrateRoot(document, <App />)
// Header hydrates immediately
// HeavyContent and AnalyticsDashboard hydrate independently as they arrive
```

The performance benefits are dramatic. Consider a page with three sections:

```jsx
function Dashboard() {
  return (
    <>
      {/* Critical: Hydrates first (100ms) */}
      <Navigation />

      {/* Non-critical: Hydrates independently (50ms each) */}
      <Suspense fallback={<Skeleton />}>
        <Stats />
      </Suspense>

      <Suspense fallback={<Skeleton />}>
        <RecentActivity />
      </Suspense>

      <Suspense fallback={<Skeleton />}>
        <UserProfile />
      </Suspense>
    </>
  )
}
```

**Without selective hydration** (React 17):
- Total hydration time: 100 + 50 + 50 + 50 = 250ms
- TTI: 250ms (must wait for everything)
- User clicks Navigation at 50ms ’ ignored, must wait 200ms more

**With selective hydration** (React 18):
- Navigation TTI: 100ms (immediately interactive)
- Stats/Activity/Profile hydrate in parallel: 50ms each
- Total time unchanged, but perceived TTI: 100ms
- User clicks Navigation at 50ms ’ React prioritizes it, becomes interactive at 100ms

The total work is identical, but the user experience transforms. Navigation becomes interactive 150ms faster from the user's perspective.

**Implementation Requires Concurrent Features**: Selective hydration depends on React 18's concurrent renderer. You must use:

- `hydrateRoot()` not `hydrate()` on the client
- `renderToPipeableStream()` not `renderToString()` on the server
- React 18+ (concurrent features are not backportable)

The APIs explicitly enable concurrent features:

```jsx
// Server: Enable streaming
import { renderToPipeableStream } from 'react-dom/server'

const { pipe } = renderToPipeableStream(<App />, {
  onShellReady() {
    response.setHeader('Content-Type', 'text/html')
    pipe(response)
  }
})

// Client: Enable selective hydration
import { hydrateRoot } from 'react-dom/client'

hydrateRoot(document.getElementById('root'), <App />)
```

**Performance Considerations**: While selective hydration improves TTI perception, it doesn't reduce total JavaScript execution time. All components still hydrate eventually. The win is parallelization and prioritization. To truly reduce hydration cost, combine selective hydration with:

- Code splitting to reduce bundle sizes
- Lazy loading to defer non-critical components
- React Server Components to eliminate hydration entirely for server components

Selective hydration is a coordination improvement, not a performance silver bullet. But for large applications, the TTI and responsiveness improvements are transformative, making previously-unusable SSR experiences smooth and responsive.

## Progressive Enhancement

Progressive enhancement in the context of hydration refers to architecting applications so core functionality works without JavaScript, with interactivity layering on top as an enhancement rather than a requirement. This philosophy aligns naturally with server rendering but conflicts with React's traditional assumption that JavaScript is essential for functionality.

The traditional React mental model assumes hydration always succeeds: server renders HTML, client downloads JavaScript, hydration executes, page becomes interactive. But this assumption fails in several real-world scenarios: JavaScript fails to download (network errors), users disable JavaScript intentionally (privacy/security), or JavaScript execution times out (slow devices). In these cases, pages render but remain entirely non-functional, creating terrible UX where content is visible but unusable.

Progressive enhancement inverts this: design for the no-JavaScript case first, then enhance with JavaScript where needed. For React applications, this means leveraging native HTML capabilities for core flows while adding React interactivity as a bonus.

**Form Handling** exemplifies progressive enhancement. Traditional React forms depend on `onSubmit` handlers:

```jsx
// Not progressively enhanced: requires JavaScript
function CommentForm({ postId }) {
  const [text, setText] = useState('')

  const handleSubmit = async (e) => {
    e.preventDefault()
    await fetch(`/api/comments/${postId}`, {
      method: 'POST',
      body: JSON.stringify({ text })
    })
  }

  return (
    <form onSubmit={handleSubmit}>
      <textarea value={text} onChange={(e) => setText(e.target.value)} />
      <button type="submit">Submit</button>
    </form>
  )
}
```

If JavaScript fails, this form is completely broken. A progressively enhanced version uses native form submission:

```jsx
// Progressively enhanced: works without JavaScript
function CommentForm({ postId }) {
  return (
    <form method="POST" action={`/api/comments/${postId}`}>
      <textarea name="text" required />
      <button type="submit">Submit</button>
    </form>
  )
}
```

The form submits via native browser POST requests when JavaScript is unavailable. With JavaScript, you can intercept and enhance:

```jsx
function CommentForm({ postId }) {
  const formRef = useRef()

  const handleSubmit = async (e) => {
    e.preventDefault()
    const formData = new FormData(formRef.current)

    // Enhanced: AJAX submission
    await fetch(`/api/comments/${postId}`, {
      method: 'POST',
      body: formData
    })

    // Enhanced: show success message without page reload
    showToast('Comment posted!')
    formRef.current.reset()
  }

  return (
    <form
      ref={formRef}
      method="POST"
      action={`/api/comments/${postId}`}
      onSubmit={handleSubmit}
    >
      <textarea name="text" required />
      <button type="submit">Submit</button>
    </form>
  )
}
```

Without JavaScript: Native form POST works, page reloads after submission.
With JavaScript: AJAX submission works, no page reload, instant feedback.

**Navigation** similarly benefits from progressive enhancement. Client-side routing enhances native links:

```jsx
// Works without JavaScript, enhanced with JavaScript
function Navigation() {
  return (
    <nav>
      <a href="/about">About</a> {/* Native navigation works */}
      <a href="/contact">Contact</a>
    </nav>
  )
}

// JavaScript enhances with smooth transitions
function EnhancedNavigation() {
  const navigate = useNavigate() // from router library

  const handleClick = (e, href) => {
    e.preventDefault()
    navigate(href) // Enhanced: no page reload
  }

  return (
    <nav>
      <a href="/about" onClick={(e) => handleClick(e, '/about')}>About</a>
      <a href="/contact" onClick={(e) => handleClick(e, '/contact')}>Contact</a>
    </nav>
  )
}
```

Without JavaScript: Links work via full page navigations.
With JavaScript: Client-side routing provides instant transitions.

**Islands Architecture** takes progressive enhancement further by isolating interactive components as "islands" in a sea of static HTML. Astro and Fresh popularized this approach, but React Server Components enable similar patterns. Most of your application renders as non-interactive server components, with small client component islands for interactivity:

```jsx
// Server Component (no JavaScript shipped)
async function BlogPost({ id }) {
  const post = await db.query('SELECT * FROM posts WHERE id = ?', id)

  return (
    <article>
      <h1>{post.title}</h1>
      <div>{post.content}</div>

      {/* Client island for interactivity */}
      <LikeButton postId={post.id} initialLikes={post.likes} />
    </article>
  )
}

// Client Component (ships JavaScript, hydrates)
'use client'
function LikeButton({ postId, initialLikes }) {
  const [likes, setLikes] = useState(initialLikes)
  const [liked, setLiked] = useState(false)

  const handleLike = async () => {
    setLiked(true)
    setLikes(likes + 1)
    await fetch(`/api/posts/${postId}/like`, { method: 'POST' })
  }

  return (
    <button onClick={handleLike} disabled={liked}>
      {liked ? 'Liked!' : 'Like'} ({likes})
    </button>
  )
}
```

The article content works perfectly without JavaScript. Only the Like button requires hydration, minimizing JavaScript payloads and expanding the no-JavaScript functionality.

**Server Actions** (React 19/Next.js) enable progressive form enhancement automatically:

```jsx
async function createComment(formData) {
  'use server'
  const text = formData.get('text')
  await db.insert('comments', { text })
}

function CommentForm() {
  return (
    <form action={createComment}>
      <textarea name="text" required />
      <button type="submit">Submit</button>
    </form>
  )
}
```

Without JavaScript: Form POSTs to server, action executes, page reloads.
With JavaScript: Framework intercepts, calls server action, updates UI without reload.

This automatic progressive enhancement is a key advantage of server actions over traditional React forms.

**Resumability** (pioneered by Qwik) goes beyond progressive enhancement by eliminating hydration entirely. Instead of re-executing components on the client, resumability serializes event listeners and state alongside HTML, allowing the client to "resume" where the server left off without re-running code:

```jsx
// Qwik example (not React, but illustrative)
export default component$(() => {
  const count = useSignal(0)

  return (
    <button onClick$={() => count.value++}>
      Clicked {count.value} times
    </button>
  )
})

// Server renders:
// <button on:click="/chunk-abc123.js#handler">Clicked 0 times</button>

// Client: Lazy loads chunk only when button clicked, no hydration
```

The event handler doesn't execute until needed, and there's no hydration step. The client "resumes" interactivity instantly. React doesn't support resumability natively, but the concept represents the ultimate progressive enhancement goal: zero-cost interactivity without hydration overhead.

Progressive enhancement trades some developer ergonomics (native forms are less flexible than React-controlled forms) for resilience and performance. For content-heavy sites where core reading/browsing functionality must work universally, this trade-off is worthwhile. Applications can achieve 90% functionality with 10% JavaScript by carefully choosing what requires client-side code.

## Hydration Across Patterns

Hydration mechanics vary significantly across SSG, SSR, and RSC patterns, with each architecture presenting unique challenges and optimization opportunities that shape how developers approach client-side interactivity.

**SSG Hydration** occurs after the browser downloads pre-built HTML files from a CDN. The HTML contains the complete rendered application state from build time, and hydration re-initializes React to make it interactive. The key characteristic is timing: hydration always happens significantly after the HTML was generated. A page built at midnight hydrates at 3 PM the next day when a user visits. This time gap creates data staleness issues.

During SSG hydration, any data fetched client-side may differ from build-time data embedded in HTML. A blog post's like count embedded during build (125 likes) might be stale by hydration time (now 143 likes). Handling this requires either accepting staleness or fetching fresh data after hydration:

```jsx
function BlogPost({ post, initialLikes }) {
  const [likes, setLikes] = useState(initialLikes) // From build time

  useEffect(() => {
    // Fetch fresh count after hydration
    fetch(`/api/posts/${post.id}/likes`)
      .then(r => r.json())
      .then(data => setLikes(data.likes))
  }, [post.id])

  return (
    <article>
      <h1>{post.title}</h1>
      <div>{post.content}</div>
      <div>
        {likes} likes
        {likes !== initialLikes && ' (updated)'}
      </div>
    </article>
  )
}
```

SSG hydration is typically fast because HTML and JavaScript bundles cache aggressively on CDNs. The entire hydration process might take 100-200ms in production. First load is slower (cold cache), but subsequent visits are near-instant as all assets load from cache. This makes SSG ideal for public content where hydration speed matters.

The challenge is coordinating stale HTML data with fresh client data. Strategies include:

1. **Accept staleness**: Display build-time data, don't update
2. **Progressive freshness**: Show stale data, update after hydration
3. **Hybrid**: Render static content as SSG, fetch dynamic data client-side
4. **ISR**: Rebuild pages periodically to reduce staleness

**SSR Hydration** occurs immediately after the server streams HTML in response to a request. Unlike SSG, server rendering and client hydration happen in the same user session, typically seconds apart. This tight coupling eliminates staleness issues: the data fetched server-side and embedded in HTML is still current when hydration occurs.

However, SSR introduces streaming complexity. When using `renderToPipeableStream()` with Suspense, the server sends HTML in multiple chunks. The initial shell hydrates first, then suspended sections hydrate as their HTML arrives:

```jsx
// Server streams in chunks
function Dashboard() {
  return (
    <>
      <Header /> {/* Hydrates immediately from initial HTML */}

      <Suspense fallback={<Skeleton />}>
        <Analytics /> {/* HTML streams later, hydrates when arrives */}
      </Suspense>

      <Suspense fallback={<Skeleton />}>
        <UserActivity /> {/* Streams and hydrates independently */}
      </Suspense>
    </>
  )
}
```

The client must coordinate hydration across these asynchronously-arriving chunks:

1. Initial HTML arrives with `<Header>` and skeleton fallbacks
2. Client hydrates `<Header>` immediately
3. `<Analytics>` HTML streams in, replaces its skeleton
4. Client hydrates `<Analytics>` independently
5. `<UserActivity>` HTML streams in, replaces its skeleton
6. Client hydrates `<UserActivity>` independently

React 18 handles this coordination automatically, but developers must ensure Suspense boundaries align with actual async operations to avoid hydration stalling. Misplaced boundaries can cause content to wait unnecessarily or lose selective hydration benefits.

SSR hydration performance depends heavily on TTFB and JavaScript bundle size. Slow server rendering delays the HTML that hydration needs, while large bundles delay hydration starting. The critical path is:

```
TTFB ’ HTML Download ’ JS Download ’ JS Parse ’ Hydration ’ TTI
```

Optimizing each step is critical:
- **Reduce TTFB**: Cache data, optimize queries, use edge rendering
- **Stream HTML**: Send shell fast, stream content
- **Reduce bundle size**: Code split, tree shake, lazy load
- **Selective hydration**: Use Suspense boundaries

**RSC Hydration** fundamentally differs because server components never hydrate. Only client components marked with `'use client'` undergo hydration, dramatically reducing the total code that must execute on the client. A page might render 100 components but hydrate only 5, slashing bundle sizes and hydration time.

The RSC payload (Flight format) contains rendered server component output and references to client components. During hydration, React deserializes this payload, reconstructs the tree structure, and hydrates only client component boundaries:

```jsx
// Server Component (no hydration, no client JavaScript)
async function BlogPost({ id }) {
  const post = await db.query('SELECT * FROM posts WHERE id = ?', id)
  const comments = await db.query('SELECT * FROM comments WHERE post_id = ?', id)

  return (
    <article>
      <h1>{post.title}</h1>
      <div>{post.content}</div>

      {/* Server-rendered list, no hydration */}
      <ul>
        {comments.map(comment => (
          <li key={comment.id}>{comment.text}</li>
        ))}
      </ul>

      {/* Only this client component hydrates */}
      <CommentForm postId={id} />
    </article>
  )
}

// Client Component (hydrates)
'use client'
function CommentForm({ postId }) {
  const [text, setText] = useState('')

  const handleSubmit = async (e) => {
    e.preventDefault()
    await fetch(`/api/comments/${postId}`, {
      method: 'POST',
      body: JSON.stringify({ text })
    })
    setText('')
  }

  return (
    <form onSubmit={handleSubmit}>
      <textarea value={text} onChange={(e) => setText(e.target.value)} />
      <button>Submit</button>
    </form>
  )
}
```

The `BlogPost` component, database queries, and comment list rendering all happen server-side. None of this code ships to the client. The client receives:

1. **RSC payload**: Serialized server component output (title, content, comment list)
2. **Client bundle**: JavaScript for `CommentForm` only

During hydration:

1. Client deserializes RSC payload
2. Reconstructs article structure (no code execution)
3. Hydrates `<CommentForm>` (downloads and executes its bundle)
4. Page becomes interactive

The hydration time is proportional only to client component count, not total component count. This creates exceptional performance: TTI decreases because less JavaScript executes, bundle sizes shrink because most components stay server-side, and hydration mismatches become less likely because fewer components undergo hydration.

**Comparison Summary**:

| Aspect | SSG | SSR | RSC |
|--------|-----|-----|-----|
| **Timing** | Hours/days after build | Seconds after request | Seconds after request |
| **Data freshness** | Stale (build-time) | Fresh (request-time) | Fresh (request-time) |
| **Hydration scope** | All components | All components | Client components only |
| **Bundle size** | Full application | Full application | Client components only |
| **TTI** | Fast (cached assets) | Moderate (TTFB + hydration) | Fast (minimal hydration) |
| **Complexity** | Simple | Moderate (streaming) | High (boundaries) |
| **Primary challenge** | Data staleness | TTFB and bundle size | Server/client boundaries |

**Choosing the Right Pattern**:

- **SSG**: Content sites, documentation, marketing pages where staleness is acceptable and performance is critical. Hydration is fast due to caching but data is old.

- **SSR**: Personalized apps, dashboards, authenticated experiences where data freshness matters. Hydration is slower than SSG but data is current.

- **RSC**: JavaScript-heavy apps where bundle size is a bottleneck. Hydration is minimal but architecture is complex.

Many applications combine patterns: SSG for marketing pages, SSR for dashboards, RSC for data-heavy views. Understanding how hydration differs across patterns enables choosing the right tool for each route or component.

---

## See Also

- [[SSG Deep Dive]] - Hydration in Static Site Generation context
- [[SSR Deep Dive]] - Streaming SSR and hydration integration
- [[RSC Deep Dive]] - How Server Components minimize hydration
- [[Streaming and Suspense]] - Selective hydration with Suspense boundaries
- [[Performance Optimization]] - Measuring and improving hydration performance
