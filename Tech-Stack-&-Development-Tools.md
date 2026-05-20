This page outlines the core technologies, frameworks, and specialized tools that power the project. If you are introducing a new dependency or utility, please update this page and document the rationale.

## Contents:
1. 

### Core Technology Stack
| Layer| Technology |Rationale |
| :--- | :--- | :--- |
| **Language** | JavaScript | One Language for all layers in the monorepo, keeping context switching to a minimum. |
| **Runtime** | Bun | Replaces Node because its faster and has better hot reloading and error logs. |
| **Database** | MySQL | Adapted because its what being used in the local server environments and store deployment targets. |

### Central Server Stack
