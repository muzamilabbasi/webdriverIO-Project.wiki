This document attempts to explain the basic styles and patterns used in function-testing codebase. New code should try to conform to these standards, so it is as easy to maintain as existing code. There are exceptions, but it's still important to know the rules

This article is particularly for those new to the functional-testing codebase, and in the process of getting their code reviewed. Before requesting a review, please read over this document, making sure that your code conforms to recommendations

The following norms should be followed for new code. For existing code, use the prevailing style in a file or module, ask the owner if you are in another team's codebase or it's not clear what style to use.

Currently the code is using ES6 lint style

# Naming & Formatting code

## Whitespace

All the code must be written with a one tab space, every new line of code should be aligned. An example 

```
describe( "Get Pre-Approved App BM flow", () => {
	var retailerPage = require( "../pages/retailerPage.js" ),
		billingPage = require( "../pages/billingPage.js" ),
		incomePage = require( "../pages/incomePage.js" ),
		utilsPage = require( "../pages/utils.js"),
		reviewPage = require( "../pages/reviewInfoPage.js"),
		dbObj = require( "./../pages/dbClient.js")
```

## Testcase Description

All it blocks should have a functional test description. What functionality is being tested

```
it( "New Retailer Pre-Approval Checkout", () => {}
```

## TestCase Names

Camel Case convention is used to write testcases in automation project. The way test case names should determine the functionality_attributes_method for example if I had to write an automated test for Brick & Mortar for pre-approval with a payment frequency off I would write a testcase as

```preapproval_PFOFF_BM -> preapproval having payment frequency off on Brick & Mortar flow```

Currently there is no limit on size of letters it should be open but testcase names shouldn't be insanely long.

## Page objects
We are using page object model for writing functional automation. Camel case convention is used to define a Page, the page defined should be clearly identifiable to where it belongs for example ```billingPage, if you noticed we don't use a _ in Page objects```


