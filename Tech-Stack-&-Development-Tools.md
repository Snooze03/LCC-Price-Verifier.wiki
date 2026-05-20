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
| **Framework** | React | Industry standard for building interactive UIs out of reusable components. |
| **Build Tool** | Vite | Keeps local development fast with instant startup times and quick hot reloading compared to older tools. |
| **Routing** | React Router| Handles browser navigation, route parameters, and view switching entirely on the client side. |
| **Styling** | TailwindCSS| Lets us style UI directly in the markup using utility classes, making design consistent and fast to tweak. |
| **Components** | Shadcn | Gives us clean, accessible UI pieces that we actually own in our source code rather than locking us into an external library. |
| **Queries** | Tanstack Query | Takes care of server state, caching, background updates, and loading states without messy useEffect loops. |
| **Form Handler** | React Hook Form | Handles input state and validation efficiently without causing constant, laggy page re-renders. |

### Local Client Stack
| Layer| Technology |Rationale |
| :--- | :--- | :--- |
| **Framework** | Expo React Native |  |
| **Build Tool** | Android Studio | Needed to compile the native code, run the device emulator, and bundle the app for actual store hardware. |
| **Routing** | Expo Router| Maps our folder structure directly to mobile screens, keeping app navigation working just like web routes. |
| **Queries** | Tanstack Query | Shared from the web stack to handle network requests, retries, and data caching on the mobile side. |
| **Global State** | Jotai | A minimal, atomic state manager that handles shared app state. |

### Local Server Stack
| Layer| Technology |Rationale |
| :--- | :--- | :--- |
| **Framework** | Fastify | Reused here to keep our local server APIs matching the central server setup, making maintenance easier. |
| **Database Connector** | Fastify-MySQL | A lightweight plugin that handles connection pooling and simple raw queries for the local store databases. |
