# Endpoint Details

| &nbsp; | Value / Description |
| -------------: | :------------- |
| **Endpoint Description:** | Fetches the list of all approved NEXARDA™ retailers. |
| **Endpoint URL:** | <a href="https://www.nexarda.com/api/v3/retailers" target="_blank">https://www.nexarda.com/api/v3/retailers</a> |
| **Example Usage:** | I want to get the full list of retailers, and loop through the results. |
| **Example Request:** | <a href="https://www.nexarda.com/api/v3/retailers" target="_blank">https://www.nexarda.com/api/v3/retailers</a> |
| **Request Methods:** | `GET` |
| **Response Formats:** | `JSON` |
| **API Restrictions:** | 🌎 Public (No API Key Required) |
| **CORS Supported:** | ✅ Yes |

# Try It Yourself

You can run this endpoint with a <a href="https://www.postman.com" target="_blank">Postman</a> account in our <a href="https://www.postman.com/nexarda/nexarda-public-api-examples/collection/43991332-86a4ac66-4954-4d7a-81b9-1b540e410c7f" target="_blank">Public API Examples</a> collection.

<a href="https://www.postman.com/nexarda/nexarda-public-api-examples/request/bfhqr3k" title="Run in Postman" target="_blank"><img src="https://imgcdn1.nexarda.com/main/static/extra/api-postman-button.png" alt="Run in Postman"></a>

# Example Response

This is an example response from the provided example request. The actual response may differ - please refer to the Postmark test for this endpoint to see live response formats, as this endpoint may have changed or added new data since documentation was written.

```jsonc
{
    "success": true,
    "code": "retailers_found", //See below for possible codes.
    "retailers": [
        {
            "id": 1,
            "name": "2Game",
            "slug": "2game",
            "images": {
                "icon": "https://imgcdn1.nexarda.com/main/static/game-stores/2game.png",
                "logo": "https://imgcdn1.nexarda.com/main/static/game-stores/2game-large.png"
            },
            "type": "Official Store",
            "is_official_store": true,
            "is_affiliate": true,
            "description": "As an official authorized digital retailer we have a digital distribution agreement with the publishers, granting us the rights to sell their products.",
            "css_class": "store--twogame",
            "website": "https://2game.com/",
            "previous_names": [],
            "alt_names": [],
            "founded": 2014,
            "coupons": [
                {
                    "code": "NEXARDA",
                    "terms": "Should work on everything.",
                    "discount": 5,
                    "is_valid": true
                }
            ],
            "is_searchable_marketplace": false,
            "total_purchase_links": {
                "all": 912,
                "games": 912,
                "consoles": 0
            }
        },
        //This list will continue...
    ]
}
```

# Response Codes

Each response will return a JSON `code` value of one of the following:

* ✅ `retailers_found` - The list of retailers was returned without issues.