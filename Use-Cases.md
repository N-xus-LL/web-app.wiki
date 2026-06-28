# Table of Contents

* [Prerequisites](#prerequisites)
* [Use Cases](#use-cases)
  * [Creating a New Item](#creating-a-new-item)
  * [Lending an Item](#lending-an-item)
  * [Borrowing an Item](#borrowing-an-item)
  * [Using the Map](#using-the-map)
  * [Viewing Statistics](#viewing-statistics)

<hr>

# Prerequisites

* User **must** be logged in.

<hr>

# Use Cases

## Creating a New Item

### Goal

The user wants to add a new item to the platform so that it can be borrowed by other users.

### Steps

1. Open the **Items** or **My Items** page.
2. Select **Create Item**.
3. Fill in the form.
4. Confirm by clicking **Create Item**.

<img width="800" alt="createitem" src="https://github.com/user-attachments/assets/4b8ff065-4443-4564-b2f6-ba119328e211" />


### Result

The user creates a new item linked to their profile which is then available for others to borrow – the item can be viewed, edited and deleted.

<hr>

## Lending an Item

### Goal

The user wants to lend one of their items to another user.

### Steps

1. Open the **Loans** page.
2. View the borrow request by selecting **Manage**.

<img width="800" alt="manageloan" src="https://github.com/user-attachments/assets/ff2306b1-3124-45d3-aae6-2c638e87daee" />

3. Propose a suitable meeting point – you can pick which strategy the system should use to find a locker, available strategies are:
   * near lender
   * midpoint
   * near borrower

<img width="800" alt="meetingpoint" src="https://github.com/user-attachments/assets/353bb335-40e6-4e33-8e6e-b538de955753" />

4. Wait for the item to be picked up, then used, and finally returned.
5. Retrieve the returned item, fill in the post-lending form (essentially selecting the state post-loaning) and send it.

<img width="800" alt="confirmreturn" src="https://github.com/user-attachments/assets/f743d2a4-93a7-48b9-870d-f2a62094d349" />

### Result

The user lends an item to another user – the system records and tracks the complete lending process.

### Notes

* The status of the loaned item can be checked on the **Loans** page.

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

<img width="800" alt="request" src="https://github.com/user-attachments/assets/9e61a2ae-9f62-4d72-8f29-25a008f6b9e2" />

4. Wait for the lender to accept the borrowing request.
5. Pick up the item at the designated locker.

<img width="800" alt="mapmeeting" src="https://github.com/user-attachments/assets/87ba8d46-ffde-42c3-be87-011b63bfe6c1" />

6. After use, return the item to the designated locker.

<img width="800" alt="return" src="https://github.com/user-attachments/assets/bbb3a442-5eba-4290-b932-2cde3119ee5e" />

### Result

The user borrows an item from another user – the system records and tracks the complete lending process.

### Notes

* The status of the borrowed item can be checked on the **Loans** page.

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

<img width="800" alt="mapusage" src="https://github.com/user-attachments/assets/9bf4114d-39b0-44f7-a630-fdb7c670e1dc" />


### Result

The user can use the interactive map to find items and view locations.

### Notes

* Selecting a location shows it's name and address.
* If access to **location services** is enabled, the map displays the user's current location.

<hr>

## Viewing Personal Statistics

### Goal

The user wants to view information about their items, loans, and reputation.

### Steps

1. Click **Profile**.
2. Click **Statistics**.

<img width="800" alt="statistics" src="https://github.com/user-attachments/assets/f0744039-2588-4fd2-9b55-1fb73ecceb70" />

### Result

The user gains insight into their lending activity, item conditions, and overall platform usage.