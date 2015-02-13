**CHARLES WAKE UP**

# Use Case 1 (US 01.05.01, US 01.06.01)

<table>
  <tr>
    <td>Name:</td>
    <td>User Sign-In</td>
  </tr>
  <tr>
    <td>Actors:</td>
    <td>Claimant, Approver</td>
  </tr>
  <tr>
    <td>Goal:</td>
    <td>Allow a user to sign-in and access the application </td>
  </tr>
  <tr>
    <td>Trigger:</td>
    <td>User enters their name and presses the sign-in button</td>
  </tr>
  <tr>
    <td>Precondition:</td>
    <td>User wants to gain access to using the application</td>
  </tr>
  <tr>
    <td>Postcondition:</td>
    <td>User gains access to using the application </td>
  </tr>
  <tr>
    <td>Basic Flow:</td>
    <td>User presses the application’s icon in the app directory 
User is prompted to enter their name
User presses the sign-in button
User is directed to the claims list screen</td>
  </tr>
  <tr>
    <td>Alternate Flow: </td>
    <td>2.a     User does not enter a name
3.a     User presses the sign-in button
4.a     User is not directed to the claims list screen and remains on the sign-in screen</td>
  </tr>
</table>


# Use Case 2

<table>
  <tr>
    <td>Name:</td>
    <td>Changing Role</td>
  </tr>
  <tr>
    <td>Actors:</td>
    <td>Claimant, Approver</td>
  </tr>
  <tr>
    <td>Goal:</td>
    <td>Allow a claimant to become an approver, and vice-versa</td>
  </tr>
  <tr>
    <td>Trigger:</td>
    <td>User is on claims list page</td>
  </tr>
  <tr>
    <td>Precondition:</td>
    <td>User is signed in, and wants to change their role</td>
  </tr>
  <tr>
    <td>Postcondition:</td>
    <td>None</td>
  </tr>
  <tr>
    <td>Basic Flow:</td>
    <td>The system presents two tabs, one for approver and one for claimant.
The user slides their screen to select the tab they want
The system shows options corresponding to the users current role currently</td>
  </tr>
</table>


# Use Case 3 (US 01.01.01, US 01.02.01, US 01.06.01)

<table>
  <tr>
    <td>Name:</td>
    <td>Create Claim</td>
  </tr>
  <tr>
    <td>Actors:</td>
    <td>Claimant</td>
  </tr>
  <tr>
    <td>Goal:</td>
    <td>Create a new valid claim with the fields filled</td>
  </tr>
  <tr>
    <td>Trigger:</td>
    <td>Create claim button</td>
  </tr>
  <tr>
    <td>Precondition:</td>
    <td>None</td>
  </tr>
  <tr>
    <td>Postcondition:</td>
    <td>Claim is serialized and user is taken to the claim summary</td>
  </tr>
  <tr>
    <td>Basic Flow:</td>
    <td>Input fields for claim details
User fills in their start date of travel, end date of travel, destinations and reasons for destinations
User presses save</td>
  </tr>
  <tr>
    <td>Alternate flow:</td>
    <td>2.b     User is informed of invalid input upon entry
3.b     User input invalid data, redirected back to 1
1-3.a  User cancels request. Use case ends</td>
  </tr>
</table>


# Use Case 4 (US 01.03.01)

<table>
  <tr>
    <td>Name:</td>
    <td>View Claim</td>
  </tr>
  <tr>
    <td>Actors:</td>
    <td>Claimant, Approver</td>
  </tr>
  <tr>
    <td>Goal:</td>
    <td>Review a claim</td>
  </tr>
  <tr>
    <td>Trigger:</td>
    <td>None</td>
  </tr>
  <tr>
    <td>Precondition:</td>
    <td>Claim to view must exist</td>
  </tr>
  <tr>
    <td>Postcondition:</td>
    <td>None</td>
  </tr>
  <tr>
    <td>Basic Flow:</td>
    <td>User presses a claim from the list
Claim is displayed
User reviews and exits by hitting back once finished reviewing</td>
  </tr>
</table>


# Use Case 5 (US 01.04.01, US 01.06.01)

<table>
  <tr>
    <td>Name:</td>
    <td>Edit Claim</td>
  </tr>
  <tr>
    <td>Actors:</td>
    <td>Claimant</td>
  </tr>
  <tr>
    <td>Goal:</td>
    <td>Edit a claim’s fields</td>
  </tr>
  <tr>
    <td>Trigger:</td>
    <td>User presses edit button from "View Claim"</td>
  </tr>
  <tr>
    <td>Precondition:</td>
    <td>Claim must be created by the claimant, user must be viewing claim and claim must be in an editable state</td>
  </tr>
  <tr>
    <td>Postcondition:</td>
    <td>Edits are applied and serialized</td>
  </tr>
  <tr>
    <td>Basic Flow:</td>
    <td>App displays an edit claim screen
User applies edits to fields
User presses save</td>
  </tr>
  <tr>
    <td>Alternate Flow: </td>
    <td>2.b     User is informed of invalid input upon entry
3.b     User input invalid data, redirected back to 1
1-3.a  User cancels request. Use case ends</td>
  </tr>
</table>


# Use Case 6 (US 01.05.01, US 01.06.01)

<table>
  <tr>
    <td>Name:</td>
    <td>Delete Claim</td>
  </tr>
  <tr>
    <td>Actors:</td>
    <td>Claimant</td>
  </tr>
  <tr>
    <td>Goal:</td>
    <td>Delete a claim </td>
  </tr>
  <tr>
    <td>Trigger:</td>
    <td>User presses delete button</td>
  </tr>
  <tr>
    <td>Precondition:</td>
    <td>Claim must be created by the claimant, user must be viewing claim and claim must be in an editable state</td>
  </tr>
  <tr>
    <td>Postcondition:</td>
    <td>Claim is deleted </td>
  </tr>
  <tr>
    <td>Basic Flow:</td>
    <td>User is prompted to delete
User presses accept
Claim is deleted
User is redirected to the list of claims</td>
  </tr>
  <tr>
    <td>Alternate Flow: </td>
    <td>2.a     User cancels delete, use case ends</td>
  </tr>
</table>


# Use Case 7 (US 02.01.01-02.02.01)

<table>
  <tr>
    <td>Name:</td>
    <td>List Claims</td>
  </tr>
  <tr>
    <td>Actors:</td>
    <td>Claimant</td>
  </tr>
  <tr>
    <td>Goal:</td>
    <td>View all available claims</td>
  </tr>
  <tr>
    <td>Trigger:</td>
    <td>Claimant opens app or returns from viewing a claim</td>
  </tr>
  <tr>
    <td>Precondition:</td>
    <td>None</td>
  </tr>
  <tr>
    <td>Postcondition:</td>
    <td>None</td>
  </tr>
  <tr>
    <td>Basic Flow:</td>
    <td>App opens and displays all of the claims created by the claimant
The claims are sorted by decreasing start date.
All of the information related to the claim is displayed
User scrolls</td>
  </tr>
</table>


# Use Case 8 (US 03.01.01)

<table>
  <tr>
    <td>Name:</td>
    <td>Add tag to claim</td>
  </tr>
  <tr>
    <td>Actors:</td>
    <td>Claimant</td>
  </tr>
  <tr>
    <td>Goal:</td>
    <td>Tag a claim</td>
  </tr>
  <tr>
    <td>Trigger:</td>
    <td>User clicks the tag button from a claim</td>
  </tr>
  <tr>
    <td>Precondition:</td>
    <td>Claim is created</td>
  </tr>
  <tr>
    <td>Postcondition:</td>
    <td>Claim is a part of the selected tag</td>
  </tr>
  <tr>
    <td>Basic Flow:</td>
    <td>User is given a text input
User types the name of the tag(s) or selects from the list
User saves</td>
  </tr>
  <tr>
    <td>Alternate Flow:</td>
    <td>2.a     TODO</td>
  </tr>
</table>


# Use Case 9 (US 04.01.01-04.04.01, US 04.08.01)

<table>
  <tr>
    <td>Name:</td>
    <td>Create Expense</td>
  </tr>
  <tr>
    <td>Actors:</td>
    <td>Claimant</td>
  </tr>
  <tr>
    <td>Goal:</td>
    <td>Create an expense with all fields</td>
  </tr>
  <tr>
    <td>Trigger:</td>
    <td>User clicks create expense button</td>
  </tr>
  <tr>
    <td>Precondition:</td>
    <td>Need a claim</td>
  </tr>
  <tr>
    <td>Postcondition:</td>
    <td>Expense is created and serialized</td>
  </tr>
  <tr>
    <td>Basic Flow:</td>
    <td>App displays input field for date, category (one of the finite list), currency (also small list), description, amount, and a toggle button for if the item is complete or not
User inputs fields
User presses save
</td>
  </tr>
  <tr>
    <td>Alternate Flow</td>
    <td>1-3.a     User aborts process use case ends</td>
  </tr>
</table>


# Use Case 9 (US 03.03.01)

<table>
  <tr>
    <td>Name:</td>
    <td>Filter Claims by Tags</td>
  </tr>
  <tr>
    <td>Actors:</td>
    <td>Claimant</td>
  </tr>
  <tr>
    <td>Goal:</td>
    <td>Reduce the number of claims </td>
  </tr>
  <tr>
    <td>Trigger:</td>
    <td>User presses filter button </td>
  </tr>
  <tr>
    <td>Precondition:</td>
    <td>None</td>
  </tr>
  <tr>
    <td>Postcondition:</td>
    <td>None</td>
  </tr>
  <tr>
    <td>Basic Flow:</td>
    <td>Keyboard appears
User starts typing filter
Clicks autocompleted filter
Repeats until finished
Presses done
Go back to filter button to remove by pressing backspace or the x</td>
  </tr>
</table>


# Use Case 10 (US 03.02.01)

<table>
  <tr>
    <td>Name:</td>
    <td>Manage Tags</td>
  </tr>
  <tr>
    <td>Actors:</td>
    <td>Claimant</td>
  </tr>
  <tr>
    <td>Goal:</td>
    <td>Rename, delete or add new tags</td>
  </tr>
  <tr>
    <td>Trigger:</td>
    <td>User presses tag button </td>
  </tr>
  <tr>
    <td>Precondition:</td>
    <td>None</td>
  </tr>
  <tr>
    <td>Postcondition:</td>
    <td>New tags are added, tags are deleted or their names changed</td>
  </tr>
  <tr>
    <td>Basic Flow:</td>
    <td>User is presented with list of tags
User can press the plus button to create a new tag by simply typing in the tag name
Tag is listed
User pressed the dots to edit the tag
Dialog appears
User edits name
Dialog disappears
User presses dots again to delete
Tag is deleted</td>
  </tr>
  <tr>
    <td>Exception Flow:</td>
    <td>4.a, 6.a     User aborts and dialog disappears</td>
  </tr>
</table>


# Use Case 11 (US 06.01.01, US 06.04.01)

<table>
  <tr>
    <td>Name:</td>
    <td>Attach receipt</td>
  </tr>
  <tr>
    <td>Actors:</td>
    <td>Claimant</td>
  </tr>
  <tr>
    <td>Goal:</td>
    <td>Add a picture of a receipt to an expense that is under 65536 bytes</td>
  </tr>
  <tr>
    <td>Trigger:</td>
    <td>User presses add picture button</td>
  </tr>
  <tr>
    <td>Precondition:</td>
    <td>Need an expense</td>
  </tr>
  <tr>
    <td>Postcondition:</td>
    <td>None</td>
  </tr>
  <tr>
    <td>Basic Flow:</td>
    <td>User is presented with camera app
User takes picture
User is redirected back to our app</td>
  </tr>
  <tr>
    <td>Exception Flow:</td>
    <td>3.a     Picture is over 65536 bytes. Use case ends</td>
  </tr>
</table>


# Use Case 11 (US 06.01.01, US 06.03.01)

<table>
  <tr>
    <td>Name:</td>
    <td>Delete receipt</td>
  </tr>
  <tr>
    <td>Actors:</td>
    <td>Claimant</td>
  </tr>
  <tr>
    <td>Goal:</td>
    <td>Remove a receipt from a claim</td>
  </tr>
  <tr>
    <td>Trigger:</td>
    <td>User presses delete picture button</td>
  </tr>
  <tr>
    <td>Precondition:</td>
    <td>Need an attached receipt expense’s claim must be editable. .</td>
  </tr>
  <tr>
    <td>Postcondition:</td>
    <td>None</td>
  </tr>
  <tr>
    <td>Basic Flow:</td>
    <td>User presses delete button from edit expense view</td>
  </tr>
</table>


# Use Case 12 (US 09.01.01)

<table>
  <tr>
    <td>Name:</td>
    <td>Work offline</td>
  </tr>
  <tr>
    <td>Actors:</td>
    <td>Claimant</td>
  </tr>
  <tr>
    <td>Goal:</td>
    <td>Synchronize claims with server</td>
  </tr>
  <tr>
    <td>Trigger:</td>
    <td>User disconnected from the internet</td>
  </tr>
  <tr>
    <td>Precondition:</td>
    <td>Lack of internet connectivity</td>
  </tr>
  <tr>
    <td>Postcondition:</td>
    <td>None</td>
  </tr>
  <tr>
    <td>Basic Flow:</td>
    <td>User is toasted that they are not connected to the internet so the claim is saved locally
When the user reconnects the data is pushed to the server and the user is toasted again</td>
  </tr>
</table>


# Use Case SOMETHING (US 04.05.01, US 06.02.01, 08.05.01)

<table>
  <tr>
    <td>Name:</td>
    <td>Viewing Expense Item</td>
  </tr>
  <tr>
    <td>Actors:</td>
    <td>Claimant, Approver</td>
  </tr>
  <tr>
    <td>Goal:</td>
    <td>Allow a user to view the details of a claim</td>
  </tr>
  <tr>
    <td>Trigger:</td>
    <td>User clicks on an existing claim to view it</td>
  </tr>
  <tr>
    <td>Precondition:</td>
    <td>User is in the view claims list page</td>
  </tr>
  <tr>
    <td>Postcondition:</td>
    <td>None</td>
  </tr>
  <tr>
    <td>Basic Flow:</td>
    <td>User clicks on a claim on the list
System displays all of the information related to that claim including a picture of the receipt
System displays any options that that user has.</td>
  </tr>
</table>


# Use Case SOMETHING (US 4.06.01)

<table>
  <tr>
    <td>Name:</td>
    <td>Editing Expense Item</td>
  </tr>
  <tr>
    <td>Actors:</td>
    <td>Claimant</td>
  </tr>
  <tr>
    <td>Goal:</td>
    <td>Allow a claimant to edit an expense item</td>
  </tr>
  <tr>
    <td>Trigger:</td>
    <td>Claimant clicks on the add button</td>
  </tr>
  <tr>
    <td>Precondition:</td>
    <td>Claimant is on the view expense page, and claim may be edited</td>
  </tr>
  <tr>
    <td>Postcondition:</td>
    <td>The current claim will be updated</td>
  </tr>
  <tr>
    <td>Basic Flow:</td>
    <td>The system prompts the user with all of the data entries for an expense, including the date the expense was incurred, a category, a textual description, amount spent, unit of currency, and the option to flag the expense as being incomplete.
The system fills out all inputs that have already been entered
The user inputs the data that they have available.
The system rejects all invalid inputs. Currency is one of CAD, USD, EUR, GBP, CHF, JPY, or CNY. Category is one of airfare, ground transport, vehicle rental, private automobile, fuel, parking, registration, accommodation, meal, or supplies.
The user hits save</td>
  </tr>
  <tr>
    <td>Exception flow:</td>
    <td>3a. The user presses discard, causing all changes to be discarded</td>
  </tr>
</table>


# Use Case SOMETHING (US 4.07.01)

<table>
  <tr>
    <td>Name:</td>
    <td>Deleting Expense Item</td>
  </tr>
  <tr>
    <td>Actors:</td>
    <td>Claimant</td>
  </tr>
  <tr>
    <td>Goal:</td>
    <td>Allow a claimant to delete an expense item</td>
  </tr>
  <tr>
    <td>Trigger:</td>
    <td>Claimant clicks on the delete button</td>
  </tr>
  <tr>
    <td>Precondition:</td>
    <td>Claimant is on the expense list page for a claim, and the claim may be edited</td>
  </tr>
  <tr>
    <td>Postcondition:</td>
    <td>The current expense will be permanently removed, and all data related to it will be deleted</td>
  </tr>
  <tr>
    <td>Basic Flow:</td>
    <td>System will prompt the user to confirm that they want to delete the item.
User enters yes</td>
  </tr>
  <tr>
    <td>Exception flow:</td>
    <td>2a. The user presses discard instead of save, causing the use case to be aborted, and no expense item is created</td>
  </tr>
</table>


# Use Case ? (US 05.01.01, 08.04.01)

<table>
  <tr>
    <td>Name:</td>
    <td>List Expenses</td>
  </tr>
  <tr>
    <td>Actors:</td>
    <td>Claimant, Approver</td>
  </tr>
  <tr>
    <td>Goal:</td>
    <td>Display all expenses recorded by the user for a particular claim in order of entry</td>
  </tr>
  <tr>
    <td>Trigger:</td>
    <td>User presses the display expenses button</td>
  </tr>
  <tr>
    <td>Precondition:</td>
    <td>User is currently viewing a claim details screen</td>
  </tr>
  <tr>
    <td>Postcondition:</td>
    <td>User is directed to a list of all expenses recorded for the claim thus far, listed in order of entry. A description, category, date incurred, cost, unit of currency, availability of photographic receipt, and completeness indicator is displayed for each listed expense. </td>
  </tr>
  <tr>
    <td>Basic Flow:</td>
    <td>User presses the display expenses button
User is directed to an expense list</td>
  </tr>
</table>


# Use Case ? (US 07.01.01, US 07.02.01)

<table>
  <tr>
    <td>Name:</td>
    <td>Submit Claim</td>
  </tr>
  <tr>
    <td>Actors:</td>
    <td>Claimant</td>
  </tr>
  <tr>
    <td>Goal:</td>
    <td>Claimant submits a claim.</td>
  </tr>
  <tr>
    <td>Trigger:</td>
    <td>Claimant presses the submit claim button.</td>
  </tr>
  <tr>
    <td>Precondition:</td>
    <td>Claim must be created by the claimant, user must be viewing a claim and the claim must be in an editable state.</td>
  </tr>
  <tr>
    <td>Postcondition:</td>
    <td>Claim is submitted, changing the claim status to ‘submitted’ and the claimant is not permitted any further changes to the claim information except for modification of the claim tag information. </td>
  </tr>
  <tr>
    <td>Basic Flow:</td>
    <td>Claimant presses the submit claim button.
Claimant is prompted to confirm the claim submission.
Claimant presses the confirmation button.
Claim is submitted.
Claimant can no longer change the information in the claim but can modify its tag information.</td>
  </tr>
  <tr>
    <td>Alternate Flow: </td>
    <td>3.a     Claimant presses the confirmation button but there are claim detail fields that are empty and/or incomplete expense items in the claim.
4.a     Claimant is informed that all there are empty claim detail fields and/or incomplete expense items in the claim and that all detail fields must be filled and expenses completed before the claim can be submitted. Claim is not submitted.
3b.    Claimant presses the decline claim submission button.
4b.    Claim is not submitted. </td>
  </tr>
</table>


# Use Case ? (US 07.03.01)

<table>
  <tr>
    <td>Name:</td>
    <td>Claim Returned</td>
  </tr>
  <tr>
    <td>Actors:</td>
    <td>Claimant</td>
  </tr>
  <tr>
    <td>Goal:</td>
    <td>Claimant can change the claim information for a claim that has not been approved and returned to the claimant. The returned claim is denoted by the status of ‘returned’.</td>
  </tr>
  <tr>
    <td>Trigger:</td>
    <td>A claimant submitted claim is not approved and returned to the claimant.</td>
  </tr>
  <tr>
    <td>Precondition:</td>
    <td>Claim must be created by the claimant, and the claimant submitted the claim.</td>
  </tr>
  <tr>
    <td>Postcondition:</td>
    <td>Claim is not approved and returned to the claimant. The returned claim is denoted by the status of ‘returned’. The claimant is permitted to change the information of the returned claim.</td>
  </tr>
  <tr>
    <td>Basic Flow:</td>
    <td>Claimant submits a claim.
The claim is not approved and returned to the claimant.
The returned claim is denoted by the status of ‘returned’.
The user is permitted to change the information of the returned claim.</td>
  </tr>
</table>


# Use Case ? (US 07.04.01)

<table>
  <tr>
    <td>Name:</td>
    <td>Claim Approved</td>
  </tr>
  <tr>
    <td>Actors:</td>
    <td>Claimant</td>
  </tr>
  <tr>
    <td>Goal:</td>
    <td>A claimant submitted claim is approved and returned to the claimant. The returned claim is denoted by the status of ‘approved’. The claimant is not permitted any further changes to the approved claim except for modification of the claim tag information.</td>
  </tr>
  <tr>
    <td>Trigger:</td>
    <td>A claimant submitted claim is approved and returned to the claimant.</td>
  </tr>
  <tr>
    <td>Precondition:</td>
    <td>Claim must be created by the claimant, and the claimant submitted the claim.</td>
  </tr>
  <tr>
    <td>Postcondition:</td>
    <td>Claim is approved and returned to the claimant. The returned claim is denoted by the status of ‘approved’. The claimant is not permitted any further changes to the claim information except for modification of the claim tag information.</td>
  </tr>
  <tr>
    <td>Basic Flow:</td>
    <td>Claimant submits a claim.
The claim is approved and returned to the claimant.
The returned claim is denoted by the status of ‘approved’.
Other than modifying the tag information of the approved claim, the claimant is not permitted any further changes to the claim.</td>
  </tr>
</table>


# Use Case ? (US 07.05.01)

<table>
  <tr>
    <td>Name:</td>
    <td>Claim Comments</td>
  </tr>
  <tr>
    <td>Actors:</td>
    <td>Claimant</td>
  </tr>
  <tr>
    <td>Goal:</td>
    <td>Claimant can see the name of the approver and any comments the approver may have made on a ‘returned’ or ‘approved’ claim.  </td>
  </tr>
  <tr>
    <td>Trigger:</td>
    <td>A claimant submitted claim is returned to the claimer as either ‘returned’ or ‘approved’.</td>
  </tr>
  <tr>
    <td>Precondition:</td>
    <td>A claimant submitted claim has been returned to the claimant. The claimant is viewing the claim details screen for the returned claim.</td>
  </tr>
  <tr>
    <td>Postcondition:</td>
    <td>The claimant is allowed to see any comments an approver may have made for the returned claim and can see the approver’s name.</td>
  </tr>
  <tr>
    <td>Basic Flow:</td>
    <td>A claimant submitted claim has been returned to the claimant as either ‘returned’ or ‘approved’.
Claimant presses the returned claim.
Claimant is directed to the claim details screen of the returned claim.
Claimant can see any comments an approver has made for the returned claim and can see the approver’s name.</td>
  </tr>
</table>


# Use Case ? (US 08.01.01-08.03.01)

<table>
  <tr>
    <td>Name:</td>
    <td>List of Submitted Claims</td>
  </tr>
  <tr>
    <td>Actors:</td>
    <td>Approver</td>
  </tr>
  <tr>
    <td>Goal:</td>
    <td>Display all submitted claims to the approver</td>
  </tr>
  <tr>
    <td>Trigger:</td>
    <td>Approver opens the app, returns from viewing a claim, or swiped </td>
  </tr>
  <tr>
    <td>Precondition:</td>
    <td>None</td>
  </tr>
  <tr>
    <td>Postcondition:</td>
    <td>None </td>
  </tr>
  <tr>
    <td>Basic Flow:</td>
    <td>App opens and displays all of the claims submitted by individuals other than the approver
The claims are sorted by increasing start date.
All of the information related to the claim is displayed</td>
  </tr>
</table>


# Use Case ? (US 08.06.01)

<table>
  <tr>
    <td>Name:</td>
    <td>Approver Adds Comment</td>
  </tr>
  <tr>
    <td>Actors:</td>
    <td>Approver</td>
  </tr>
  <tr>
    <td>Goal:</td>
    <td>Allow approver to leave a comment</td>
  </tr>
  <tr>
    <td>Trigger:</td>
    <td>Approver hits the return or approve button. </td>
  </tr>
  <tr>
    <td>Precondition:</td>
    <td>Approver is in the view claim screen</td>
  </tr>
  <tr>
    <td>Postcondition:</td>
    <td>Approver adds a comment to the claim</td>
  </tr>
  <tr>
    <td>Basic Flow:</td>
    <td>System asks approver to enter a comment
Approver enters comment
Approver presses the confirm button
System adds comment to claim
</td>
  </tr>
  <tr>
    <td>Exception Flow:</td>
    <td>2-3a. Approver presses the cancel button</td>
  </tr>
</table>


# Use Case ? (US 08.07.01)

<table>
  <tr>
    <td>Name:</td>
    <td>Approver Returns Claim</td>
  </tr>
  <tr>
    <td>Actors:</td>
    <td>Approver</td>
  </tr>
  <tr>
    <td>Goal:</td>
    <td>Allow approver to return a claim</td>
  </tr>
  <tr>
    <td>Trigger:</td>
    <td>Approver hits the return</td>
  </tr>
  <tr>
    <td>Precondition:</td>
    <td>Approver is in the view claim screen</td>
  </tr>
  <tr>
    <td>Postcondition:</td>
    <td>Claims status is now returned. Approver is in the view claims screen</td>
  </tr>
  <tr>
    <td>Basic Flow:</td>
    <td>System asks approver to enters an optional comment
Approver enters a comment if they have one
Approver presses the confirm button
System adds comment to claim
</td>
  </tr>
  <tr>
    <td>Exception Flow:</td>
    <td>2-3a. Approver presses the cancel button</td>
  </tr>
</table>


# Use Case ? (US 08.08.01)

<table>
  <tr>
    <td>Name:</td>
    <td>Approver Approves Claim</td>
  </tr>
  <tr>
    <td>Actors:</td>
    <td>Approver</td>
  </tr>
  <tr>
    <td>Goal:</td>
    <td>Allow approver to approve a claim</td>
  </tr>
  <tr>
    <td>Trigger:</td>
    <td>Approver hits the approve button</td>
  </tr>
  <tr>
    <td>Precondition:</td>
    <td>Approver is in the view claim screen</td>
  </tr>
  <tr>
    <td>Postcondition:</td>
    <td>Claims status is now approved. Approver is in the view claims screen</td>
  </tr>
  <tr>
    <td>Basic Flow:</td>
    <td>System asks approver to enters an optional comment
Approver enters a comment if they have one
Approver presses the confirm button
System adds comment to claim
</td>
  </tr>
  <tr>
    <td>Exception Flow:</td>
    <td>2-3a. Approver presses the cancel button</td>
  </tr>
</table>

