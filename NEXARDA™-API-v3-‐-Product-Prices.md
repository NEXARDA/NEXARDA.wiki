# Endpoint Details

| &nbsp; | Value / Description |
| -------------: | :------------- |
| **Endpoint Description:** | Fetches the prices (aka. purchase links or offers) for a specific NEXARDA™ product. |
| **Endpoint URL:** | <a href="https://www.nexarda.com/api/v3/prices" target="_blank">https://www.nexarda.com/api/v3/prices</a> |
| **Example Usage:** | I want to fetch the prices for the video game <a href="https://www.nexarda.com/games/six-days-in-fallujah-(2781)" target="_blank">Six Days in Fallujah</a> in GBP (£). |
| **Example Request:** | <a href="https://www.nexarda.com/api/v3/prices?type=game&id=2781&currency=GBP" target="_blank">https://www.nexarda.com/api/v3/prices?type=game&id=2781&currency=GBP</a> |
| **Request Methods:** | `GET` |
| **Response Formats:** | `JSON` |
| **API Restrictions:** | 🌎 Public (No API Key Required) |
| **CORS Supported:** | ✅ Yes |
| **Special Notes:** | Each item in the `prices` object can have different keys depending on the `type` filter passed.<br>Each item in the `prices.list` list can have different keys depending on the `type` filter passed. |

# Try It Yourself

You can run this endpoint with a <a href="https://www.postman.com" target="_blank">Postman</a> account in our <a href="https://www.postman.com/nexarda/nexarda-public-api-examples/collection/43991332-86a4ac66-4954-4d7a-81b9-1b540e410c7f" target="_blank">Public API Examples</a> collection.

<a href="https://www.postman.com/nexarda/nexarda-public-api-examples/request/un9edu4" title="Run in Postman" target="_blank"><img src="https://imgcdn1.nexarda.com/main/static/extra/api-postman-button.png" alt="Run in Postman"></a>

# Example Response

This is an example response from the provided example request. The actual response may differ - please refer to the Postmark test for this endpoint to see live response formats, as this endpoint may have changed or added new data since documentation was written.

```jsonc
{
    "success": true,
    "code": "game_prices_found", //See below for possible codes.
    "message": "Here are the prices for \"Six Days in Fallujah\".",
    "info": {
        "id": 2781,
        "name": "Six Days in Fallujah",
        "slug": "/games/six-days-in-fallujah-(2781)",
        "cover": "https://imgcdn1.nexarda.com/uploads/-/2023/1691877489-1d62ffa760683e4cc24d551af2961ae9fd0e532d1de3929bea8ef3d262203147.png",
        "banner": "https://imgcdn1.nexarda.com/uploads/-/2023/1691877489-3aea4b90e70fa78520c247bcfa46e539d396ca3724fecf0cbfa8569d0406dc03.png",
        "release": 1687392000
    },
    "prices": {
        "currency": "GBP",
        "currency_symbol": "£",
        "lowest": 12.93,
        "highest": 29.71,
        "max_discount": 35,
        "stores": 20,
        "offers": 20,
        "editions": [
            "Standard Edition"
        ],
        "regions": [
            "Global",
            "Europe"
        ],
        "list": [
            {
                "url": "https://nexarda.co/plg/651?currency=USD",
                "store": {
                    "name": "GamersGate",
                    "image": "https://imgcdn1.nexarda.com/main/static/game-stores/gamersgate.png",
                    "type": "Official Store",
                    "official": true
                },
                "edition": "Standard Edition",
                "edition_full": "Standard Edition FOR:WINDOWS",
                "region": "Global",
                "platform": "Steam",
                "available": true,
                "price": 35.59,
                "discount": 0,
                "coupon": {
                    "available": true,
                    "discount": 11,
                    "code": "NEXARDA",
                    "price_without": 39.99,
                    "terms": "Should work on everything (only works at cart with 1 item max)."
                }
            },
            //This list will continue...
        ]
    }
}
```

# Response Codes

Each response will return a JSON `code` value of one of the following:

* ✅ `game_prices_found` - The prices for the video game or bundle product were returned without issues.
* ✅ `console_prices_found` - The prices for the console or gaming gear product were returned without issues.
* ❌ `invalid_type` - The type of product filter specified is invalid.
* ❌ `game_not_found` - The video game or bundle with the given id was not found.
* ❌ `console_not_found` - The console or gaming gear with the given id was not found.

# Pricing Information

For all purchase link prices displayed, you should know the following negative values:

* `-99` - Means price is unavailable (or unknown).
* `-1` - Means product is out of stock.