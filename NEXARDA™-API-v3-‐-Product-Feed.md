# Endpoint Details

| &nbsp; | Value / Description |
| -------------: | :------------- |
| **Endpoint Description:** | Returns a data feed of all NEXARDA™ items for a specific type (e.g. games or consoles). |
| **Endpoint URL:** | <a href="https://www.nexarda.com/api/v3/feed" target="_blank">https://www.nexarda.com/api/v3/feed</a> |
| **Example Usage:** | I want to get the full list of video games, and cache the results on my server. |
| **Example Request:** | <a href="https://www.nexarda.com/api/v3/feed?type=games" target="_blank">https://www.nexarda.com/api/v3/feed?type=games</a> |
| **Request Methods:** | `GET` |
| **Response Formats:** | `JSON` |
| **API Restrictions:** | 🔑 Restricted (API Key Required) |
| **CORS Supported:** | ❌ No |
| **Special Notes:** | Each item in the `items` list can have different keys depending on the `type` filter passed. |

# Try It Yourself

You can run this endpoint with a <a href="https://www.postman.com" target="_blank">Postman</a> account in our <a href="https://www.postman.com/nexarda/nexarda-public-api-examples/collection/43991332-86a4ac66-4954-4d7a-81b9-1b540e410c7f" target="_blank">Public API Examples</a> collection.

<a href="https://www.postman.com/nexarda/nexarda-public-api-examples/request/6qzsyst" title="Run in Postman" target="_blank"><img src="https://imgcdn1.nexarda.com/main/static/extra/api-postman-button.png" alt="Run in Postman"></a>

# Example Response

This is an example response from the provided example request. The actual response may differ - please refer to the Postmark test for this endpoint to see live response formats, as this endpoint may have changed or added new data since documentation was written.

```jsonc
{
    "success": true,
    "code": "games_feed_built", //See below for possible codes.
    "message": "Video games and bundles feed built successfully with 3,381 items.",
    "items": [
        {
            "id": 2895,
            "type": "game",
            "name": "Like a Dragon Gaiden: The Man Who Erased His Name",
            "cover": "https://imgcdn1.nexarda.com/uploads/-/2025/1764621291-4cea67855e38a5c0597b24a9d3b40eeb937b95dd5074c4e43d67126056ca809d.png",
            "banner": "https://imgcdn1.nexarda.com/uploads/-/2025/1764621291-992063c8f0b04d5712933616fa77a50acf5348aea8e8a2fac3ad5137cc26c7de.png",
            "release_date": 1699488000,
            "short_description": "ERASE YOUR PAST TO PROTECT YOUR FUTURE Once a legendary yakuza, Kazuma Kiryu faked his own death and abandoned his name for the sake of protecting his family. Now, he is thrust into conflict by a mysterious figure attempting to drive him out of hiding.",
            "early_access": false,
            "screenshots": [],
            "website": "https://gaiden.sega.com/",
            "wiki": "https://yakuza.fandom.com/wiki/Like_a_Dragon_Gaiden:_The_Man_Who_Erased_His_Name",
            "discord": "",
            "franchises": [
                {
                    "id": 282,
                    "name": "Yakuza",
                    "slug": "/franchises/yakuza-(282)"
                }
            ],
            "developers": [
                {
                    "id": 787,
                    "name": "RGG Studio",
                    "slug": "/studios/rgg-studio-(787)"
                }
            ],
            "publishers": [
                {
                    "id": 9,
                    "name": "SEGA Corporation",
                    "slug": "/studios/sega-corporation-(9)"
                }
            ],
            "slug": "/games/like-a-dragon-gaiden-the-man-who-erased-his-name-(2895)",
            "prices": {
                "GBP": 3.15,
                "EUR": 3.59,
                "USD": 4.21
            },
            "discounts": {
                "GBP": 78,
                "EUR": 78,
                "USD": 78
            },
            "external_skus": {
                "steam": 2375550,
                "opencritic": 15800
            }
        },
        //This list will continue...
    ]
}
```

# Response Codes

Each response will return a JSON `code` value of one of the following:

* ✅ `games_feed_built` - The video games & bundles data feed was returned without issues.
* ✅ `consoles_feed_built` - The consoles & gaming gear data feed was returned without issues.
* ❌ `forbidden` - Please provide your API key or contact us for one.

# Pricing Information

For all product prices displayed, you should know the following negative values:

* `-1` - Means product is unavailable.