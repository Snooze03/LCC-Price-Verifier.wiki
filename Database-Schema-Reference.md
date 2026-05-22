This page outlines the standard development cycle for modifying and handling schema state changes safely using **Prisma** and **Bun**.

---

## Database Schema Lifecycle
- As noted in *Tech Stack & Development Tools* documentation, this server leverages **Prisma ORM** with the **Bun** runtime engine.
- The models are located in `prisma/models` directory

Each model is stored in its own file. If you are adding a new model, create a new Prisma file inside the models directory using the following pattern:
  1. Create a new .prisma file inside the `prisma/models/` directory.
  2. Use snake_case naming conventions matching the model name (e.g., `new_model_name.prisma`).


When structural features require modifications to the database tables, follow this execution flow to avoid schema drift:

*some schema change* --> make migrations `bun x --bun prisma migrate dev --name descriptive_migration_name`

> 💡For more details about prisma please visit the [official documentation](https://www.prisma.io/docs)
