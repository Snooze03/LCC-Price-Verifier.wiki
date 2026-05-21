# Developer Getting Started Guide

This onboarding wiki details how to set up the development and run the development environment.

---

## Contents

1. [Local Environment Requirements](#1-local-environment-requirements)
   * [System Pre-requisites](#system-pre-requisites)
2. [Cloning the Repository](#2-cloning-the-repository)
   * [Why this is mandatory](#why-this-is-mandatory)
3. [Installing Dependencies](#3-installing-dependencies)
   * [Step-by-Step Installation](#step-by-step-installation)
4. [Env Setup](#4-env-setup)
   * [Central Server env](#central-server-env)
   * [Local & Central Client and Local Server env](#local--central-client-and-local-server-env)
5. [Running the Application Layers](#5-running-the-application-layers)
   * [Prerequisites](#prerequisites)
   * [Quick Reference Execution Table](#quick-reference-execution-table)

## 1. Local Environment Requirements

Before cloning the repository, ensure your machine has the following core tools. If any of these utilities are missing, download and configure them before moving forward.

### System Pre-requisites

| Tool | Download | Guide |
|-------|-----|------------|
| Git | [Download](https://git-scm.com/install/windows) | [Git Initial Setup](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup) |
| Android Studio | [Download](https://developer.android.com/studio)| |
| Bun | [Download](https://bun.com/) | [Documentation](https://bun.com/docs/guides) |
| Java 17 | [Download](https://adoptium.net/temurin/releases?version=17&os=any&arch=any) | [java_home Setup](https://mkyong.com/java/how-to-set-java_home-on-windows-10/) |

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

### Central Server env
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

### Local & Central Client and Local Server env
- **Production:** Should be the DNS of the `central_server` (e.g., https://central-server...)
- **In Development:** The local endpoint of the `central_server` (e.g., http://127.0.0.1:3002)


## 5 Running the Application Layers

The project layers use standardized development workflows. Ensure your dependencies are installed and `.env` files are configured before executing the startup commands below.
### Prerequisites
1. **[Expo Go App](https://expo.dev/go) | SDK 54:** Install this on the price verifier device.
> 💡 **Note:** Always test the application on the actual device. What works on the web might not always work on the device.
### Quick Reference Execution Table

| Layer| Local Development Command / Workflow |
| :--- | :--- |
| `central_server` | `cd central_server`<br>`bun prisma generate` *(First time setup)*<br>`bun prisma db push` *(First time setup)*<br>`bun run dev` |
| `central_client` | `cd central_client`<br>`bun run dev` |
| `local_server` | `cd local_server`<br>`bun run dev` *(Launches interactive terminal CLI)* |
| `local_client` | `cd local_client` <br>`bun x expo start` |