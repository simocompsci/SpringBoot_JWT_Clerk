# Student Portal Authentication

A practical example of integrating **Clerk authentication** with a **Next.js App Router frontend**, a **Spring Boot REST API secured with Spring Security**, and **PostgreSQL**.

This repository demonstrates how to authenticate users with Clerk while maintaining a local application user record in your own database.

## Stack

- **Clerk** — identity provider, sign-in, sign-up, and session management
- **Next.js App Router** — frontend and protected-page handling
- **Spring Boot + Spring Security** — stateless API authentication using Clerk session JWTs
- **PostgreSQL** — application data and local user records
- **Clerk webhooks + Svix** — secure synchronization of Clerk users with PostgreSQL

The student portal (grades, averages, and course cards) is only the demo domain. The authentication design can be adapted to other applications.

> **Credentials:** Never commit real credentials. Keep `frontend/.env*` and `backend/.env*` out of version control. Replace all example values with credentials from your own Clerk application and local database.

---

## 1. Architecture

There are two separate flows in this implementation:

1. **Request authentication:** a user signs in with Clerk, the frontend sends a Clerk session JWT to the Spring Boot API, and Spring Security validates it.
2. **User synchronization:** Clerk sends user lifecycle events to a backend webhook, which creates, updates, or deletes the corresponding local user record.

These flows work together, but they serve different purposes.

### 1.1 System architecture

```mermaid
flowchart TB
    subgraph Identity["Clerk — Identity Provider"]
        C["Clerk Dashboard<br/>Users, credentials and sessions"]
        S["Clerk Session<br/>Signed JWT"]
        W["Clerk Webhooks<br/>user.created / updated / deleted"]
        C --> S
    end

    subgraph Frontend["Next.js — Frontend"]
        B["User's Browser"]
        P["ClerkProvider + Clerk UI"]
        M["proxy.ts<br/>Protects frontend pages"]
        A["API client<br/>getToken()"]
        B <--> P
        P --> M
        P --> A
    end

    subgraph Backend["Spring Boot — REST API"]
        F["Spring Security<br/>JWT authentication filter"]
        V["JwtTokenService<br/>Verify JWT signature and claims"]
        R["StudentRepository<br/>Find user by Clerk ID"]
        SC["SecurityContext<br/>Authenticated Student principal"]
        API["Protected Controllers and Services"]
        WH["ClerkWebhookController<br/>Verify Svix signature"]
        CS["ClerkService<br/>Create / update / delete student"]
        F --> V --> R --> SC --> API
        WH --> CS
    end

    DB[("PostgreSQL<br/>students, courses, grades")]

    S -->|"Session JWT"| A
    A -->|"Authorization: Bearer JWT"| F
    R <--> DB
    CS <--> DB
    W -->|"HTTPS POST + Svix signature"| WH

    classDef identity fill:#e8e7ff,stroke:#7770c9,color:#242044
    classDef frontend fill:#e5f2ff,stroke:#4b8dcc,color:#172c43
    classDef backend fill:#e6f5ea,stroke:#4d9663,color:#183522
    classDef database fill:#fff1d9,stroke:#c58b36,color:#493313
    class C,S,W identity
    class B,P,M,A frontend
    class F,V,R,SC,API,WH,CS backend
    class DB database
```

### 1.2 Request authentication flow

The normal authenticated API request works as follows:

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Browser
    participant Clerk
    participant Next as Next.js
    participant Spring as Spring Security
    participant DB as PostgreSQL
    participant API as REST Controller

    User->>Browser: Open application
    Browser->>Clerk: Sign in / restore session
    Clerk-->>Browser: Authenticated session

    Browser->>Next: Request protected page
    Next->>Clerk: Check session using Clerk middleware
    Clerk-->>Next: Session is valid
    Next-->>Browser: Allow page access

    Browser->>Clerk: getToken()
    Clerk-->>Browser: Clerk session JWT
    Browser->>Spring: API request + Bearer JWT

    Spring->>Spring: Verify JWT signature and validity
    Spring->>Spring: Extract Clerk user ID (sub)
    Spring->>DB: Find student by clerk_id
    DB-->>Spring: Student record
    Spring->>Spring: Set SecurityContext principal
    Spring->>API: Continue authenticated request
    API-->>Browser: Return authorized data
```

**What each component does:**

| Component | Responsibility |
| --- | --- |
| Clerk | Authenticates the user and issues a signed session JWT. |
| Next.js `ClerkProvider` | Makes Clerk's authentication state and hooks available to the frontend. |
| Next.js `proxy.ts` | Protects frontend routes such as `/workspace`. |
| Frontend API client | Obtains a session JWT with `getToken()` and attaches it to API requests. |
| Spring Security filter | Validates the incoming JWT and establishes the authenticated principal. |
| `JwtTokenService` | Verifies the Clerk JWT using the configured public key and extracts its subject. |
| `StudentRepository` | Resolves the Clerk user ID to the local student record. |
| PostgreSQL | Stores the local application user and domain data. |
| REST controllers | Handle requests using the authenticated `Student` principal. |

### 1.3 User synchronization flow

A Clerk user and a local application user are not automatically the same database record. This repository uses webhooks to keep a local `Student` record synchronized with Clerk.

```mermaid
sequenceDiagram
    autonumber
    participant Clerk
    participant Svix as Webhook delivery
    participant Controller as ClerkWebhookController
    participant Service as ClerkService
    participant DB as PostgreSQL

    Clerk->>Svix: User lifecycle event
    Svix->>Controller: POST /api/webhooks/clerk<br/>Payload + Svix headers
    Controller->>Controller: Verify Svix signature
    Controller->>Controller: Read event type and payload
    Controller->>Service: Process user event

    alt user.created
        Service->>DB: Insert or upsert Student
    else user.updated
        Service->>DB: Update Student
    else user.deleted
        Service->>DB: Delete Student
    end

    Controller-->>Svix: HTTP 200 OK
```

The webhook endpoint is public in Spring Security because Clerk cannot provide a user's session JWT when delivering an event. It is **not unauthenticated in the security sense**: the controller verifies the Svix signature using the webhook signing secret before processing the event.

### 1.4 Important security boundaries

- **Clerk owns identity.** Passwords, email verification, sessions, and social login are managed by Clerk. This application does not store passwords or implement its own login endpoint.
- **Next.js protects pages.** The Clerk middleware in `proxy.ts` prevents unauthenticated users from opening protected frontend routes.
- **Spring Security protects the API.** Frontend route protection is not sufficient. A user can call the API directly, so the backend independently validates every protected request.
- **PostgreSQL stores application users.** The `students` table contains a local representation of a Clerk user. Its unique `clerk_id` column links the two systems.
- **Webhooks synchronize identity data.** The backend does not create a local user through a frontend registration request. Clerk's `user.created` event triggers local user creation.

In short:

```text
Next.js proxy.ts          → Can this user access the frontend page?
Spring Security           → Is this API request authenticated?
Clerk webhook + Svix      → Is this user lifecycle event authentic?
PostgreSQL                 → Does this Clerk user have a local application record?
```

---

## 2. Authentication lifecycle

### 2.1 First sign-in

1. The browser opens the application. `frontend/app/layout.tsx` wraps the frontend in `<ClerkProvider>`.
2. The user opens `/sign-in`, which renders Clerk's `<SignIn>` component.
3. Clerk handles the authentication process and creates a session.
4. The user is redirected to `/workspace`.
5. `frontend/proxy.ts` checks the Clerk session and protects the workspace route.
6. Clerk sends a `user.created` webhook to `POST /api/webhooks/clerk`.
7. `ClerkWebhookController` verifies the Svix signature.
8. `ClerkService` extracts the Clerk user ID, primary email, first name, and last name, then creates the local `Student` record.
9. The frontend calls `getToken()` and sends the resulting JWT to the Spring Boot API.
10. Spring Security validates the JWT, extracts the `sub` claim, and looks up the matching student using `StudentRepository.findByClerkId()`.
11. The authenticated `Student` is placed in the Spring Security context.
12. The controller can now access the current student using `@AuthenticationPrincipal`.

> **First-sign-in timing:** Clerk webhook delivery is asynchronous. The frontend may make an API request before the `students` row has been created. In that case, this implementation returns `401 No local user record for this token`. Once the webhook is processed, the request can succeed. If the issue persists, check your webhook configuration and delivery logs.

### 2.2 Subsequent sign-ins and API requests

On later visits:

1. Clerk restores the existing session.
2. `proxy.ts` allows access to protected pages when the session is valid.
3. The frontend obtains a current session JWT using `getToken()`.
4. The API client attaches it to the request:

   ```http
   Authorization: Bearer <clerk-session-jwt>
   ```

5. Spring Security validates the JWT and resolves the local student.
6. The controller receives the authenticated principal.
7. Clerk sends `user.updated` or `user.deleted` events when the user's identity record changes.

The backend does not create a new local student on every API request.

### 2.3 Invalid or missing tokens

| Situation | Expected behavior |
| --- | --- |
| Missing `Authorization` header | Protected endpoint rejects the request. |
| Header is not a Bearer token | The filter does not authenticate the request; protected access is denied. |
| Invalid or expired JWT | Authentication fails with `401`. |
| Valid JWT but no matching local student | Authentication fails with `401 No local user record for this token`. |
| Valid JWT and matching student | The controller receives the authenticated `Student` principal. |
| `POST /api/webhooks/clerk` | No user JWT required; a valid Svix signature is required. |

### 2.4 Webhook events

| Clerk event | Backend action |
| --- | --- |
| `user.created` | Creates or upserts the local student. |
| `user.updated` | Updates the existing student. |
| `user.deleted` | Deletes the local student. |

The webhook controller:

1. Reads the raw request body and Svix headers.
2. Verifies the webhook signature using `CLERK_WEBHOOK_SIGNING_SECRET`.
3. Parses the event type and event data.
4. Calls `ClerkService` to process supported user events.
5. Returns `200 OK` when processing succeeds.
6. Returns an error response when verification or processing fails, allowing Clerk to retry delivery.

---

## 3. Repository files involved in authentication

The following files are the main implementation points. Paths are relative to the repository root.

### 3.1 Frontend

| File | Purpose |
| --- | --- |
| `frontend/app/layout.tsx` | Wraps the application in `<ClerkProvider>`. |
| `frontend/app/(auth)/layout.tsx` | Layout for authentication pages. |
| `frontend/app/(auth)/sign-in/[[...sign-in]]/page.tsx` | Renders Clerk's `<SignIn>` component. |
| `frontend/proxy.ts` | Clerk middleware that protects `/workspace(.*)`. |
| `frontend/app/page.tsx` | Public landing page with signed-in/signed-out UI. |
| `frontend/app/workspace/layout.tsx` | Protected workspace layout, including Clerk's `<UserButton />`. |
| `frontend/lib/api.ts` | Axios client and helper that attaches the Clerk session token. |
| `frontend/services/Grades.ts` | Example authenticated API service. |
| `frontend/services/Stats.ts` | Another example authenticated API service. |
| `frontend/package.json` | Frontend dependencies, including Clerk, Axios, Next.js, and React. |

### 3.2 Backend

| File | Purpose |
| --- | --- |
| `backend/pom.xml` | Declares Spring Security, JPA, PostgreSQL, JWT, Svix, and other dependencies. |
| `backend/src/main/resources/application.properties` | Database configuration and Clerk property mapping. |
| `backend/src/main/java/com/example/backend/BackendApplication.java` | Spring Boot entry point. |
| `backend/src/main/java/com/example/backend/Config/SecurityConfig.java` | Stateless security configuration, CORS, public webhook route, and filter setup. |
| `backend/src/main/java/com/example/backend/Config/JwtAuthenticationFilter.java` | Reads the Bearer token, resolves the local student, and sets the security principal. |
| `backend/src/main/java/com/example/backend/Service/JwtTokenService.java` | Loads the Clerk public key and verifies/parses session JWTs. |
| `backend/src/main/java/com/example/backend/Controller/ClerkWebhookController.java` | Receives Clerk events and verifies Svix signatures. |
| `backend/src/main/java/com/example/backend/Service/ClerkService.java` | Creates, updates, and deletes local students from webhook events. |
| `backend/src/main/java/com/example/backend/Entity/Student.java` | Local user entity; `clerk_id` links it to Clerk. |
| `backend/src/main/java/com/example/backend/Repository/StudentRepository.java` | Finds local users by Clerk ID. |

### 3.3 Files unrelated to the authentication mechanism

The following are part of the student portal demo. You do not need to copy them to reuse the authentication flow:

```text
backend/
  Entity/Course.java
  Entity/Grade.java
  enums/ExamType.java
  enums/StudentStatus.java
  DTO/
  Controller/GradesController.java
  Controller/StatsController.java
  Service/GradeService.java
  Service/StatsService.java
  Repository/GradeRepository.java

frontend/
  app/workspace/page.tsx
  app/workspace/grades/page.tsx
  app/workspace/_components/
  lib/types.ts
  lib/workspace.ts
```

The grades and statistics controllers are still useful examples of how to use `@AuthenticationPrincipal Student student` to scope data to the authenticated user.

### 3.4 Minimal files to reuse the authentication flow

**Frontend**

```text
app/
  layout.tsx
  (auth)/
    layout.tsx
    sign-in/
      [[...sign-in]]/
        page.tsx
proxy.ts
lib/
  api.ts
```

Add a protected layout with `<UserButton />` if you want profile and sign-out controls.

**Backend**

```text
pom.xml
src/main/resources/application.properties
src/main/java/.../
  Config/
    SecurityConfig.java
    JwtAuthenticationFilter.java
  Service/
    JwtTokenService.java
    ClerkService.java
  Controller/
    ClerkWebhookController.java
  Entity/
    Student.java
  Repository/
    StudentRepository.java
```

You will also need the corresponding environment variables, database table, and Clerk webhook configuration described below.

---

## 4. Run the project locally

Follow these steps in order. You need your own Clerk application and local PostgreSQL database.

### 4.1 Prerequisites

Install the following:

| Requirement | Version / notes |
| --- | --- |
| JDK | 25 (configured in `backend/pom.xml`) |
| Node.js | 20+; Node 22 LTS is recommended for Next.js 16 |
| npm | Included with Node.js |
| PostgreSQL | 14+ |
| Clerk account | Create a Clerk application |
| ngrok | Optional, but useful for exposing the local webhook endpoint |

The repository includes the Maven wrapper, so you do not need to install Maven globally.

### 4.2 Configure Clerk

1. Create an application in the [Clerk Dashboard](https://dashboard.clerk.com/).
2. Enable the sign-in methods you want to support.
3. Copy the **Publishable Key** and **Secret Key**.
4. Find the PEM public key used to verify your Clerk session tokens in the Clerk Dashboard's JWT/session settings.
5. You will configure the webhook signing secret in step 4.6.

Make sure the frontend and backend use credentials from the **same Clerk application**.

> This repository currently defines a `/sign-in` page. If you want users to sign up through a dedicated page, add `app/(auth)/sign-up/[[...sign-up]]/page.tsx` using Clerk's `<SignUp>` component, or invite users through the Clerk Dashboard.

### 4.3 Create the PostgreSQL database

Create a database named `student_portal`:

```bash
psql -U postgres -c "CREATE DATABASE student_portal;"
```

The default database configuration is:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/student_portal
spring.datasource.username=postgres
spring.datasource.password=password
```

Update these values in `backend/src/main/resources/application.properties` if your local PostgreSQL configuration differs.

For local development, Hibernate uses:

```properties
spring.jpa.hibernate.ddl-auto=update
```

This allows the application to create or update the tables automatically. Use database migrations and `validate` in production.

### 4.4 Configure the backend environment

Create a file named `backend/.env`.

The backend loads it through this configuration:

```properties
spring.config.import=optional:file:.env[.properties]
```

Add the following values:

```properties
CLERK_WEBHOOK_SIGNING_SECRET=whsec_your_webhook_signing_secret
CLERK_JWT_PUBLIC_KEY=-----BEGIN PUBLIC KEY-----MIIBIjAN...your-public-key...IDAQAB-----END PUBLIC KEY-----
CLERK_JWT_ISSUER=https://your-instance.clerk.accounts.dev
CLERK_JWT_AUDIENCE=http://localhost:3000/
```

**Important formatting details:**

- Do not use `export`.
- Do not surround values with quotes.
- Keep `CLERK_JWT_PUBLIC_KEY` on one line, including the PEM header and footer.
- The backend loader removes the PEM markers and whitespace before parsing.
- `CLERK_JWT_ISSUER` and `CLERK_JWT_AUDIENCE` are configuration values, but issuer and audience enforcement are currently commented out in `JwtTokenService`. See the production notes before deploying.

The backend maps these environment variables in `application.properties`:

```properties
clerk.webhook.signing-secret=${CLERK_WEBHOOK_SIGNING_SECRET}
clerk.jwt.public-key=${CLERK_JWT_PUBLIC_KEY}
clerk.jwt.issuer=${CLERK_JWT_ISSUER}
clerk.jwt.audience=${CLERK_JWT_AUDIENCE}
```

**Run the backend from inside the `backend/` directory.** The `.env` import uses a relative path, so starting the application from the repository root may prevent it from finding the file.

### 4.5 Start the Spring Boot backend

From the repository root:

```bash
cd backend
./mvnw spring-boot:run
```

On Windows PowerShell:

```powershell
cd backend
.\mvnw.cmd spring-boot:run
```

The backend should be available at:

```text
http://localhost:8081
```

If startup fails while parsing the public key, check that `CLERK_JWT_PUBLIC_KEY` is present and formatted as a single-line PEM value.

### 4.6 Expose the webhook endpoint

Clerk needs a publicly reachable HTTPS URL to deliver webhook events to your local backend.

Start ngrok in another terminal:

```bash
ngrok http 8081
```

Copy the HTTPS forwarding URL generated by ngrok. In the Clerk Dashboard:

1. Open your application's **Webhooks** settings.
2. Add an endpoint using the ngrok URL:

   ```text
   https://your-ngrok-url.ngrok-free.app/api/webhooks/clerk
   ```

3. Subscribe to these events:
   - `user.created`
   - `user.updated`
   - `user.deleted`
4. Save the endpoint.
5. Copy its **Signing Secret**. This is different from your Clerk Secret Key.
6. Set the value in `backend/.env`:

   ```properties
   CLERK_WEBHOOK_SIGNING_SECRET=whsec_your_webhook_signing_secret
   ```

7. Restart the backend if you changed the environment file.
8. Use the Clerk Dashboard's webhook testing or retry feature to test delivery.

The webhook route is intentionally public in `SecurityConfig`, but the controller must verify the Svix signature. Do not remove this verification.

**Keep ngrok running while testing sign-up and user updates.** If its forwarding URL changes, update the webhook endpoint in Clerk.

### 4.7 Configure the frontend environment

Create `frontend/.env.local`:

```env
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_your_publishable_key
CLERK_SECRET_KEY=sk_test_your_secret_key
NEXT_PUBLIC_API_URL=http://localhost:8081
```

Notes:

- `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` is exposed to the browser and is required by Clerk's frontend integration.
- `CLERK_SECRET_KEY` is server-side only. Never prefix it with `NEXT_PUBLIC_`.
- `NEXT_PUBLIC_API_URL` is the backend base URL. The API client appends `/api/v1` for application endpoints.

### 4.8 Start the Next.js frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Open:

```text
http://localhost:3000
```

To test a production build locally:

```bash
npm run build
npm start
```

### 4.9 Verify the complete flow

1. Make sure PostgreSQL is running.
2. Start the Spring Boot backend.
3. Start ngrok and confirm that the Clerk webhook endpoint uses its current HTTPS URL.
4. Start the Next.js frontend.
5. Open `http://localhost:3000`.
6. Click **Log in** and sign in with a test Clerk account.
7. Confirm that the user appears in the Clerk Dashboard.
8. Check that the webhook created the local student:

   ```bash
   psql -U postgres -d student_portal \
     -c "SELECT clerk_id, email, first_name, last_name FROM students;"
   ```

9. Confirm that the browser reaches `/workspace`.
10. Confirm that the Overview and Grades pages can retrieve authenticated API data.
11. Update the user's first or last name in Clerk and verify that the local row is updated.
12. Delete a test user in Clerk and verify that the local row is deleted.

The authentication flow creates the `students` row only. It does not seed courses or grades. Add demo portal data separately if you want the Overview and Grades pages to display information.

---

## 5. API reference

### Public endpoint

| Method | Path | Authentication |
| --- | --- | --- |
| `POST` | `/api/webhooks/clerk` | No user JWT; requires a valid Svix signature. |

### Protected endpoints

All other application endpoints require a Clerk session JWT:

```http
Authorization: Bearer <clerk-session-jwt>
```

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/api/v1/grades` | Returns grades for the authenticated student. |
| `GET` | `/api/v1/stats/courses/average` | Returns course averages. |
| `GET` | `/api/v1/stats/semesters/average` | Returns semester averages. |

### Accessing the authenticated user

Controllers can access the current student through Spring Security:

```java
@AuthenticationPrincipal Student student
```

Use this principal to scope database queries to the authenticated user. Do not trust a student ID supplied by the browser in a request body or query parameter to decide whose data should be returned.

---

## 6. Environment variable reference

### Frontend

| Variable | Required | Purpose |
| --- | --- | --- |
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Yes | Clerk browser-side key used by `<ClerkProvider>` and Clerk components/hooks. |
| `CLERK_SECRET_KEY` | Yes | Server-side Clerk secret key. Never expose it to the browser. |
| `NEXT_PUBLIC_API_URL` | Yes | Spring Boot API base URL, without `/api/v1`. |

### Backend

| Variable | Required | Purpose |
| --- | --- | --- |
| `CLERK_WEBHOOK_SIGNING_SECRET` | Yes | Svix signing secret used to verify webhook requests. |
| `CLERK_JWT_PUBLIC_KEY` | Yes | PEM public key used to verify Clerk session JWT signatures. |
| `CLERK_JWT_ISSUER` | Configured | Expected JWT issuer. Enforcement is currently commented out in `JwtTokenService`. |
| `CLERK_JWT_AUDIENCE` | Configured | Expected JWT audience. Enforcement is currently commented out in `JwtTokenService`. |

### Database

The current defaults in `backend/src/main/resources/application.properties` are:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/student_portal
spring.datasource.username=postgres
spring.datasource.password=password
```

For a real deployment, use environment-specific configuration and a dedicated database user with only the permissions it needs.

---

## 7. Troubleshooting

### `401 No local user record for this token`

The JWT is valid, but the backend cannot find a matching `students.clerk_id` record.

Check:

- The Clerk webhook URL is correct and uses HTTPS.
- The backend is reachable through ngrok.
- The webhook subscribes to `user.created`.
- `CLERK_WEBHOOK_SIGNING_SECRET` matches the signing secret for that endpoint.
- The webhook was delivered successfully.
- The `students` table contains the Clerk user ID.

This can happen briefly after first sign-in because webhook delivery is asynchronous. Check the Clerk webhook delivery logs and retry the event if necessary.

### `401 Invalid or expired token`

Check:

- The frontend and backend use the same Clerk application.
- `CLERK_JWT_PUBLIC_KEY` belongs to that application.
- The token has not expired. Sign out and sign in again as a quick test.
- If issuer/audience validation has been enabled, the expected values match the token claims.

### Backend fails to start with a public-key parsing error

Check `backend/.env`:

- Keep `CLERK_JWT_PUBLIC_KEY` on one line.
- Remove surrounding quotes.
- Include the PEM header/footer and valid Base64 key material.
- Restart the backend after changing the file.
- Start Spring Boot from the `backend/` directory so the relative `.env` path resolves correctly.

### Webhook returns `400`

Check:

- The endpoint path is `/api/webhooks/clerk`.
- You used the **webhook signing secret**, not the Clerk Secret Key.
- The ngrok URL in Clerk matches the currently running tunnel.
- The controller receives the raw request body needed for Svix verification.
- The event type is one of the supported subscriptions.

### CORS error in the browser

`SecurityConfig` currently allows this origin:

```text
http://localhost:3000
```

If your frontend uses another origin, update the allowed origins in `SecurityConfig`:

```java
config.setAllowedOrigins(List.of("http://localhost:3000"));
```

Restart the backend after changing the configuration. In deployment, allow only the actual frontend origin(s) you use.

### User signs in but `/workspace` redirects to `/sign-in`

Check:

- The Clerk environment keys are present and valid.
- `frontend/proxy.ts` is being picked up by Next.js.
- The Clerk application allows the current domain/origin.
- The sign-in route exists at `/sign-in`.
- The sign-in redirect configuration points to `/workspace`.

### Student insertion fails for a new Clerk user

The `Student` entity currently declares these fields as non-null:

```text
clerk_id
first_name
last_name
email
```

`ClerkService` reads the primary email and names from the Clerk webhook payload. Depending on the sign-in method and profile, a user may not have all these fields populated. Ensure the Clerk profile supplies the required values, or make the relevant entity/database fields nullable if your application allows it.

### Database connection refused

Check:

- PostgreSQL is running.
- The `student_portal` database exists.
- The datasource URL, username, and password are correct.
- Port `5432` is not occupied by another PostgreSQL instance.

### Port already in use

Default ports:

| Service | Port |
| --- | --- |
| Next.js frontend | `3000` |
| Spring Boot backend | `8081` |
| PostgreSQL | `5432` |

If you change the backend port, update `NEXT_PUBLIC_API_URL` and the ngrok command. If you change the frontend origin, update the CORS allowed origins.

---

## 8. Production and security considerations

This repository is a learning and local-development example. Review the following before using the implementation in production.

1. **Enable issuer and audience validation.**  
   `JwtTokenService` currently verifies the JWT signature using `verifyWith(publicKey)`, but the `requireIssuer(issuer)` and `requireAudience(audience)` checks are commented out. Enable and test the appropriate claim validation against actual Clerk session tokens. Do not assume that merely configuring the environment variables enforces these checks.

2. **Use environment-specific secrets.**  
   Keep test keys out of production. Store production secrets in a secure secrets manager and rotate any credentials that may have been exposed.

3. **Restrict CORS.**  
   Replace the hardcoded `http://localhost:3000` origin with the exact frontend origin used in production.

4. **Reduce verbose security logging.**  
   The current configuration sets `logging.level.org.springframework.security=TRACE`. Use an appropriate production log level and avoid exposing sensitive request or authentication details.

5. **Use database migrations.**  
   Replace `spring.jpa.hibernate.ddl-auto=update` with a migration-based approach such as Flyway or Liquibase, and use `validate` in production.

6. **Use HTTPS.**  
   Serve the frontend, backend API, and webhook endpoint over HTTPS.

7. **Keep webhook signature verification.**  
   The webhook endpoint is public by design, but Svix signature verification is essential to prevent forged user lifecycle events.

8. **Do not add a separate password login unnecessarily.**  
   Clerk owns passwords and sessions. The backend acts as a resource server that validates Clerk-issued JWTs. The `BCryptPasswordEncoder` bean in `SecurityConfig` is not used by this Clerk flow and can be removed if nothing else needs it.

9. **Handle webhook eventual consistency.**  
   A user can have a valid Clerk session before the local student record exists. Design the frontend to handle this temporary state instead of treating every such response as a permanently invalid session.

10. **Review required profile fields.**  
    Clerk may omit first or last names depending on the authentication method. Decide whether these fields really need to be non-null in your own application.

11. **Consider webhook reliability and idempotency.**  
    Webhook deliveries may be retried. Make event processing safe to repeat, and consider tracking processed event IDs if your application needs stronger duplicate-event protection.

---

## 9. Quick reference

| Item | Local value |
| --- | --- |
| Frontend | `http://localhost:3000` |
| Backend API | `http://localhost:8081` |
| Clerk webhook | `POST http://localhost:8081/api/webhooks/clerk` |
| PostgreSQL | `postgresql://localhost:5432/student_portal` |
| Protected frontend routes | `/workspace(.*)` |
| Public frontend page | `/` |
| Sign-in page | `/sign-in` |

### Startup order

Open separate terminals and run:

```bash
# 1. Start PostgreSQL using your system's service manager

# 2. Start the backend
cd backend
./mvnw spring-boot:run

# 3. Expose the webhook endpoint (separate terminal)
ngrok http 8081

# 4. Configure the Clerk webhook with the ngrok HTTPS URL

# 5. Start the frontend (separate terminal)
cd frontend
npm install
npm run dev

# 6. Open the application
# http://localhost:3000
```

---

## 10. Further reading

- [Clerk documentation](https://clerk.com/docs)
- [Clerk Next.js documentation](https://clerk.com/docs/nextjs/getting-started/quickstart)
- [Clerk webhooks documentation](https://clerk.com/docs/webhooks/overview)
- [Svix documentation](https://docs.svix.com/)
- [Spring Security documentation](https://docs.spring.io/spring-security/reference/)
- [Spring Boot documentation](https://docs.spring.io/spring-boot/)
