### usage

bring max 100 repositories from user, order by number of stars desc

* vars
* which API to fetch depending on env
* store repositories list
* if env is production fetch from github api, otherwise, mock api
* styles
* repositories list component
* initial bootstrap props and state
* fetch user repositories
* if user has no repos
* set repos state
* fetch repos at mount
* if props or state change, fetch again
* render DOM
* sort repositories by stars desc
* calc stars desc
* map repositories