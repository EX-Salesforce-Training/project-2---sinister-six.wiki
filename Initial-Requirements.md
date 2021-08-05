## Client-Defined Requirements
- Create a page for customers where they can create an appointment with a sales associate or a service representative
- Create an HR app
- Create a shop app
- Create a customer portal that ties everything together

## Visualforce Pages to Migrate
- Dealership page
- Price Book page
- Home/Navigation page
- Campaign can be expanded upon a bit more

## Questions
_"What are some roadblocks that we might run into when dealing with your data?"_
- Under the extension for the Navigation page, be sure to overload the constructor at the bottom of the page.
- The Case/Lead Assignment and Auto-Response rules are specific to certain users. You must change the username in the metadata for each one.

_"What are some Github roadblocks, and how did you overcome them?"_
- When trying to retrieve from an org, it would automatically add a sharing rule to Product2. You'd find it in the object file for Product2. Go ahead and delete the sharing rule whenever you retrieve.