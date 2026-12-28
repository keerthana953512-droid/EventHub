# EventHub — Event Management & Resource Allocation Platform

A full‑stack, production‑style college project built with **React**, **Spring Boot**, and **MySQL**.

EventHub lets **Clients** browse decoration designs (with photos and prices), request event
bookings, and confirm them; **Planners** manage events, resources and staff allocation; and
**Staff** update setup/maintenance status for the events they're assigned to.

---

## 1. Tech Stack

| Layer      | Technology                                             |
|------------|---------------------------------------------------------|
| Frontend   | React 18, React Router 6, Axios, Context API             |
| Backend    | Spring Boot 3 (Web, Data JPA, Security, Validation), JWT |
| Database   | MySQL 8                                                  |
| Auth       | JWT (stateless), BCrypt password hashing, role-based ACL |

## 2. Project Structure

```
eventhub/
├── database/
│   └── schema.sql              # DB schema + seed data (users, designs, resources)
├── backend/                    # Spring Boot API (port 8080)
│   └── src/main/java/com/eventhub/
│       ├── model/               # JPA entities
│       ├── repository/          # Spring Data repositories
│       ├── dto/                 # Request/response payloads
│       ├── service/             # Business logic
│       ├── controller/          # REST controllers
│       ├── security/            # JWT filter, util, user details
│       ├── config/              # Security + CORS config
│       └── exception/           # Global exception handling
└── frontend/                   # React SPA (port 3000)
    └── src/
        ├── api/                 # Axios service layer
        ├── context/             # Auth context (JWT, role)
        ├── components/
        │   ├── auth/            # Login / Register
        │   ├── client/          # Design gallery, booking, confirmation
        │   ├── planner/         # Dashboard, resources, allocations
        │   ├── staff/           # Setup/status dashboard
        │   └── common/          # Navbar, PrivateRoute, Loader
        └── styles/
```

## 3. Getting Started

### 3.1 Database

```bash
mysql -u root -p < database/schema.sql
```

This creates the `eventhub` database, all tables, and seed data:
- 3 demo users (see table below)
- 6 decoration design packages with prices & images
- A handful of sample resources (venues, equipment, staff)

| Username  | Password    | Role    |
|-----------|-------------|---------|
| planner1  | Password@1  | PLANNER |
| staff1    | Password@1  | STAFF   |
| client1   | Password@1  | CLIENT  |

> Passwords are stored as BCrypt hashes in `schema.sql`. The plain-text password for all
> seeded accounts is `Password@1`.

### 3.2 Backend

Edit `backend/src/main/resources/application.properties` if your MySQL credentials differ,
then:

```bash
cd backend
mvn spring-boot:run
```

API will be available at `http://localhost:8080/api`.

### 3.3 Frontend

```bash
cd frontend
npm install
npm start
```

App will be available at `http://localhost:3000`. The dev server proxies `/api` calls to
`http://localhost:8080` (see `"proxy"` in `package.json`).

## 4. Core Flows

1. **Client** logs in → browses **Design Gallery** (image + price per package) → clicks
   **"Select This Design"** → fills in event date/location/notes → submits a booking
   request (`status = PLANNING`).
2. **Planner** sees the new request on the dashboard, allocates **Resources**
   (venue/equipment/staff) with quantities, and moves the event to `CONFIRMED` (or requests
   changes).
3. **Staff** views events they're allocated to and updates the setup status
   (`PENDING → IN_PROGRESS → READY`).
4. **Client** sees live status on **"My Bookings"** and clicks **"Confirm Booking"** once
   happy with the plan — this locks the event and generates the final cost summary
   (design price + allocated resource costs).

## 5. Role-Based Access

Enforced both in the API (`@PreAuthorize`) and the UI (conditional rendering + protected
routes):

- `PLANNER` — full CRUD on events, resources, allocations
- `STAFF` — read events they're allocated to, update status only
- `CLIENT` — read/create their own events, read designs, confirm their own bookings

## 6. Notes for Grading / Review

- Passwords are hashed with BCrypt; JWT tokens expire after 24h (`jwt.expiration` in
  `application.properties`).
- `Allocation` is the join entity implementing the Many-to-Many between `Event` and
  `Resource`, carrying the extra `quantity` attribute.
- Global exception handling returns consistent JSON error bodies via
  `GlobalExceptionHandler`.
- Decoration images use royalty-free placeholder photography (Lorem Picsum) — swap the
  `imageUrl` column in `schema.sql` for real photos before a real deployment.
