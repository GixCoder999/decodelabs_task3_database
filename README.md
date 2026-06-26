# Task 3: Database Schema

## Overview
This task defines the PostgreSQL database design for the hospital system. It covers the core entities needed for the later API and full-stack work: users, patients, doctors, and appointments.

The schema is intentionally simple but realistic enough to support authentication, patient profiles, doctor records, and appointment booking. In Task 4, this structure maps cleanly to the full-stack application’s backend domain model.

## Tech Stack
- PostgreSQL
- SQL
- Neon database platform

## Project Structure
- `schema.txt` - table definitions, constraints, and foreign keys
- `queries.txt` - example SQL queries and data operations
- `config.txt` - database platform and environment notes

## Schema Summary
- `users` stores login credentials
- `patients` links a profile to a user account
- `doctors` stores doctor metadata and specialization
- `appointments` connects patients and doctors with scheduling details

## Notes
- The schema uses UUID primary keys
- Foreign keys enforce relationships between patients, users, doctors, and appointments
- The design is suitable as a foundation for the API and full-stack tasks

## How To Use
Use a PostgreSQL client or the `psql` CLI to load the schema:

```bash
psql -h <host> -U <user> -d <database> -f schema.txt
```

After that, run the sample statements from `queries.txt` in the same client for testing or adaptation.
