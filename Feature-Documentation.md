# Table of Contents

## Web Application
- [User Authentication](#user-authentication)
- [User Profile Management](#user-profile-management)
- [REST API](#rest-api)
- [Item Search and Filtering](#item-search-and-filtering)
- [Item Management](#item-management)
- [Lending System](#lending-system)
- [Map Visualization](#map-visualization)
- [Statistics Visualization](#statistics-visualization)

## Desktop Application
- [Database Management](#database-management)
- [Web Scraping](#web-scraping)
- [Mock Data Generation](#mock-data-generation)

<hr>

# Web Application

## User Authentication

### Purpose

This feature provides **<u>secure</u> user registration**, **login**, and **logout** functionality.

### Implementation

Registration is performed through a registration form; submitted data is validated by the **backend**, which then creates a **new user account**.

As a common security practice, **password hashes** are stored inside database, and **hash verification** is done upon **logging in procedure**.

Users can log in using their own **identifier** (username or email address) and **password**; credentials are validated by the **backend**. After a successful login, the system issues a **JWT token** that is used to authenticate subsequent requests, due to certain pages and functionalities being accessible only to **authenticated users**.

When a user logs out, the **JWT token** is removed and access to protected resources is revoked.

### Usage

#### Registration

1. Open the Menu dropdown and select **Register**.
2. Enter a username, email address, password, first name, and last name.
3. The system validates the submitted information.
4. After successful registration, the user is redirected to the **Login** page.

#### Login

1. Open the Menu dropdown and select **Login**.
2. Enter a username/email address and password.
3. The system validates the submitted credentials.
4. After a successful login, the user is redirected to the **Home** page.
* The user can log out at any time through the **Profile Menu**.

<hr>

## User Profile & Identity Management

### Purpose

This feature allows users to view and modify their profile information; users can update their **profile information** (first and last name) as well as **identity information** (username, email address, and password) – users can also permanently delete their account.

### Implementation

The profile management page is implemented using **React**; profile & identity information can be modified through a set of forms – when a user attempts to delete their account, a confirmation dialog is displayed.

Profile & identity updates and account deletion are performed through **REST API** requests to the backend; before changes are saved, the system validates the submitted information. User data is updated dynamically after successful changes.

### Usage

1. Open the Menu dropdown and select **Profile**.
2. Modify any profile fields as needed.
3. Save the changes.
* The user can delete the account at any time through the **Profile Menu**.

<hr>

## REST API

### Purpose

The **backend** provides a **REST API** that serves as the **central communication layer** between the **frontends** (web & desktop applications) and the **database**; it bears responsibility of handling business logic and ensuring secure and structured access to system data.

### Implementation

**REST API** is implemented in **Kotlin** using the **Ktor framework** – **backend** communicates with a **PostgreSQL** database, and exchanges data with **frontends** in **JSON** format. The backend provides several endpoints for editing users, items, loans and locations, and handles all of the business logic.

The **API** provides functionality for user management, item management, and the lending system; as aforementioned, **authentication** is handled using **JWT tokens**.

The **API** also supports location-based queries using **PostGIS**, allowing retrieval of items based on proximity. It supports finding the nearest item or items within a defined radius.

The **web frontend** uses the **API** to display and manage user-facing data and functionality.
The **desktop application** uses the **API** for administrative operations such as creating, updating, and removing records. 

### Usage

The following examples illustrate common **API** endpoints:

* `POST /users/login` - Used for logging in users; provides **user authentication** and **JWT token** generation.
* `GET /items` - Retrieves all items.
* `POST /items` - Creates a new item.
* `GET /items/nearby` - Retrieves all items within a certain geographical location.
* `POST /api/loans/{loanId}/cancel` - Cancels a loan.

<hr>

## Item Search and Filtering

### Purpose

This feature allows users to search for items based on name and location. Users can search for the nearest available item or all items within a specified distance from a selected location. Search results can also be displayed on the map.

### Implementation

The item search page is implemented using React. The item list updates dynamically according to the selected filters.

Filtering by name is performed on the client side, while location-based searches are performed through **REST API** requests to the backend. The system supports finding the nearest item to a selected location as well as finding all items within a specified radius.

Search results can be transferred to the map page, where only items matching the current search criteria are displayed.

### Usage

1. Open the **Items** page.
2. Optionally filter items by name.
3. Select a location by entering an address or using your current location.
4. Specify a search radius.
5. Search for the nearest item or all items within the selected area.
6. Optionally display the results on the map.

<hr>

## Item Management

### Purpose

This feature allows users to create, view, edit and delete items.

### Implementation

Users can create a new item through a dedicated item creation form – submitted data is validated and sent to the backend through the **REST API**. Only logged in users can create items.

An item can be edited by viewing it and selecting **Edit Item**; items can also be deleted – when a user attempts to delete an item, a confirmation dialog is displayed.
Only the owner of the item can edit and delete it.

Users can see their listed items on the **My Items** page. The items of other users can be seen on their user page.

The item management interface is implemented using **React** and communicates with the **backend** through **REST API** requests.

### Usage

#### Creating an item

1. Open the **Items** page or **My Items** page.
2. Select **Create Item**.
3. Fill the required fields.
4. Confirm.

#### Editing an Item

1. Open the **Items** page or **My Items** page.
2. View one of your items.
3. Select **Edit**.
4. Modify the fields as needed.
5. Save the changes.

#### Deleting an Item

1. Open the **Items** page or **My Items** page.
2. Select **Delete**.
3. Confirm.

<hr>

## Lending System

### Purpose

This feature allows users to borrow available items from other users.
Borrowing an item creates a new loan transaction within the system – the item is stored in a locker at an agreed-upon location. After it is used, the item is then returned by the borrower, then the condition of an item is rated by the lender, and thereafter the loan is completed.

### Implementation

Listed items can be borrowed. This creates a new loan record stored in the database.

The borrower can send a borrow request to the item owner, optionally including a message. After the lender accepts the request, the system recommends suitable lockers using several criteria, such as proximity to the lender and borrower and the dimensions of the selected item. After deciding on a locker the item is then stored.

The borrower retrieves the item from the selected locker and returns it to the same location after use. The lender confirms the return and records the condition of the item, completing the loan. Loans may also be cancelled before completion.

Locker recommendations are implemented using a **domain specific language** (DSL) used by the **backend**. Available locker locations are displayed on a map during the selection process.

The current loan status can be seen on the **Loans** page. It also shows all past loans. The **Loans** page is implemented using **React**.

### Usage

#### Borrowing an Item

1. Open the Items page.
2. View the desired item.
3. Optionally add a message.
4. Send a borrow request.
5. Wait for the lender to accept the request.
6. Pick up the item and set the loan status to active on the Loans page.
7. After use return the item and set the loan status to returned.

#### Lending an Item

1. Open the Loans page.
2. View the borrow request by selecting Manage.
3. Propose a suitable meeting point.
4. Wait for the item to be picked up.
5. Retrieve the returned item, select the item condition and confirm the return.

<hr>

## Map Visualization

### Purpose

This feature allows users to see items and locations on an interactive map.

### Implementation

The map is implemented using **React Leaflet**, which is based on the **Leaflet [JavaScript] library**.

The map displays items, locations and the user's current location, all of which are updated dynamically. Access to location services must be enabled to display the user's position.

Different marker types are represented using distinct colors. Users can view additional information about items and locations directly on the map, including names and descriptions. Selecting an item provides a link to its detailed information page.

The map supports filtering by item name and allows users to enable or disable different map layers.

The map can be accessed without authentication.

### Usage

1. Open the **Map** page.
2. Filter the map if needed.
3. Select an item.

<hr>

## Statistics Visualization

### Purpose

This feature allows users to review their statistics using data visualizations – users can view information about their items and loans using data charts.

### Implementation

The **Statistics page** provides users with an overview of information related to their items, loans, and reputation – data charts are used to present this information in a more intuitive manner.

Item condition statistics are displayed using a bar chart; loan statistics for both lending and borrowing activities are displayed using donut charts, while the ratio of active and completed loans is presented using a pie chart.

Each chart includes a legend explaining the displayed categories – if no data is available, the chart displays a "No Data" message instead.

Data visualizations are implemented using the **D3.js [JavaScript] library**.

### Usage

1. Open the **Profile Menu** dropdown and select **Statistics**.
2. View your statistics.

<hr>

# Desktop Application

## Database Management

### Purpose

This feature allows administrators to view, create, edit and delete data stored in the database.

### Implementation

Administrators can view and manage records related to users, items, loans and locations stored in the database. New records can be created through dedicated forms that collect the required information. All editable fields of a record can be edited. Data records can be deleted.

The desktop application supports searching by name for users, items and locations. Loans can be searched for by their UUID and filtered by status. Users, items and loans can be organized by newest or oldest.

The database management screen is implemented using Kotlin. Access to the backend API is required for database management operations.

### Usage

1. Open the screen labeled **Podatki** (Data).
1. Select the desired tab.
3. Perform an action of choice:
    1. Filter the list
    2. Add a new record
    3. Update a record
    4. Delete records

<hr>

## Web Scraping

### Purpose

This feature allows administrators to **parse data from external sources** and **edit it before adding it to the database** – this feature is used for **collection of realistic data** that can be used as **test data** within the system.

### Implementation

Administrators can scrape data from the internet, view the results, edit them and add them to the database.

The application retrieves **item information** through the **Bolha API**, and **location information** through the **Overpass API** – parsing of scraped data is done using the **jsoup library**.

**Internet access** is required for **web scraping** functionality, access to the **backend API** is required to **save the data to the database**.

### Usage

1. Open the screen labeled **Spletni API** (Web API).
2. Select the desired tab.
3. Begin parsing data.
4. Edit the data before adding it to the database.

<hr>

## Mock Data Generation

### Purpose

This feature allows administrators to **<u>easily</u> generate realistic mock data** and **add it to the database**.

### Implementation

Administrators can generate mock data for users, items, loans and locations – for generated records that require relationships with existing data, appropriate generation order is taken into account.

Items and loans have their own settings for selecting specific **conditions**, **damage policies** or **statuses** that are up for consideration during the mock data generation process – administrators select the amount of records to be generated.

Access to the **backend API** is required to save the **mock data** to the **database** – majority of mock data is generated with **pseudo-number generation**; wherever viable (and sensical), **kotlin-faker** was additionally used.

### Usage

1. Open the screen labeled **Generator**.
2. Select the amount of data records to generate.
3. Select the types of data to generate.
4. Select the desired settings for items and loans.
5. Generate and save the data records.