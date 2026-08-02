# Event Organiser

A Laravel-based web application for creating, managing, and booking events. Users can act as organisers who create and manage events, or attendees who browse and book them. Events can be grouped into categories, and a real-time AJAX search/filter feature lets users find events quickly without reloading the page.

**Author:** Owen Cespon

---

## 1. Overview

Event Organiser is built around three core entities — **Users**, **Events**, and **Bookings** — with an additional **Categories** entity used to classify events. The project was developed incrementally, building out models, migrations, and seeders one feature at a time to keep the codebase reliable and easy to debug.

## 2. ER Diagram

The database schema consists of the following tables and relationships:

| Table | Key Fields | Notes |
|---|---|---|
| **USERS** | `id` (PK), `name`, `email`, `password`, `role`, `timestamps` | Represents both organisers and attendees, distinguished by `role`. |
| **EVENTS** | `id` (PK), `title`, `description`, `event_date`, `event_time`, `location`, `capacity`, `organiser_id` (FK), `timestamps` | Each event belongs to one organising user. |
| **BOOKINGS** | `id` (PK), `event_id` (FK), `user_id` (FK), `timestamps` | Join table connecting users to the events they've booked. |
| **CATEGORIES** | `id` (PK), `name`, `timestamps` | Predefined event categories (e.g., photography, art, wellness). |
| **CATEGORY_EVENT** | `id` (PK), `event_id` (FK), `category_id` (FK), `timestamps` | Pivot table enabling a many-to-many relationship between events and categories. |

**Relationships:**
- A **User** *organises* many **Events** (one-to-many).
- A **User** *books* many **Events** through the **Bookings** table (many-to-many).
- An **Event** *has* many **Bookings** (one-to-many).
- An **Event** *is categorized as* many **Categories**, and a **Category** *includes* many **Events**, via the `CATEGORY_EVENT` pivot table (many-to-many).

## 3. Development Approach

Development followed an incremental process:

1. Reviewed the base project schema and mapped out relationships between Users, Events, and Bookings.
2. Built Eloquent models for each entity.
3. Created migrations and seeders to populate events, organisers, and attendees.
4. Added functionality one piece at a time, testing each part before moving to the next.

This approach kept errors isolated and easy to trace — rather than debugging across the whole codebase, issues (often small syntax mistakes or incorrect route/function usage) could be pinpointed within the specific part of the app just built. The process also deepened familiarity with Laravel features such as factories, seeders, and Eloquent relationships.

## 4. Featured Functionality: AJAX Event Search & Filtering

### Why this feature
Real-time search and filtering lets users find events instantly, without a full page reload — making the app feel faster and more responsive.

### Database changes
To support categorization:
- Added a **Category** model/schema with a `name` field.
- Defined a many-to-many relationship: an Event can belong to many Categories, and a Category can include many Events.
- Created a `category_event` pivot table linking `event_id` and `category_id`.
- Built a `CategorySeeder` to assign a random set of predefined categories to seeded events.

### How it works (user perspective)
- A search bar is available on the Events page.
- As the user types, an AJAX request is sent to the `EventController`, which filters events based on the query.
- Results are returned as JSON and rendered dynamically on the page — no reload required.
- Selecting filter options (e.g., photography, art, wellness) triggers the same AJAX-driven update, instantly refreshing the displayed events.

### Why it stands out
This feature removes the need for full-page reloads by automating the fetch-and-display cycle as the user interacts with the search bar or filters. It improves usability and makes it faster for users to locate events relevant to their interests.

## 5. Tech Stack

- **Framework:** Laravel
- **ORM:** Eloquent
- **Frontend interactivity:** AJAX (vanilla JS / jQuery)
- **Database:** Migrations & Seeders (Laravel's schema builder)

## 6. Getting Started

> Update the steps below to match your actual project setup (composer dependencies, `.env` config, etc.).

```bash
# Clone the repository
git clone <repo-url>
cd event-organiser

# Install dependencies
composer install
npm install

# Set up environment
cp .env.example .env
php artisan key:generate

# Run migrations and seeders
php artisan migrate --seed

# Serve the application
php artisan serve
```

## 7. Project Structure Highlights

- `app/Models/` — Eloquent models: `User`, `Event`, `Booking`, `Category`
- `database/migrations/` — Schema definitions, including the `category_event` pivot table
- `database/seeders/` — `EventSeeder`, `CategorySeeder`, and related seeders
- `app/Http/Controllers/EventController.php` — Handles event listing, AJAX search, and filtering logic

## 8. Reflection

This project reinforced the value of incremental development: building small, testable pieces before moving forward made it far easier to catch and fix bugs — especially subtle syntax errors or incorrect route/function usage — without having to comb through the entire codebase. It also deepened understanding of core Laravel concepts, including Eloquent relationships, factories, and seeders.
