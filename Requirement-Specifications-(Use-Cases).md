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

