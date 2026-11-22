# ERD Guide

This guide describes the current database structure for the Mauban Waste
Collection system. Use [schema.sql](./schema.sql) as the authoritative source
when creating the entity-relationship diagram.

## Entities and attributes

### `users`

- **`id`** — Primary key, `INT`
- `username` — `VARCHAR(100)`, unique, required
- `password_hash` — `VARCHAR(255)`, nullable
- `role` — `ENUM('admin', 'collector', 'developer', 'resident')`, required
- `status` — `ENUM('active', 'inactive')`, required
- `privacy_consented_at` — `DATETIME`, nullable
- `privacy_policy_version` — `VARCHAR(20)`, nullable
- `created_at` — `DATETIME`, required

### `routes`

- **`id`** — Primary key, `INT`
- `name` — `VARCHAR(100)`, unique, required
- `barangay` — `VARCHAR(100)`, required
- `status` — `ENUM('active', 'inactive')`, required

### `route_points`

- **`id`** — Primary key, `INT`
- **`route_id`** — Foreign key to `routes.id`, required
- `point_order` — `INT`, required
- `point_name` — `VARCHAR(100)`, required
- `latitude` — `DECIMAL(10,7)`, required
- `longitude` — `DECIMAL(10,7)`, required

### `vehicles`

- **`id`** — Primary key, `INT`
- `vehicle_number` — `VARCHAR(50)`, unique, required
- `status` — `ENUM('active', 'inactive')`, required

### `drivers`

- **`id`** — Primary key, `INT`
- `name` — `VARCHAR(100)`, required
- **`vehicle_id`** — Foreign key to `vehicles.id`, nullable
- **`user_id`** — Foreign key to `users.id`, unique, nullable
- **`route_id`** — Foreign key to `routes.id`, nullable
- `status` — `ENUM('active', 'inactive')`, required

### `schedule`

- **`id`** — Primary key, `INT`
- **`route_id`** — Foreign key to `routes.id`, nullable
- `day_name` — `VARCHAR(20)`, required
- `collection_time` — `VARCHAR(50)`, required
- `status` — `ENUM('active', 'inactive')`, required

### `gps_locations`

- **`id`** — Primary key, `BIGINT`
- `collector_username` — `VARCHAR(100)`, required
- `latitude` — `DECIMAL(10,7)`, required
- `longitude` — `DECIMAL(10,7)`, required
- `accuracy` — `DECIMAL(10,2)`, nullable
- `recorded_at` — `DATETIME`, required

### `developer_maintenance_tasks`

- **`id`** — Primary key, `INT`
- `title` — `VARCHAR(150)`, required
- `details` — `TEXT`, nullable
- `status` — `ENUM('in_progress', 'completed')`, required
- `created_by` — `VARCHAR(100)`, required
- `created_at` — `DATETIME`, required
- `completed_at` — `DATETIME`, nullable

## Relationships and cardinality

| Parent | Child | Relationship |
|---|---|---|
| `routes` | `route_points` | One route has zero or many route points |
| `routes` | `drivers` | One route has zero or many drivers |
| `routes` | `schedule` | One route has zero or many schedules |
| `vehicles` | `drivers` | One vehicle has zero or many driver records |
| `users` | `drivers` | One user has zero or one driver record |

The following fields contain usernames but are not formal foreign keys:

- `gps_locations.collector_username` stores a collector username.
- `developer_maintenance_tasks.created_by` stores the task creator username.

Show these as dashed or annotated relationships if they are included in the
ERD rather than as solid foreign-key relationships.

## Foreign-key actions

- Deleting a route sets related `drivers.route_id` and `schedule.route_id` to
  `NULL`.
- Deleting a route deletes its related `route_points`.
- Deleting a vehicle sets related `drivers.vehicle_id` to `NULL`.
- Deleting a user sets related `drivers.user_id` to `NULL`.

## Optional relationships

The nullable foreign keys mean:

- A driver may have no vehicle.
- A driver may have no route.
- A driver may have no linked user account.
- A schedule may temporarily have no route.
- A route may have no points, drivers, or schedules.

## Suggested ERD layout

```text
users
  1 ───── 0..1 drivers
              │
              ├── 0..many ─── routes
              └── 0..many ─── vehicles

routes
  1 ───── 0..many route_points
  1 ───── 0..many schedule

users
  - - - username - - - gps_locations

users
  - - - username - - - developer_maintenance_tasks
```

Use solid lines for actual foreign keys:

- `route_points.route_id` → `routes.id`
- `drivers.vehicle_id` → `vehicles.id`
- `drivers.user_id` → `users.id`
- `drivers.route_id` → `routes.id`
- `schedule.route_id` → `routes.id`

