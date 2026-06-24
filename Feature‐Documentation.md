# Feature Documentation

## Table of Contents

### Web Application
- [User Authentication](#user-authentication)
- [User Profile Management](#user-profile-management)
- [REST API](#rest-api)
- [Item Search and Filtering](#item-search-and-filtering)
- [Item Lending](#item-lending)
- [Map Visualization](#map-visualization)
- [Statistics Visualization](#statistics-visualization)

### Desktop Application
- [Data Parsing](#data-parsing)
- [Data Generator](#data-generator)

## Web Application

### User Authentication

#### Purpose

This feature provides secure user registration, login, and logout functionality.

#### Implementation

Registration is performed through a registration form. Submitted data is validated by the backend, which then creates a new user account.

Users can log in using either their username or email address together with their password. Credentials are validated by the backend. After a successful login, the system issues a JWT token that is used to authenticate subsequent requests. Certain pages and functionalities are accessible only to authenticated users.

When a user logs out, the authentication token is removed and access to protected resources is revoked.

Passwords are not stored as plain text in the database. Instead, password hashes are stored.

#### Usage

Registration

* Open the Menu dropdown and select Register.
* Enter a username, email address, password, first name, and last name.
* The system validates the submitted information.
* After successful registration, the user is redirected to the Login page.

Login

* Open the Menu dropdown and select Login.
* Enter a username/email address and password.
* The system validates the submitted credentials.
* After a successful login, the user is redirected to the home page.
* The user can log out at any time through the user menu.

### User Profile Management

#### Purpose

This feature allows users to view and modify their profile information. Users can update their first name, last name, username, email address, and password. They may also permanently delete their account.

#### Implementation

The profile management page is implemented using React. Profile information can be modified through a set of forms. When a user attempts to delete their account, a confirmation dialog is displayed.

Profile updates and account deletion are performed through REST API requests to the backend. Before changes are saved, the system validates the submitted information. User data is updated dynamically after successful changes.

#### Usage

* Open the Menu dropdown and select Profile.
* Modify any profile fields as needed.
* Save the changes.
* Delete the account if necessary.

### REST API

#### Purpose

The backend provides a REST API that serves as the central communication layer between the web application, the desktop application, and the database. It is responsible for handling business logic and ensuring secure and structured access to system data.

#### Implementation

The REST API is implemented in Kotlin using the Ktor framework. It communicates with a PostgreSQL database and exchanges data in JSON format. The backend provides several endpoints for editing users, items, loans and locations, and handles all of the business logic.

The API provides functionality for user management, item management, and the lending system. Authentication is handled using JWT tokens.

The API also supports location-based queries using PostGIS, allowing retrieval of items based on proximity. It supports finding the nearest item or items within a defined radius.

The desktop application uses the API for administrative operations such as creating, updating, and removing records. The web frontend uses the API to display and manage user-facing data and functionality.

#### Usage

The following examples illustrate typical API usage:

* POST /users/login - Used to log in users. Provides user authentication and JWT token generation.
* GET /items - Retrieves all items.
* POST /items - Creates a new item.
* GET /items/nearby - Retrieves all items within a certain geographical location.
* POST /api/loans/{loanId}/cancel - Cancels a loan.

### Item Search and Filtering

#### Purpose

This feature allows users to search for items based on name and location. Users can search for the nearest available item or all items within a specified distance from a selected location. Search results can also be displayed on the map.

#### Implementation

The item search page is implemented using React. The item list updates dynamically according to the selected filters.

Filtering by name is performed on the client side, while location-based searches are performed through REST API requests to the backend. The system supports finding the nearest item to a selected location as well as finding all items within a specified radius.

Search results can be transferred to the map page, where only items matching the current search criteria are displayed.

#### Usage

* Open the Items page.
* Optionally filter items by name.
* Select a location by entering an address or using your current location.
* Specify a search radius.
* Search for the nearest item or all items within the selected area.
* Optionally display the results on the map.

### Item Lending

### Map Visualization

### Statistics Visualization

## Desktop Application

### Data Parsing

### Data Generator