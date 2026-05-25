# Endpoint Details

| &nbsp; | Value / Description |
| -------------: | :------------- |
| **Endpoint Description:** | Fetches the details for a specific NEXARDA™ product. |
| **Endpoint URL:** | <a href="https://www.nexarda.com/api/v3/product" target="_blank">https://www.nexarda.com/api/v3/product</a> |
| **Example Usage:** | I want to fetch the details of the video game <a href="https://www.nexarda.com/games/dark-souls-remastered-(101)" target="_blank">Dark Souls Remastered</a>. |
| **Example Request:** | <a href="https://www.nexarda.com/api/v3/product?type=game&id=101" target="_blank">https://www.nexarda.com/api/v3/product?type=game&id=101</a> |
| **Request Methods:** | `GET` |
| **Response Formats:** | `JSON` |
| **API Restrictions:** | 🌎 Public (No API Key Required) |
| **CORS Supported:** | ✅ Yes |
| **Special Notes:** | Each item in the `product` object can have different keys depending on the `type` filter passed. |

# Try It Yourself

You can run this endpoint with a <a href="https://www.postman.com" target="_blank">Postman</a> account in our <a href="https://www.postman.com/nexarda/nexarda-public-api-examples/collection/43991332-86a4ac66-4954-4d7a-81b9-1b540e410c7f" target="_blank">Public API Examples</a> collection.

<a href="https://www.postman.com/nexarda/nexarda-public-api-examples/request/wdhu1wc" title="Run in Postman" target="_blank"><img src="https://imgcdn1.nexarda.com/main/static/extra/api-postman-button.png" alt="Run in Postman"></a>

# Example Response

This is an example response from the provided example request. The actual response may differ - please refer to the Postmark test for this endpoint to see live response formats, as this endpoint may have changed or added new data since documentation was written.

```jsonc
{
    "success": true,
    "code": "game_found", //See below for possible codes.
    "message": "Video game product found (is valid).",
    "product": {
        "type": "game",
        "id": 101,
        "name": "Dark Souls Remastered",
        "slug": "/games/dark-souls-remastered-(101)",
        "short_desc": "Then, there was fire. Re-experience the critically acclaimed, genre-defining game that started it all. Beautifully remastered, return to Lordran in stunning high-definition detail running at 60fps. Dark Souls Remastered includes the main game plus the Artorias of the Abyss DLC.",
        "images": {
            "cover": "https://imgcdn1.nexarda.com/uploads/-/2021/1639232400-3fd9f4a37b76ed321ae5189902019a828254346a56797d78bf7a04b4705c4940.jpg",
            "banner": "https://imgcdn1.nexarda.com/uploads/-/2021/1639232400-bfdede4f80267fba3eb407af4f2275c24e640553364b29a0e86cdbf1831e74c6.jpg"
        },
        "release": 1527120000,
        "upcoming": false,
        "developers": [
            {
                "id": 19,
                "name": "Bandai Namco Entertainment",
                "slug": "/studios/bandai-namco-entertainment-(19)"
            }
        ],
        "publishers": [
            {
                "id": 43,
                "name": "FromSoftware",
                "slug": "/studios/fromsoftware-(43)"
            },
            {
                "id": 19,
                "name": "Bandai Namco Entertainment",
                "slug": "/studios/bandai-namco-entertainment-(19)"
            }
        ],
        "platforms": [
            "Steam",
            "Xbox One",
            "PlayStation 4",
            "Nintendo Switch"
        ],
        "systems": [
            "PC",
            "Console"
        ],
        "media": {
            "screenshots": [
                "https://imgcdn1.nexarda.com/uploads/-/2021/1614028366-5899b0720a9da7c0ea03cdc240a5ae6b9dcc7dbb0fe11f7f63d4bbbdc77d7a09.jpg",
                "https://imgcdn1.nexarda.com/uploads/-/2021/1614028366-06ebe5469be107b1ab183396b14a66d7c85cbfd7147553bb5be167bf6b22951a.jpg",
                "https://imgcdn1.nexarda.com/uploads/-/2021/1614028366-3d0b7b9b72aab6a20b21af0af69e0eb4e52ba0e164023da9bb551ae1dc94c05b.jpg"
            ],
            "youtube_trailer_ids": [
                "KfjG9ZLGBHE"
            ],
            "raw_trailer_urls": []
        }
    }
}
```

# Response Codes

Each response will return a JSON `code` value of one of the following:

* ✅ `game_found` - The details for the video game or bundle product were returned without issues.
* ✅ `console_found` - The details for the console or gaming gear product were returned without issues.
* ❌ `invalid_type` - The type of product filter specified is invalid.
* ❌ `game_not_found` - The video game or bundle with the given id was not found.
* ❌ `console_not_found` - The console or gaming gear with the given id was not found.