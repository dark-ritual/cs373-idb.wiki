The API is designed to produce JSON format data sets revolving around a general card, a specific edition of that card, a set of card editions (such as the "Stronghold" or "Tempest" sets), or an artist. A single card may have several editions across sets, and sometimes even within a single set. Each artist is for a specific edition of one or more cards, but it is conceivable that an artist could have created art for multiple editions of a single card.

FORMAT: 1A
HOST: http://api.darkritual.cards/

### Data: The Gathering API

Data: The Gathering is a simple API allowing players to view cards, sets, and artists.

#### All Editions of All Cards [/cards]

##### List All cards [GET]

+ Response 200 (application/json)

        [
            {
                "name": "Dark Ritual",
                "id": "dark-ritual",
                "url": "https://api.deckbrew.com/mtg/cards/dark-ritual",
                "types": [
                    "instant"
                ],
                "colors": [
                    "black"
                ],
                "cmc": 1,
                "cost": "{B}",
                "text": "Add {B}{B}{B} to your mana pool.",
                "formats": {
                    "commander": "legal",
                    "legacy": "legal",
                    "vintage": "legal"
                },
                "editions": [
                    {
                        "multiverse_id": 1149,
                        "number": "",
                        "set": "Revised Edition",
                        "set_id": "3ED",
                        "rarity": "common",
                        "artist": "Sandra Everingham",
                        "artist_id": "sandra-everingham",
                        "layout": "normal"
                    },
                    ...
                ]
            },
            ...
        ]

#### All Editions of a Card [/cards/{id}]

##### List ONE card by id [GET]

+ Response 200 (application/json)

        {
            "name": "Dark Ritual",
            "id": "dark-ritual",
            "types": [
                "instant"
            ],
            "colors": [
                "black"
            ],
            "cmc": 1,
            "cost": "{B}",
            "text": "Add {B}{B}{B} to your mana pool.",
            "formats": {
                "commander": "legal",
                "legacy": "legal",
                "vintage": "legal"
            },
            "editions": [
                {
                    "multiverse_id": 1149,
                    "number": "",
                    "set": "Revised Edition",
                    "set_id": "3ED",
                    "rarity": "common",
                    "artist": "Sandra Everingham",
                    "artist_id": "sandra-everingham",
                    "layout": "normal"
                },
                ...
            ]
        }
        
#### Specific Edition of a Card [/editions/{multiverseid}]

##### List ONE card edition by multiverse_id [GET]

+ Response 200 (application/json)

        {
            "name": "Dark Ritual",
            "id": "dark-ritual",
            "multiverse_id": 1149,
            "number": "",
            "set": "Revised Edition",
            "set_id": "3ED",
            "rarity": "common",
            "artist": "Sandra Everingham",
            "artist_id": "sandra-everingham",
            "layout": "normal"
        }
            

#### All sets [/sets]

##### List ALL sets [GET]

+ Response 200 (application/json)

        [
            {
                "set": "Revised Edition",
                "set_id": "3ED"
            },
            ...
        ]

#### All card editions in a set [/sets/{set_id}]

##### List card editions by set_id [GET]

+ Response 200 (application/json)

        {
            [
                {
                    "name": "Dark Ritual",
                    "id": "dark-ritual",
                    "multiverse_id": 1149,
                    "number": "",
                    "rarity": "common",
                    "artist": "Sandra Everingham",
                    "artist_id": "sandra-everingham",
                    "layout": "normal"
                },
                ...
            ]
        }

#### All artists [/artists]

##### List all artists [GET]

+ Response 200 (application/json)

        [
            {
                "artist": "Sandra Everingham",
                "artist_id": "sandra-everingham"
            },
            ...
        ]

#### All card editions by an artist [/artists/{artist_id}]

##### List card editions by artist_id [GET]

+ Response 200 (application/json)

        {
            "artist": "Sandra Everingham",
            "artist_id": "sandra-everingham",
            "editions": [
                {
                    "name": "Dark Ritual",
                    "id": "dark-ritual",
                    "multiverse_id": 1149,
                    "number": "",
                    "set": "Revised Edition",
                    "set_id": "3ED",
                    "rarity": "common",
                    "layout": "normal"
                },
                ...
            ]
        }