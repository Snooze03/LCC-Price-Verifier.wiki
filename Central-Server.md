# Development Flow & Database Management

This page outlines the standard development cycle for modifying and handling schema state changes safely using Prisma and Bun.

---

## Database Schema Lifecycle
- As noted in *Tech Stack & Development Tools* documentation, this server leverages **Prisma ORM** with the **Bun** runtime engine.
- The models are in the `prisma/models` directory
- Each model is stored in its own file 

When structural features require modifications to the database tables, follow this execution flow to avoid schema drift:

*edit schema* --> make migrations `bun x --bun prisma migrate dev --name descriptive_migration_name`
