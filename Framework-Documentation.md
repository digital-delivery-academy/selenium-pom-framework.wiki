
## Components

All of the classes are really well commented (if I do say so myself).

### BasePageObject
 
This is an asbtract page object that takes care of all of the core page object stuff (like initiating annotated WebElements/lcoators).

### WebDriverBuilder

This takes care of setting up consistently configured browsers for tests to use that use the WebDriverListener
implementation.

### WebDriverListener

This implements EventFiringWebDriver that gives us opportunities to add some stablising code to `before` and `after` steps in WebDriver (like `click()` and `findBy` and `onException`).

### AbstractTest

This is responsible for getting a new WebDriver instance and doing the initial navigation to the application under test.  This should be used by
all Test classes.

### Tests
These are in the tests module and are arranged by class.  Each method in the class is a distinct and associated test to the area of functionality that
the class is concerned with (this is a logical concept not a codified one).

The test classes all extend/inherit form the AbstractTest which is responsible for the `BeforeAll` and `AfterAll` steps.

Assertions should be in each `@Test` not abstracted away.  The arguments for this are well known, I'm not googling it for you.  
If you aren't familiar with them though, take a little time to educate yourself about why this is important (from a credible resource like Richard Bradshaw or Mark Winteringham or Alan Richardson or Ministry of Testing etc).

#### Test Data

There's a utility library included as standard here that can help with generating common test data.  The full documentation 
for that repository is here: https://www.mockneat.com/

A few basic examples though:

```
// Get random person details (email address, first and last names)
emails().get();
names().first().get();
names().last().get();

// Get random Strings/Numbers of a given length
strings().size(5).type(NUMBERS).get();
```

There are a few things that mockneat doesn't deal with, and we've added a few helpers around that:

```
// futureDate and pastDate can be staticlly imported for use
// Date formats for arguments and returns are dd/MM/yyyy

futureDate("01/06/2020", 5); // will return 06/06/2020

pastDate("06/06/2020", 5); // will return 01/06/2020
```

### Utilities

There are a number of utility classes that hide a tiny bit of complexity from you (if you need it that is).  It's anticipated that 
a fair few newcomers might use this repo across Evoco's clients, so there's a tiny little wrapper/problems solved in the areas 
listed below to get things going.

If I was working heavily in Selenium, I'd usually rely more on the WebDriverListener class for adding stablity and only really
wrap things up in helper classes/methods if I found I had to repeat a more complicated action frequently.

We're not trying to be all things to all people with this repo, so I'm not writing a full set of things *might*
help people, when the likelihood is that it would just be superfluous.

The helpers are organised here (and are all statically accessed:

- `FindByUtils` 
- `JavaScriptUtils`
- `JsonUtils`
- `SelectBoxUtils`