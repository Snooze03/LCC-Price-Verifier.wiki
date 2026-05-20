This page outlines the core technologies, frameworks, and specialized tools that power the project. If you are introducing a new dependency or utility, please update this page and document the rationale.

## Contents:
1. [Core Technology Stack](#core-technology-stack)
2. [Central Server Stack](#central-server-stack)

### Core Technology Stack
This table outlines the foundational technologies shared across all system layers to ensure performance, type safety, and development velocity.
| Layer| Technology |Rationale |
| :--- | :--- | :--- |
| **Language** | JavaScript | One Language for all layers in the monorepo, keeping context switching to a minimum. |
| **Runtime** | Bun | Replaces Node because its faster and has better hot reloading and error logs. |
| **HTTP Client** | Axios | Provides a unified, promise-based client for clean request interception, automatic JSON transformation, and robust error handling across layers. |
| **Database** | MySQL | Adapted because its what being used in the local server environments and store deployment targets. |
| **Validation** | Zod | Used on all layers for end-to-end type safety and schema verification. |

### Central Server Stack
| Layer| Technology |Rationale |
| :--- | :--- | :--- |
| **Framework** | Fastify | Chosen for its lightweight architecture, fast routing, and low performance overhead. |
| **ORM** | Prisma | Simplifies database interactions with declarative schemas, auto-generated migrations, and type-safe queries. |
| **Authentication** | JWT Tokens | Simple but reliable authentication to secure communications between the central server and connected clients. |
| **Password Hashing** | Argon2 | Chosen for its secure, modern resistance against brute-force and side-channel attacks. |

### Central Client Stack
| Layer| Technology |Rationale |
| :--- | :--- | :--- |
| **Framework** | React |  |
| **Build Tool** | Vite |  |
| **Routing** | React Router|  |
| **Styling** | TailwindCSS|  |
| **Components** | Shadcn | |
| **Queries** | Tanstack Query | |
| **Form Handler** | React Hook Form | |

### Local Client Stack
| Layer| Technology |Rationale |
| :--- | :--- | :--- |
| **Framework** | Expo React Native |  |
| **Build Tool** | Android Studio |  |
| **Routing** | Expo Router|  |
| **Queries** | Tanstack Query | |
| **Global State** | Jotai |  |

### Local Server Stack
| Layer| Technology |Rationale |
| :--- | :--- | :--- |
| **Framework** | Fastify |  |
| **Database Connector** | Fastify-MySQL | |
