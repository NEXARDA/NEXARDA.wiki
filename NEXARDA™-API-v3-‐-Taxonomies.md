# Endpoint Details

| &nbsp; | Value / Description |
| -------------: | :------------- |
| **Endpoint Description:** | Fetches a list of taxonomies of a specific type used by the NEXARDA™ platform. |
| **Endpoint URL:** | <a href="https://www.nexarda.com/api/v3/taxonomies" target="_blank">https://www.nexarda.com/api/v3/taxonomies</a> |
| **Example Usage:** | I want to fetch all the video game features used on the NEXARDA™ platform. |
| **Example Request:** | <a href="https://www.nexarda.com/api/v3/taxonomies?type=game_features" target="_blank">https://www.nexarda.com/api/v3/taxonomies?type=game_features</a> |
| **Request Methods:** | `GET` |
| **Response Formats:** | `JSON` |
| **API Restrictions:** | 🌎 Public (No API Key Required) |
| **CORS Supported:** | ✅ Yes |
| **Special Notes:** | Each response can have different keys depending on the `type` filter passed. |

# Try It Yourself

You can run this endpoint with a <a href="https://www.postman.com" target="_blank">Postman</a> account in our <a href="https://www.postman.com/nexarda/nexarda-public-api-examples/collection/43991332-86a4ac66-4954-4d7a-81b9-1b540e410c7f" target="_blank">Public API Examples</a> collection.

<a href="https://www.postman.com/nexarda/nexarda-public-api-examples/request/skjd2e9" title="Run in Postman" target="_blank"><img src="https://imgcdn1.nexarda.com/main/static/extra/api-postman-button.png" alt="Run in Postman"></a>

# Example Response

This is an example response from the provided example request. The actual response may differ - please refer to the Postmark test for this endpoint to see live response formats, as this endpoint may have changed or added new data since documentation was written.

```jsonc
{
    "success": true,
    "code": "game_features_listed",
    "message": "Here is a list of all video game features.",
    "features": [
        {
            "id": 7,
            "name": "Achievements",
            "icon": "fas fa-trophy",
            "alt_names": [
                "Trophies"
            ],
            "is_featured": false,
            "display_order": 0,
            "mapping_steam": [
                "Steam Achievements"
            ]
        },
        //This list will continue...
    ]
}
```

# Response Codes

Each response will return a JSON `code` value of one of the following:

* ✅ `game_genres_listed` - The list of game genres were returned without issues.
* ✅ `game_features_listed` - The list of game features were returned without issues.
* ✅ `game_age_ratings_listed` - The list of game age ratings were returned without issues.
* ❌ `invalid_type` - The type of taxonomy filter specified is invalid.