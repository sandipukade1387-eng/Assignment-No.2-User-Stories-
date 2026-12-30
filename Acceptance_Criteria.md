Project Name: College Inventory Management System

US-01: Admin Login
- Given the administrator is on the login page.
- When correct login details are entered.
- Then the administrator should be logged in successfully.


US-02: Add Items
- Given the administrator is logged in.
- When valid item details are entered.
- Then a new item should be added to the inventory.


US-03: View Items
- Given the administrator is logged in.
- When the inventory page is opened.
- Then all available items should be displayed.


US-04: Update Items
- Given an item already exists in the inventory.
- When the administrator updates item details.
- Then the updated information should be saved.


US-05: Delete Items
- Given an item exists in the inventory.
- When the administrator deletes the item.
- Then the item should be removed from the inventory.


US-06: Manage Stock
- Given an item is available in the inventory.
- When the administrator updates the stock quantity.
- Then the new stock quantity should be displayed.


US-07: Issue Items
- Given a staff member requests an item.
- When the administrator approves the request.
- Then the item should be issued to the staff member.
US-08: Return Items
- Given an item has been issued to a staff member.
- When the staff member returns the item.
- Then the stock quantity should be updated.


US-09: View Reports
- Given the administrator is logged in.
- When the inventory reports page is opened.
- Then inventory details should be displayed.


US-10: Low Stock Notification
- Given the stock quantity is below the minimum level.
- When the system checks the inventory.
- Then a low-stock notification should be displayed.
