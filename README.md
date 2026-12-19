# EventHive — Event Management Database

> **Assignment:** B8A3 · Assignment 3  
> **Database:** PostgreSQL

## Project Overview

EventHive is a relational database project for an event management platform. It is designed to organize users, manage events, and maintain ticket booking records.

The database supports essential event management operations, including tracking booking history, identifying events without bookings, finding upcoming events with available seats, and calculating ticket sales and revenue.

This project demonstrates relational database design, data integrity, table relationships, and practical SQL querying techniques using PostgreSQL.

---

## Design Considerations

- The database consists of three related tables: `users`, `events`, and `bookings`.
- Users can have either an `organizer` or `attendee` role. The default role is `attendee`.
- An organizer can create multiple events, while each event belongs to exactly one organizer.
- Both organizers and attendees can book events, but an organizer cannot book their own event.
- A user can book the same event more than once. Therefore, duplicate user-event combinations are allowed in the `bookings` table.
- Each booking preserves the ticket price at the time of booking. Later changes to an event's price do not affect existing booking records.
- Event capacity is maintained through `total_seats` and `available_seats`. Available seats must remain between zero and the total capacity.
- Confirmed bookings reduce available seats, while cancelling a confirmed booking restores the seats.
- Cancelled bookings remain in the database to preserve booking history but are excluded from confirmed ticket sales and revenue calculations.
- User passwords are stored as hashed values rather than plain text.
- All three tables contain `created_at` and `updated_at` timestamps. These timestamps are populated and maintained automatically.
- CHECK constraints enforce valid user roles, booking statuses, ticket quantities, seat capacities, and ticket prices.

---

## Database Tables

### 1. Users

Stores account information for event organizers and attendees.

**Attributes:**

| Column | Description |
|---|---|
| `id` | Primary key, auto-generated |
| `name` | User's full name |
| `email` | Unique email address |
| `password` | Hashed password |
| `role` | `attendee` or `organizer`, default `attendee` |
| `created_at` | Record creation timestamp |
| `updated_at` | Last modification timestamp |

### 2. Events

Stores information about events created by organizers.

**Attributes:**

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

### 3. Bookings

Stores ticket reservations and connects users with events.

**Attributes:**

| Column | Description |
|---|---|
| `id` | Primary key, auto-generated |
| `event_id` | Foreign key referencing `events(id)` |
| `attendee_id` | Foreign key referencing `users(id)` |
| `tickets_booked` | Number of tickets; must be at least one |
| `total_price` | Total booking amount preserved at booking time |
| `status` | `confirmed` or `cancelled`, default `confirmed` |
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

The `bookings` table acts as the junction table between users and events, representing the many-to-many relationship between attendees and events. It also stores booking-specific information such as ticket quantity, total price, and booking status.

---

## Entity Relationship Diagram (ERD)

The ERD illustrates the database structure, including its entities, primary keys, foreign keys, and relationships.

**View the EventHive ERD:**

[EventHive Database Diagram — DrawSQL](https://drawsql.app/teams/md-monirul/diagrams/eventhive-database)

---

## SQL Queries

The `queries.sql` file contains four queries that address the required database operations.

### Query 1: Booking History — INNER JOIN

**Requirement:**

Retrieve every booking with the attendee's name and the corresponding event details. Display both confirmed and cancelled bookings, ordered by booking ID in ascending order.

**Explanation:**

The `bookings` table is joined with `users` through `attendee_id` and with `events` through `event_id`, using `INNER JOIN`.

The query retrieves the required booking, attendee, and event information without filtering out cancelled bookings. The results are ordered by booking ID in ascending order.

### Query 2: Events Without Bookings — NOT EXISTS

**Requirement:**

Find events that have never received any booking, regardless of booking status.

**Explanation:**

A correlated subquery checks whether a matching record exists in the `bookings` table for each event.

`NOT EXISTS` returns only events for which no booking record is found. An event with only cancelled bookings is excluded because it still has booking history.

The results are ordered by event ID in ascending order.

### Query 3: Available Tech Events — WHERE

**Requirement:**

Retrieve technology events that have at least one available seat and are scheduled on or after February 1, 2027, at 9:00 AM Dhaka time.

**Explanation:**

The query uses `WHERE` with `AND` to apply three conditions:

- The event category must be `tech`.
- The event must have at least one available seat.
- The event date must be on or after the specified timestamp.

The cutoff is inclusive, so events starting exactly at the specified date and time are also included.

The results are ordered by event date in ascending order, followed by event ID.

### Query 4: Ticket Sales and Revenue — GROUP BY and HAVING

**Requirement:**

Calculate the number of confirmed bookings, total tickets sold, and total revenue for each event that has more than two confirmed bookings.

**Explanation:**

The query joins `events` and `bookings`. The `WHERE` clause excludes cancelled bookings before grouping.

`GROUP BY` groups records by event ID and title, ensuring that events with identical titles are calculated separately.

`COUNT()` calculates the number of confirmed bookings, while `SUM()` calculates the total tickets sold and revenue.

`HAVING` filters the grouped results to include only events with more than two confirmed bookings.

The results are ordered by revenue in descending order. Event ID in ascending order is used to resolve ties.

---

## Sample Data and Query Verification

The database includes a sample dataset to test the required SQL queries.

| Table | Sample Records |
|---|---:|
| Users | 5 |
| Events | 7 |
| Bookings | 15 |

The sample records include both confirmed and cancelled bookings, events with no booking history, events with different seat availability, and events with identical titles.

The dataset is designed to verify the expected results of all four queries, including booking history, unbooked events, available tech events, and confirmed ticket sales and revenue.

---

## Key Features

- Three-table relational database structure.
- Primary keys, foreign keys, unique constraints, and CHECK constraints.
- Organizer and attendee roles with a default role.
- Event capacity and available seat validation.
- Booking and cancellation with seat availability management.
- Historical booking price preservation.
- Automatic creation and update timestamps.
- Database triggers for relevant booking and seat management operations.
- PostgreSQL queries using `INNER JOIN`, `NOT EXISTS`, `WHERE`, `GROUP BY`, `HAVING`, `COUNT()`, and `SUM()`.

---

## Project Structure

```text
EventHive/
│
├── eventhive_database.sql
├── queries.sql
└── README.md
```

| File | Description |
|---|---|
| `eventhive_database.sql` | Creates the database tables, constraints, triggers, and inserts sample records. |
| `queries.sql` | Contains the four required PostgreSQL queries. |
| `README.md` | Documents the database design, relationships, and query explanations. |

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

If you are using the PostgreSQL command-line interface (`psql`), you can connect with:

```sql
\c eventhive
```

**Step 3: Create tables and insert sample data**

Execute `eventhive_database.sql`. This file creates the required tables, constraints, and triggers, and inserts the sample records.

**Step 4: Execute the required queries**

Run the four queries from `queries.sql` to retrieve the required results.

**Step 5: Verify the results**

Compare the query outputs with the expected results provided in the assignment instructions.

---

## Viva Video

**Submission Link:**  
[#]

Make sure the video is accessible to the evaluator and follows the assignment's viva submission instructions.

---

## Conclusion

EventHive demonstrates the design and implementation of a relational database for an event management platform. Through structured tables, well-defined relationships, data integrity constraints, and practical SQL queries, the project covers the essential concepts of database design and data retrieval using PostgreSQL.