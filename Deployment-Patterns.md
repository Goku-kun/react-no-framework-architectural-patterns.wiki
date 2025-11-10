# Deployment Patterns

Deploying React applications varies dramatically across rendering patterns. Static Site Generation deploys to CDNs as static files, Server-Side Rendering requires runtime servers, and React Server Components demand specialized bundling and edge coordination. This guide explores production deployment strategies, infrastructure requirements, and operational considerations for each pattern.

---

## Table of Contents

- [SSG Deployment](#ssg-deployment)
- [SSR Deployment](#ssr-deployment)
- [RSC Deployment](#rsc-deployment)
- [Edge Computing](#edge-computing)

---

## SSG Deployment

Static Site Generation produces build artifacts that deploy to content delivery networks, eliminating runtime servers and enabling global distribution with minimal operational complexity.

**Static Hosting Platforms**

Multiple platforms specialize in static hosting with automatic CDN distribution:

**Vercel** provides zero-configuration deployment with GitHub integration. Pushing to main triggers builds automatically, deploys to global edge networks, and provides instant rollbacks:

```bash
# Install Vercel CLI
npm install -g vercel

# Deploy from command line
vercel

# Production deployment
vercel --prod

# Configuration in vercel.json
{
  "buildCommand": "npm run build",
  "outputDirectory": "dist",
  "cleanUrls": true,
  "trailingSlash": false,
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        {
          "key": "Cache-Control",
          "value": "public, max-age=31536000, immutable"
        }
      ]
    }
  ]
}
```

**Netlify** offers similar functionality with powerful redirect and header configurations:

```toml
# netlify.toml
[build]
  command = "npm run build"
  publish = "dist"

[[redirects]]
  from = "/blog/*"
  to = "/blog/:splat"
  status = 200

[[headers]]
  for = "/*.js"
  [headers.values]
    Cache-Control = "public, max-age=31536000, immutable"

[[headers]]
  for = "/*.html"
  [headers.values]
    Cache-Control = "public, max-age=0, must-revalidate"
```

**Cloudflare Pages** provides unlimited bandwidth at no cost with edge function capabilities:

```yaml
# wrangler.toml
name = "my-static-site"
type = "webpack"
account_id = "your-account-id"
route = "example.com/*"

[site]
bucket = "./dist"
```

**AWS S3 + CloudFront** offers maximum control and cost efficiency at scale:

```bash
# Build static files
npm run build

# Sync to S3
aws s3 sync dist/ s3://my-bucket --delete

# Invalidate CloudFront cache
aws cloudfront create-invalidation \
  --distribution-id DISTRIBUTION_ID \
  --paths "/*"
```

Configure S3 bucket for static website hosting:

```json
{
  "IndexDocument": {
    "Suffix": "index.html"
  },
  "ErrorDocument": {
    "Key": "404.html"
  }
}
```

CloudFront distribution configuration:

```json
{
  "Origins": [
    {
      "Id": "S3-my-bucket",
      "DomainName": "my-bucket.s3.amazonaws.com",
      "S3OriginConfig": {
        "OriginAccessIdentity": ""
      }
    }
  ],
  "DefaultCacheBehavior": {
    "TargetOriginId": "S3-my-bucket",
    "ViewerProtocolPolicy": "redirect-to-https",
    "Compress": true,
    "CachePolicyId": "658327ea-f89d-4fab-a63d-7e88639e58f6"
  }
}
```

**Build Pipelines and CI/CD**

Automated deployment on git push ensures consistent builds and testing:

```yaml
# .github/workflows/deploy.yml
name: Deploy SSG Site

on:
  push:
    branches: [main]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test

      - name: Build static site
        run: npm run build

      - name: Deploy to S3
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        run: |
          aws s3 sync dist/ s3://my-bucket --delete
          aws cloudfront create-invalidation --distribution-id ${{ secrets.CLOUDFRONT_ID }} --paths "/*"
```

**Atomic Deployments**

Atomic deployments prevent users from seeing partially updated sites. Deploy to a new directory, then atomically swap routing:

```bash
# Build with content hash
npm run build # Outputs to dist/v1234567

# Upload new version
aws s3 sync dist/v1234567 s3://my-bucket/v1234567

# Update CloudFront origin to new version (atomic swap)
aws cloudfront update-distribution \
  --id DISTRIBUTION_ID \
  --distribution-config file://new-config.json
```

Or use Netlify/Vercel's built-in atomic deploys that upload new versions completely before routing traffic.

**Multi-Region Distribution**

Global users benefit from geographically distributed edge nodes. CloudFront automatically replicates to 200+ edge locations. For additional control, deploy to multiple regions explicitly:

```bash
# Deploy to multiple S3 regions
aws s3 sync dist/ s3://us-east-bucket
aws s3 sync dist/ s3://eu-west-bucket
aws s3 sync dist/ s3://ap-southeast-bucket

# Route53 geolocation routing
{
  "Type": "A",
  "Name": "example.com",
  "GeoLocation": {
    "ContinentCode": "EU"
  },
  "AliasTarget": {
    "HostedZoneId": "Z2FDTNDATAQYW2",
    "DNSName": "eu-west-cloudfront.cloudfront.net",
    "EvaluateTargetHealth": false
  }
}
```

**Cache Invalidation Strategies**

After deployment, invalidate CDN caches to serve fresh content:

```javascript
// Selective invalidation (only changed files)
const changedFiles = getChangedFiles() // Compare with previous build

await Promise.all(
  changedFiles.map(file =>
    cloudfront.createInvalidation({
      DistributionId: DISTRIBUTION_ID,
      InvalidationBatch: {
        Paths: { Quantity: 1, Items: [`/${file}`] },
        CallerReference: Date.now().toString()
      }
    }).promise()
  )
)
```

Alternatively, use content hashing to avoid invalidation entirely:

```javascript
// webpack.config.js
module.exports = {
  output: {
    filename: '[name].[contenthash].js',
    chunkFilename: '[name].[contenthash].chunk.js'
  }
}
```

New content hashes create new URLs, bypassing cached versions automatically.

---

## SSR Deployment

Server-Side Rendering requires runtime Node.js environments, scaling strategies, and operational monitoring unlike static deployments.

**Node.js Hosting Options**

**Serverless Functions** (AWS Lambda, Vercel Functions, Netlify Functions) provide automatic scaling without server management:

```javascript
// pages/api/ssr.js (Vercel)
export default async function handler(req, res) {
  const { renderToPipeableStream } = await import('react-dom/server')

  const { pipe } = renderToPipeableStream(<App />, {
    onShellReady() {
      res.setHeader('Content-Type', 'text/html')
      pipe(res)
    }
  })
}
```

Deploy configuration:

```json
{
  "functions": {
    "pages/api/ssr.js": {
      "memory": 1024,
      "maxDuration": 10
    }
  }
}
```

**Containerized Services** (Docker, Kubernetes) offer more control for complex applications:

```dockerfile
# Dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --production

COPY . .
RUN npm run build

EXPOSE 3000

CMD ["node", "server.js"]
```

Kubernetes deployment:

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ssr-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: ssr-app
  template:
    metadata:
      labels:
        app: ssr-app
    spec:
      containers:
      - name: ssr-app
        image: my-registry/ssr-app:latest
        ports:
        - containerPort: 3000
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 30
          periodSeconds: 10
---
apiVersion: v1
kind: Service
metadata:
  name: ssr-app-service
spec:
  selector:
    app: ssr-app
  ports:
  - protocol: TCP
    port: 80
    targetPort: 3000
  type: LoadBalancer
```

**Scaling Strategies**

SSR applications scale horizontally by adding server instances. Load balancers distribute traffic:

```javascript
// server.js with clustering
const cluster = require('cluster')
const os = require('os')

if (cluster.isMaster) {
  const numCPUs = os.cpus().length

  console.log(`Master process starting ${numCPUs} workers`)

  for (let i = 0; i < numCPUs; i++) {
    cluster.fork()
  }

  cluster.on('exit', (worker, code, signal) => {
    console.log(`Worker ${worker.process.pid} died. Starting new worker...`)
    cluster.fork()
  })
} else {
  const express = require('express')
  const app = express()

  app.get('*', handleSSR)

  app.listen(3000, () => {
    console.log(`Worker ${process.pid} listening on port 3000`)
  })
}
```

**Auto-scaling** adjusts capacity based on load:

```yaml
# Kubernetes HorizontalPodAutoscaler
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: ssr-app-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: ssr-app
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

**Cold Start Optimization for Serverless**

Serverless functions suffer cold start latency when scaling from zero. Mitigation strategies:

```javascript
// Keep functions warm with periodic pings
// CloudWatch Events trigger every 5 minutes
export const warmup = async (event) => {
  if (event.source === 'aws.events') {
    console.log('Warmup ping')
    return { statusCode: 200 }
  }

  // Regular request handling
  return handleSSR(event)
}
```

Reduce bundle sizes to minimize cold start parsing time:

```javascript
// webpack.config.js - Externalize AWS SDK (already in Lambda runtime)
module.exports = {
  target: 'node',
  externals: {
    'aws-sdk': 'aws-sdk'
  },
  optimization: {
    minimize: true
  }
}
```

**Monitoring and Logging**

Track server health, response times, and errors:

```javascript
// Express middleware for metrics
const prometheus = require('prom-client')

const httpRequestDuration = new prometheus.Histogram({
  name: 'http_request_duration_ms',
  help: 'Duration of HTTP requests in ms',
  labelNames: ['method', 'route', 'status_code'],
  buckets: [50, 100, 200, 500, 1000, 2000, 5000]
})

app.use((req, res, next) => {
  const start = Date.now()

  res.on('finish', () => {
    const duration = Date.now() - start
    httpRequestDuration.labels(req.method, req.route?.path || req.path, res.statusCode).observe(duration)
  })

  next()
})

// Metrics endpoint
app.get('/metrics', async (req, res) => {
  res.set('Content-Type', prometheus.register.contentType)
  res.end(await prometheus.register.metrics())
})
```

Centralized logging with structured logs:

```javascript
const winston = require('winston')

const logger = winston.createLogger({
  format: winston.format.json(),
  transports: [
    new winston.transports.Console(),
    new winston.transports.File({ filename: 'error.log', level: 'error' }),
    new winston.transports.File({ filename: 'combined.log' })
  ]
})

app.use((req, res, next) => {
  logger.info('Request received', {
    method: req.method,
    url: req.url,
    userId: req.session?.userId
  })
  next()
})
```

---

## RSC Deployment

React Server Components require specialized bundling, server runtime, and coordination between server and client components, adding complexity to deployment.

**Server Runtime Requirements**

RSC applications need a Node.js server runtime to render Server Components on-demand:

```javascript
// server.js - RSC server
import { renderToReadableStream } from 'react-server-dom-webpack/server'
import express from 'express'

const app = express()

app.get('/rsc/*', async (req, res) => {
  const Component = await import(`./app${req.path}.js`)

  const stream = renderToReadableStream(<Component.default />, {
    bundlerConfig: clientManifest
  })

  res.setHeader('Content-Type', 'text/x-component')
  stream.pipeTo(res)
})

app.listen(3000)
```

**Bundling for Deployment**

RSC requires three separate bundles:

1. **Server bundle**: Server Components and their dependencies
2. **Client bundle**: Client Components and hydration code
3. **Shared bundle**: Code used by both server and client

```javascript
// webpack.config.js
module.exports = [
  // Server bundle
  {
    name: 'server',
    target: 'node',
    entry: './server.js',
    output: {
      path: path.resolve(__dirname, 'dist/server'),
      filename: 'server.js'
    },
    externals: [nodeExternals()]
  },
  // Client bundle
  {
    name: 'client',
    target: 'web',
    entry: './client.js',
    output: {
      path: path.resolve(__dirname, 'dist/client'),
      filename: '[name].[contenthash].js'
    }
  }
]
```

**Edge vs Origin Deployment**

Server Components can run at the edge for lower latency or at origin servers for more capabilities:

**Edge deployment** (Vercel Edge Functions, Cloudflare Workers) limits runtime but reduces TTFB:

```javascript
// middleware.js (Vercel Edge)
export const config = { runtime: 'edge' }

export default async function middleware(req) {
  const { renderToReadableStream } = await import('react-server-dom-webpack/server.edge')

  const stream = renderToReadableStream(<App />)

  return new Response(stream, {
    headers: { 'Content-Type': 'text/x-component' }
  })
}
```

Edge limitations: No filesystem access, no native modules, 1MB bundle size limit.

**Origin deployment** allows full Node.js capabilities:

```javascript
// Deploy to AWS Lambda or containerized services
export default async function handler(req, res) {
  const { renderToReadableStream } = await import('react-server-dom-webpack/server')

  // Can access database, filesystem, etc.
  const data = await db.query('SELECT * FROM products')

  const stream = renderToReadableStream(<App data={data} />)
  stream.pipeTo(res)
}
```

**Caching at Edge**

Cache RSC payloads at the edge for frequently accessed routes:

```javascript
// Cloudflare Workers with RSC caching
export default {
  async fetch(request, env, ctx) {
    const cache = caches.default
    const cacheKey = new Request(request.url, request)

    let response = await cache.match(cacheKey)

    if (!response) {
      // Render RSC at edge
      response = await renderRSC(request)

      // Cache for 60 seconds
      response.headers.set('Cache-Control', 'public, max-age=60')
      ctx.waitUntil(cache.put(cacheKey, response.clone()))
    }

    return response
  }
}
```

**Deployment Pipeline**

Build and deploy RSC applications:

```yaml
# .github/workflows/deploy-rsc.yml
name: Deploy RSC App

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Build bundles
        run: |
          npm run build:server
          npm run build:client

      - name: Deploy server to AWS Lambda
        run: |
          zip -r server.zip dist/server
          aws lambda update-function-code \
            --function-name rsc-server \
            --zip-file fileb://server.zip

      - name: Deploy client to S3/CloudFront
        run: |
          aws s3 sync dist/client s3://client-bucket
          aws cloudfront create-invalidation \
            --distribution-id ${{ secrets.CLOUDFRONT_ID }} \
            --paths "/*"
```

---

## Edge Computing

Edge computing deploys server-side logic to CDN edge locations, reducing geographic latency by running code close to users.

**What Runs at Edge**

Edge runtimes (Cloudflare Workers, Vercel Edge Functions, Deno Deploy) support JavaScript/TypeScript with limitations:

- No Node.js-specific APIs (`fs`, `child_process`)
- Limited CPU time (typically 10-50ms)
- No long-running connections
- Bundle size limits (1-5MB)

Good edge use cases:

- **Authentication/authorization**: Check tokens, redirect unauthorized users
- **A/B testing**: Route users to variants
- **Personalization**: Inject user-specific content
- **Edge rendering**: Simple SSR without heavy computation

```javascript
// Edge middleware for authentication
export const config = { runtime: 'edge' }

export async function middleware(request) {
  const token = request.cookies.get('auth-token')

  if (!token) {
    return Response.redirect('/login')
  }

  // Verify token at edge (fast)
  const isValid = await verifyJWT(token)

  if (!isValid) {
    return Response.redirect('/login')
  }

  return NextResponse.next()
}
```

**When to Use Edge vs Origin**

| Scenario | Edge | Origin |
|----------|------|--------|
| Static content |  CDN | L |
| Simple auth checks |  Edge function | L |
| Database queries | L |  Origin server |
| Heavy computation | L |  Origin server |
| Long-running tasks | L |  Origin server |
| External API calls |   Edge (if fast) |  Origin |

**Edge Rendering Example**

Render personalized HTML at the edge:

```javascript
// Edge function with light rendering
export const config = { runtime: 'edge' }

export default async function handler(request) {
  const geo = request.geo
  const userName = request.cookies.get('user-name')

  // Light template rendering at edge
  const html = `
    <!DOCTYPE html>
    <html>
      <head><title>Welcome</title></head>
      <body>
        <h1>Hello ${userName || 'Guest'}</h1>
        <p>You're connecting from ${geo.city}, ${geo.country}</p>
      </body>
    </html>
  `

  return new Response(html, {
    headers: { 'Content-Type': 'text/html' }
  })
}
```

**Runtime Limitations**

Edge environments restrict certain operations:

```javascript
// L Won't work at edge
import fs from 'fs'
const data = fs.readFileSync('data.json')

// L Won't work at edge
const db = require('pg')
const result = await db.query('SELECT * FROM users')

//  Works at edge
const response = await fetch('https://api.example.com/data')
const data = await response.json()

//  Works at edge (with edge-compatible JWT library)
import { verify } from '@tsndr/cloudflare-worker-jwt'
const isValid = await verify(token, secret)
```

**CDN Configuration**

Configure edge caching and routing:

```javascript
// Cloudflare Workers configuration
export default {
  async fetch(request, env) {
    const url = new URL(request.url)

    // Cache static assets aggressively
    if (url.pathname.match(/\.(js|css|png|jpg|woff2)$/)) {
      return fetch(request, {
        cf: {
          cacheTtl: 31536000,
          cacheEverything: true
        }
      })
    }

    // Edge render HTML pages
    if (url.pathname.endsWith('.html')) {
      const response = await renderAtEdge(request)
      return new Response(response.body, {
        headers: {
          'Content-Type': 'text/html',
          'Cache-Control': 'public, max-age=300'
        }
      })
    }

    // Proxy API calls to origin
    return fetch(request)
  }
}
```

**Trade-offs**

Edge computing reduces latency but increases complexity:

- **Pros**: Lower TTFB (10-50ms), geographic distribution, auto-scaling
- **Cons**: Runtime limitations, debugging difficulty, vendor lock-in, cold starts (though minimal)

Use edge for hot paths (authentication, routing, light rendering) while keeping heavy computation at origin servers or serverless functions with full Node.js runtimes.

---

## See Also

**Pattern Deep Dives:**
- [[SSG Deep Dive]] - Static deployment and CDN strategies
- [[SSR Deep Dive]] - Server deployment and scaling
- [[RSC Deep Dive]] - React Server Components deployment requirements

**Related Concepts:**
- [[Performance Optimization]] - Performance monitoring and optimization
- [[Hybrid Architectures]] - Deploying hybrid applications
- [[Bundling and Code Splitting]] - Asset optimization for deployment
- [[Streaming and Suspense]] - Streaming deployment considerations
