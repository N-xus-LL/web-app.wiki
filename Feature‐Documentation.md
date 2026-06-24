# Feature Documentation

## Table of Contents

### Web Application
- [User Authentication](#user-authentication)
- [User Profile Management](#user-profile-management)
- [REST API](#rest-api)
- [Item Search and Filtering](#item-search-and-filtering)
- [Item Management](#item-management)
- [Lending System](#lending-system)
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

### Item Management

#### Purpose

This feature allows users to create, view, edit and delete items.

#### Implementation

Users can create a new item through a dedicated item creation form. Submitted data is validated and sent to the backend through the REST API. Only logged in users can create items.

An item can be edited by viewing it and selecting Edit Item. Items can also be deleted. When a user attempts to delete an item, a confirmation dialog is displayed. Only the owner of the item can edit and delete it.

Users can see their listed items on the My Items page. The items of other users can be seen on their user page.

The item management interface is implemented using React and communicates with the backend through REST API requests.

#### Usage

Creating an item

* Open the Items page or My items page.
* Select Create Item.
* Fill the required fields.
* Confirm.

Editing an item

* Open the Items page or My items page.
* View one of your items.
* Select Edit Item.
* Modify the fields as needed.
* Save the changes.

Deleting an item

* Open the Items page or My items page.
* Select Delete.
* Confirm.

### Lending System

#### Purpose

This feature allows users to borrow available items from other users. Borrowing an item creates a new loan transaction within the system. The item is stored in a locker at an agreed upon location. After it is used the item is then returned by the borrower, which completes the loan.

#### Implementation

Listed items can be borrowed. This creates a new loan record stored in the database.

The borrower can send a borrow request to the item owner, optionally including a message. After the lender accepts the request, the system recommends suitable lockers using several criteria, such as proximity to the lender and borrower and the dimensions of the selected item. After deciding on a locker the item is then stored.

The borrower retrieves the item from the selected locker and returns it to the same location after use. The lender confirms the return and records the condition of the item, completing the loan. Loans may also be cancelled before completion.

Locker recommendations are implemented using a domain specific language (DSL) used by the backend. Available locker locations are displayed on a map during the selection process.

The current loan status can be seen on the Loans page. It also shows all past loans. The Loans page is implemented using React.

#### Usage

Borrowing an item

* Open the Items page.
* View the desired item.
* Optionally add a message.
* Send a borrow request.
* Wait for the lender to accept the request.
* Pick up the item and set the loan status to active on the Loans page.
* After use return the item and set the loan status to returned.

Lending an item

* Open the Loans page.
* View the borrow request by selecting Manage.
* Propose a suitable meeting point.
* Wait for the item to be picked up.
* Retrieve the returned item, select the item condition and confirm the return.

### Map Visualization

#### Purpose

This feature allows users to see items and locations on an interactive map.

#### Implementation

The map is implemented using React Leaflet, which is based on the Leaflet JavaScript library.

The map displays items, locations and the user's current location, all of which are updated dynamically. Access to location services must be enabled to display the user's position.

Different marker types are represented using distinct colors. Users can view additional information about items and locations directly on the map, including names and descriptions. Selecting an item provides a link to its detailed information page.

The map supports filtering by item name and allows users to enable or disable different map layers.

The map can be accessed without authentication.

#### Usage

* Open the Map page.
* Filter the map if needed.
* Select an item.

### Statistics Visualization

#### Purpose

This feature allows users to review their statistics using data visualizations. Users can view information about their items and loans using data charts.

#### Implementation

The Statistics page provides users with an overview of information related to their items, loans, and reputation. Data charts are used to present this information in a more intuitive manner.

Item condition statistics are displayed using a bar chart. Loan statistics for both lending and borrowing activities are displayed using donut charts, while the ratio of active and completed loans is presented using a pie chart.

Each chart includes a legend explaining the displayed categories. If no data is available, the chart displays a "No Data" message instead.

Data visualizations are implemented using the D3.js JavaScript library.

#### Usage

* Open the Menu dropdown and select Statistics.
* View your statistics.

## Desktop Application

### Data Parsing

### Data Generator