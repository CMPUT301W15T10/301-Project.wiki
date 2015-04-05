# Use Case 1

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
       
       1. User presses the application’s icon in the app directory  <br>
       2. User is prompted to enter their name <br>
       3. User presses the sign-in button <br>
       4. User is directed to the claims list screen   
        
     </td>
  </tr>
  <tr>
    <td>Alternate Flow: </td>
    <td>
        2.a  User does not enter a name <br>
        3.a  User presses the sign-in button<br>
        4.a  User is not directed to the claims list screen and remains on the sign-in screen
    </td>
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
       1. User fills out the input fields for claim details<br>
       2. User fills in their start date of travel, end date of travel, destinations and reasons for destinations<br>
       3. User presses save
    </td>
  </tr>
  <tr>
    <td>Alternate flow:</td>
    <td>
        2.b User is informed of invalid input upon entry<br>
        3.b User input invalid data, redirected back to 1<br>
        1-3.a User cancels request. Use case ends
    </td>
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
    <td>One or more claims have been created by the user. These claims are therefore available for review by the user.</td>
  </tr>
  <tr>
    <td>Postcondition:</td>
    <td>None</td>
  </tr>
  <tr>
    <td>Basic Flow:</td>
    <td>
       1. User presses a claim from the list<br>
       2. Claim is displayed<br>
       3. User reviews and exits by hitting back once finished reviewing
    </td>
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
       1. App displays an edit claim screen<br>
       2. User applies edits to fields<br>
       3. User presses save
    </td>
  </tr>
  <tr>
    <td>Alternate Flow: </td>
    <td>
        2.b User is informed of invalid input upon entry<br>
        3.b User input invalid data, redirected back to 1<br>
        1-3.a User cancels request. Use case ends
    </td>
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
        1. User is prompted to delete<br>
        2. User presses accept<br>
        3. Claim is deleted<br>
        4. User is redirected to the list of claims
    </td>
  </tr>
  <tr>
    <td>Alternate Flow: </td>
    <td>2.a     User cancels delete, use case ends</td>
  </tr>
</table>


# Use Case 6 (US 02.01.01, US 02.02.01)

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
1. App opens and displays all of the claims created by the claimant<br>
2. The claims are sorted by decreasing start date.<br>
3. All of the information related to the claim is displayed<br>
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
1. The system presents two tabs, one for approver and one for claimant.<br>
2. The user slides their screen to select the tab they want<br>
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
1. User is given a text input<br>
2. User types the name of the tag(s) or selects from the list<br>
3. User saves</td>
  </tr>
  <tr>
    <td>Alternate Flow:</td>
    <td>2.a User aborts process</td>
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
1. App displays input field for date, category (one of the finite list), currency (also small list), description and amount.<br>
2. User inputs fields<br>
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
1. Keyboard appears<br>
2. User starts typing filter<br>
3. Clicks auto completed filter<br>
4. Repeats until finished<br>
5. User presses done<br>
6. Go back to filter button to remove by pressing backspace or the x</td>
  </tr>
</table>


# Use Case 11 (US 03.02.01)

<table>
  <tr>
    <td>Name:</td>
    <td>Create tag</td>
  </tr>
  <tr>
    <td>Actors:</td>
    <td>Claimant</td>
  </tr>
  <tr>
    <td>Goal:</td>
    <td>Add new tags</td>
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
    <td>New tags are added</td>
  </tr>
  <tr>
    <td>Basic Flow:</td>
    <td>
1. User is presented with list of tags<br>
2. User presses the plus button <br>
3. User types in the tag name<br>
4. User presses accept<br>
  </tr>
  <tr>
    <td>Exception Flow:</td>
    <td>3.a     User aborts and dialog disappears</td>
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
1. User is presented with camera app<br>
2. User takes picture<br>
3. User is redirected back to our app</td>
  </tr>
  <tr>
    <td>Exception Flow:</td>
    <td>3.a     Picture is over 65536 bytes. Use case ends</td>
  </tr>
</table>


# Use Case 13 (US 06.03.01)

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
    <td>1. The system prompts the user with all of the data entries for an expense, including the date the expense was incurred, a category, a textual description, amount spent, unit of currency, and the option to flag the expense as being incomplete.<br>
2. The user inputs the data that they have available.<br>
3. The system rejects all invalid inputs. Currency is one of CAD, USD, EUR, GBP, CHF, JPY, or CNY. Category is one of airfare, ground transport, vehicle rental, private automobile, fuel, parking, registration, accommodation, meal, or supplies.<br>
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
    <td>1. User clicks on a claim on the list<br>
2. System displays all of the information related to that claim including a picture of the receipt<br>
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
    <td>1. The system prompts the user with all of the data entries for an expense, including the date the expense was incurred, a category, a textual description, amount spent, unit of currency, and the option to flag the expense as being incomplete.<br>
2. The system fills out all inputs that have already been entered<br>
3. The user inputs the data that they have available.<br>
4. The system rejects all invalid inputs. Currency is one of CAD, USD, EUR, GBP, CHF, JPY, or CNY. Category is one of airfare, ground transport, vehicle rental, private automobile, fuel, parking, registration, accommodation, meal, or supplies.<br>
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
    <td>1. System will prompt the user to confirm that they want to delete the item.<br>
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
1. User presses the display expenses button<br>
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
1. Claimant presses the submit claim button.<br>
2. Claimant is prompted to confirm the claim submission.<br>
3. Claimant presses the confirmation button.<br>
4. Claim is submitted.<br>
5. Claimant can no longer change the information in the claim but can modify its tag information.</td>
  </tr>
  <tr>
    <td>Alternate Flow: </td>
    <td>3.a     Claimant presses the confirmation button but there are claim detail fields that are empty and/or incomplete expense items in the claim.<br>
4.a     Claimant is informed that all there are empty claim detail fields and/or incomplete expense items in the claim and that all detail fields must be filled and expenses completed before the claim can be submitted. Claim is not submitted.<br>
3b.    Claimant presses the decline claim submission button.<br>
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
1. Claimant submits a claim.<br>
2. The claim is not approved and returned to the claimant.<br>
3. The returned claim is denoted by the status of ‘returned’.<br>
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
1. Claimant submits a claim.<br>
2. The claim is approved and returned to the claimant.<br>
3. The returned claim is denoted by the status of ‘approved’.<br>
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
1. A claimant submitted claim has been returned to the claimant as either ‘returned’ or ‘approved’.<br>
2. Claimant presses the returned claim.<br>
3. Claimant is directed to the claim details screen of the returned claim.<br>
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
1. App opens and displays all of the claims submitted by individuals other than the approver<br>
2. The claims are sorted by increasing start date.<br>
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
1. System asks approver to enter a comment<br>
2. Approver enters comment<br>
3. Approver presses the confirm button<br>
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
1. System asks approver to enters an optional comment<br>
2. Approver enters a comment if they have one<br>
3. Approver presses the confirm button<br>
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
1. System asks approver to enters an optional comment<br>
2. Approver enters a comment if they have one<br>
3. Approver presses the confirm button<br>
4. System adds comment to claim
</td>
  </tr>
  <tr>
    <td>Exception Flow:</td>
    <td>2-3a. Approver presses the cancel button</td>
  </tr>
</table>  


# Use Case 28 (US 03.02.01)

<table>
  <tr>
    <td>Name:</td>
    <td>Rename Tags</td>
  </tr>
  <tr>
    <td>Actors:</td>
    <td>Claimant</td>
  </tr>
  <tr>
    <td>Goal:</td>
    <td>Rename tag</td>
  </tr>
  <tr>
    <td>Trigger:</td>
    <td>User presses tag button</td>
  </tr>
  <tr>
    <td>Precondition:</td>
    <td>Tag exists</td>
  </tr>
  <tr>
    <td>Postcondition:</td>
    <td>Tag is renamed</td>
  </tr>
  <tr>
    <td>Basic Flow:</td>
    <td>
1. User is presented with list of tags<br>
2. User pressed the dots and then edit<br>
3. Dialog appears<br>
6. User edits name, presses accept<br>
7. Dialog disappears<br>
</td>
  </tr>
  <tr>
    <td>Exception Flow:</td>
    <td>6.a     User aborts and dialog disappears</td>
  </tr>
</table>

# Use Case 29 (US 03.02.01)

<table>
  <tr>
    <td>Name:</td>
    <td>Delete Tag</td>
  </tr>
  <tr>
    <td>Actors:</td>
    <td>Claimant</td>
  </tr>
  <tr>
    <td>Goal:</td>
    <td>Delete tag</td>
  </tr>
  <tr>
    <td>Trigger:</td>
    <td>User presses tag button</td>
  </tr>
  <tr>
    <td>Precondition:</td>
    <td>Tag exists</td>
  </tr>
  <tr>
    <td>Postcondition:</td>
    <td>Tag is deleted</td>
  </tr>
  <tr>
    <td>Basic Flow:</td>
    <td>
1. User is presented with list of tags<br>
2. User pressed the dots then delete<br>
3. Tag is deleted</td>
  </tr>
</table>


Junit tests are located in the test package in the code section.


# Use Cases Updated and Written for Project Part 5 (8 April 2015)


# Expense Claims/Overall
# Use Case 30 (US 01.07.01)

<table>
  <tr>
    <td>Name:</td>
    <td>Attach a Geolocation to a Claim Destination</td>
  </tr>
  <tr>
    <td>Actors:</td>
    <td>Claimant</td>
  </tr>
  <tr>
    <td>Goal:</td>
    <td>When the user is adding a destination to a claim, the user is allowed to specify and set a geolocation for the destination.</td>
  </tr>
  <tr>
    <td>Trigger:</td>
    <td>User presses the 'Tap to select a geolocation' button on the edit destination screen.</td>
  </tr>
  <tr>
    <td>Precondition:</td>
    <td>User has created a claim and presses the 'Tap to choose a destination' button on the edit claim screen.</td>
  </tr>
  <tr>
    <td>Postcondition:</td>
    <td>The geolocation that the user specifies and sets for the claim destination will be saved and will appear persistently on the edit destination screen.</td>
  </tr>
  <tr>
    <td>Basic Flow:</td>
    <td>
       1. User presses the 'Tap to choose a destination' button on the edit claim screen.<br>
       2. User presses the 'Tap to select a geolocation' button on the edit destination screen.<br>
       3. User specifies and sets a geolocation either by navigating a digital map view or selecting the current GPS position returned.<br>
    </td>
  </tr>
  <tr>
    <td>Alternate flow:</td>
    <td>
        2.b User does not press the 'Tap the select a geolocation button' on the edit destination screen.<br>
        4. User navigates to modify other fields on the edit destination screen.<br>
    </td>
  </tr>
</table>


# Expense Claims/Listing
# Use Case 31 (US 02.03.01)

<table>
  <tr>
    <td>Name:</td>
    <td>Colour Code Claims Based on Distant or Nearby Travel</td>
  </tr>
  <tr>
    <td>Actors:</td>
    <td>Claimant</td>
  </tr>
  <tr>
    <td>Goal:</td>
    <td>Claims displayed on the claims list screen will be colour coded based on the distance from a claim's first destination geolocation to the user's home geolocation. This will allow users to distinguish between claims for distant or nearby travel.</td>
  </tr>
  <tr>
    <td>Trigger:</td>
    <td>User navigates to and views the claims list screen.</td>
  </tr>
  <tr>
    <td>Precondition:</td>
    <td>User has created a claim(s) and has created one or more destinations in the claim(s). The user has also specified and set a geolocation for at least the very first destination in the claim's list of destinations.</td>
  </tr>
  <tr>
    <td>Postcondition:</td>
    <td>The claims displayed on the claims list screen will each have an associated colour coded visual symbol that denotes how far away the geolocation for the first destination in a claim is from the user's home geolocation.</td>
  </tr>
  <tr>
    <td>Basic Flow:</td>
    <td>
       1. User navigates to the claims list screen.<br>
       2. Each claim displayed on the claims list screen returns a colour coded visual symbol that will distinguish whether it is distant or nearby travel in relation to the user's home geolocation.<br>
    </td>
  </tr>
  <tr>
    <td>Alternate flow:</td>
    <td>
        2.b If the user has not created any destinations in their claims or has not set any geolocations for the claim destinations, then these claims on the claims list screen will not be distinguised for distant or nearby travel.<br>
    </td>
  </tr>
</table>


# Expense Items/Overall
# Use Case 32 (US 04.09.01)

<table>
  <tr>
    <td>Name:</td>
    <td>Attach a Geolocation to an Editable Expense</td>
  </tr>
  <tr>
    <td>Actors:</td>
    <td>Claimant</td>
  </tr>
  <tr>
    <td>Goal:</td>
    <td>The user is allowed to specify and set a geolocation for an editable expense as a means to record where the expense was incurred.</td>
  </tr>
  <tr>
    <td>Trigger:</td>
    <td>User presses the Add Geolocation button on the edit expense screen.</td>
  </tr>
  <tr>
    <td>Precondition:</td>
    <td>User is creating or modifying an editable expense on the edit expense screen and wants to specify and set a geolocation for the expense.</td>
  </tr>
  <tr>
    <td>Postcondition:</td>
    <td>The geolocation that the user specifies and sets for the editable expense will be saved and will appear persistently on the edit expense screen.</td>
  </tr>
  <tr>
    <td>Basic Flow:</td>
    <td>
       1. User presses the Add Geolocation button on the edit expense screen.<br>
       2. User is taken to the associated edit geolocation screen.<br>
       3. User is allowed to specify and set a geolocation either by navigating (clicking, dragging) to a particular location on a digital map view or by selecting the current position returned by the GPS.<br>
    </td>
  </tr>
  <tr>
    <td>Alternate flow:</td>
    <td>
        1.b User does not press the Add Geolocation button on the edit expense screen.<br>
        4. User navigates to modify other fields on the edit expense screen.<br>
    </td>
  </tr>
</table>


# Expense Item/Listing
# Use Case 19 UPDATE (US 05.01.01, 08.04.01)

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
    <td>User is directed to a list of all expenses recorded for the claim thus far, listed in order of entry. A description, category, date incurred, cost, unit of currency, availability of photographic receipt, availability of an attached geolocation, and completeness indicator is displayed for each listed expense. </td>
  </tr>
  <tr>
    <td>Basic Flow:</td>
    <td>
1. User presses the display expenses button<br>
2. User is directed to an expense list that will display a list of expenses with their properties summarised.</td>
  </tr>
</table>


# Expense Claims/Approval
# Use Case 33 (US 08.09.01)

<table>
  <tr>
    <td>Name:</td>
    <td>Approver Cannot Return or Approve Expense Claims For Which the Approver Was the Claimant. </td>
  </tr>
  <tr>
    <td>Actors:</td>
    <td>Approver</td>
  </tr>
  <tr>
    <td>Goal:</td>
    <td>The approver is not allowed to return or approve expense claims for which the approver was the claimant.</td>
  </tr>
  <tr>
    <td>Trigger:</td>
    <td>When signed into the application as an approver, the user attempts to return or approve expense claims for which they were the claimant.</td>
  </tr>
  <tr>
    <td>Precondition:</td>
    <td>As a claimant, the user has created and submitted an expense claim(s) for an approver to approve. The same user later logs onto the application as an approver and attempts to return or approve those claims for which they were the claimant.</td>
  </tr>
  <tr>
    <td>Postcondition:</td>
    <td>A message cautions the approver user about trying to return or approve claims for which the approver user was the original claimant and notes that such actions are impossible.</td>
  </tr>
  <tr>
    <td>Basic Flow:</td>
    <td>
       1. User signs into the application as an approver.<br>
       2. User selects to review an expense claim that for which they were the claimant.<br>
       3. User attempts to press the return or approve buttons for the expense claim.<br>
       4. A message cautions the approver user about trying to return or approve claims for which the approver user was the original claimant and notes that such actions are impossible.<br>
    </td>
  </tr>
  <tr>
    <td>Alternate flow:</td>
    <td>
        3.b User does not attempt to return or approve claims for which they were the claimant.<br>
        5. The approver user is allowed to navigate to, review, and return or approve expense claims for which they were not the claimant.<br>
    </td>
  </tr>
</table>


# Geolocation
# Use Case 34 (US 10.01.01)

<table>
  <tr>
    <td>Name:</td>
    <td>Set Home Geolocation</td>
  </tr>
  <tr>
    <td>Actors:</td>
    <td>Claimant</td>
  </tr>
  <tr>
    <td>Goal:</td>
    <td>The user is allowed to specify and set their home geolocation (where they consider their personal place of residence).</td>
  </tr>
  <tr>
    <td>Trigger:</td>
    <td>User presses the Edit Home Geolocation button on the claims list screen.</td>
  </tr>
  <tr>
    <td>Precondition:</td>
    <td>User has successfully logged into the application and is on the claims list screen.</td>
  </tr>
  <tr>
    <td>Postcondition:</td>
    <td>The home geolocation that the user has set will be saved and will appear persistently when the user presses the Edit Home Geolocation button and enters the edit home geolocation screen.</td>
  </tr>
  <tr>
    <td>Basic Flow:</td>
    <td>
       1. User logs onto the application.<br>
       2. User is taken to the claims list screen.<br>
       3. User presses the Edit Home Geolocation button.<br>
       4. User is taken to the edit geolocation screen.<br>
       5. User is allowed to select from various locations to set as their home geolocation.
    </td>
  </tr>
  <tr>
    <td>Alternate flow:</td>
    <td>
        3.b User does not press on the Edit Home Geolocation button.<br>
        3.c User navigates to use the application's other functionality.<br>
    </td>
  </tr>
</table> 

# Use Case 35 (US 10.02.01)

<table>
  <tr>
    <td>Name:</td>
    <td>Specify Geolocation with GPS or Map</td>
  </tr>
  <tr>
    <td>Actors:</td>
    <td>Claimant</td>
  </tr>
  <tr>
    <td>Goal:</td>
    <td>The user is allowed to specify a geolocation manually by navigating a digital map view or with the assistance of GPS.</td>
  </tr>
  <tr>
    <td>Trigger:</td>
    <td>User navigates to an edit geolocation screen associated with setting a home geolocation, claim destination geolocation, or expense geolocation.</td>
  </tr>
  <tr>
    <td>Precondition:</td>
    <td>User has successfully logged into the application and is either wanting to a) edit their home geolocation from the claims list screen, b) edit the geolocation of a destination from the edit claim screen, or c)edit the geolocation of an expense from the edit expense screen.</td>
  </tr>
  <tr>
    <td>Postcondition:</td>
    <td>The geolocation that the user specifies either by navigating the map view or selecting the current GPS position will be saved and will appear persistently as the geolocation that the user has set for their home, claim destination geolocation, or expense geolocation.</td>
  </tr>
  <tr>
    <td>Basic Flow:</td>
    <td>
       1. User presses the Edit Home Geolocation button on the claims list screen.<br>
       1.II. User presses the Add Destination Geolocation button on the edit claim screen.<br>
       1.III. User presses the Add Geolocation button on the edit expense screen.<br>
       2. User is taken to the associated edit geolocation screen.<br>
       3. User is allowed to specify and set a geolocation either by navigating (clicking, dragging) to a particular location on a digital map view or by selecting the current position returned by the GPS.
    </td>
  </tr>
  <tr>
    <td>Alternate flow:</td>
    <td>
        1.b User does not press on any of the various edit/add geolocation buttons.<br>
        4. User navigates to use the application's other functionality.<br>
    </td>
  </tr>
</table>

# Use Case 36 (US 10.03.01)

<table>
  <tr>
    <td>Name:</td>
    <td>View Set or Attached Geolocation with a Map</td>
  </tr>
  <tr>
    <td>Actors:</td>
    <td>Claimant</td>
  </tr>
  <tr>
    <td>Goal:</td>
    <td>The user is allowed to view any geolocation that has been set as a home geolocation, claim destination geolocation, or expense geolocation using a map view.</td>
  </tr>
  <tr>
    <td>Trigger:</td>
    <td>User presses either the a) Edit Home Geolocation button on the claims list screen, b) Add Destination Geolocation button on the edit claim screen, or c) Add Geolocation button on the edit expense screen and enters the associated edit geolocation screen.</td>
  </tr>
  <tr>
    <td>Precondition:</td>
    <td>User has already set a geolocation for either the home geolocation, claim destination geolocation, or expense geolocation.</td>
  </tr>
  <tr>
    <td>Postcondition:</td>
    <td>The geolocation that the user had previously set for either the home geolocation, claim destination geolocation, or expense geolocation will appear flagged on a digital map view that appears on the associated edit geolocation screen.</td>
  </tr>
  <tr>
    <td>Basic Flow:</td>
    <td>
       1. User presses the Edit Home Geolocation button on the claims list screen.<br>
       1.II. User presses the Add Destination button on the edit claim screen.<br>
       1.III. User presses the Add Location button on the edit expense screen.<br>
       2. User is taken to the associated edit geolocation screen.<br>
       3. The geolocation that the user has set previously will appear flagged on a digital map view that appears on the associated geolocation screen.
    </td>
  </tr>
  <tr>
    <td>Alternate flow:</td>
    <td>
        3.b User has not previously set any geolocation.<br>
        4. No specific geolocation is flagged on the digital map view.<br>
    </td>
  </tr>
</table>