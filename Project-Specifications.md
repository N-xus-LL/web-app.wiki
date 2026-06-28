# Table of Contents

* [Project Purpose](#project-purpose)
* [Solution Overview](#solution-overview)
* [Tech Stack Overview](#tech-stack-overview)
* [Major Features](#major-features)
* [Requirements](#requirements)

<hr>

# Project Purpose

In modern communities, many items (such as power tools, sports equipment, or books) are used only occasionally and remain unused most of the time. At the same time, other community members may want to borrow such items temporarily but are unable to find them, do not know whom to trust, or consider purchasing a new item too expensive and environmentally unfriendly.

The purpose of this project is to **create a secure platform for temporary item lending**, where users can **add their own items to the system** and **make them available for borrowing by other users**.

<hr>

# Solution Overview

**LendLoop** is a platform that allows users to register physical items, giving each item a **digital identity**, and make them available for **local community lending**.

The **web application** allows users to register and log into the system, where they can add items and see them displayed on an interactive map. Users can search for items they need and reserve or borrow them for a specified period of time – the system maintains records of **lending & borrowing histories**.

The solution is based on a modern multi-layer architecture that clearly separates the **frontend**, **backend**, and **database** layers – this approach provides **high modularity**, **seamless maintenance and scalability**.

<hr>

# Tech Stack Overview

**Tech stack** of the project:
* **Database:** [PostgreSQL](https://www.postgresql.org/) + [PostGIS](https://postgis.net/)
* **Backend:** [Ktor](https://ktor.io/)
* **Web Frontend:** [React](https://react.dev/)
* **Build and Development Tools:** [pnpm](https://pnpm.io/) + [Vite](https://vite.dev/)
* **Web Server + Reverse Proxy:** [Nginx](https://nginx.org/en/)
* **Containerization:** [Docker](https://www.docker.com/)

<hr>

# Major Features

* **Users** can register and log in.
* **Users** can manage their profiles.
* **Users** can create, edit, and delete items associated with their profile.
* **Web app** displays items on an interactive map.
* **Users** can search and filter available items.
* **Borrowers** can request an item for borrowing, pickup and return it.
* **Lenders** can select a lending location and rate the condition of an item post-borrowing.
* **Web app** maintains a history of loans and transactions.

<hr>

# Requirements

* **Supported Browsers:** Google Chrome, Mozilla Firefox, and Microsoft Edge.
* Access to **location services** must be enabled to display the user's location on the map.
* **JavaScript** must be enabled in the browser.
* **Docker** and **Docker Compose** must be installed to deploy and run the application.