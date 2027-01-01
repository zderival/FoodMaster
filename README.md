# FoodMaster

**Live demo:** https://foodmastersite.netlify.app

Enter the ingredients you have, compare up to five matching recipes (calories, protein, servings, cooking time, and what else you'd need to buy), then open one and cook from it one step at a time.

> The backend runs on Render's free tier. Between 10 pm and 8 am Eastern it goes to sleep, so the first search can take about 2 minutes while it starts up. After that, searches are fast.

A **Java 21** / **Spring Boot** REST API for personalized recipe generation, nutrition tracking, and AI-powered meal planning, with a plain HTML, CSS, and JavaScript frontend for the guest demo. FoodMaster combines traditional recipe search with intelligent recommendations, LLM-powered recipe generation, and nutrition-aware meal planning while emphasizing secure authentication, clean architecture, and performance optimization.

---

# Features

## Guest Features

* Search recipes by ingredients with optional filters (cuisine, diet, allergies, and preferences)
* View complete recipe details, including ingredients, instructions, and nutrition information

## Authenticated Features

* Secure JWT-based registration and login
* Save and manage favorite recipes
* AI-powered recipe generation using Gemini when Spoonacular returns no matching recipes
* Create and manage personalized nutrition profiles (diet, allergies, preferences, and fitness goals)
* Receive personalized recipe recommendations using a Priority Queue–based ranking algorithm
* View the 10 most recently viewed recipes
* Generate AI-powered weekly meal plans with support for regenerating individual days or meals

---

# Performance

| Feature                                | Before    | After    | Improvement       |
| --------------------------------------- | --------: | -------: | -----------------: |
| Recipe detail caching (single request)  | 1240 ms   | 434 ms   | **65% faster**      |
| Gemini response caching                 | 23,798 ms | 505 ms   | **98% faster**      |
| Recipe detail caching (under load, k6)  | 1.78 s    | 5.52 ms  | **~99.7% faster**   |

Load-tested with **k6**: 20 concurrent virtual users hitting a cached recipe endpoint sustained **~4,000+ requests/sec at p95 ~11ms with a 0% failure rate** across 40,000+ requests.

### Spoonacular API cost per search

| | Quota points per search |
| --- | ---: |
| Before | 7.73 |
| After | 1.30 (**83% fewer**) |

Each search used to call Spoonacular's `complexSearch` and then `/information` once for each of the 5 results. Search now takes everything it needs from the single `complexSearch` response. Full instructions and recipe-sized ingredient amounts load only when a user opens a recipe (`GET /recipes/{id}`, about 1.1 points the first time, then served from an in-memory cache). Measured with Spoonacular's `X-API-Quota-Request` response header on a single search before and after the change.

---

# Tech Stack

* **Java 21**
* **Spring Boot**
* **Spring Security + JWT** — Stateless authentication
* **Spring Cache** — Response caching
* **JPA (Hibernate)** — ORM and persistence
* **MySQL** — Relational database
* **Spoonacular API** — Recipe search and recommendations
* **Gemini API** — AI recipe generation and meal planning
* **Docker & Docker Compose** — Containerized deployment
* **Lombok** — Boilerplate reduction
* **HTML, CSS, JavaScript** — Frontend, no framework
* **Netlify, Render, TiDB Cloud** — Hosting for the frontend, backend, and database
* **JUnit 5 + MockMvc** — Integration testing against a real Spring context and security filter chain
* **k6** — Load and concurrency testing
* **GitHub Actions** — Continuous integration

---

# Deployment

| Piece    | Host                  | Details |
| -------- | --------------------- | ------- |
| Frontend | Netlify               | Plain HTML, CSS, and JavaScript; publishes only the `frontend/` folder and updates on every push to `main` |
| Backend  | Render (free, Docker) | Built from a multi-stage Dockerfile; fits the 512 MB memory limit (measured 255 MiB idle, 270.5 MiB after a search); deploys only after CI checks pass |
| Database | TiDB Cloud Starter    | MySQL-compatible, TLS-encrypted connections, same region as the backend (Oregon) |

* Secrets and the allowed CORS origins come from environment variables, so no live key is in the repository and a new frontend address needs no code change.
* A scheduled ping from 8 am to 10 pm Eastern keeps the free backend awake. It requests a cached recipe, so after the first ping following a restart it costs no Spoonacular points.

---

# Not Built Yet

The live demo covers the guest flow: search by ingredients, compare recipes, open one, and cook from its steps. Still missing from the demo page:

* **Accounts in the page.** The `/auth/register` and `/auth/login` endpoints exist, but the page has no login or register screen.
* **Personal features in the page.** Saved recipes, recently viewed, recommendations, nutrition profiles, and the meal planner exist as API endpoints only.
* **AI fallback for guests.** The Gemini fallback runs only for logged-in users, so guests never see AI-generated recipes.
* **Frontend tests.** The page is tested by hand in the browser; only the backend has automated tests.
* **Known quirks.** Some ingredient units read oddly (for example "4 servings parsley"), and recipe notes are separated from steps with a simple text rule (lines starting with "NOTE").

---

# How This Was Built

* **Written by me:** all backend code and all frontend logic (the fetch calls, response handling, parsing recipe steps, the "Also needed" matching, expand/collapse, the cooking view, and the error states).
* **AI-assisted:** the CSS styling and drafting this README. AI also acted as a tutor and reviewer: it explained new concepts, reviewed my diffs, and helped research hosting options, but did not write the application logic.
* **How I checked AI's work:** I described each design first, and every CSS chunk went in only after I could explain what each rule does. Every claim in this README was checked against my own tests and commit history.

---

# Architecture Highlights

* Stateless JWT authentication with Spring Security (no server-side sessions)
* DTO separation between external API responses and internal domain models
* Global exception handling using a centralized `GlobalExceptionHandler` with typed custom exceptions, including graceful handling of upstream Spoonacular rate-limit errors (mapped to `503` instead of a generic `500`)
* Spring Cache with `@Lazy` self-injection to resolve Spring AOP proxy limitations
* Custom `LLMCacheKeyGenerator` using normalized, sorted composite cache keys for deterministic LLM caching
* Priority Queue–based recommendation engine that scores recipes using nutrition-goal-specific formulas
* Stack-based recipe history that stores each user's 10 most recently viewed recipes with database-level deduplication
* Nested JPA entity relationships (`MealPlan → WeekPlan → DayPlan`) implemented using `@OneToMany` and `@JoinColumn`
* Custom `AuthenticationEntryPoint` to ensure unauthenticated requests correctly return `401 Unauthorized` rather than Spring Security's default `403 Forbidden`

---

# Testing

## Integration Testing

FoodMaster is covered by integration tests built with **MockMvc** and **`@SpringBootTest`**, exercising the full Spring context (real security filter chain, real database, `@Transactional` rollback after each test) rather than isolated unit mocks. Coverage includes:

* Unauthenticated access to protected endpoints correctly returns `401`
* Invalid input (e.g. an invalid nutrition goal) correctly returns `400` via `GlobalExceptionHandler`
* Duplicate user registration correctly returns `409`

## Load Testing

Load testing with **k6** was used to validate performance under concurrency and to surface bugs that unit/integration tests didn't catch. Full methodology and results are documented in [`LOAD_TESTING.md`](./LOAD_TESTING.md), including:

* Baseline vs. cached response times for recipe lookups
* Concurrent load against cached and uncached endpoints
* Full recommendation-engine path under load (real user, real saved recipe, real Spoonacular calls)

### Bugs Found Through Testing

Load and integration testing surfaced and led to fixes for three real production bugs:

1. **Missing 401 entry point** — unauthenticated requests were falling through to a default `403` instead of `401`; fixed with a custom `AuthenticationEntryPoint`.
2. **Null-pointer on optional filters** — `RecipeService.searchRecipes` threw an NPE when `allergies` was omitted from a search request; fixed with a null-safe fallback.
3. **Unhandled upstream rate limiting** — a Spoonacular `429` (rate limit) was falling through to a generic exception handler and returning `500` under concurrent load (97% failure rate in testing); fixed by explicitly catching `HttpClientErrorException` and returning a proper `503` with a clear message. Re-tested at ~12,000 requests with a 0.00% failure rate.

---

# REST API Endpoints

## Authentication

* `POST /auth/register`
* `POST /auth/login`

## Recipes

* `POST /recipes/search` — Search recipes using ingredients and optional filters
* `GET /recipes/{id}` — Retrieve recipe details (automatically records history for authenticated users)

## Saved Recipes

* `POST /saved/save`
* `DELETE /saved/remove`
* `GET /saved/getRecipes`

## Nutrition Profile

* `POST /profile/create`
* `GET /profile/get`
* `PUT /profile/update`
* `DELETE /profile/delete`

## Recommendations

* `GET /recommendations/getRecommendations`

## Recipe History

* `GET /history/recipes`

## Meal Planner

* `POST /mealplanner/createPlanner?weeks={1-4}`
* `GET /mealplanner/getPlanner`
* `PUT /mealplanner/updateDay`
* `PUT /mealplanner/updateMeal`

---

# Continuous Integration

Every push and pull request runs the integration test suite via **GitHub Actions** (`.github/workflows/tests.yml`), using a MySQL 8 service container with a health check, JDK 21, and secrets injected for the required API keys. k6 load tests are intentionally excluded from CI to avoid burning real third-party API quota on every push — they're run manually and documented in `LOAD_TESTING.md`.

---

# Running with Docker

## Prerequisites

* Docker Desktop installed and running

## 1. Clone the repository

```bash
git clone https://github.com/zderival/FoodMaster
cd FoodMaster
```

## 2. Create a `.env` file in the project root

```env
MYSQL_Password=your_mysql_root_password
spoonacualr_api_key=your_spoonacular_api_key
gemini_api_key=your_gemini_api_key
jwt_key=a_long_random_secret
```

Names are case-sensitive and must match exactly, including the `spoonacualr` spelling used in `application.properties`.

## 3. Start the application

```bash
docker compose up --build
```

The API will be available at:

```
http://localhost:8080
```

---

# Running Without Docker

1. Start a MySQL instance.
2. Create a database named `food_master`.
3. Configure your database credentials and API keys in `application.properties` (or environment variables).
4. Run the application using IntelliJ IDEA or:

```bash
mvn spring-boot:run
```