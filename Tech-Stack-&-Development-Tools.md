This page outlines the core technologies, frameworks, and specialized tools that power the project. If you are introducing a new dependency or utility, please update this page and document the rationale.

## Contents:
1. [Core Technology Stack](#core-technology-stack)
2. [Shared Ecosystem Utilities](#shared-ecosystem-utilities)
3. [Central Server Stack](#central-server-stack)
4. [Central Client Stack](#central-client-stack)
5. [Local Client Stack](#local-client-stack)
6. [Local Server Stack](#local-server-stack)

### Core Technology Stack
This table outlines the foundational technologies shared across **all** system layers to ensure performance, type safety, and development velocity.
| Layer | Technology | Rationale |
| :--- | :--- | :--- |
| **Language** | JavaScript | One Language for all layers in the monorepo, keeping context switching to a minimum. |
| **Runtime** | Bun | Replaces Node because its faster and has better hot reloading and error logs. |
| **HTTP Client** | Axios | Provides a unified, promise-based client for clean request interception, automatic JSON transformation, and robust error handling across layers. |
| **Database** | MySQL | Adapted because its what being used in the local server environments and store deployment targets. |
| **Validation** | Zod | Used on all layers for end-to-end type safety and schema verification. |

### Shared Ecosystem Utilities
These frameworks are selectively shared across specific layers to maintain architectural consistency and reuse core development patterns.
| Tool | Shared Across | Rationale |
| :--- | :--- | :--- |
| **Fastify** | Central Server / Local Server | Keeps our server-side API design identical. |
| **Tanstack Query** | Central Client / Local Client | Acts as our unified server-state engine, handling caching, and background updates the exact same way on web and mobile. |

### Central Server Stack
| Layer| Technology |Rationale |
| :--- | :--- | :--- |
| **Framework** | Fastify | *(See Shared Ecosystem)* Chosen for its lightweight architecture, fast routing, and low performance overhead. |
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
| **Queries** | Tanstack Query | *(See Shared Ecosystem)* Eliminates messy `useEffect` loops by handling web state caching cleanly. |
| **Form Handler** | React Hook Form | Handles input state and validation efficiently without causing constant, laggy page re-renders. |

### Local Client Stack
| Layer| Technology |Rationale |
| :--- | :--- | :--- |
| **Framework** | Expo React Native | Lets us build fast using our existing JavaScript and React knowledge. |
| **Build Tool** | Android Studio | Used to bundle the application for apk release. |
| **Development Sandbox** | Expo Go App v.54 | Used to preview live changes and test the application without building the apk. |
| **Routing** | Expo Router| Maps our folder structure directly to mobile screens, keeping app navigation working just like web routes. |
| **Queries** | Tanstack Query | *(See Shared Ecosystem)* Reused on the mobile side to handle offline caching and network retry behaviors. |
| **Global State** | Jotai | A minimal, atomic state manager that handles shared app state. |

### Local Server Stack
| Layer| Technology |Rationale |
| :--- | :--- | :--- |
| **Framework** | Fastify | *(See Shared Ecosystem)* Reused here to match the central backend setup. |
| **Database Connector** | Fastify-MySQL | A lightweight plugin that handles connection pooling and simple raw queries for the local store databases. |
