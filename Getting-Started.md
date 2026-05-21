# Developer Getting Started Guide

This onboarding wiki details how to set up your environment, and run the complete monorepo locally.

---

## 1. Local Environment Requirements

Before cloning the repository, you need to ensure your development environment has the following core tooling. If you are missing any of these utilities, please download and configure them before moving forward.

### System Pre-requisites
*   **[Git](https://git-scm.com/install/windows)**
*   **[Android Studio](https://developer.android.com/studio)**
*   **[Bun](https://bun.com/)**
*   **[Java 17](https://adoptium.net/temurin/releases?version=17&os=any&arch=any)**

## 2. Cloning the Repository

> ⚠️ **CRITICAL NOTE (On Windows):** You **must** clone this repository directly in the root of your `C:` drive (e.g., `C:\project-directory`). 

### Why this is mandatory:
1. **Path Length Failures:** Windows enforces a strict maximum path length limit of 255 characters. Because Android Studio builds deep nested directory trees for compiler outputs, building the project inside deep user folders (like `C:\Users\Name\Documents\...`) will cause the build pipeline to crash with path-limit errors.
2. **Build Performance:** Keeping the project directory structure as close to the root drive as possible significantly reduces compile and synchronization times in Android Studio.

**Clone the Repostiory**
```bash
git clone https://github.com/Snooze03/LCC-Price-Verifier.git pricever
```

## 3. Installing Dependencies
- `cd` into each layer directory (e.g., central_server, central_client ...)
```bash
cd central_server
```
- install the dependencies for each layer
```bash
bun i
```

## 4. .env Setup
- Each layer has a `.example.env` file, copy that file and rename it to `.env`
- populate/replace the variable values
```env
# CENTRAL SERVER .env

# --- Secure Random Keys ---
JWT_SECRET_KEY=         
COOKIE_SECRET_KEY=
ARGON_PEPPER=
# --------------------------

# ---- Prisma DB Config ----
DATABASE_URL="mysql://user:password@host:port/database_name"
# --------------------------

# ---- Fastify Prisma Plugin DB Config ----
DATABASE_USER="user"
DATABASE_PASSWORD="password"
DATABASE_NAME="db_name"
DATABASE_HOST="localhost"
DATABASE_PORT=3306
# -----------------------------------------
```

5.1 Running Central Server

- android studio
- setup java home using the java 17 adoptium
- [Article](https://mkyong.com/java/how-to-set-java_home-on-windows-10/)
- to build open android studio and open a terminal cd into the local_client/android directory
- type the following command
```bash
.\gradlew assembleRelease
```

