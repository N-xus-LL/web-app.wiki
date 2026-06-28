# Table of Contents

* [Prerequisites](#prerequisites)
* Web App
  * [Creating a New Item](#creating-a-new-item)
  * [Lending an Item](#lending-an-item)
  * [Borrowing an Item](#borrowing-an-item)
  * [Using the Map](#using-the-map)
  * [Viewing Statistics](#viewing-statistics)

<hr>

# Prerequisites

## Web App:
* User **must** be logged in.

<hr>

# Web App

<hr>

## Creating a New Item

### Goal

The user wants to add a new item to the platform so that it can be borrowed by other users.

### Steps

1. Open the **Items** or **My Items** page.
2. Select **Create Item**.
3. Fill in the form.
4. Confirm by clicking **Create Item**.

### Result

The user creates a new item linked to their profile which is then available for others to borrow – the item can be viewed, edited and deleted.

<hr>

## Lending an Item

### Goal

The user wants to lend one of their items to another user.

### Steps

1. Open the **Loans** page.
2. View the borrow request by selecting **Manage**.
3. Propose a suitable meeting point – you can pick which strategy the system should use to find a locker, available strategies are:
   * near lender
   * midpoint
   * near borrower
4. Wait for the item to be picked up, then used, and finally returned.
5. Retrieve the returned item, fill in post-lending form (essentially selecting the state post-loaning) and send it.

### Result

The user lends an item to another user – the system records and tracks the complete lending process.

### Notes

* Status of lended item can be checked on the **Loans** page.

<hr>

## Borrowing an Item

### Goal

The user wants to borrow an item listed by another user.

### Steps

1. Open the **Items** or **Map** page.
2. View the available items.
   * Items can be filtered.
3. Send a borrow request.
   * Optionally add a message.
4. Wait for the lender to accept the borrowing request.
5. Pick up the item at the designated locker.
6. After use, return the item to the designated locker.

### Result

The user borrows an item from another user – the system records and tracks the complete lending process.

### Notes

* Status of borrowed item can be checked on the **Loans** page.

<hr>

## Using the Map

### Goal

The user wants to explore available items and view locations using the interactive map.

### Steps

1. Open the **Map** page.
* Perform filtering if needed:
  * Select the layers you want to see in the top right corner of the map.
  * Filter items by name.
* Select an item by clicking on it's icon – the item name link redirects you to its detailed information page.

### Result

The user can use the interactive map to find items and view locations.

### Notes

* Selecting a location shows it's name and address.
* If access to **location services** is enabled, the map displays user's current location.

<hr>

## Viewing Personal Statistics

### Goal

The user wants to view information about their items, loans, and reputation.

### Steps

1. Click **Profile**.
2. Click **Statistics**.

### Result

The user gains insight into their lending activity, item conditions, and overall platform usage.