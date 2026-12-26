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



## EXAMPLE
-----------------------------------------------------------------
# End-to-End Flow of a Food Ordering App (like Swiggy or Zomato)
 
> This is how such an app is typically built, not the confirmed internal design of Swiggy or Zomato.
 
## One order, start to finish
 
1. **Open the app:** Images come from a CDN. Your location goes to the backend, which finds nearby restaurants using a geographic index, with popular results cached.
2. **Log in:** You enter your phone number and an OTP. The server rate-limits attempts and issues a session token.
3. **Search:** Typing is debounced and sent to a search engine such as Elasticsearch, which handles typos and ranking. Results are paginated.
4. **Add to cart:** The screen updates instantly, while the server rechecks price and stock. It never trusts prices sent by the phone.
5. **Pay:** The backend creates an order marked "payment pending", and a payment gateway takes the money. An idempotency key stops a retry creating a second charge.
6. **Confirm:** The gateway sends a signed webhook. The server verifies it, then marks the order "paid".
7. **Notify:** An "order paid" event goes into a queue such as Kafka. The restaurant, delivery-matching and notification services each act on it.
8. **Assign a rider:** Matching considers distance, food preparation time and rider availability.
9. **Track:** The rider's phone sends its location every few seconds, and your app receives updates over WebSockets or by polling.
10. **Finish:** The order is marked delivered, then invoicing, rider payout, rating and analytics run in the background.
 
## When things go wrong
 
| Problem | How it's handled |
|---|---|
| Money debited, no confirmation | Check status with the gateway; reconcile or refund |
| A service is slow | Timeouts and circuit breakers |
| Dinner-time rush | More stateless servers behind load balancers; queues absorb spikes |
| Bad release | Roll out to a few users first, then roll back if errors rise |
| Database failure | Switch to a replica; restore from backups if data is damaged |
 
## Behind the scenes
 
- **Before release:** Code review, automated tests, a staging environment and feature flags.
- **Security:** Encrypted traffic, role checks (a customer can't edit a menu) and card data kept with the payment provider.
- **Monitoring:** Dashboards for errors, p95 latency and payment success rate, with alerts to an on-call engineer.
 
## Your first version
 
You would need only one backend, PostgreSQL, a payment gateway and a simple order status field. Kafka, separate services and live matching come with scale.
 
---
 
# Second Example: Instagram
 
> **How to read this:** ✅ means Instagram's engineers or published talks have described it (mostly 2016–2018, so it may have changed). 🔹 means a typical choice for such a feature, not confirmed for Instagram.
 
## One post, start to finish
 
1. You log in and pick a photo or reel. The app compresses it and uploads it.
2. The server checks your session and stores the file in media storage.
3. Background jobs create different sizes and video qualities, and run safety checks.
4. Post details (author, caption, file link) are saved.
5. Followers' feeds are updated or built when they open the app, then ranked.
6. Media is delivered through a CDN. Likes, comments and notifications follow.
 
## Tools by feature, and what could go wrong with an alternative
 
An alternative is not always wrong. It becomes a problem under the condition described.
 
| Feature | Tool | Why | Alternative and where it can go wrong |
|---|---|---|---|
| Backend | ✅ Python + Django | Fast to build; login and security basics included | **Microservices from day one:** a small team spends its time on deployment and network failures |
| Core data | ✅ PostgreSQL | Relations and transactions for users and posts | **Schema-less database:** duplicate or orphaned records unless your code enforces the rules |
| Feed, inbox, fraud detection | ✅ Cassandra | Handles heavy writes across many servers | **One SQL server:** becomes a write bottleneck at large scale. **Cassandra too early:** no flexible joins and more operational work |
| Follows, likes (social graph) | ✅ TAO (Meta's own) | Very fast reads of who is connected to what | **Repeated SQL joins without caching:** slow pages for popular accounts. A graph database is possible but adds another system to run |
| Caching | ✅ Memcached | Avoids repeating the same database reads | **No cache:** database overload. **Cache without expiry rules:** stale counts, or private posts still visible |
| Background jobs | ✅ Celery + RabbitMQ | Slow work happens after the response | **Doing it inside the request:** uploads hang or time out. **Threads in the web server:** jobs vanish on restart |
| Photo and video files | ✅ Everstore (Meta's own); 🔹 S3 for you | Built for huge numbers of files | **Files in the database:** large, slow backups. **App server disk:** other servers can't see the file |
| Media delivery | 🔹 CDN | Serves from near the viewer | **Direct from your server:** slow for distant users and high bandwidth load |
| Video processing | 🔹 FFmpeg | Makes several qualities | **Original file only:** buffering on weak mobile networks |
| Feed ordering | 🔹 Machine learning ranking | Shows likely interesting posts first | **Time order only:** simpler and fine early on, but good posts get buried |
| Search | 🔹 Elasticsearch | Typo handling and ranking | **SQL `LIKE '%text%'`:** slow on large tables without a suitable index |
| Direct messages | 🔹 MQTT or WebSockets | Instant two-way delivery | **Frequent polling:** drains battery and floods the server |
| Notifications | 🔹 APNs and FCM | Reach phones when the app is closed | **WebSockets alone:** nothing arrives once the connection closes |
 
## The key design choice: building the feed
 
- **Push (copy each post into followers' feeds):** fast to read, but one celebrity post causes millions of writes.
- **Pull (collect posts when the user opens the app):** cheap to write, but slow for someone following many accounts.
- **Hybrid:** push for most accounts and pull for very popular ones.
 
## If you build a small version
 
Use Django or Node, PostgreSQL, object storage with a CDN, and one job queue. Build the feed with a simple query first. Add the rest when measurements show you need it.
 
## Sources
 
- https://opensource.com/article/18/10/instagram-scaled-infrastructure
- https://www.infoq.com/news/2018/11/instagram-across-continents/
- https://speakerdeck.com/carljm/instagram-under-the-hood
- https://b.hatena.ne.jp/site/www.instagram-engineering.com (excerpts of Instagram Engineering posts)
 
