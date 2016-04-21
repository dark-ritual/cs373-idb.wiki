Our data was scraped from the [Deckbrew API](https://deckbrew.com/api/). Data was collected by iterating through the cards pages, using the requests library in Python3. For each page, we used the requests.get function to pull in the JSON data for all of the cards on that page.

After we have this data, for each page, we iterate through the cards listed on that page, and look at the data for that card, as well as inserting the base card information (mana cost, type, etc.) into the database.

For each card, we iterate through the editions listed on the cards page for that card, and look at the artist and set. If either of these have not been seen before, we fetch their data from the /artist or /set pages respectively, again using `requests.get`, and add it to the database. Once we are sure that the artist and the set data is in the database, we insert the edition, with all of the necessary foreign key references in place.

Some editions were ignored for this stage of the project because the cards themselves are really strange, especially those from the Unglued and Unhinged sets, some of which are just straight up untemplate-able.