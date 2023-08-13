# Available Endpoints
Here is a list of all available endpoints you can use.
* [Website Status](#website-status)
* [Retailers List](#retailers-list)
* [Product Search](#product-search)
* [Product Details](#product-details)
* [Product Prices (Offers)](#product-prices)
* [Random Product Image](#random-product-image)

***

## Website Status
**Endpoint URL:** <a href="https://www.nexarda.com/api/v3/status" target="_blank">https://www.nexarda.com/api/v3/status</a> — `GET`<br>
**Endpoint Description:** Fetches the service status of NEXARDA™.

**Example Usage:** I want to check if the website is currently accessible, the `online` value should be `true`.<br>
**Example Response:** Please see the example provided below.

```json
{
    "online": true,
    "under_development": false,
    "reason": "..."
}
```

***

## Retailers List
**Endpoint URL:** <a href="https://www.nexarda.com/api/v3/retailers" target="_blank">https://www.nexarda.com/api/v3/retailers</a> — `GET`<br>
**Endpoint Description:** Fetches the list of currently active approved NEXARDA™ retailers.

**Example Usage:** I want to get the full list of retailers, and loop through the results.<br>
**Example Response:** Please see the example provided below.

```json
[
    {
        "id": 1,
        "name": "Example Store",
        "slug": "example-store",
        "images": {
            "icon": "https://imgcdn1.nexarda.com/main/static/game-stores/example-store.png",
            "logo": "https://imgcdn1.nexarda.com/main/static/game-stores/example-store-large.png"
        },
        "type": "Official Store",
        "is_official_store": true,
        "is_affiliate": false,
        "description": "...",
        "css_class": "store--example-store",
        "website": "https://www.example.com/",
        "previous_names": ["Renamed Example Store", "Another Store Name"],
        "founded": 2005,
        "coupons": [
            {
                "code": "EXAMPLE",
                "terms": "Save 5% on your first purchase!",
                "discount": 5
            },
            ...
        ]
    },
    ...
]
```

***

## Product Search
**Endpoint URL:** <a href="https://www.nexarda.com/api/v3/search" target="_blank">https://www.nexarda.com/api/v3/search</a> — `GET`<br>
**Endpoint Description:** Searches NEXARDA™ for entries including video games, game studios, game franchises, website users and game consoles.

**Example Usage:** I want to search for a video game with the name "Example Game", and fetch the product ID.<br>
**Example Request:** <a href="https://www.nexarda.com/api/v3/search?type=games&q=Example+Game" target="_blank">https://www.nexarda.com/api/v3/search?type=games&q=Example+Game</a><br>
**Example Response:** Please see the example provided below.

```json
{
    "success": true,
    "message": "Showing 50 results for \"Example Game\".",
    "results": {
        "page": 1,
        "pages": 39,
        "shown": 50,
        "total": 1948,
        "items": [
            {
                "type": "Game",
                "title": "Example Game (2008)",
                "text": "This game is currently unavailable",
                "slug": "/games/example-game-(2457)",
                "image": "...",
                "game_info": {
                    "id": "2457",
                    "name": "Example Game",
                    "short_desc": "...",
                    "release_date": 1218641841,
                    "upcoming": false,
                    "delisted": false,
                    "cancelled": false,
                    "spotlight": true,
                    "lowest_price": 21.50,
                    "highest_discount": 35,
                    "developers": [708],
                    "publishers": [1543],
                    "platforms": [
                        {
                            "name": "Steam",
                            "slug": "steam",
                            "icon": "fab fa-steam"
                        },
                        ...
                    ],
                    "age_ratings": [
                        {
                            "id": "esrb-mature",
                            "name": "ESRB Mature (17+)"
                        },
                        ...
                    ]
                }
            },
            ...
        ]
    }
}
```

**Query Strings:** You can also use query strings to modify the response or add additional search criteria.<br>
Here is a list of query strings you can use with this endpoint:
* `q` - The search term e.g. "Example Game".
* `type` - Search for a specific type of product (allowed values: games, franchises, users, consoles, summary).
* `currency` - Show prices in a specific currency (allowed values: GBP, EUR, USD).
* `output` - Returns the response in a specific format (allowed values: json, html).
* `page` - Jump to a specific page number (has no effect when `type` is set to "summary").

***

## Product Details
To get details for a specific product e.g. the [Dark Souls Remastered](https://www.nexarda.com/games/dark-souls-remastered-(101)) video game by [FromSoftware](https://www.nexarda.com/studios/fromsoftware-(43)) we simply find the ID (#101) and pass it to this endpoint below.

```
$ curl https://www.nexarda.com/api/v3/product?type=game&id=101&currency=GBP

//We can then parse the JSON and fetch the product details.
//JSON path for game name: "$.product.name" --> "Dark Souls Remastered".
```

## Product Prices
To fetch all the prices (offers) of a video game use this endpoint below.

```
$ curl https://www.nexarda.com/api/v3/prices?type=game&id=913&currency=USD

//We can then loop through the list of offers by retailers to show prices directly in your web app.
```