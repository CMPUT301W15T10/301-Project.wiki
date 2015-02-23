# Requirements Specification

Overall, your use cases are pretty good, but the almost complete lack of tests
impacted your mark.

### misc

 *  Why is there a page called rough work on user cases? This wiki is also a git repository, so there is no need to store old work. You can always go back in time and get it if needed. **(revised deleted it)**
 *  flow steps should relate to actors, etc. eg. System displays expenses sorted ascending by date
 *  flow is not properly formatted :(  **(revised)**
 *  needs to be a bit more formal. Eg. "needs a claim," "repeats until finished" (repeats which steps?) "user presses tag button" without a pre-condition, where are we?

### good

 * Use cases are numbered
 * Use cases refer to user stories by id
 * Most use cases have good exceptions/alternate flow
 * the tables look nice

### bad

 *  Most use cases don't have tests.
 *  Use cases and user stories do not line up? Eg. Use Case 1 covers US01.05.01 and US01.06.01, but neither of those are even related to that use case? **(revised use case 1)**
 *  Some use cases are missing exceptions/alternate flow eg. UC6: what if there are no claims?
 *  simple mistakes, eg. UC6 lists US02.01.01, should be both US02.* stories **(revised)**
 *  UC11 should be split into three use cases. It is not a reasonable use case that a user adds a tag, edits it, then deletes it. Why would someone do that?
 *  did not cover all use cases (no US06.03.01). But you were close! **(revised, mislabeled a use case)**



# User Interface Mockups and Storyboard

Mostly good, needs a bit more commenting, misses some parts of the app.

### misc

 * why is there a button labeled Submit/Approve/Return?

### bad

 * each screen should have a title so that I can easily tell what it does **(revised: all titled)**
 * storyboard should have a title too **(revised: all titled)**
 * storyboard sequence is confusing. From the assignment: "provide one storyboard sequence for a non-trivial but coherent scenario of using your application" what is the coherent scenario? **(revised: added Storyboard folder in Edited UI.)**
 * what are the half-screens that are linked from some buttons? Are these modal windows? They should be described **(revised: added little labels as modal windows so anyone who views the mockups know.)**
 * The tag-typing thing that is described in the use cases is not actually shown in the mockups. How is a tag added to the claims? **(Will discuss with Alex in Lab Thursday)**

### good

 * most elements are well-described in the mockup
 * The mockup is generally legible/understandable
 * I can follow the storyboard from screen to screen and understand what is happening


# Release Planning

Good job

### bad
 * Your milestones are a bit confusing. Why is there a Project Part 4 with no tickets? **(Revised, bundled that milestone in with the beta milestone)**

### good
 * the page on the wiki provides some good cursory information
 * the planning looks good, achievable, etc.


# Glossary

### bad

 * Some terms are defined a bit more technically than I wanted (Claim, Expense) **(Revised, redefined for clarity)**
 * more links would be nice

### good

 * fairly complete
 * some external links