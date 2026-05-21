# Developer Getting Started Guide

This onboarding wiki details how to set up the development and run the development environment.

---

## 1. Local Environment Requirements

Before cloning the repository, ensure your machine has the following core tools. If any of these utilities are missing, download and configure them before moving forward.

### System Pre-requisites
*   **[Git](https://git-scm.com/install/windows)**
*   **[Android Studio](https://developer.android.com/studio)**
*   **[Bun](https://bun.com/)**
*   **[Java 17](https://adoptium.net/temurin/releases?version=17&os=any&arch=any)**

## 2. Cloning the Repository

> ⚠️ **CRITICAL NOTE (On Windows):** You **must** clone this repository directly in the root of your `C:` drive (e.g., `C:\project-directory`). 

### Why this is mandatory:
1. **Path Length Failures:** Windows enforces a strict maximum path length limit of 255 characters. Because Android Studio builds deep nested directory trees for compiler outputs, building the project inside deep user folders (like `C:\Users\Name\Documents\...`) will cause the build to crash with path-limit errors.
2. **Build Performance:** Keeping the project directory structure as close to the root drive as possible significantly reduces compile and synchronization times in Android Studio.

**Clone the Repostiory**
```bash
git clone https://github.com/Snooze03/LCC-Price-Verifier.git pricever
```

## 3. Installing Dependencies
- Navigate into each layer separately to install its required node packages.

### Step-by-Step Installation:

1. Open your terminal at the project root directory.
2. Navigate (`cd`) into the target application layer.
3. Run the installation package command using **Bun**.

```bash
cd central_server
```
- Install the dependencies for each layer
```bash
bun i
```

## 4. Env Setup
> 💡 **Security Note:** Never commit .env files to Git. They are explicitly ignored via the root `.gitignore` to prevent leaking sensitive credentials. Always update the `.example.env` template whenever you introduce a new environment variable.

1. Navigate into the layer directories and locate the `.example.env` files.
2. Copy the `.example.env` to the same directory and rename it to `.env`
3. Populate the `.env` variables


## 5.1 Running Monorepo

### Central Server Prerequisites
1. **Database:** Ensure you have a **new**, active, and empty database instance ready.
2. **Environment Configuration:** Ensure `.env` is populated with the **new** database credentials.
3. **Random Keys:** Populate the `random keys` env variables with secure characters, and do not loose it especially in production.
```env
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


## 5.2 Running Central Server and Client, and Local Server
1. Navigate (`cd`) into `central_client`/`central_server`/`local_server`
2. Run the server
```bash
bun run dev
```

## 5.4 Running Local Client
### Prerequisites
1. **[Expo Go App](https://expo.dev/go) | SDK 54:** Install this on the price verifier device.

- Navigate (`cd`) into `local_client`
- Run the server
```bash
bun x expo start
```
> 💡 **Note:** Always test the application on the actual device. What works on the web might not always work on the device.


- android studio
- setup java home using the java 17 adoptium
- [Article](https://mkyong.com/java/how-to-set-java_home-on-windows-10/)
- to build open android studio and open a terminal cd into the local_client/android directory
- type the following command
```bash
.\gradlew assembleRelease
```

