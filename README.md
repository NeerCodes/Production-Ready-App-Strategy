# Production-Ready App Development: From Zero to Launch and Beyond

A step-by-step guide: what to do, which tool to use, and why. It includes all 48 items from the two shorts, plus the steps they leave out.

## How to use this guide

**Production ready** means real strangers can use your app, it doesn’t leak their data, you know when it breaks, and you can recover.

Don’t build everything at once. Go in this order:

1. **Every app:** stages 0–8 (plan, build, secure, test, deploy, monitor, back up).
2. **Once people use it:** speed and polish.
3. **Only when measurements demand it:** scaling.

## Default stack

Pick one stack and stick to it. This one uses a single language and suits a solo developer or small team.

| Layer | Tool | Why |
| --- | --- | --- |
| Language | TypeScript | Catches type mistakes before users do |
| Frontend | React + Vite (Next.js if search traffic matters) | Large ecosystem; Next.js renders pages on the server for SEO |
| Styling | Tailwind CSS + shadcn/ui | Consistent, accessible components quickly |
| Backend | Node.js with Express or NestJS | Same language as frontend; NestJS adds structure for bigger teams |
| Database | PostgreSQL | Reliable, relational, handles most needs |
| Database access | Prisma or Drizzle | Typed queries and tracked schema changes |
| All-in-one option | Supabase | Postgres, login and file storage without building them |

## Stage 0: Plan

| Step | Tool | Why |
| --- | --- | --- |
| Define the problem and target user | Google Docs, Notion | Stops you building things nobody wants |
| Talk to 5–10 possible users | Calls, Google Forms | Cheapest way to find a wrong idea |
| List MVP features and what you will not build | Notion, Trello | Keeps the first version small |
| Write user stories and “done” criteria | GitHub Issues, Linear | Gives you something to test against |
| Set targets: users, speed, budget, downtime allowed | A one-page doc | Decides how much engineering you actually need |

## Stage 1: Design

| Step | Tool | Why |
| --- | --- | --- |
| User flows and wireframes | Excalidraw, Figma | Changing a drawing is cheaper than changing code |
| UI design, colors, fonts | Figma | One consistent look |
| Data model (tables and relationships) | dbdiagram.io | The hardest thing to change later |
| API contract | OpenAPI (Swagger) | Frontend and backend agree before coding |
| Architecture diagram | Excalidraw, Mermaid | Shows how parts connect and where they can fail |

Start with a **monolith**: one backend, organised into modules. Microservices add network failures and deployment work you don’t need yet.

## Stage 2: Project setup

| Step | Tool | Why |
| --- | --- | --- |
| Version control | Git + GitHub | History, rollback, collaboration |
| Branches and pull requests | GitHub | Changes get reviewed before going live |
| Formatting and linting | Prettier, ESLint | Consistent code, fewer silly bugs |
| Local environment | Docker Compose | Same database and services on every machine |
| Configuration and secrets | `.env` files (never committed), host’s secret store | Keys in Git get stolen |
| AI coding help | Claude Code or similar | Faster work, but you review every change |

## Stage 3: Build the core

Build one full feature at a time: database, API, screen, test.

| Step | Tool | Why |
| --- | --- | --- |
| Database migrations | Prisma Migrate, Drizzle Kit | Schema changes are repeatable |
| REST API | Express, NestJS | The controlled door to your data |
| Validate every input on the server | Zod | Browser checks can be bypassed |
| Frontend data fetching | TanStack Query | Handles loading, caching and retries |
| Login and sessions | Better Auth, Clerk, Supabase Auth | Home-made login is easy to get wrong |
| File uploads | S3, Cloudflare R2, Cloudinary | App servers shouldn’t store user files |
| Email | Resend, Amazon SES | Verification and password reset |
| Payments, if needed | Razorpay, Stripe | They handle card data so you don’t |
| **Paginate API results** | Cursor or offset queries | Never send thousands of rows at once |
| **Set API timeouts** | `AbortSignal`, server settings | One slow service shouldn’t freeze yours |

## Stage 4: User experience

| Step | Tool | Why |
| --- | --- | --- |
| **Responsive layouts** | Tailwind breakpoints | Many users are on phones |
| **Skeleton loaders** | shadcn Skeleton | Waiting feels shorter |
| **Empty states** | Custom components | Tells new users what to do next |
| **Clear form errors** | React Hook Form + Zod | Users can fix mistakes |
| **Toast messages** | Sonner | Confirms an action worked |
| **Undo button** | Soft delete or delayed action | Forgives accidents |
| **Optimistic UI** | TanStack Query | Screen updates instantly, reverts on failure |
| **Prevent layout shifts** | Fixed image sizes, Lighthouse | Stops buttons jumping |
| **Page transitions** | Motion | Polish; add late |
| **Dark mode** | Tailwind `dark:` classes | Comfort |
| Accessibility | axe DevTools, keyboard testing | People with disabilities can use it |

## Stage 5: Security

Do this before any real user signs up. Use the OWASP Top 10 as your checklist.

| Step | Tool | Why |
| --- | --- | --- |
| **Hash passwords with Argon2id** | `argon2`, or your auth provider | A leaked database doesn’t reveal passwords |
| **Keep API keys on the server** | Backend environment variables | Anything in frontend code is public |
| **Role-based access (RBAC)** | Backend middleware | Users can’t perform admin actions |
| Check ownership on every record | Backend checks | Stops user A reading user B’s data by changing an ID |
| **Row level security** | Postgres / Supabase policies | The database enforces access too; essential if the browser talks to Supabase directly |
| **Prevent SQL injection** | ORM or parameterised queries | Input can’t become a database command |
| Prevent XSS and CSRF | React escaping, DOMPurify, SameSite cookies, CSRF tokens | Stops scripts and forged requests acting as your user |
| **Secure cookies** | `HttpOnly`, `Secure`, `SameSite` | Harder to steal sessions |
| Security headers and CORS | Helmet, `cors` | Limits what browsers allow |
| HTTPS | Host’s certificates, Let’s Encrypt | Encrypts traffic |
| **Rate limiting** | `express-rate-limit`, Cloudflare | Slows password guessing and abuse |
| **Two-factor login** | Auth provider, authenticator apps | A stolen password isn’t enough; require it for admins |
| **Verify webhook signatures** | Provider’s SDK | Nobody can fake a “payment successful” message |
| **Update dependencies** | Dependabot, `npm audit` | Fixes known holes |
| Scan for leaked secrets | GitHub secret scanning, Gitleaks | Catches committed keys |

## Stage 6: Testing

| Test | Tool | Why |
| --- | --- | --- |
| Unit | Vitest | Checks individual logic fast |
| **Integration** | Vitest + Supertest, Testcontainers | Checks API and database together |
| End to end | Playwright | Clicks through signup or checkout like a user |
| Load | k6 | Finds the breaking point before users do |
| Manual on real phones | Your devices | Catches what automation misses |

Test login, payments and permissions first. Don’t chase 100% coverage.

## Stage 7: Deploy

| Step | Tool | Why |
| --- | --- | --- |
| Automated checks on every change (CI) | GitHub Actions | Broken code doesn’t get merged |
| Automated release (CD) | GitHub Actions, host integration | No manual, error-prone steps |
| Packaging | Docker | Runs the same everywhere |
| Frontend hosting | Vercel, Netlify, Cloudflare | Easy and fast |
| Backend hosting | Render, Railway, AWS | Start simple; move to AWS when you need control |
| Managed database | Neon, Supabase, AWS RDS | Less maintenance for you |
| Domain and DNS | Any registrar, Cloudflare | Your address |
| **Staging site** | A second environment | Try changes without risking real users |
| **Health checks** | A `/health` endpoint | Host restarts or skips broken servers |
| **Feature flags** | PostHog, Unleash | Switch a feature off without redeploying |
| **Automated rollbacks** | Host or pipeline setting | Bad release reverts quickly |

## Stage 8: Monitoring and recovery

| Step | Tool | Why |
| --- | --- | --- |
| **Error tracking** | Sentry | You hear about crashes before complaints |
| **Structured logging** | Pino | Searchable record of what happened; never log passwords |
| **Tracing** | OpenTelemetry | Shows where a slow request spent time |
| **p95 latency** | Grafana, Datadog | 95% of requests are faster than this; shows slow experiences averages hide |
| Uptime alerts | UptimeRobot, Better Stack | Tells you the site is down |
| **Automated backups** | Database provider’s backups | Recovers from deletion or corruption |
| Restore drill | Restore into a test database | An untested backup may not work |
| Incident notes | A short runbook | Calm, known steps at 2 a.m. |

## Stage 9: Speed

Measure first with Lighthouse and your monitoring, then fix what is slow.

| Step | Tool | Why |
| --- | --- | --- |
| **Database indexes** | `EXPLAIN ANALYZE` | Finds rows without scanning everything |
| **Fix N+1 queries** | ORM joins or includes | One query instead of hundreds |
| **Connection pooling** | PgBouncer, built-in pools | Database connections are limited |
| **Redis caching** | Redis, Upstash | Reuses expensive results; plan when they expire |
| **CDN** | Cloudflare, CloudFront | Serves files from near the user |
| **Brotli compression** | CDN or server setting | Smaller downloads |
| **WebP images** | Sharp, Cloudinary | Lighter pages |
| **Lazy-load images** | `loading="lazy"` | Loads only what is seen |
| **Split code by page** | `React.lazy`, Vite | Faster first load |
| **Debounce search** | A small hook | No request on every keystroke |

## Stage 10: Scale

Add these only when one server is not enough, or a specific failure calls for them. Timeouts and idempotency for payments are worth doing early.

| Step | Tool | Why |
| --- | --- | --- |
| **Stateless servers** | Sessions in database or Redis, files in S3 | Any server can handle any request |
| **Horizontal scaling** | Host autoscaling | More copies handle more traffic |
| **Load balancing** | Host’s balancer, AWS ALB, Nginx | Spreads requests across copies |
| **Job queue** | BullMQ, Amazon SQS | Emails and reports run in the background with retries |
| **Circuit breakers** | `opossum` | Stops calling a failing service for a while |
| **Idempotency keys** | A stored unique key per request | A retry doesn’t charge twice |
| Kubernetes | Much later, if ever | Powerful, but heavy to run |

## Stage 11: Launch and operate

| Step | Tool | Why |
| --- | --- | --- |
| Privacy policy and terms | Legal review | Required when collecting data; in India check the DPDP Act |
| Account and data deletion | An in-app option | Privacy rights and trust |
| SEO | Google Search Console | People can find you |
| Product analytics | PostHog, Google Analytics | Shows what users actually do |
| Feedback and support | A form, an email address | Tells you what to fix |
| Cost alerts | Cloud billing alerts | Avoids surprise bills |
| Documentation | README, API docs | Others, and future you, can run it |

Mobile apps need a few extra things: React Native with Expo or Flutter, secure on-device storage, crash reporting, and Play Store or App Store review.

## Using AI prompts safely

The shorts suggest giving Claude one item at a time, which is a good habit. Make each request checkable:

> Add rate limiting to my login route. First explain your plan. Allow 5 attempts per minute, add a test that proves the 6th is blocked, and don’t change other files.

Then read the change, run the test and commit. “The AI added it” does not mean it works.

## Suggested learning order

1. Git, TypeScript, React.
2. Node, REST APIs, PostgreSQL.
3. Login and security basics.
4. Testing, Docker, GitHub Actions, deployment.
5. Monitoring and backups.
6. Caching, queues and scaling.

Build one small app, such as a task manager with login, and take it through every stage up to 8.
