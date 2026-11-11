# ⚡ store-redis

Welcome to the **Store Redis Caching** project!
Now that you have built a complete website, set up your database, and orchestrated your services using Docker, it is time to take your application to the next level!
In this assignment, we will focus on performance optimization: making your backend run significantly faster, reducing database load, and handling high-traffic requests efficiently using **Redis caching**

## 📋 Table of Contents
- [📚 Resources](#-resources)
- [🎯 Assignments](#-assignments)
  - [Task 1: Docker Compose Redis Setup](#task-1-docker-compose-redis-setup)
  - [Task 2: API Connection & Verification](#task-2-api-connection--verification)
  - [Task 3: Redis Integration for `GET /api/items`](#task-3-redis-integration-for-get-apiitems)
  - [Task 4: Cache Invalidation](#task-4-cache-invalidation-post-put-delete)
  - [🏆 Bonus Challenge](#-bonus-challenge-dynamic-middleware-for-get-apiordersid)
- [✅ Verification & Deliverables](#-verification--deliverables)

---

## 📚 Resources

  🌐 [Official Redis Documentation](https://redis.io/) - Explore the official Redis website for comprehensive guides, CLI command references, architecture overviews, and official client libraries for Node.js.
> ★ *feel free to use any other resource you find online*

## 🎯 Assignments

### Task 1: Docker Compose Redis Setup
> **Objective:** Spin up a containerized Redis instance locally using Docker Compose.

* **Requirements:**
  1. Add the Redis service to your existing `docker-compose.yml`.
  2. Map port `6379` of the host to port `6379` inside the Redis container.
  3. Verify that running `docker compose up -d` successfully starts the Redis container without errors.

---

### Task 2: API Connection & Verification

* **Requirements:**
  1. Install your preferred Redis client library in `store-backend`:
     ```bash
     npm install redis
     ```
  2. Create a connection module (`redisClient.ts`) connecting to `localhost:6379`.
  3. Add a startup verification check (e.g., executing `.ping()`) to ensure the API logs a successful connection upon server boot.

---

### Task 3: Redis Integration for `GET /api/items`

* **Requirements:**
  1. On requests to `GET /api/items`:
     * **Cache Hit:** Check Redis for key `items:all`. If data exists, parse and return it immediately.
     * **Cache Miss:** If data does not exist, query MongoDB, store the result in Redis using `setex`, and return the data.
  2. **UI Verification:**
     * Open your browser's **Developer Tools** (Network tab) on the Store UI.
     * Perform the initial request to `/api/items` (**Cache Miss** — slower response time).
     * Refresh the page to trigger subsequent requests (**Cache Hit** — significantly faster sub-10ms response time).

---

### Task 4: Cache Invalidation (`POST`, `PUT`, `DELETE`)

* **Requirements:**
 Update your item mutation route handlers, After successfully executing the database operation, clear the existing cache by removing key `items:all`
    * `POST /api/items` (Create Item)
    * `PUT /api/items/:id` (Update Item)
    * `DELETE /api/items/:id` (Delete Item)
---

## 🏆 Bonus Challenge: Dynamic Middleware for `GET /api/orders/:id`

* **Requirements:**
  1. Create a custom middleware function (e.g., `cacheMiddleware`).
  2. Dynamically generate a Redis key using `req.originalUrl` (e.g., `cache:/api/orders/123`).
  3. If cached data exists in Redis, return the JSON payload immediately.
  4. If not, intercept/override `res.json` to store the payload in Redis under that specific URL key before returning the response.
  5. Attach this middleware specifically to the route `GET /api/orders/:id`.
