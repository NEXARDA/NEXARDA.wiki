# Endpoint Details

| &nbsp; | Value / Description |
| -------------: | :------------- |
| **Endpoint Description:** | Attempts to find a specific NEXARDA™ video game or bundle from an external identifier (e.g. Steam App ID). |
| **Endpoint URL:** | <a href="https://www.nexarda.com/api/v3/find" target="_blank">https://www.nexarda.com/api/v3/find</a> |
| **Example Usage:** | I want to find the NEXARDA™ video game <a href="https://www.nexarda.com/games/warhammer-40000-space-marine-2-(2263)" target="_blank">Warhammer 40,000: Space Marine 2</a> by using its <a href="https://store.steampowered.com/app/2183900/" target="_blank">Steam App ID (2183900)</a>. |
| **Example Request:** | <a href="https://www.nexarda.com/api/v3/find?steam=2183900&output=json" target="_blank">https://www.nexarda.com/api/v3/find?steam=2183900&output=json</a> |
| **Request Methods:** | `GET` |
| **Response Formats:** | `HTML (REDIRECT)` `JSON` |
| **API Restrictions:** | 🌎 Public (No API Key Required) |
| **CORS Supported:** | ✅ Yes (JSON Format Only) |

# Try It Yourself

You can run this endpoint with a <a href="https://www.postman.com" target="_blank">Postman</a> account in our <a href="https://www.postman.com/nexarda/nexarda-public-api-examples/collection/43991332-86a4ac66-4954-4d7a-81b9-1b540e410c7f" target="_blank">Public API Examples</a> collection.

<a href="https://www.postman.com/nexarda/nexarda-public-api-examples/request/suz6hpu" title="Run in Postman" target="_blank"><img src="https://imgcdn1.nexarda.com/main/static/extra/api-postman-button.png" alt="Run in Postman"></a>

# Example Response

This is an example response from the provided example request. The actual response may differ - please refer to the Postmark test for this endpoint to see live response formats, as this endpoint may have changed or added new data since documentation was written.

```jsonc
{
    "success": true,
    "code": "game_found", //See below for possible codes.
    "message": "Here is the video game info.",
    "game": {
        "id": 2263,
        "name": "Warhammer 40,000: Space Marine 2"
    }
}
```

# Response Codes

Each response will return a JSON `code` value of one of the following:

* ✅ `game_found` - The video game or bundle information was returned without issues.
* ❌ `game_not_found` - The video game or bundle with the given external product id was not found.