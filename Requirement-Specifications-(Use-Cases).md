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
    <td>
1. User presses the application’s icon in the app directory  
2. User is prompted to enter their name   
3. User presses the sign-in button   
4. User is directed to the claims list screen</td>
  </tr>
  <tr>
    <td>Alternate Flow: </td>
    <td>
2.a  User does not enter a name
3.a  User presses the sign-in button
4.a  User is not directed to the claims list screen and remains on the sign-in screen</td>
  </tr>
</table>


# Use Case 2 (US 01.01.01, US 01.02.01, US 01.06.01)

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
    <td>
1. Input fields for claim details
2. User fills in their start date of travel, end date of travel, destinations and reasons for destinations
3.User presses save</td>
  </tr>
  <tr>
    <td>Alternate flow:</td>
    <td>2.b     User is informed of invalid input upon entry
3.b     User input invalid data, redirected back to 1
1-3.a  User cancels request. Use case ends</td>
  </tr>
</table>


# Use Case 3 (US 01.03.01)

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
    <td>
1. User presses a claim from the list
2. Claim is displayed
3. User reviews and exits by hitting back once finished reviewing</td>
  </tr>
</table>


# Use Case 4 (US 01.04.01, US 01.06.01)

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
    <td>
1. App displays an edit claim screen
2. User applies edits to fields
3. User presses save</td>
  </tr>
  <tr>
    <td>Alternate Flow: </td>
    <td>2.b     User is informed of invalid input upon entry
3.b     User input invalid data, redirected back to 1
1-3.a  User cancels request. Use case ends</td>
  </tr>
</table>


# Use Case 5 (US 01.05.01, US 01.06.01)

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
    <td> Claim must be created by the claimant, user must be viewing claim and claim must be in an editable state</td>
  </tr>
  <tr>
    <td>Postcondition:</td>
    <td>Claim is deleted </td>
  </tr>
  <tr>
    <td>Basic Flow:</td>
    <td>
1. User is prompted to delete
2. User presses accept
3. Claim is deleted
4. User is redirected to the list of claims</td>
  </tr>
  <tr>
    <td>Alternate Flow: </td>
    <td>2.a     User cancels delete, use case ends</td>
  </tr>
</table>


# Use Case 6 (US 02.01.01, US 02.01.01)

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
    <td>/Postcondition:</td>
    <td>None</td>
  </tr>
  <tr>
    <td>Basic Flow:</td>
    <td>
1. App opens and displays all of the claims created by the claimant
2. The claims are sorted by decreasing start date.
3. All of the information related to the claim is displayed
4. User scrolls</td>
  </tr>
</table>


# Use Case 7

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
    <td>
1. The system presents two tabs, one for approver and one for claimant.
2. The user slides their screen to select the tab they want
3. The system shows options corresponding to the users current role currently</td>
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
    <td>
1. User is given a text input
2. User types the name of the tag(s) or selects from the list
3. User saves</td>
  </tr>
  <tr>
    <td>Alternate Flow:</td>
    <td>2.a     TODO</td>
  </tr>
</table>


# Use Case 9 (US 04.01.01, US 04.02.01, US 04.03.01, US 04.08.01)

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
    <td>
1. App displays input field for date, category (one of the finite list), currency (also small list), description and amount.
2. User inputs fields
3. User presses save
</td>
  </tr>
  <tr>
    <td>Alternate Flow</td>
    <td>1-3.a     User aborts process use case ends</td>
  </tr>
</table>


# Use Case 10 (US 03.03.01)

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
    <td>
1. Keyboard appears
2. User starts typing filter
3. Clicks autocompleted filter
4. Repeats until finished
5. User presses done
6. Go back to filter button to remove by pressing backspace or the x</td>
  </tr>
</table>


# Use Case 11 (US 03.02.01)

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
    <td>
1. User is presented with list of tags
2. User can press the plus button to create a new tag by simply typing in the tag name
3. Tag is listed
4. User pressed the dots to edit the tag
5. Dialog appears
6. User edits name
7. Dialog disappears
8. User presses dots again to delete
9. Tag is deleted</td>
  </tr>
  <tr>
    <td>Exception Flow:</td>
    <td>4.a, 6.a     User aborts and dialog disappears</td>
  </tr>
</table>


# Use Case 12 (US 06.01.01, US 06.04.01)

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
    <td>
1. User is presented with camera app
2. User takes picture
3. User is redirected back to our app</td>
  </tr>
  <tr>
    <td>Exception Flow:</td>
    <td>3.a     Picture is over 65536 bytes. Use case ends</td>
  </tr>
</table>


# Use Case 13 (US 06.01.01, US 06.04.01)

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
    <td>1. User presses delete button from edit expense view</td>
  </tr>
</table>


# Use Case 14 (US 09.01.01)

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
    <td>1. User is toasted that they are not connected to the internet so the claim is saved locally
When the user reconnects the data is pushed to the server and the user is toasted again</td>
  </tr>
</table>


# Use Case 15 (US 4.01.01-4.04.01)

<table>
  <tr>
    <td>Name:</td>
    <td>Creating Expense Item</td>
  </tr>
  <tr>
    <td>Actors:</td>
    <td>Claimant</td>
  </tr>
  <tr>
    <td>Goal:</td>
    <td>Allow a claimant to add an expense item</td>
  </tr>
  <tr>
    <td>Trigger:</td>
    <td>Claimant clicks on the add button</td>
  </tr>
  <tr>
    <td>Precondition:</td>
    <td>Claimant is on the expense list page for a claim, and claim may be edited</td>
  </tr>
  <tr>
    <td>Postcondition:</td>
    <td>The current claim will have a new expense item added</td>
  </tr>
  <tr>
    <td>Basic Flow:</td>
    <td>1. The system prompts the user with all of the data entries for an expense, including the date the expense was incurred, a category, a textual description, amount spent, unit of currency, and the option to flag the expense as being incomplete.
2. The user inputs the data that they have available.
3. The system rejects all invalid inputs. Currency is one of CAD, USD, EUR, GBP, CHF, JPY, or CNY. Category is one of airfare, ground transport, vehicle rental, private automobile, fuel, parking, registration, accommodation, meal, or supplies.
4. The user hits save</td>
  </tr>
  <tr>
    <td>Exception flow:</td>
    <td>2a. The user presses discard instead of save, causing the use case to be aborted, and no expense item is created</td>
  </tr>
</table>


# Use Case 16 (US 04.05.01, US 06.02.01, 08.05.01)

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
    <td>1. User clicks on a claim on the list
2. System displays all of the information related to that claim including a picture of the receipt
3. System displays any options that that user has.</td>
  </tr>
</table>


# Use Case 17 (US 4.06.01)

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
    <td>1. The system prompts the user with all of the data entries for an expense, including the date the expense was incurred, a category, a textual description, amount spent, unit of currency, and the option to flag the expense as being incomplete.
2. The system fills out all inputs that have already been entered
3. The user inputs the data that they have available.
4. The system rejects all invalid inputs. Currency is one of CAD, USD, EUR, GBP, CHF, JPY, or CNY. Category is one of airfare, ground transport, vehicle rental, private automobile, fuel, parking, registration, accommodation, meal, or supplies.
5. The user hits save</td>
  </tr>
  <tr>
    <td>Exception flow:</td>
    <td>3a. The user presses discard, causing all changes to be discarded</td>
  </tr>
</table>


# Use Case 18 (US 4.07.01)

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
    <td>1. System will prompt the user to confirm that they want to delete the item.
2. User enters yes</td>
  </tr>
  <tr>
    <td>Exception flow:</td>
    <td>2a. The user presses discard instead of save, causing the use case to be aborted, and no expense item is created</td>
  </tr>
</table>


# Use Case 19 (US 05.01.01, 08.04.01)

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
    <td>
1. User presses the display expenses button
2. User is directed to an expense list</td>
  </tr>
</table>


# Use Case 20 (US 07.01.01, US 07.02.01)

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
    <td>
1. Claimant presses the submit claim button.
2. Claimant is prompted to confirm the claim submission.
3. Claimant presses the confirmation button.
4. Claim is submitted.
5. Claimant can no longer change the information in the claim but can modify its tag information.</td>
  </tr>
  <tr>
    <td>Alternate Flow: </td>
    <td>3.a     Claimant presses the confirmation button but there are claim detail fields that are empty and/or incomplete expense items in the claim.
4.a     Claimant is informed that all there are empty claim detail fields and/or incomplete expense items in the claim and that all detail fields must be filled and expenses completed before the claim can be submitted. Claim is not submitted.
3b.    Claimant presses the decline claim submission button.
4b.    Claim is not submitted. </td>
  </tr>
</table>


# Use Case 21 (US 07.03.01)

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
    <td>
1. Claimant submits a claim.
2. The claim is not approved and returned to the claimant.
3. The returned claim is denoted by the status of ‘returned’.
4. The user is permitted to change the information of the returned claim.</td>
  </tr>
</table>


# Use Case 22 (US 07.04.01)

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
    <td>
1. Claimant submits a claim.
2. The claim is approved and returned to the claimant.
3. The returned claim is denoted by the status of ‘approved’.
4. Other than modifying the tag information of the approved claim, the claimant is not permitted any further changes to the claim.</td>
  </tr>
</table>


# Use Case 23 (US 07.05.01)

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
    <td>
1. A claimant submitted claim has been returned to the claimant as either ‘returned’ or ‘approved’.
2. Claimant presses the returned claim.
3. Claimant is directed to the claim details screen of the returned claim.
4. Claimant can see any comments an approver has made for the returned claim and can see the approver’s name.</td>
  </tr>
</table>


# Use Case 24 (US 08.01.01-08.03.01)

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
    <td>
1. App opens and displays all of the claims submitted by individuals other than the approver
2. The claims are sorted by increasing start date.
3. All of the information related to the claim is displayed</td>
  </tr>
</table>


# Use Case 25 (US 08.06.01)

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
    <td>
1. System asks approver to enter a comment
2. Approver enters comment
3. Approver presses the confirm button
4. System adds comment to claim
</td>
  </tr>
  <tr>
    <td>Exception Flow:</td>
    <td>2-3a. Approver presses the cancel button</td>
  </tr>
</table>


# Use Case 26 (US 08.07.01)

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
    <td>
1. System asks approver to enters an optional comment
2. Approver enters a comment if they have one
3. Approver presses the confirm button
4. System adds comment to claim
</td>
  </tr>
  <tr>
    <td>Exception Flow:</td>
    <td>2-3a. Approver presses the cancel button</td>
  </tr>
</table>


# Use Case 27 (US 08.08.01)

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
    <td>
1. System asks approver to enters an optional comment
2. Approver enters a comment if they have one
3. Approver presses the confirm button
4. System adds comment to claim
</td>
  </tr>
  <tr>
    <td>Exception Flow:</td>
    <td>2-3a. Approver presses the cancel button</td>
  </tr>
</table>





**UC 1) (User story 1.01.01-1.02.01)**  
Use case name: Claim Initialization  
Participating actors: Claimant  
Goal: To initialize the details of a claim appropriately with name, start and end date, destinations of travel, and reason for travel. These details will be saved.   
Trigger: Claimant clicks on ‘add claim’ action button  
Precondition: Claimant knows travel details  
Postcondition: On success, the travel details are saved and claimant is taken to claim summary display.   
**Basic Flow:**   
1. System prompts user to enter the claim details.  
2. User enters details.  
3. System ensures proper inputs.  
4. User hits add claim  

**UC 2) (User story 1.03.01)**  
Use case name: Claim Review  
Participating actors: Claimant  
Goal: To review details of any claim from the claims summary list.  
Trigger: Claimant clicks on an available claim on the claims summary list.  
Precondition: Claimant must be on the Claim List view page, signed in as a user, and have created at least one claim.  
Postcondition: On success, the claimant is taken to an individual claim details page  
**Basic Flow:**  

**UC 3) (User story )**  
Use case name: Claim Edit  
Participating actors:  
Goal:  
Trigger:  
Precondition:  
Postcondition:  
**Basic Flow:**  

**UC 4) (User story 1.05.01)**  
Use case name: Claim Delete  
Participating actors: Claimant  
Goal: Be able to delete an expense claim  
Trigger: Press delete button  
Precondition: Claimant wants to delete expense claim, and they may also edit the claim  
Postcondition: The deleted claim is no longer listed, and all of its expense items are removed  
**Basic Flow:**  
1. System asks to confirm that the user wants to delete the claim  
2. User enters yes  
3. System permanently deletes the claim, and its expense items  

**UC 5) (User story 1.06.01)**  
Use case name: Data Persistence  
Participating actors: Claimant  
Goal: To save any changes to claims and expenses that the claimant makes.  
Trigger: Claimant clicks on the save button  
Precondition: Whenever the claimant edits a claim or an expense  
Postcondition: Change(s) that claimant makes to a claim or expense is saved and shown on the claim or expense detail page.  
**Basic Flow:**  
1. Claimant changes something/deletes something within the claim  
2. System saves data  

**UC 6) (User story 2.01.01-2.02.01)**  
Use case name: Claim Listings  
Participating actors: Claimant
Goal: Properly list all of the expense claims by starting date  
Trigger: Claimant has navigated to the list claims page  
Precondition: Claimant wants to see a list of claims  
Postcondition: Claims are displayed along with their start date, destinations of travel, status, tags, and total currency amounts. They will be sorted by descending start date (most recent to oldest)  
**Basic Flow:**  
1. User navigates to the list claims page  
2. System displays the claims, sorted by start date  

**UC 7) (User story 3.01.01)**  
Use case name: Tagging a Claim  
Participating actors: Claimant  
Goal: Claimant can add any number of tags to a claim within the claim edit page  
Trigger: Claimant clicks on an Add tags button  
Precondition: Claimant is currently inside a claim editor and knows what they want to tag to the claim  
Postcondition: Tag will be shown in claim details page and inserted into that claims list of tags. If it is a new tag it is added to users list of tags.   
**Basic Flow:**  
1. User navigates to the claim details page. 
2. System displays the details of the selected claim  
3. User chooses to add a tag  
4. System gives user the option to choose an existing tag or to type in a new tag  
5. User chooses the tag  
6. System saves the details and returns user to the claim details page  

**UC 8) (User story 3.02.01)**  
Use case name: Manage Tags  
Participating actors: Claimant  
Goal: To display a list of all available tags for the claimant and allow the claimant to add, rename, or delete a tag.   
Trigger: Claimant clicks on the Manage Tags button on the list claims page and is taken to a list tags page.  
Precondition: Claimant is on the list claims page and wants to modify a tag that one or more claims are tagged under.  
Postcondition: Added tag names show up in the list tags page, names of tags that have been renamed are displayed on the list tags page, and tags that have been removed no longer appear on the list tags page. Changes to the tags are represented in individual claim details pages as well.  
**Basic Flow:**  
1. Claimant navigates to list claims page  
2. Claimant clicks on manage tags button  
3. Claimant is taken to list tags page  
4. System displays all available tags in a list  
5. Claimant clicks on the add tag button to access a prompt to type in and make a new tag  
6. Claimant clicks on edit button next to a tag to access a prompt to edit the tag  
7. Claimant clicks on delete button next to a tag to access a prompt to permanently delete the tag  

**UC 9) (User story 3.03.01)**  
Use case name: Filter Claim List  
Participating actors: Claimant  
Goal: To allow the claimant to filter his list of claims based on the alphanumeric tags he has added to them.  
Trigger: Claimant selects one or more claims from the filters’ tag selection bar  
Precondition: Claimant is on claim list page and knows which tags they want to filter the claims by. Claimants should have tagged a claim  
Postcondition: Claim List no longer shows all claims but instead shows all claims that contain the selected tags.  
**Basic Flow:**  
1. User Navigates to Claim List page  
2. System displays all claims (empty filter)  
3. User selects the filter option  
4. system prompts user with potential tags to filter from  
5. User selects all tags they wish to filter by  
6. System returns user to Claim List page and displays all claims with the chosen tags.  

**UC 10) (User story 4.01.01-4.03.01)**  
Use case name: Expense Item Initialization  
Participating actors: Claimant  
Goal: To initialize the details of an expense item appropriately with date, category, textual description, amount spent, and unit of currency  
Trigger: Claimant clicks on ‘add expense’ button  
Precondition: Claimant knows expense details. Does not need to know all values  
Postcondition: On success, the expense details are saved and claimant is taken to expense summary display.   
**Basic Flow:**  
1. System prompts user to enter the expense item details.  
2. User enters details.  
3. System ensures proper inputs. Currency is one of CAD, USD, EUR, GBP, CHF, JPY, or CNY. Category is one of airfare, ground transport, vehicle rental, private automobile, fuel, parking, registration, accommodation, meal, or supplies.  
4. User hits add expense button  

**UC 11) (User story 4.04.01)**  
Use case name: Expense Item Flag  
Participating actors: Claimant  
Goal: To be able to flag a claim as incomplete, even if all item fields have values  
Trigger: Claimant presses flag button on expense item  
Precondition: Claimant is able to edit the expense item, and plans on adding more detail  
Postcondition: The expense item is flagged as being incomplete, which will be shown when expense item is listed  
**Basic Flow:**  

**UC XXXX) (User story 4.05.01)**  
Use case name: Expense Review  
Participating actors: Claimant  
Goal: To review details of any expense.  
Trigger: Claimant clicks on an expense on the claims expense list.  
Precondition: Claimant must be on the Claim Expense List view page, signed in as a user, have created a claim, and have create an expense  
Postcondition: On success, the claimant is taken to an expense details page, which lists all of the details of a claim, including date, category, textual description, amount spent, unit of currency, whether there is a photographic receipt, and incompleteness status.  
**Basic Flow:**  

**UC XXXX) (User story 4.06.01)**  
Use case name: Claim Edit  
Participating actors: Claimant  
Goal:  
Trigger:  
Precondition:  
Postcondition:  
**Basic Flow:**  

**UC XXXX) (User story 4.07.01)**  
Use case name: Expense Delete  
Participating actors: Claimant  
Goal: Be able to delete an expense claim  
Trigger: Press delete button  
Precondition: Claimant wants to delete the expense, and they may also edit the expense  
Postcondition: The deleted claim is no longer listed, and any associated receipt  
**Basic Flow:**  
1. System asks to confirm that the user wants to delete the expense  
2. User enters yes  
3. System permanently deletes the expense, and any associated receipt  

**UC XXXX) (User story 5.01.01)**  
Use case name: Expense Item Listings  
Participating actors: Claimant  
Goal: Properly list all of the expense items by order of entry  
Trigger: Claimant has navigated to the list expense page for a specific expense claim  
Precondition: Claimant wants to see a list of expense items  
Postcondition: Items are displayed with their date, category, textual description, amount spent, unit of currency, whether there is a photographic receipt, and incompleteness indicator.  
**Basic Flow:**  
1. User navigates to the list claims page  
2. System displays the claims, sorted by order of entry  

**UC XX#) (User story 6.01.01-6.04.01)**  
Use case name: Attaching Receipts  
Participating actors: claimant, sysadmin  
Goal: manage the photo the claimant wants attached to an expense item. Sysadmin shrinks the file to the appropriate size (65536 bytes).  
Trigger:  clicks photo icon button  
Precondition: The claimant must be on the edit page for an expense item which has a receipt the claimant wishes to be attached to the expense.  
Postcondition: Depending on the claimants decision the expense will either have a new photo appended to it,or no photo at all (may have deleted the existing one or canceled the photo). Claimant’s photo is compressed to the appropriate size by the system.  
**Basic Flow:**  


**UC XX) (User Story 7.01-7.02)**  
Use case name: Claim Submission  
Participating actors: Claimant  
Goal: Claimant submits a claim, officially changing the status of the claim to submitted. Claimant is warned with a caution pop up if certain fields in the claim details are not filled in.  
Trigger: Claimant clicks on the Submit Claim button  
Precondition: Claimant is on a claim detail page and wishes to submit a claim that they think is complete and ready for submission.   
Postcondition: On success, the claim is sent/submitted to the approver’s database. The status of the claim is formally changed to Submitted and the claimant is not allowed to affect any more changes to it. If there are any fields left empty in the claim details or expense details of the claim, a cautionary text box that suggests that some claim or expense details have been left blank appears.  
**Basic Flow:**  

**UC XXXX) (User story 7.03.01)**  
Use case name: Claim Not Approved  
Participating actors: Claimant  
Goal: Allow Claimant to respond to returned claims  
Trigger: Claim is returned by approver
Precondition: Claimant earlier submitted claim, which was then returned by the approver.  
Postcondition: Claimant can edit the claim, and the claims status is now returned  
**Basic Flow:**  


**UC XXXX) (User story 7.04.01)**  
Use case name: Claim Approved  
Participating actors: Claimant  
Goal: Allow Claimant to know claim was approved  
Trigger: Claim is approved by approver  
Precondition: Claimant earlier submitted claim, which was then returned by the approver.  
Postcondition: Claimant is still unable to edit the claim, and the claims status is now approved  
**Basic Flow:**  

**UC XXXX) (User story 7.05.01)**  
Use case name: Claim Approver Comments  
Participating actors: Claimant  
Goal: Allow Claimant to view the most recent approvers name, and any comments they had, once a claim is returned or approved  
Trigger: Claimant is viewing Claim information  
Precondition: Approver has approved or returned the claim  
Postcondition: Claimant can view approvers name and comments  
**Basic Flow:**  

**UC ??) (User story 8.01.01-8.03.01)**  
Use case name: List of Submitted Claims  
Participating actors: Approver  
Goal: Display list of submitted claims to the approver.  
Trigger: Approver logging in.  
Precondition: User must be signed in as an approver  
Postcondition: Approver should have a list of claims correctly ordered by the system which they can view.  
**Basic Flow:**  

**UC XXXX) (User story 8.04.01)**  
Use case name: Expenses List for Submitted Claim  
Participating actors: Approver  
Goal: Display list of all expense items for a claim by order of entry.  
Trigger: Approver selects a submitted claim to look at  
Precondition: User must be signed in as an approver  
Postcondition: Approver should have a list of expense items correctly ordered by the system. Each expense item should display its date, category, textual description, amount spent, unit of currency, and whether it has a photographic receipt  
**Basic Flow:**  

**UC XXXX) (User story 8.05.01)**  
Use case name: Display receipt for expense item  
Participating actors: Approver  
Goal: Display the receipt for an expense item, if it has one  
Trigger: Approver selects the expense item  
Precondition: The item must have an attached photographic receipt  
Postcondition: System should display the photographic receipt attached to the expense item  
**Basic Flow:**  

**UC XXXX) (User story 8.06.01)**  
Use case name: Add comment to Claim  
Participating actors: Approver  
Goal: Add a comment to a claim  
Trigger: Approver presses the add comment button  
Precondition: The approver must be viewing the information for a submitted expense claim  
Postcondition: The System will save the comment with the claim  
**Basic Flow:**  
System prompts the user for the comment  
Approver enters the comment  


**UC XXXX) (User story 8.07.01-8.08.01)**  
Use case name: Approver Evaluated Claim?  
Participating actors: Approver  
Goal: Allow the approver to pass judgement on the expense claim  
Trigger: Approver clicks the claim status decided button.  
Precondition: The approver is viewing a submitted expense claim  
Postcondition: The claims status is now either approved or returned, depending on what the approver decided  
**Basic Flow:**  
System asks approver if the claim was returned or approved  
Approver selects/enters returned or approved  

