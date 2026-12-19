# EventHive — Event Management Database

> **Assignment:** B8A3 · Assignment 3  
> **Database:** PostgreSQL

## Project Overview

EventHive is a relational database design project for an event management platform. It is designed to organize users, manage events, and maintain ticket booking records.

The database demonstrates essential database concepts, including relational schema design, primary keys, foreign keys, data integrity constraints, table relationships, and SQL queries.

It supports booking history tracking, identifying events without bookings, checking upcoming events with available seats, and calculating confirmed ticket sales and revenue.

## Important Links

- **ERD Diagram:** [View EventHive Database Diagram](https://drawsql.app/teams/md-monirul/diagrams/eventhive-database)
- **Viva Video:** [Watch EventHive Viva Video](https://drive.google.com/drive/folders/1tUdOHtbQe5gNczOblbMWhRhyjO0wiYtp?usp=sharing)

---

## Database Design

The database consists of three related tables:

1. **users** — Stores information about event organizers and attendees.
2. **events** — Stores event details and organizer information.
3. **bookings** — Stores ticket booking records and connects users with events.

### 1. Users Table

Stores account information for event organizers and attendees.

| Column | Description |
|---|---|
| `id` | Primary key, auto-generated |
| `name` | User's full name |
| `email` | Unique email address |
| `password` | Hashed password |
| `role` | `attendee` or `organizer`; defaults to `attendee` |
| `created_at` | Record creation timestamp |
| `updated_at` | Last modification timestamp |

### 2. Events Table

Stores information about events created by organizers.

| Column | Description |
|---|---|
| `id` | Primary key, auto-generated |
| `title` | Event title; not unique |
| `description` | Event description |
| `category` | Event category |
| `date` | Event date and time |
| `location` | Event venue or online location |
| `total_seats` | Total event capacity; must be greater than zero |
| `available_seats` | Remaining seats; between zero and total capacity |
| `price` | Ticket price; zero or greater, with two decimal places |
| `organizer_id` | Foreign key referencing `users(id)` |
| `created_at` | Record creation timestamp |
| `updated_at` | Last modification timestamp |

### 3. Bookings Table

Stores ticket reservations and connects users with events.

| Column | Description |
|---|---|
| `id` | Primary key, auto-generated |
| `event_id` | Foreign key referencing `events(id)` |
| `attendee_id` | Foreign key referencing `users(id)` |
| `tickets_booked` | Number of tickets; must be at least one |
| `total_price` | Total booking amount preserved at booking time |
| `status` | `confirmed` or `cancelled`; defaults to `confirmed` |
| `created_at` | Record creation timestamp |
| `updated_at` | Last modification timestamp |

---

## Table Relationships

The database contains three one-to-many relationships:

| Relationship | Cardinality | Description |
|---|---|---|
| Users → Events | 1:N | One organizer can create multiple events, while each event belongs to one organizer. |
| Users → Bookings | 1:N | One user can make multiple bookings, while each booking belongs to one user. |
| Events → Bookings | 1:N | One event can have multiple bookings, while each booking refers to one event. |

The `bookings` table acts as a junction table between users and events, representing the many-to-many relationship between attendees and events.

It also stores booking-specific information, such as ticket quantity, total price, and booking status.

---

## Design Considerations and Business Rules

- Users can have either an `organizer` or `attendee` role. The default role is `attendee`.
- Both organizers and attendees can book events, but an organizer cannot book their own event.
- Each event belongs to exactly one organizer.
- A user can book the same event more than once. Duplicate user-event combinations are allowed.
- Every event starts with all seats available.
- The available seat count must remain between zero and the total capacity.
- Confirmed bookings reduce available seats.
- Cancelling a confirmed booking restores the available seats.
- Cancelled bookings remain in the database to preserve booking history.
- Only confirmed bookings are included in ticket sales and revenue calculations.
- Each booking preserves the ticket price at the time of booking. Later event price changes do not affect existing booking records.
- User passwords are stored as hashed values rather than plain text.
- CHECK constraints validate user roles, booking statuses, ticket quantities, seat capacities, and ticket prices.
- All three tables contain `created_at` and `updated_at` timestamps. Creation timestamps are populated automatically, and update timestamps are refreshed when records change.

---

## SQL Queries

The `queries.sql` file contains four required PostgreSQL queries.

### Query 1: Booking History — INNER JOIN

**Requirement:**

Retrieve every booking with the attendee's name and corresponding event details. Include both confirmed and cancelled bookings and order the results by booking ID in ascending order.

**Implementation:**

Uses `INNER JOIN` to connect the `bookings` table with the `users` and `events` tables.

**Key Concepts:**
- `INNER JOIN`
- Table relationships
- `ORDER BY`

### Query 2: Events Without Bookings — NOT EXISTS

**Requirement:**

Find events that have never received any booking, regardless of booking status.

**Implementation:**

Uses a correlated subquery with `NOT EXISTS` to check whether a matching booking record exists for each event.

An event with only cancelled bookings is also excluded because it still has booking history.

**Key Concepts:**
- `NOT EXISTS`
- Correlated subquery
- `ORDER BY`

### Query 3: Available Tech Events — WHERE

**Requirement:**

Retrieve technology events that have at least one available seat and are scheduled on or after February 1, 2027, at 9:00 AM Dhaka time.

**Implementation:**

Uses the `WHERE` clause with `AND` to apply three conditions:

- The event category must be `tech`.
- The event must have at least one available seat.
- The event date must be on or after the specified timestamp.

The cutoff is inclusive, so events starting exactly at the specified date and time are also included.

**Key Concepts:**
- `WHERE`
- `AND`
- Timestamp comparison
- `ORDER BY`

### Query 4: Ticket Sales and Revenue — GROUP BY and HAVING

**Requirement:**

Calculate the number of confirmed bookings, total tickets sold, and total revenue for each event that has more than two confirmed bookings.

**Implementation:**

Uses `WHERE` to exclude cancelled bookings before grouping.

`GROUP BY` groups booking records by event ID and title, ensuring that events with identical titles are calculated separately.

- `COUNT()` calculates the number of confirmed bookings.
- `SUM()` calculates total tickets sold and revenue.
- `HAVING` filters grouped results to include only events with more than two confirmed bookings.

Results are ordered by revenue in descending order, with event ID in ascending order to resolve ties.

**Key Concepts:**
- `WHERE`
- `GROUP BY`
- `HAVING`
- `COUNT()`
- `SUM()`
- `ORDER BY`

---

## Sample Data and Query Verification

The required sample dataset was used to test the four SQL queries.

| Table | Sample Records |
|---|---:|
| Users | 5 |
| Events | 7 |
| Bookings | 15 |

The sample dataset includes:

- Confirmed and cancelled bookings.
- Events with no booking history.
- Events with different seat availability.
- Events with identical titles.
- Bookings with historical ticket prices.

The query results were checked against the expected outputs provided in the assignment instructions.

---

## Key Features

- Three-table relational database structure.
- Primary keys and foreign keys.
- Unique and CHECK constraints.
- One-to-many and many-to-many relationships.
- Organizer and attendee roles.
- Automatic primary key generation.
- Event capacity and seat availability management.
- Booking and cancellation operations.
- Historical booking price preservation.
- Creation and update timestamps.
- PostgreSQL queries using `INNER JOIN`, `NOT EXISTS`, `WHERE`, `GROUP BY`, `HAVING`, `COUNT()`, and `SUM()`.

---

## Project Structure

```text
EventHive/
│
├── queries.sql
└── README.md
```

| File | Description |
|---|---|
| `queries.sql` | Contains the four required PostgreSQL queries. |
| `README.md` | Documents the database design, ERD, table relationships, business rules, and query explanations. |

---

## How to Run

### Prerequisites

- PostgreSQL
- pgAdmin 4 or another PostgreSQL-compatible SQL client

### Setup Instructions

**Step 1: Create the database**

```sql
CREATE DATABASE eventhive;
```

**Step 2: Connect to the database**

Connect to the newly created `eventhive` database using pgAdmin or your preferred PostgreSQL client.

If you are using the PostgreSQL command-line interface (`psql`), connect with:

```sql
\c eventhive
```

**Step 3: Create the database structure**

Use the [EventHive ERD](https://drawsql.app/teams/md-monirul/diagrams/eventhive-database) as the reference to create the required tables, columns, constraints, and relationships in PostgreSQL.

**Step 4: Insert sample data**

Insert the sample users, events, and bookings provided in the assignment instructions into their respective tables.

**Step 5: Execute the required queries**

Run the four queries from the `queries.sql` file.

**Step 6: Verify the results**

Compare the query outputs with the expected results provided in the assignment instructions.

---

## Conclusion

EventHive demonstrates the design of a relational database for an event management platform.

Through structured tables, well-defined relationships, data integrity constraints, sample records, and practical SQL queries, this project covers essential database design and data retrieval concepts using PostgreSQL.