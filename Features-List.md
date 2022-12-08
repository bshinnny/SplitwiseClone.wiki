### Friending:
*  Add friend
   1. if an expense or payment is made, a friend automatically added
   2. Add friend through matching email (automatic)
* Display friends
   Sidebar to display a list of friends
* Delete friends
   Settings icon -> dropdown -> button to delete friend -> another page with “Edit Friend Info” Friend Email, 2 buttons cancel & delete friend
### Expenses:
* Create Expenses
   1. From the dashboard, create an orange button to “Add an expense”.
   2. From the friend sidebar, an orange button to “Add an expense”
   3. From the group (if time allows), the orange button to “Add an expense”
   4. Module to add expense
* Display Expenses
   1. All expenses tab
   2. On the dashboard
   3. Show expenses after clicking on the friend profile
* Delete Expenses
   Conditionally render if you are the owner of expense, can delete expense
* Update Expenses
   The Edit button next to the delete expense button brings up the form (same as create expense)
   CAN ONLY update or delete expenses if you’re the owner of the created expense
### Comments: 
   1. create comments
   2. display comments
   3. delete comments
   4. update comments
### Groups
* Create group
   1. Form to create a group
   2. Form to create a group
   3. Add users based on email
   4. Throw an error if the email doesn’t exist
   The form includes the name of the group, description, and group type (list: home, trip couple, other)1. Add users based on email
   Throw an error if the email doesn’t exist
   The form includes the name of the group, description, and group type (list: home, trip couple, other)
* Update Group
   A button that brings up a form to update the name of the group, description, and group type (list: home, trip, couple, other)
* Delete Group
   Button to delete the group and sets group_id of expenses/transactions to null
### Transaction History: 
* Show History
   1. When an expense is paid/complete, show it as a transaction on the “Transaction History” tab
   2. display history
   3. delete the history