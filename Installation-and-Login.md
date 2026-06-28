# Table of Contents

- [Requirements](#requirements)
- [Download](#download)
- [Running Application with Docker](#running-application-with-docker)
- [Running Local Development Build](#running-local-development-build)
- [Login Guide](#login-guide)

<hr>

# Requirements

[Git](https://git-scm.com/) must be installed to clone the repository.

**LendLoop** uses **Docker** and **Docker Compose** to run the application. The easiest way to set up **Docker** is by downloading **Docker Desktop**, which can be found [here](https://www.docker.com/products/docker-desktop/).

For frontend development, both [Node.js](https://nodejs.org/en) and [corepack](https://corepack.org/) are required.

<hr>

# Download

To download **LendLoop**:
1. On the [repository page](`https://github.com/N-xus-LL/web-app.git`), select the **Code** button.
2. Choose one of the following:
   - Clone using the **HTTPS URL** (`https://github.com/N-xus-LL/web-app.git`)
   - Download the **ZIP file**
* For the latest stable version, clone project from the `release` branch.

<hr>

# Running Application with Docker

Using **Docker** to run the web application is recommended for most users – to run **LendLoop** using **Docker**, open the terminal in the project's main folder (`web-app`) and run the following commands:

1. Pull the latest docker image:
```bash
docker compose -f docker-compose.server.yml pull
```

2. Run the application:
```bash
docker compose -f docker-compose.server.yml up -d
```

3. After running the application, visit `http://localhost` to view the app.

If you are using **Docker Desktop**, you can stop the application by going to the containers tab and stopping the container labeled `web-app`.
To stop the application using the terminal, open the terminal in the project's main folder (`web-app`) and run this command:
```bash
docker compose -f docker-compose.server.yml down
```

<hr>

# Running Local Development Build

Running the web application locally is recommended for development purposes.

To start the **database** and **backend**, open the terminal in the `backend` folder (`web-app/backend`) and run the following command:

```bash
docker compose up -d db backend
```

To install `pnpm` and start the **frontend**, open the terminal in the `frontend` folder (`web-app/frontend`) and use these commands:

```bash
corepack enable
corepack pnpm install
corepack pnpm dev
```

After running `corepack pnpm dev`, go to any of the shown links in the terminal to use the application.

<hr>

# Login Guide

To make a new user account, open the **Menu** icon in the top right corner and select **Register** – this will open a page with a registration form.
You will be prompted to insert your username, email address, password, first name and last name – all fields are required.

After filling the form, select the **Register** button – you will be redirected to the **Login** page, where you can insert your username or email address and your password to log in.
To go to the **Login** page manually, open the Menu icon in the top right corner and select **Login**.
After logging in, you will be redirected to the **Home** page.