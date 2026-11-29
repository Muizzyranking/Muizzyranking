# Hi, I'm Muiz 👋

I am a Software engineer. Backend is my specialty, and I work across the stack. I build APIs, background job systems, and AI integrations, mostly in Python, with Next.js and React on the frontend.

I'm open to remote, hybrid, and on-site roles. I can start immediately.

## Projects

### Settle

**What it is:** A web app that helps a small business collect payments by bank transfer and see who has paid.

**How it works:** Each business gets its own bank account details through Nomba's Virtual Account API. It can also send a payment link to a customer. When the customer pays, Nomba sends a webhook (an automatic message from one system to another), and Settle matches the transfer to the right payment on its own. Processing is idempotent: if the same webhook arrives twice, the payment is not counted twice. The ledger is append-only: records are added and never edited, so every balance can be traced back to its records. Recurring billing follows the calendar.

**Built with:** FastAPI, PostgreSQL, Redis, Next.js

### Insighta Labs

**What it is:** An API that stores user and demographic data and lets a client search it.

**How it works:** A client can search with a plain-language query, for example "Nigerian males under the age of 20". A rule-based parser (no AI model) understands queries like this. A client can also upload a CSV file, and the API stores each row as a database entry. A single upload of 500k+ rows takes under 40 seconds. Sign-in works in the browser (cookie flow) and from the command line (OAuth with PKCE). Access tokens are short-lived JWTs, and refresh tokens are single-use and stored hashed.

### Flint

**What it is:** A background job scheduler built from scratch. It does not use Celery or a Redis queue.

**How it works:** Jobs wait in an in-memory heap, ordered by priority. Aging raises the priority of a job the longer it waits, so low-priority jobs do not wait forever. A job can depend on other jobs (a dependency graph, also called a DAG), and a retry or a failure passes on to the jobs that depend on it. Jobs that keep failing go to a dead-letter queue (a holding place for failed jobs), and an alert fires when that queue reaches a set size.

**Built with:** FastAPI, PostgreSQL, Redis, Next.js

### Wallet Service

**What it is:** A wallet backend. A user holds a balance, adds money, and moves money between wallets.

**How it works:** Deposits go through Paystack. Webhook processing is idempotent, so a repeated Paystack webhook does not credit a wallet twice. Transfers are atomic: all the database writes in a transfer succeed together, or none of them do. Users sign in with Google OAuth and use JWTs. Other services call the API with scoped API keys.

**Built with:** Django, Django Ninja, PostgreSQL

### Galleria

**What it is:** An event photo platform that uses face recognition to match faces across photos.

**How it works:** RetinaFace finds the faces in each uploaded photo. ArcFace turns each face into an embedding (a list of numbers that describes the face). Embeddings are stored in PostgreSQL, and vector search finds the closest matches to a face. A Celery pipeline processes uploads in the background.

**Built with:** FastAPI, PostgreSQL, Redis, Celery, Next.js

## Work

- **Anvila**: An AI-agent manifest generator. A user describes an agent, the AI asks follow-up questions if the description lacks detail, then generates the files, and the user publishes them to GitHub. Led an 11-engineer team and shipped it in under a month. 100+ manifests were generated in the first week.
- **Taskingdom**: A task-based gaming platform with real-money rewards. Moved heavy operations to Celery and Redis. Response time dropped from 2-3 seconds to under 100ms.
- **Meerge Africa**: A food commerce platform with four services (Supplier, Delivery, Customer, Kitchen). Designed and led the Supplier service. Acted as backend lead for 8 weeks.

## Stack

- **Languages**: Python, TypeScript, JavaScript, SQL, Bash
- **Backend**: Django, Django REST Framework, Django Ninja, FastAPI, Flask, Celery, REST APIs, JWT, OAuth, RBAC
- **Frontend**: Next.js, React, Tailwind CSS, HTML, CSS
- **Databases**: PostgreSQL, Redis, MySQL
- **DevOps**: Docker, GitHub Actions, CI/CD, Nginx, Gunicorn, Uvicorn, AWS EC2, Linux, Git

## Learning

AI and machine learning.

## Contact

- Portfolio: [muizzyranking.me](https://muizzyranking.me)
- LinkedIn: [linkedin.com/in/muizzyrankin](https://linkedin.com/in/muizzyrankin)
- Email: oyebowaleabdulmuiz@gmail.com
---

# Blog posts
<!-- BLOG-POST-LIST:START -->
- [AI Can Build Your Software. So What Exactly Are You Paying a Developer For?](https://muizzyranking.me/blog/what-are-you-paying-a-developer-for-in-the-age-of-ai)
- [The Art of Git Is Dying](https://muizzyranking.me/blog/the-art-of-git-is-dying)
- [Why I Built My Own Rate Limiting Library for FastAPI](https://muizzyranking.me/blog/why-i-built-fastlimit)
- [My Experience With HNG: Two Tasks That Stuck With Me](https://muizzyranking.me/blog/my-experience-with-hng)
- [Understanding the Linux Shell: Aliases, Special Parameters, and Security](https://muizzyranking.me/blog/understanding-the-linux-shell-aliases-special-parameters-and-security)
<!-- BLOG-POST-LIST:END -->

---

> :wq
