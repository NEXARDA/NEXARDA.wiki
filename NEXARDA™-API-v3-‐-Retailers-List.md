# Endpoint Details

| &nbsp; | Value / Description |
| -------------: | :------------- |
| **Endpoint Description:** | Fetches the list of all approved NEXARDA™ retailers. |
| **Example Usage:** | I want to get the full list of retailers, and loop through the results. |
| **Endpoint URL:** | <a href="https://www.nexarda.com/api/v3/retailers" target="_blank">https://www.nexarda.com/api/v3/retailers</a> |
| **Request Methods:** | `GET` |
| **Response Formats:** | `JSON` |
| **API Restrictions:** | 🌎 Public (No API Key Required) |
| **CORS Supported:** | ✅ Yes |

# Try It Yourself
You can run this endpoint with a <a href="https://www.postman.com" target="_blank">Postman</a> account in our <a href="https://www.postman.com/nexarda/nexarda-public-api-examples/collection/43991332-86a4ac66-4954-4d7a-81b9-1b540e410c7f" target="_blank">Public API Examples</a> collection.

<a href="https://www.postman.com/nexarda/nexarda-public-api-examples/request/bfhqr3k" title="Run in Postman" target="_blank"><img src="https://imgcdn1.nexarda.com/main/static/extra/api-postman-button.png" alt="Run in Postman"></a>

# Example Response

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