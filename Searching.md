We decided against using any of the recommended search tools because many of them were expensive, and/or quite complicated to use. Instead, we used the underlying SQL engine to generate our results. This allows us to do several things:

1. Sorting of results by number of terms matched. This also guarantees that all "AND" search results show up first.

2.  Mark all "AND" and "OR" results as what they are, for easy display on the front-end.

3.  Paginate the search results with the same method the other pages are paginated, without much additional effort.

4.  Highlight the results of the search via the backend, so they can be displayed without additional effort by the front-end. Note that the first several fields are not highlighted; these fields are used by the front-end to display the card images, link to pages, etc.

This was accomplished by using a SQL query which finds all results which match any of the search terms on any of card name, card text, card types, card subtypes, card formats, card colors, card flavor, edition rarity, edition layout, artist name, set id, or set name. The SQL query also took in a page number, and only produced results for that page. Once these matches were found, we counted up how many terms were found in any single field of the match, found the max of these, and sorted the results by this. We also labeled each result as an "AND" result or an "OR" result; the "AND" results being those that matched *all* of the search terms. Because of this the "AND" results will not be repeated in the "OR" results, preventing unnecessary redundancy in the search result. Finally, these were paired up with proper keys, and returned from the back-end in JSON format.

At the front-end, a search bar is used to capture user queries. JavaScript will turn a search query into the proper API request. Once receiving the JSON response, ROUTEPARAMS is set in order for the page to access the results. Two elements, each with ng-repeat and ng-show attributes, are used to loop through the results and display them in their appropriate "AND" or "OR" list.