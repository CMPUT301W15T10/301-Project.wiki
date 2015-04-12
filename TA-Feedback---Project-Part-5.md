##Code Base of Prototype

#### Good

 * only 2 warnings (and only a few @SuppressWarnings, with comments)
 * generally clean code, not too much repitition etc.
 * code is less noisy than before
 * covers almost all use cases

#### Holding you back from excellence

 * disabling strict threading in LoginController... ouch. Why not use AsyncTask?
 * some methods are pretty big
 * some methods get pretty far indented
 * non-alphanumeric tags possible
 * app doesn't ever seem to actually save to ES? This just won't happen on my phone.


##Tangible Demo

#### Good

 * Good demo, well delivered
 * Obviously planned

#### Holding you back from excellence

 * a bit short


##Code Documentation
#### Good

 * all activities have class-level comment
 * nice comments on data passed through intents
 * some code examples
 * generally readable

#### Holding you back from excellence

 * does not always match code. For instance EditExpenseActivity does not use setResult, contrary to the documentation
 * could use a bit more detail, examples, etc. in some places

##Test Cases

#### Good

 * Models well tested
 * Some use cases tested

#### Holding you back from excellence

 * 2 tests fail
 * not all use cases tested
 * use case tests using controllers and models would have been acceptable
 * some tests are fragile (eg. RemoteSaverTest)


##OOD

#### Good

 * MVCish
 * class diagram is very well organized, very readable.
 * comments on diagram
 * multiplicities
 * Claim and User implement Saveable, but the arrow is backwards. You got this right in other parts of the diagram (eg. ClaimListController implements TagsChangedListener).
 * sequence diagram exists and displays non-trivial sequence
 * sequence diagram uses returns
 * sequence diagram uses activation boxes correctly

#### Holding you back from excellence

 * Some controller code in activities: eg. ClaimsClaimantAdapter.performFiltering
 * Sequence Diagram: User should be a stickfigure, not a box
 * lifelines all run from top to bottom in your diagram. Some should start part way down. For instance, ClaimViewActivity should be created by viewClaim() and then die at 'End Activity'
 * no roles on relationships
 * some important classes missing (App, LoginController, SettingsController)


##Addressing Feedback

#### Good

 * addressed some feedback. Still not enough code examples in documentation


##Refactoring

#### Good

 * lots of good refactorings
 * well-documented

##Power Use Tool

 * report in wiki

##Requirements Specification (new requirements)

#### Good

 * added user stories to wiki
 * added new use cases to wiki
 * also updated some use cases as needed
 * gps use cases are written at a good level of generality

#### Holding you back from excellence

 * for use cases like 32 where the user has to pick a location, you should reference the use case for that, like 1. user is on expense activity, 2. user presses edit location button 3. user edits location as per use case 35
 * new use cases not tested! :sob: 


##Tool Use of Git/Wiki/Issues

You have done a good job of using git & GitHub throughout the project.

##Video Demo

#### Good
 
 * exists
 * easy to follow
 * nice presentation with text on left and app on right
 * sort of promotes the app "how easy is it for the approver?"

#### Holding you back from excellence

 * doesn't exactly _sell_ the app, so much as demonstrate it..