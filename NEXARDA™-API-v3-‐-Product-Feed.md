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
            "id": 3769,
            "name": "007 First Light",
            "slug": "/games/007-first-light-(3769)",
            "prices": {
                "GBP": 38.04,
                "EUR": 42.5,
                "USD": 50.63
            },
            "discounts": {
                "GBP": 13,
                "EUR": 13,
                "USD": 13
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
* ❌ `invalid_api_key` - Please provide your API key or contact us for one.