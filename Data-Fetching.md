# Data Fetching - Deep Dive

A comprehensive technical exploration of data fetching patterns across React rendering architectures, from build-time to request-time to component-level fetching.

---

## Table of Contents

- [Data Fetching Fundamentals](#data-fetching-fundamentals)
- [SSG Data Fetching](#ssg-data-fetching)
- [SSR Data Fetching](#ssr-data-fetching)
- [RSC Data Fetching](#rsc-data-fetching)
- [The Waterfall Problem](#the-waterfall-problem)
- [Solving Waterfalls](#solving-waterfalls)
- [Caching Strategies](#caching-strategies)
- [Request Deduplication](#request-deduplication)

---

## Data Fetching Fundamentals

Data fetching in React applications operates across three fundamental dimensions: where fetching occurs (server vs client), when it occurs (build time vs request time vs render time), and how data serializes across network boundaries. Understanding these dimensions is essential for architecting performant applications regardless of rendering pattern.

The where question determines infrastructure requirements and performance characteristics. Server-side fetching accesses data sources with minimal latencya database query might take 5-10ms from an application server but 50-200ms from a browser due to network overhead and connection establishment. Server-side fetching also operates within your security boundary, allowing direct database access, internal API calls, and secret usage without exposing credentials to clients. Client-side fetching requires public APIs, authentication tokens in browsers, and accepts higher latency but enables personalization and real-time updates after initial page load.

The when question shapes data freshness and user experience. Build-time fetching (SSG) captures data snapshots frozen until the next build, enabling infinite caching but requiring strategies for staleness. Request-time fetching (SSR) provides fresh data per user but demands server infrastructure and adds latency to TTFB. Render-time fetching (client-side) delivers maximum freshness and enables progressive loading but creates loading states and waterfalls that degrade perceived performance.

Serialization concerns arise whenever data crosses boundariesserver to client, or build time to runtime. React can only serialize JSON-compatible data: strings, numbers, booleans, arrays, plain objects. Functions, class instances, Dates, Maps, Sets, and other complex types require explicit serialization strategies. Server-rendered HTML embeds serialized data as JSON in `<script>` tags or data attributes, which the client deserializes during hydration. Mismatched serialization between server and client causes hydration errors.

Error handling strategies vary by fetching location. Server-side errors can return proper HTTP status codes (404, 500) with error pages, while client-side errors require error boundaries and retry logic. Server-side fetching fails fastif data is unavailable, the server can't render the page. Client-side fetching degrades gracefullythe page renders while data loads, showing loading states or stale data until fresh data arrives. This difference in error behavior fundamentally shapes architecture decisions.

The architectural choices cascade from these fundamentals. SSG fetches at build time on servers, serializes to JSON embedded in HTML, and rehydrates on clients. SSR fetches at request time on servers, streams HTML with embedded data, and hydrates immediately. RSC fetches during rendering on servers, serializes through the Flight protocol, and requires no hydration for server components. Client-side rendering fetches after JavaScript loads, handles errors with boundaries, and updates reactively. Each pattern makes different trade-offs across the where/when/how dimensions.

## SSG Data Fetching

Static Site Generation fetches data at build time, embedding it directly into pre-rendered HTML files that serve from CDNs. This approach treats data fetching as a compilation step rather than a runtime concern, fundamentally changing how developers think about data architecture.

The build pipeline executes data fetching in Node.js during the build process, typically orchestrated by frameworks like Next.js, Gatsby, or custom build scripts. Each page that requires data imports fetching functions that execute once during build, loading data from various sources:

**File System Sources** represent the simplest SSG data pattern. Markdown files, JSON files, or YAML configurations stored in the repository become the CMS:

```jsx
// pages/blog/[slug].jsx
import fs from 'fs'
import path from 'path'
import matter from 'gray-matter'
import { marked } from 'marked'

export async function getStaticPaths() {
  const postsDirectory = path.join(process.cwd(), 'content/posts')
  const filenames = fs.readdirSync(postsDirectory)

  const paths = filenames.map(filename => ({
    params: { slug: filename.replace(/\.md$/, '') }
  }))

  return { paths, fallback: false }
}

export async function getStaticProps({ params }) {
  const filePath = path.join(process.cwd(), 'content/posts', `${params.slug}.md`)
  const fileContents = fs.readFileSync(filePath, 'utf8')

  const { data, content } = matter(fileContents)
  const html = marked(content)

  return {
    props: {
      frontmatter: data,
      content: html
    }
  }
}

export default function BlogPost({ frontmatter, content }) {
  return (
    <article>
      <h1>{frontmatter.title}</h1>
      <time>{frontmatter.date}</time>
      <div dangerouslySetInnerHTML={{ __html: content }} />
    </article>
  )
}
```

This pattern works excellently for blogs, documentation, and content sites where writers commit Markdown files. The build process reads all files, parses frontmatter, renders Markdown to HTML, and generates static pages. No database is needed, and content versions with git.

**CMS API Sources** enable non-technical content editing through headless CMS platforms like Contentful, Strapi, or Sanity:

```jsx
export async function getStaticProps({ params }) {
  const contentful = require('contentful')

  const client = contentful.createClient({
    space: process.env.CONTENTFUL_SPACE_ID,
    accessToken: process.env.CONTENTFUL_ACCESS_TOKEN
  })

  const entries = await client.getEntries({
    content_type: 'blogPost',
    'fields.slug': params.slug
  })

  const post = entries.items[0]

  return {
    props: {
      post: {
        title: post.fields.title,
        content: post.fields.content,
        publishedAt: post.fields.publishedAt
      }
    },
    revalidate: 3600 // ISR: regenerate every hour
  }
}
```

The build fetches content via CMS APIs, transforming responses into props that serialize into HTML. API credentials remain server-side, never exposing keys to browsers. The `revalidate` option enables Incremental Static Regeneration, automatically rebuilding pages periodically or on-demand.

**External API and Database Sources** allow SSG pages to fetch from any data source accessible during build:

```jsx
import { PrismaClient } from '@prisma/client'

export async function getStaticProps() {
  const prisma = new PrismaClient()

  const products = await prisma.product.findMany({
    where: { published: true },
    include: { category: true, reviews: true },
    orderBy: { popularity: 'desc' },
    take: 50
  })

  return {
    props: {
      products: JSON.parse(JSON.stringify(products)) // Serialize dates
    },
    revalidate: 600 // Rebuild every 10 minutes
  }
}
```

The build connects directly to databases, fetches data, and embeds it in HTML. This approach works for product catalogs, leaderboards, or any data that changes infrequently relative to traffic volume.

**Build-Time Performance Optimization** becomes critical as page counts grow. Parallel rendering prevents build time explosion:

```jsx
// build.js - Custom build script
import { Worker } from 'worker_threads'
import pLimit from 'p-limit'

async function buildPages(pages) {
  const limit = pLimit(8) // 8 parallel builds

  const builds = pages.map(page =>
    limit(() => buildPage(page))
  )

  await Promise.all(builds)
}

async function buildPage(page) {
  // Fetch data and render page
  const data = await fetchDataForPage(page)
  const html = await renderToString(<Page data={data} />)
  await fs.writeFile(`dist/${page.path}/index.html`, html)
}
```

This parallelization reduces build times from hours to minutes for large sites. Incremental builds regenerate only changed pages, further optimizing build performance.

**Caching Build Data** prevents redundant API calls across pages:

```jsx
const cache = new Map()

export async function getCachedPosts() {
  if (cache.has('posts')) {
    return cache.get('posts')
  }

  const posts = await fetchPostsFromCMS()
  cache.set('posts', posts)
  return posts
}

// Multiple pages can use cached data
export async function getStaticProps() {
  const posts = await getCachedPosts() // Hits cache after first call
  return { props: { posts } }
}
```

This optimization is crucial when many pages fetch the same shared data (navigation, categories, site metadata).

The primary challenge with SSG data fetching is managing staleness. Data embedded at build time ages until the next build. Solutions include frequent builds (via webhooks from CMS), Incremental Static Regeneration, or hybrid approaches where critical fresh data fetches client-side after page load. Understanding this staleness/performance trade-off is essential for successful SSG implementation.

## SSR Data Fetching

Server-Side Rendering fetches data on the server for every incoming request, providing fresh data at the cost of server resources and increased Time To First Byte. Unlike SSG's one-time build fetching, SSR data fetching executes per user, enabling personalization and real-time accuracy.

The request lifecycle determines when and how data fetching occurs. When a user navigates to an SSR page, the server receives the request, extracts parameters and cookies, fetches necessary data, renders React components with that data, and streams HTML to the client. This entire process happens synchronously in the request path, making data fetching latency directly impact TTFB.

**Request-Scoped Data Loading** uses framework-specific patterns to fetch data before rendering:

```jsx
// Next.js App Router
export default async function Page({ params }) {
  // This is a React Server Component
  const post = await db.query(
    'SELECT * FROM posts WHERE slug = ?',
    [params.slug]
  )

  const comments = await db.query(
    'SELECT * FROM comments WHERE post_id = ?',
    [post.id]
  )

  return (
    <article>
      <h1>{post.title}</h1>
      <div>{post.content}</div>

      <CommentList comments={comments} />
    </article>
  )
}
```

The component itself performs data fetching via async/await. Since this executes on the server per request, each user receives current data reflecting the database state at request time. Database credentials and connection pooling remain server-side, maintaining security.

**Parallel Data Fetching** prevents sequential waterfalls that multiply latency:

```jsx
// WRONG: Sequential fetching (300ms total)
async function getPageData(userId) {
  const user = await fetchUser(userId) // 100ms
  const posts = await fetchPosts(user.id) // 100ms
  const comments = await fetchComments(user.id) // 100ms
  return { user, posts, comments }
}

// RIGHT: Parallel fetching (100ms total)
async function getPageData(userId) {
  const [user, posts, comments] = await Promise.all([
    fetchUser(userId), // All three fetch in parallel
    fetchPosts(userId),
    fetchComments(userId)
  ])
  return { user, posts, comments }
}
```

Parallel fetching collapses multiple round-trips into a single latency window, critically important for reducing TTFB. The difference between 300ms and 100ms TTFB significantly impacts user experience.

**Request Context Access** enables authentication and personalization:

```jsx
// Next.js App Router with cookies
import { cookies } from 'next/headers'

export default async function Dashboard() {
  const cookieStore = cookies()
  const sessionToken = cookieStore.get('session')

  // Verify authentication
  const user = await verifySession(sessionToken)
  if (!user) {
    redirect('/login')
  }

  // Fetch user-specific data
  const [profile, orders, recommendations] = await Promise.all([
    fetchProfile(user.id),
    fetchOrders(user.id),
    fetchRecommendations(user.preferences)
  ])

  return (
    <div>
      <h1>Welcome, {profile.name}</h1>
      <OrderList orders={orders} />
      <Recommendations items={recommendations} />
    </div>
  )
}
```

The server accesses cookies, validates sessions, and fetches personalized data before rendering. This server-side authentication prevents exposing sensitive data to clients and eliminates client-side auth checks that create UX jank.

**Server-Side Caching** reduces database load and improves TTFB:

```jsx
import { unstable_cache } from 'next/cache'

const getCachedProducts = unstable_cache(
  async () => {
    return await db.query('SELECT * FROM products WHERE featured = true')
  },
  ['featured-products'],
  {
    revalidate: 60, // Cache for 60 seconds
    tags: ['products']
  }
)

export default async function Homepage() {
  const products = await getCachedProducts() // Cached on server

  return <ProductGrid products={products} />
}

// Invalidate cache on product updates
export async function updateProduct(id, data) {
  await db.update('products', id, data)
  revalidateTag('products') // Bust cache
}
```

Server-side caching sits between the application and database, serving cached responses for hot paths while allowing cache invalidation via tags. This dramatically reduces database load for frequently accessed pages.

**Streaming and Suspense Integration** allows sending partial HTML before all data loads:

```jsx
import { Suspense } from 'react'

export default function Dashboard() {
  return (
    <div>
      <Header /> {/* Renders immediately */}

      <Suspense fallback={<Skeleton />}>
        <SlowDataComponent /> {/* Fetches in parallel, streams later */}
      </Suspense>

      <Suspense fallback={<Skeleton />}>
        <AnotherSlowComponent />
      </Suspense>
    </div>
  )
}

async function SlowDataComponent() {
  const data = await fetchSlowData() // 500ms query
  return <div>{data.content}</div>
}
```

The server sends the shell (`<Header>` and fallbacks) immediately, then streams `SlowDataComponent` HTML as it resolves. This improves perceived performance by showing content progressively rather than waiting for all data before sending any HTML.

**Data Loading Patterns** vary by framework:

- **Next.js App Router**: Async Server Components fetch directly
- **Remix**: Loader functions fetch before rendering
- **SvelteKit**: Load functions fetch before page renders
- **Custom SSR**: Middleware or component-level fetching

All patterns share the goal of fetching data on the server before rendering, but the APIs differ. Understanding your framework's data loading mechanism is essential for effective SSR implementation.

The primary SSR data fetching challenge is balancing freshness with performance. Every request pays the data fetching latency cost, making optimization critical. Strategies include aggressive server-side caching, parallel fetching, database query optimization, and streaming to show partial content quickly while slow data loads.

## RSC Data Fetching

React Server Components fundamentally change data fetching by allowing components to fetch data directly on the server without explicit data loading functions, eliminating traditional SSR's loader patterns and enabling component-level data colocation.

Unlike SSR where data fetching happens before rendering via loaders, RSC components fetch data during rendering. A server component is an async function that can await promises directly in its body, fetching data as part of the component logic rather than in a separate pre-render phase:

```jsx
// Server Component - fetches during render
async function BlogPost({ slug }) {
  // Direct database query in component
  const post = await db.posts.findOne({ where: { slug } })

  if (!post) {
    notFound() // Return 404
  }

  return (
    <article>
      <h1>{post.title}</h1>
      <AuthorCard authorId={post.authorId} />
      <div>{post.content}</div>
      <CommentSection postId={post.id} />
    </article>
  )
}

// Nested Server Component - fetches independently
async function AuthorCard({ authorId }) {
  const author = await db.users.findOne({ where: { id: authorId } })

  return (
    <div>
      <img src={author.avatar} alt={author.name} />
      <span>{author.name}</span>
    </div>
  )
}

// Another nested Server Component
async function CommentSection({ postId }) {
  const comments = await db.comments.findMany({
    where: { postId },
    orderBy: { createdAt: 'desc' }
  })

  return (
    <ul>
      {comments.map(comment => (
        <li key={comment.id}>{comment.text}</li>
      ))}
    </ul>
  )
}
```

Each component fetches its own data independently. `BlogPost` fetches the post, `AuthorCard` fetches the author, `CommentSection` fetches comments. This colocation keeps data fetching logic next to the component that renders it, improving maintainability.

**Automatic Parallel Fetching** is RSC's killer feature. When React renders the tree, it encounters multiple async components and automatically fetches their data in parallel:

```jsx
async function Dashboard() {
  return (
    <div>
      {/* All three components fetch in parallel automatically */}
      <UserProfile userId={1} />
      <RecentOrders userId={1} />
      <Recommendations userId={1} />
    </div>
  )
}

async function UserProfile({ userId }) {
  const user = await db.users.findOne({ where: { id: userId } })
  return <div>{user.name}</div>
}

async function RecentOrders({ userId }) {
  const orders = await db.orders.findMany({
    where: { userId },
    limit: 5
  })
  return <OrderList orders={orders} />
}

async function Recommendations({ userId }) {
  const recs = await api.getRecommendations(userId)
  return <RecsList items={recs} />
}
```

React's rendering engine issues all three fetches concurrently without explicit `Promise.all()`. This automatic parallelization eliminates waterfall problems that plague traditional component architectures.

**Direct Database Access** is safe in server components since they never execute on clients:

```jsx
import { PrismaClient } from '@prisma/client'

const db = new PrismaClient()

async function Products() {
  // Direct SQL query - safe because this never runs on client
  const products = await db.$queryRaw`
    SELECT p.*, c.name as category_name
    FROM products p
    JOIN categories c ON p.category_id = c.id
    WHERE p.published = true
    ORDER BY p.popularity DESC
    LIMIT 20
  `

  return (
    <div>
      {products.map(product => (
        <ProductCard key={product.id} product={product} />
      ))}
    </div>
  )
}
```

Database clients, connection strings, and credentials remain server-side. The component code never bundles for the client, so there's no risk of exposing secrets. This dramatically simplifies architecture by eliminating API layers needed to protect databases in traditional React apps.

**Composition Patterns** enable powerful data fetching strategies:

```jsx
// Parent fetches core data
async function BlogLayout({ slug }) {
  const post = await db.posts.findOne({
    where: { slug },
    include: { author: true }
  })

  return (
    <article>
      <h1>{post.title}</h1>
      <Author author={post.author} /> {/* Pass fetched data */}

      {/* Child fetches independently */}
      <RelatedPosts tags={post.tags} />

      {/* Client component for interactivity */}
      <LikeButton postId={post.id} />
    </article>
  )
}

// Server component receives data as props
function Author({ author }) {
  return <div>{author.name} - {author.bio}</div>
}

// Server component fetches independently
async function RelatedPosts({ tags }) {
  const posts = await db.posts.findMany({
    where: { tags: { some: { name: { in: tags } } } },
    take: 5
  })

  return (
    <ul>
      {posts.map(post => (
        <li key={post.id}><a href={`/blog/${post.slug}`}>{post.title}</a></li>
      ))}
    </ul>
  )
}

// Client component receives data as props
'use client'
function LikeButton({ postId }) {
  const [liked, setLiked] = useState(false)

  return (
    <button onClick={() => setLiked(true)}>
      {liked ? 'Liked!' : 'Like'}
    </button>
  )
}
```

Data can flow top-down (parent fetches, passes props) or be fetched at the component level. Client components receive data as props but can't fetch directly (they're not async). This creates a natural separation where data fetching stays server-side while interactivity lives client-side.

**Request Memoization** prevents duplicate fetches:

```jsx
// Multiple components can call this without duplication
async function getUser(id) {
  'use cache' // Next.js 15+ - memoizes within request

  return await db.users.findOne({ where: { id } })
}

async function Header() {
  const user = await getUser(1) // First call - fetches
  return <div>{user.name}</div>
}

async function Sidebar() {
  const user = await getUser(1) // Second call - cached within request
  return <div>{user.email}</div>
}
```

The framework automatically deduplicates identical fetches within a single request, preventing N+1 query problems when multiple components need the same data.

**Server Actions** enable mutations with automatic revalidation:

```jsx
'use server'
async function createComment(formData) {
  const text = formData.get('text')
  const postId = formData.get('postId')

  await db.comments.create({
    data: { text, postId: parseInt(postId) }
  })

  revalidatePath(`/blog/${postId}`) // Refetch page data
}

// Client component using server action
'use client'
function CommentForm({ postId }) {
  return (
    <form action={createComment}>
      <input type="hidden" name="postId" value={postId} />
      <textarea name="text" required />
      <button type="submit">Post Comment</button>
    </form>
  )
}
```

Server actions execute on the server, perform mutations, and trigger data revalidation. The page automatically refetches affected data and updates the UI, creating a seamless mutation ’ refetch ’ rerender cycle.

RSC data fetching eliminates traditional loading states for initial render since data fetches before HTML streams to clients. Loading states appear only for client-side navigations or mutations. This architectural shift dramatically simplifies component code by removing the loading/error/data state machine from most components.

## The Waterfall Problem

The waterfall problem occurs when data fetching operations execute sequentially rather than in parallel, with each fetch waiting for the previous one to complete before starting. This cascading delay multiplies latency, transforming microseconds of individual operations into seconds of total loading time.

The issue emerges naturally from how component hierarchies and data dependencies interact. Consider a traditional React application rendering a user profile:

```jsx
function ProfilePage() {
  const [user, setUser] = useState(null)

  useEffect(() => {
    fetch(`/api/users/123`)
      .then(r => r.json())
      .then(setUser)
  }, [])

  if (!user) return <Loading />

  return (
    <div>
      <h1>{user.name}</h1>
      <Posts userId={user.id} /> {/* Can't render until user loads */}
    </div>
  )
}

function Posts({ userId }) {
  const [posts, setPosts] = useState(null)

  useEffect(() => {
    fetch(`/api/posts?userId=${userId}`)
      .then(r => r.json())
      .then(setPosts)
  }, [userId])

  if (!posts) return <Loading />

  return (
    <ul>
      {posts.map(post => (
        <li key={post.id}>
          <h2>{post.title}</h2>
          <Comments postId={post.id} /> {/* Can't render until posts load */}
        </li>
      ))}
    </ul>
  )
}

function Comments({ postId }) {
  const [comments, setComments] = useState(null)

  useEffect(() => {
    fetch(`/api/comments?postId=${postId}`)
      .then(r => r.json())
      .then(setComments)
  }, [postId])

  if (!comments) return <Loading />

  return <ul>{comments.map(c => <li key={c.id}>{c.text}</li>)}</ul>
}
```

The fetch sequence becomes:

```
1. ProfilePage renders ’ useEffect triggers ’ fetch /api/users/123 (200ms)
2. User data arrives ’ Posts renders ’ useEffect triggers ’ fetch /api/posts?userId=123 (150ms)
3. Posts data arrives ’ Comments render ’ useEffect triggers ’ fetch /api/comments?postId=1 (100ms)

Total time: 200 + 150 + 100 = 450ms
```

Each component waits for its parent's data before fetching its own data. The 450ms total is purely sequential latencyno computation is happening during these waits, just network round-trips. If these fetches could happen in parallel, total time would be the maximum individual latency (200ms), not the sum.

**Why Waterfalls Happen**:

1. **Component Hierarchy Dependencies**: Child components need parent data as props, forcing sequential rendering
2. **Sequential Effects**: `useEffect` only runs after render completes, preventing prefetching
3. **Render-Then-Fetch Pattern**: Components must render before triggering fetches, adding render time to network time
4. **Framework Limitations**: Client-side React has no way to "see" future data needs before rendering

**Visual Waterfall Diagram**:

```
Timeline:
0ms     200ms        350ms         450ms
|--------|-----------|-------------|
  User     Posts       Comments
  Fetch    Fetch       Fetch
           ‘ waits     ‘ waits
           for user    for posts

Ideal Parallel Execution:
0ms     200ms
|--------|
  All fetches complete in parallel
```

The waterfall transforms a 200ms theoretical loading time into 450ms actual, more than doubling perceived latency. For deeper component trees or slower networks, waterfalls can create 2-5 second loading experiences where data arrives in visible waves, frustrating users.

**SSR Doesn't Automatically Solve Waterfalls**: Even with SSR, waterfalls can occur if data fetching happens inside components:

```jsx
// SSR with sequential fetching
async function ProfilePage({ userId }) {
  const user = await fetchUser(userId) // 200ms

  return (
    <div>
      <h1>{user.name}</h1>
      <Posts userId={user.id} /> {/* Now this component fetches */}
    </div>
  )
}

async function Posts({ userId }) {
  const posts = await fetchPosts(userId) // 150ms - waits for ProfilePage to fetch first

  return <ul>{posts.map(post => <li key={post.id}>{post.title}</li>)}</ul>
}
```

The waterfall still exists because `Posts` can't fetch until `ProfilePage` finishes rendering. The solution requires architectural changes, not just SSR.

## Solving Waterfalls

Eliminating waterfalls requires rethinking how and when data fetching occurs, moving from render-triggered fetching to prefetching, parallel loading, and component-level async patterns.

**Parallel Fetching with Promise.all**: The simplest solution fetches all data at the top level before rendering:

```jsx
async function ProfilePage({ userId }) {
  // Fetch everything in parallel
  const [user, posts, comments] = await Promise.all([
    fetchUser(userId),
    fetchPosts(userId),
    fetchComments(userId) // Assumes we can fetch comments without post IDs
  ])

  return (
    <div>
      <h1>{user.name}</h1>
      <Posts posts={posts} comments={comments} />
    </div>
  )
}
```

This collapses sequential fetches into a single parallel operation. Total time becomes `max(200, 150, 100) = 200ms` instead of `450ms`. However, this requires knowing all data needs upfront, which doesn't always work for nested dependencies.

**Router-Level Data Loading**: Frameworks can prefetch data before rendering:

```jsx
// Remix loader - runs before component renders
export async function loader({ params }) {
  // All loaders run in parallel
  const [user, posts] = await Promise.all([
    fetchUser(params.userId),
    fetchPosts(params.userId)
  ])

  return json({ user, posts })
}

export default function ProfilePage() {
  const { user, posts } = useLoaderData()

  // Data already loaded, no waterfalls
  return (
    <div>
      <h1>{user.name}</h1>
      <Posts posts={posts} />
    </div>
  )
}
```

Remix, SvelteKit, and similar frameworks run loaders before rendering, allowing parallel prefetching. This eliminates component-level waterfalls entirely for initial page loads.

**RSC Automatic Parallelization**: React Server Components automatically parallelize component-level fetches:

```jsx
async function ProfilePage({ userId }) {
  return (
    <div>
      {/* React fetches both in parallel automatically */}
      <UserHeader userId={userId} />
      <Posts userId={userId} />
    </div>
  )
}

async function UserHeader({ userId }) {
  const user = await fetchUser(userId) // Fetches in parallel with Posts
  return <h1>{user.name}</h1>
}

async function Posts({ userId }) {
  const posts = await fetchPosts(userId) // Fetches in parallel with UserHeader
  return <ul>{posts.map(post => <li key={post.id}>{post.title}</li>)}</ul>
}
```

React's rendering engine detects the parallel async components and issues both fetches concurrently. No manual `Promise.all()` neededparallelization is automatic.

**Preload Functions**: Separate data fetching from rendering:

```jsx
// Preload function - starts fetch immediately
function preloadUser(userId) {
  return fetchUser(userId) // Returns Promise
}

function preloadPosts(userId) {
  return fetchPosts(userId)
}

// Component calls preloads early
function ProfilePage({ userId }) {
  // Start fetches before rendering children
  const userPromise = preloadUser(userId)
  const postsPromise = preloadPosts(userId)

  return (
    <Suspense fallback={<Loading />}>
      <UserHeader userPromise={userPromise} />
      <Posts postsPromise={postsPromise} />
    </Suspense>
  )
}

function UserHeader({ userPromise }) {
  const user = use(userPromise) // React 19 - unwraps Promise
  return <h1>{user.name}</h1>
}
```

The `use()` hook (React 19) allows components to unwrap Promises passed as props, enabling parents to start fetches early while children render lazily. This creates parallel fetching without hoisting all data logic to the root.

**Streaming with Suspense**: Show content incrementally while fetching:

```jsx
function ProfilePage({ userId }) {
  return (
    <div>
      {/* Header shows immediately while posts load */}
      <Suspense fallback={<HeaderSkeleton />}>
        <UserHeader userId={userId} />
      </Suspense>

      <Suspense fallback={<PostsSkeleton />}>
        <Posts userId={userId} />
      </Suspense>

      <Suspense fallback={<CommentsSkeleton />}>
        <Comments userId={userId} />
      </Suspense>
    </div>
  )
}
```

Each Suspense boundary streams independently. If `UserHeader` finishes first (200ms), it displays while `Posts` (350ms) and `Comments` (450ms) continue loading. Users see content progressively rather than waiting for all data, improving perceived performance even if total time is unchanged.

**GraphQL Resolvers**: GraphQL's resolver model enables parallel field fetching:

```graphql
query ProfilePage($userId: ID!) {
  user(id: $userId) {
    name
    email
  }
  posts(userId: $userId) {
    title
    content
  }
  comments(userId: $userId) {
    text
    createdAt
  }
}
```

GraphQL servers parallelize resolver execution, fetching `user`, `posts`, and `comments` concurrently. The total query time is the slowest resolver, not the sum of all resolvers. This eliminates waterfalls at the API layer.

**Prefetching on Hover**: Start fetching before navigation:

```jsx
function BlogPostLink({ slug }) {
  const prefetch = usePrefetch()

  return (
    <a
      href={`/blog/${slug}`}
      onMouseEnter={() => prefetch(`/blog/${slug}`)} // Prefetch on hover
    >
      Read more
    </a>
  )
}
```

When users hover over links, the application prefetches data for that route. By the time they click, data is already loading or loaded, making navigation feel instant. This trades unnecessary prefetches (hover without click) for dramatically faster perceived navigation.

The key insight is that waterfalls result from architecture, not network speed. Faster servers don't fix waterfallsparallel fetching strategies do. Choosing the right pattern (router loaders, RSC, preloading, streaming) depends on your framework and use case, but all share the goal of eliminating sequential fetch chains.

## Caching Strategies

Caching sits between data sources and rendering, absorbing repeated fetches to reduce latency and infrastructure load. Effective caching strategies vary by architecture and data volatility, requiring careful invalidation logic to balance staleness with performance.

**Client-Side Caching with React Query**: Client-side caches store API responses in memory, serving cached data on re-renders and background refetching for freshness:

```jsx
import { useQuery } from '@tanstack/react-query'

function UserProfile({ userId }) {
  const { data: user, isLoading, error } = useQuery({
    queryKey: ['user', userId],
    queryFn: () => fetch(`/api/users/${userId}`).then(r => r.json()),
    staleTime: 60000, // Consider fresh for 60 seconds
    cacheTime: 300000, // Keep in cache for 5 minutes
    refetchOnWindowFocus: true, // Refetch when user returns to tab
  })

  if (isLoading) return <Loading />
  if (error) return <Error error={error} />

  return <div>{user.name}</div>
}
```

React Query manages cache lifecycle automatically: it caches responses keyed by `queryKey`, serves cached data immediately on re-render, marks data stale after `staleTime`, refetches in background, and garbage collects after `cacheTime`. This creates optimal UX where cached data displays instantly while fresh data loads silently.

**Cache Invalidation** is critical for consistency:

```jsx
import { useMutation, useQueryClient } from '@tanstack/react-query'

function UpdateProfile() {
  const queryClient = useQueryClient()

  const mutation = useMutation({
    mutationFn: (updates) => fetch('/api/profile', {
      method: 'PATCH',
      body: JSON.stringify(updates)
    }),
    onSuccess: (data, variables) => {
      // Invalidate and refetch user queries
      queryClient.invalidateQueries(['user'])

      // Or update cache optimistically
      queryClient.setQueryData(['user', data.id], data)
    }
  })

  return <button onClick={() => mutation.mutate({ name: 'New Name' })}>Update</button>
}
```

After mutations, invalidate affected queries to refetch fresh data, or optimistically update the cache with expected results. This keeps the UI consistent with server state.

**SWR (Stale-While-Revalidate)**: Similar to React Query but with different defaults:

```jsx
import useSWR from 'swr'

function Posts() {
  const { data, error, mutate } = useSWR('/api/posts', fetcher, {
    revalidateOnFocus: true,
    revalidateOnReconnect: true,
    dedupingInterval: 2000, // Dedupe requests within 2 seconds
  })

  // Manually revalidate
  const refresh = () => mutate()

  return (
    <div>
      <button onClick={refresh}>Refresh</button>
      {data?.map(post => <PostCard key={post.id} post={post} />)}
    </div>
  )
}
```

SWR serves stale data immediately while revalidating in background, following the HTTP stale-while-revalidate caching directive. This creates fast UI updates while ensuring eventual consistency.

**Server-Side Caching with Redis**: Cache expensive queries or API responses on the server:

```jsx
import { createClient } from 'redis'

const redis = createClient()

async function getCachedPosts() {
  const cacheKey = 'posts:featured'

  // Check cache first
  const cached = await redis.get(cacheKey)
  if (cached) {
    return JSON.parse(cached)
  }

  // Cache miss - fetch from database
  const posts = await db.posts.findMany({
    where: { featured: true },
    orderBy: { publishedAt: 'desc' }
  })

  // Store in cache with expiration
  await redis.set(cacheKey, JSON.stringify(posts), {
    EX: 600 // Expire after 10 minutes
  })

  return posts
}

// Invalidate cache on updates
async function updatePost(id, data) {
  await db.posts.update({ where: { id }, data })
  await redis.del('posts:featured') // Bust cache
}
```

Redis caches sit between application servers and databases, serving hot-path queries from memory (sub-millisecond) instead of hitting the database (5-50ms). This reduces database load and improves TTFB for SSR pages.

**CDN Edge Caching**: Cache entire HTML responses at CDN edges:

```jsx
// Next.js revalidate option
export async function generateMetadata({ params }) {
  return {
    headers: {
      'Cache-Control': 'public, s-maxage=60, stale-while-revalidate=600'
    }
  }
}

// Or explicit revalidation
export const revalidate = 60 // Revalidate every 60 seconds
```

CDN caching stores fully-rendered HTML at edge locations worldwide. Subsequent requests within the cache window serve directly from edge memory without touching origin servers. The `stale-while-revalidate` directive allows serving stale cache while fetching fresh content in background, preventing cache stampedes.

**Tag-Based Invalidation**: Invalidate groups of related cache entries:

```jsx
// Next.js cache tags
async function getBlogPost(slug) {
  'use cache'
  const post = await db.posts.findOne({ where: { slug } })

  unstable_cacheTag('posts', `post-${post.id}`)

  return post
}

// Invalidate by tag
async function updatePost(id) {
  await db.posts.update({ where: { id }, data })

  revalidateTag(`post-${id}`) // Invalidates this post
  revalidateTag('posts') // Invalidates all posts
}
```

Tags allow fine-grained invalidation without tracking every individual cache key. Updating a post invalidates that specific post's cache and general post listings, ensuring consistency.

**Request Deduplication** (covered in next section) prevents duplicate fetches within a single request, complementing longer-term caching strategies.

The caching hierarchy typically looks like:

```
User Request
    “
CDN Edge Cache (60s-3600s)
    “
Application Server
    “
Server Memory Cache (React Query Server, etc.)
    “
Redis Cache (60s-3600s)
    “
Database Query Result Cache
    “
Database
```

Each layer reduces latency: CDN serves in 10-50ms, Redis in 1-5ms, and database in 10-100ms. Effective caching multiplies performance, but requires careful invalidation to avoid serving stale data.

## Request Deduplication

Request deduplication prevents multiple identical fetches within a single request or user session, a critical optimization when multiple components request the same data independently.

The problem emerges in component-driven architectures where multiple components need the same data:

```jsx
function BlogPost({ slug }) {
  const post = usePost(slug) // Fetches post
  return (
    <article>
      <PostHeader slug={slug} /> {/* Also needs post data */}
      <PostContent slug={slug} /> {/* Also needs post data */}
      <PostFooter slug={slug} /> {/* Also needs post data */}
    </article>
  )
}

function PostHeader({ slug }) {
  const post = usePost(slug) // Duplicate fetch!
  return <h1>{post.title}</h1>
}
```

Without deduplication, this renders four separate fetches for the same post. Request deduplication ensures only one actual fetch occurs regardless of how many components request the data.

**React 19 `use()` with Promises**: Pass promises as props, components unwrap them:

```jsx
function BlogPost({ slug }) {
  // Create promise once
  const postPromise = fetchPost(slug)

  return (
    <article>
      <PostHeader postPromise={postPromise} />
      <PostContent postPromise={postPromise} />
      <PostFooter postPromise={postPromise} />
    </article>
  )
}

function PostHeader({ postPromise }) {
  const post = use(postPromise) // Unwraps promise
  return <h1>{post.title}</h1>
}
```

The promise is created once and shared. Multiple `use()` calls on the same promise don't create multiple fetchesthey all await the same underlying fetch.

**Manual Deduplication with Map**: Track in-flight requests:

```jsx
const fetchCache = new Map()

function dedupedFetch(url) {
  // Return existing promise if fetch is in-flight
  if (fetchCache.has(url)) {
    return fetchCache.get(url)
  }

  // Create new promise
  const promise = fetch(url)
    .then(r => r.json())
    .finally(() => {
      // Clean up after fetch completes
      fetchCache.delete(url)
    })

  fetchCache.set(url, promise)
  return promise
}

// Usage
function usePost(slug) {
  const [post, setPost] = useState(null)

  useEffect(() => {
    dedupedFetch(`/api/posts/${slug}`).then(setPost)
  }, [slug])

  return post
}
```

Multiple components calling `dedupedFetch` with the same URL receive the same promise, ensuring only one network request occurs. The cache clears after the fetch completes, so subsequent renders fetch fresh data.

**React Query Automatic Deduplication**: React Query dedupes by default:

```jsx
function PostHeader({ slug }) {
  const { data } = useQuery(['post', slug], () => fetchPost(slug))
  return <h1>{data.title}</h1>
}

function PostContent({ slug }) {
  const { data } = useQuery(['post', slug], () => fetchPost(slug))
  return <div>{data.content}</div>
}

// Only one fetch occurs - React Query dedupes by query key
```

React Query tracks in-flight requests by query key. Multiple components with identical query keys share the same fetch, with all components receiving the result when it completes.

**Server-Side Deduplication with `cache()`**: Next.js and React Server Components provide request-scoped caching:

```jsx
import { cache } from 'react'

const getPost = cache(async (slug) => {
  console.log('Fetching post:', slug) // Logs once per request
  return await db.posts.findOne({ where: { slug } })
})

async function BlogPost({ slug }) {
  const post = await getPost(slug) // First call - fetches

  return (
    <article>
      <PostHeader slug={slug} />
      <PostContent slug={slug} />
    </article>
  )
}

async function PostHeader({ slug }) {
  const post = await getPost(slug) // Second call - cached within request
  return <h1>{post.title}</h1>
}
```

The `cache()` wrapper memoizes results for the duration of a single request. Multiple components calling `getPost(slug)` with the same slug receive the cached result without re-querying the database. This prevents N+1 query problems in server component trees.

**GraphQL Automatic Deduplication**: GraphQL batches and dedupes field resolvers automatically:

```graphql
query {
  post1: post(id: "123") { title }
  post2: post(id: "123") { author }
}
```

Even though the query requests the same post twice, GraphQL's data loader pattern batches and dedupes the database queries, issuing only one fetch for post 123.

Request deduplication is essential for component-driven architectures where data needs are distributed across the component tree. Without it, rendering a component tree can trigger dozens of duplicate fetches, overwhelming servers and creating terrible performance. With deduplication, components can freely request data knowing the framework ensures efficiency.

---

## See Also

- [[SSG Deep Dive]] - Build-time data fetching patterns
- [[SSR Deep Dive]] - Request-time data fetching strategies
- [[RSC Deep Dive]] - Server Component data fetching capabilities
- [[Streaming and Suspense]] - Async data loading with Suspense
- [[Performance Optimization]] - Measuring and optimizing data fetching performance
- [[Hydration]] - How fetched data serializes across server/client boundaries
