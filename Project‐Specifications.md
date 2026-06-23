# Project Specifications

## Project Purpose

In modern communities, many items (such as power tools, sports equipment, or books) are used only occasionally and remain unused most of the time. At the same time, other community members may want to borrow such items temporarily but are unable to find them, do not know whom to trust, or consider purchasing a new item too expensive and environmentally unfriendly.

The purpose of this project is to create a secure platform for temporary item lending, where users can add their own items to the system and make them available for borrowing by other users.

## Solution Overview

LendLoop is a platform that allows users to register physical items, giving each item a digital identity, and make them available for local community lending.

The web application allows users to register and log into the system, where they can add items and see them displayed on an interactive map. Users can search for items they need and reserve or borrow them for a specified period of time. The system maintains records of transactions and lending history. Blockchain technology is used to ensure transparency and traceability of transactions.

The solution is based on a modern multi-layer architecture that clearly separates the frontend, backend, and database layers. This approach provides high modularity, easier maintenance, and improved scalability.

In addition to the web application, the solution includes a desktop application used for data management and test data generation. The desktop application is intended for administrative purposes rather than end users. Administrators can manually add new data, generate test records, or manage data obtained from external sources. Database records can be modified or deleted through the application.

The desktop application communicates with the backend through the REST API provided by the web application.

### Technology Overview

Main technologies used in the project:

* Web Frontend: React (JavaScript)
* Web Backend: Kotlin with the Ktor framework
* Desktop Application: Kotlin
* Database: PostgreSQL with the extension PostGIS
* Web Server: Nginx as a reverse proxy
* Build and Development Tools: Vite, pnpm
* Containerization: Docker

## Functional Requirements

* The system allows users to register and log in.
* Users can create, edit, and delete items associated with their profile.
* The system displays items on an interactive map.
* Users can search and filter available items.
* Users can borrow items from other users.
* The system allows users to select a lending location.
* The system maintains a history of loans and transactions.
* Users can manage their profiles.
* The backend provides communication through a REST API.

## System Requirements

### General Requirements

* An active internet connection is required.
* The system enables communication via REST API architecture.
* Data is stored in a PostgreSQL relational database.

### Web Application Requirements

* Supported browsers: Google Chrome, Mozilla Firefox, and Microsoft Edge.
* Access to location services must be enabled to display the user's location on the map.
* JavaScript must be enabled in the browser.
* Docker and Docker Compose must be installed to deploy and run the application.

### Desktop Application Requirements

* The application supports Windows, Linux, and macOS operating systems.
* A compatible Kotlin/JVM runtime environment is required.
* Internet access is required for web scraping functionality.
* Access to the backend API is required for database management operations.