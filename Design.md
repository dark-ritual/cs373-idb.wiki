HOST: http://api.darkritual.cards/

# Data: The Gathering API

Data: The Gathering is a simple API allowing players to view cards, sets, and artists.

## Card Collection [/cards]

### List All cards [GET]

+ Response 200 (application/json)

        [
            {
                "name": "Dark Ritual",
                "id": "dark-ritual",
                "url": "https://api.deckbrew.com/mtg/cards/dark-ritual",
                "store_url": "http://store.tcgplayer.com/magic/product/show?partner=DECKBREW\u0026ProductName=dark-ritual",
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
                        "set": "Revised Edition",
                        "set_id": "3ED",
                        "rarity": "common",
                        "artist": "Sandra Everingham",
                        "artist_id": "sandra-everingham",
                        "multiverse_id": 1149,
                        "number": "",
                        "layout": "normal",
                        "price": {
                            "low": 0,
                            "median": 0,
                            "high": 0
                        },
                        "url": "https://api.deckbrew.com/mtg/cards?multiverseid=1149",
                        "image_url": "https://image.deckbrew.com/mtg/multiverseid/1149.jpg",
                        "set_url": "https://api.deckbrew.com/mtg/sets/3ED",
                        "store_url": "http://store.tcgplayer.com/magic/revised-edition/dark-ritual?partner=DECKBREW"
                    },
                    ...
                ]
            },
            ...
        ]

## Card [/cards/{id}]

### List ONE card [GET]

+ Response 200 (application/json)

        {
            "name": "Dark Ritual",
            "id": "dark-ritual",
            "url": "https://api.deckbrew.com/mtg/cards/dark-ritual",
            "store_url": "http://store.tcgplayer.com/magic/product/show?partner=DECKBREW\u0026ProductName=dark-ritual",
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
                    "set": "Revised Edition",
                    "set_id": "3ED",
                    "rarity": "common",
                    "artist": "Sandra Everingham",
                    "artist_id": "sandra-everingham",
                    "multiverse_id": 1149,
                    "number": "",
                    "layout": "normal",
                    "price": {
                        "low": 0,
                        "median": 0,
                        "high": 0
                    },
                    "url": "https://api.deckbrew.com/mtg/cards?multiverseid=1149",
                    "image_url": "https://image.deckbrew.com/mtg/multiverseid/1149.jpg",
                    "set_url": "https://api.deckbrew.com/mtg/sets/3ED",
                    "store_url": "http://store.tcgplayer.com/magic/revised-edition/dark-ritual?partner=DECKBREW"
                },
                ...
            ]
        }

## Set Collection [/sets]

### List ALL sets [GET]

+ Response 200 (application/json)

        [
            {
                "set": "Revised Edition",
                "set_id": "3ED",
                "editions": [
                    {
                        "name": "Dark Ritual",
                        "id": "dark-ritual",
                        "multiverse_id": 1149
                    },
                    ...
                ]
            },
            ...
        ]

## Set [/sets/{set_id}]

### List ALL sets [GET]

+ Response 200 (application/json)

        {
            "set": "Revised Edition",
            "set_id": "3ED",
            "editions": [
                {
                    "name": "Dark Ritual",
                    "id": "dark-ritual",
                    "multiverse_id": 1149
                },
                ...
            ]
        }

## Artist Collection [/artists]

### List all artists [GET]

+ Response 200 (application/json)

        [
            {
                "artist": "Sandra Everingham",
                "artist_id": "sandra-everingham",
                "editions": [
                    {
                        "name": "Dark Ritual",
                        "id": "dark-ritual",
                        "multiverse_id": 1149
                    },
                    ...
                ]
            },
            ...
        ]

## Artist [/artists/{artist_id}]

### List all artists [GET]

+ Response 200 (application/json)

        {
            "artist": "Sandra Everingham",
            "artist_id": "sandra-everingham",
            "editions": [
                {
                    "name": "Dark Ritual",
                    "id": "dark-ritual",
                    "multiverse_id": 1149
                },
                ...
            ]
        }