### Friending:
*  Adding a friend. (POST)
   1. If an expense or payment is made, a friend is automatically added.
   2. Add friend through matching email through "Add Friend" button on the sidebar. (AUTOMATIC)
* Display all friends. (GET)
   1. On any display screen, friends should be visible from the sidebar.
* Display specific friend's profile. (GET)
   1. When clicking on a friend's name in the sidebar, take user to friend's profile.
   2. Display friend information and transaction history between user and that friend.
* Delete friends. (DELETE)
   1. On a friend's profile, when user clicks the "Settings" icon, user has the option to delete a friend.
   2. This button will take user to the Delete a Friend page where user A can confirm if they want to actually remove user B as a friend.

### Expenses:
* Add a new expense. (POST)
   1. User can add an expense for any group or friend(s).
       - This will take user to the "Add an Expense" modal, where after specifying group/friend(s), description, amount, split, & notes, the expense will be posted for all users involved. 
   2. From the dashboard, user can add any expense for a group or friend(s) by clicking on the orange "Add an Expense" button.
   3. From a friend's profile, user can add any expense for that friend(s) by clicking on the orange "Add an Expense" button.
   4. From a group's profile, user can add any expense for that group by clicking on the orange "Add an Expense" button.
* Display user expenses. (GET)
   1. On the dashboard, user can see what they owe to other users and what they are owed from other users.
   2. On the "All Expenses" page, user can see history of past expenses paid and paid out as well as current expenses.
* Display expenses with a friend. (GET)
   1. Similar to the "All Expenses" page, user can see history of past expenses paid and paid out as well as current expenses with the friend.
* Display expenses with a group. (GET)
   1. Similar to the "All Expenses" page, user can see history of past expenses paid and paid out as well as current expenses with the group.
* Delete an expense. (DELETE)
   1. If user is the owner/payer of that expense, user has the option to remove that expense if it hasn't yet been paid back.
* Update an expense. (UPDATE)
   1. If user is the owner/payer of that expense, user has the option to edit that expense if it hasn't yet been paid back.

### Comments: 
* Create an expense comment. (POST)
   1. Users associated with the expense can post a comment on that expense by clicking on any displayed expense and adding text into the "Notes/Comments" box and clicking the orange "Submit" button.
* Display expense's comments. (GET)
   1. When clicking on any displayed expense, user can see any comments made by users involved with that expense in the "Notes and Comments" section.
* Delete an expense comment. (DELETE)
   1. When clicking on any displayed expense, user can see any comments made by users involved with that expense in the "Notes and Comments" section.
      - If user owns this comment, they should be able to delete it by clicking the "X" button.
* Update an expense comment. (UPDATE)
   1. When clicking on any displayed expense, user can see any comments made by users involved with that expense in the "Notes and Comments" section.
      - If user owns this comment, they should be able to update it by first clicking the "Edit" button and then filling out the "Notes/Comments" box before clicking the orange "Submit" button.

### Groups:
* Create a group. (POST)
   1. On the "Groups" section of the sidebar, user can create a new group by clicking the "Add Group" button.
      - This action should redirect user to the "Create a Group" form where user can input group name, members, and group type.
      - Group members will be added by email with the server returning an error if that email doesn't belong to a user.
* Display a group. (GET)
   1. After clicking on an already created group in the "Groups" section of the sidebar, user should see group information including expenses and group members.
* Update a group. (UPDATE)
   1. When on a group's page, a member of that group can click the "Settings" icon and have the option to edit group information including group name, members, and group type.
* Delete a group. (DELETE)
   1. When on a group's page, a member of that group can click the "Settings" icon and have the option to delete group information including group name, members, and group type.
      - Deleting a group will also delete that groups expense/transaction history.

### Transaction History (BONUS): 
* Display Transaction History (GET)
   1. When an expense is fully paid or fully received, show it as a transaction on the “Transaction History” tab in the sidebar.