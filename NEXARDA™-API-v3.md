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
**Endpoint URL:** <a href="https://www.nexarda.com/api/v3/status" target="_blank">https://www.nexarda.com/api/v3/status</a><br>
**Description:** Fetches the service status of NEXARDA™.<br>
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
**Endpoint URL:** <a href="https://www.nexarda.com/api/v3/retailers" target="_blank">https://www.nexarda.com/api/v3/retailers</a><br>
**Description:** Fetches the list of currently active approved NEXARDA™ retailers.<br>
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

## Search
To search for items by search term e.g. all video games matching "call of duty" you can pass the search term to this endpoint below.
The following types are available: games, franchises, studios, consoles, users

```
$ curl https://www.nexarda.com/api/v3/search?type=games&q=call+of+duty&currency=EUR

//We can then loop through the results of all video games matching the search term.
```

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