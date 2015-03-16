### Code Base of Prototype

 * you don't need comments about who created what and when, git will keep track of this for you
 * you have so much code already, and very little docmentation. You have to have a comment at the top of each file explaining why the class exists, how it is used. etc. **(Done)** 
 * App.mObjectTransfer is terrifying. This is java, do you really have to have a globally-namespaced type-unchecked map of named objects?
 * why use TITLE_UNNAMED in Claim instead of null? 
 * Use your ClaimUtils class in other models too.
 * document weird things. Tag.Tag() exists for Gson, but you should have a comment, not just cryptic string values
 * I think Claim implementing TagsChangedListener is a weird choice.
 * Overall your code looks good, although it seems a bit more complex than I would expect.

### Code Documentation

 * some parts have nice javadoc
 * some parts have almost no documentation **(Done)** 

### OOD

 * mostly seems good
 * obviously MVC
 * make sure you update your class diagrams **(Done)** 
 * The large number of classes without documentation makes it hard to grasp your overall architecture during a quick review **(Done)** 

### Test Cases

 * From your commit log it looks like you are doing lots of good testing
 * Mocks in tests are nice
 * In the future, you do not need to test simple getters/setters. Eg. UserTest.testGetUserName
 * Tests generally seem comprehensive
 * some tests don't assert enough. Eg. TagsManaerTest.deleteListener. If the listener is not called, then nothing will be asserted, and the test will pass when it shouldn't