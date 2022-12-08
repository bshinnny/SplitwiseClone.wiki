### Friending:
*  Add friend
1. if an expense or payment is made, a friend automatically added
2. Add friend through matching email (automatic)
* Display friends
Sidebar to display a list of friends
* Delete friends
Settings icon -> dropdown -> button to delete friend -> another page with <h1> “Edit Friend Info” <h3> Friend Email, 2 buttons cancel & delete friend

***

Expenses:
Create Expenses
From dashboard, orange button to “Add an expense”.
From friend, orange button to “Add an expense”
From group (if time allows), orange button to “Add an expense”
Module to add expense
Display Expenses
All expenses tab
On dashboard
Show expenses after clicking on friend profile


Delete Expenses
Conditionally render if you are owner of expense, can delete expense
Update Expenses
Edit button next to delete expense button, brings up form (same as create expense)
CAN ONLY update or delete expenses if you’re owner of the created expense
Transaction History: 
Show History
When expense is paid/complete, show as transaction on “Transaction History” tab
 display history, delete history
Comments: create comments, display comments, delete comments, update comments
Groups
Create group
Form to create a group
Add users based on email
Throw error if email doesn’t exist
Form includes name of group, description, group type (list: home, trip couple, other)
Update Group
Button that brings up form to update name of group, description, and group type (list: home, trip, couple, other)
Delete Group
Button to delete group, sets group_id of expenses/transactions to null
