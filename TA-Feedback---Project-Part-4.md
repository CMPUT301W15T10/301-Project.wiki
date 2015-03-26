## Code  base of prototype

### misc.

 * There is still sooo much code

### good

 * activities tend to contain only view code
 * code style looks consistent
 * for your design, the implementation is generally good

### what is  holding you back from excellence

 * 33 warnings in Eclipse. Some are very very easy to fix (just get your IDE to clean imports for you). Some are actually important (raw types, no serialVersionUID field, unchecked casts).
 * some parts of the code definitely need more comments. For instance, EditClaimActivity.mEdittingDestination is a Pair<String, String>. What do those two strings represent?

## Tangible Demo

The demo was pretty good.

## Code Documentation

### good

 * Some classes have good javadoc, most activities, for instance

### what is  holding you back from excellence

 * javadoc not compiled. From assignment:  "Deliver the compiled Javadoc documentation to your source repository."
 * many classes missing javadoc. Eg. TextWatcherAdapter, CalendarActivity.Builder
 * per-class comments are often not descriptive enough. Eg. Claim.Builder, Expense.Builder. If many teammates could not understand this code, then it should be documented with examples
 * generally just not very comprehensive. Much of the documentation that exists  provides no real information.

## Test Cases

### misc.

 * this was just a bit of a mess. The duplicated tests made it hard to mark, and I wasn't sure what was supposed to work or not

### good

 * some tests, some of which are very good
 * decent test coverage

### what is  holding you back from excellence

 * tests have very few comments.. 
 * configuration change needed to run tests in Eclipse (had to add JUnit4 to export list)
 * many tests that just fail. That's fine, but you don't have comments on why they are there, what they should be testing, etc... Failing tests for features that are not yet implemented should at least reference a ticket in your issue tracker.
 * some tests that probably are supposed to work fail
 * "something" is not a good assertion message
 * TagsManagerTest.testsetup() is weird. This code should happen in setUp(), but instead you have it run as a test. This causes all of the other tests in the class to fail with NullPointerException. Once I fixed this (renamed testsetup to setUp()), those tests passed
 * CommentTest has tests that throw IllegalArgumentExceptions. It seems like maybe they are there to test those exceptions.. but if that's the case then they should pass when the exception is thrown, and fail otherwise.
 * Duplicated tests?? Almost all of your tests are in your repo in two places, with very few differences between them

## OOD

### misc.
### good

 * smells MVCish
 * some obvious design patterns

### what is  holding you back from excellence

 * why do you just have two controllers?
 * TagsManager has listeners, which makes it a controller and a model at the same time.
 * Your UML does not represent your code. A bunch of classes are missing, some relationships are wrong... This is a big problem

## Release Planning

good :)

## Addressing Feedback

The Project Part 4 Summary (for Alex) page on your wiki is nice, but I didn't see it until I was almost done marking. Maybe next time you can mention that you have made something like this.

### good

 * removed App.mOjbectTransfer!
 * sort of did more testing

### what is  holding you back from excellence

 * added documentation, but it was not great
 * updated class diagrams, but they still don't match the code
 * a bunch of specific requests (eg. improve testDeleteListener()) were ignored
 * some feedback marked as done is not really addressed (UML stuff, for instance).