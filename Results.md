### usage

show user details

* show user details
* add search user cypress tests
* add result user details cypress tests

### component steps:

* vars
* if env is production fetch from github api, otherwise, mock api
* styles
* repositories list component
* initial bootstrap props and state
* process to check if user has more than one page of items
* Github API limits items from each request
* intercept request's header Link
* if there is a Link at header, there is more than one page to grab
* position of last page string
* parse int page number
* add enought position
* get end of string
* get substring with `NUMBER_OF_PAGES`
* store number of pages
* fetch last page
* `ITEMS_LAST_PAGE`
* (`NUMBER_OF_PAGES` - 1) * 100 items per page + `ITEMS_LAST_PAGE`
* set state
* if there is no header's Link, there is less than 100 items starred and no pagination
* fetch number of items starred by user
* function to get number of pages and number of starred
* if there is an user, fetch starred
* if user changed, fetch starred
* render DOM
* IF error render `USER NOT FOUND`
* IF success, render user infos
* render repositories