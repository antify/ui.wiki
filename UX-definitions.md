# Routing
Only whole page changes should get tracked in the browser history. 

Changes on filtering and sorting should be written in the page query but not into the browser history.

# Validation on inputs

Inputs get validated in following usecases:

## Client side
- If there's an initial value (value is not null and not in skeleton state)
- If there's an initial value after skeleton loading finished (value is not null)
- On blur out of an input element (loosing focus state). (This prevent showing to early to mutch errors)
- On value change if the current state is an error, warning or info state (This gives the user an instant feedback that he solved the problem) (Following the "[Reward early, punish late pattern](https://medium.com/wdstack/inline-validation-in-forms-designing-the-experience-123fb34088ce)")
- Before submitting the form, all elements of the whole form get validated

## Server side
- On reading the request body from a http request (post or put), all elements of the whole form get validated

# CRUD behave
This section defines, how the interaction from the users action throught the server back to the client for CRUD operations should looks like.

## Create

## Read

## Update

## Delete
- User click delete button
- App shows dialog with 'Do you really want to delete this entry?' with option to "Delete" and "Cancel"
- User click "Delete" button
- App send DELETE request to the server
- Server verifies authentication and authorization - throw 401 or 403 on failure
-- On 401 - application redirects to login page
-- On 403 - application toast "You have not the right permissions"
- Server tries to find the entry which should get deleted - return `{"notFound": true}` on failure
- Appliactions toast always (even on notFound too) success message "Deleted"

# SSR
SSR is not supported in the antify world. Why? Antify is concepted for applications, not for content apps like a blog, webshop or website. Therefore the most biggest advantage, supporting SEO, does not exists anymore.

A big disadvantage of SSR is, it comes with a bunch of headaches and make thinks more complicated. The biggest challange is to log and detect errors if something went wrong on server to server requests.

To keep things simple, we decided to not support SSR.

# Unsorted
- Skeleton is only showing once on initial loading the component. Loading data later should be displayed with disable or loading animation.
- Pagination: Changing any filter property or items per page, the results should start from page 1.
- Every page is with his filters and states reachable througth a single url. It must be can shared with others or saved as bookmark in the browser to get fast to a specific state of page.