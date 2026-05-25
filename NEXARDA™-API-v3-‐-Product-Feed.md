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
| **Special Notes:** | Each item in the `items` list has different keys depending on the `type` filter passed. |

# Try It Yourself

You can run this endpoint with a <a href="https://www.postman.com" target="_blank">Postman</a> account in our <a href="https://www.postman.com/nexarda/nexarda-public-api-examples/collection/43991332-86a4ac66-4954-4d7a-81b9-1b540e410c7f" target="_blank">Public API Examples</a> collection.

<a href="#" title="Run in Postman" target="_blank"><img src="https://imgcdn1.nexarda.com/main/static/extra/api-postman-button.png" alt="Run in Postman"></a>

# Example Response

```jsonc
coming soon
```

# Response Codes

Each response will return a JSON `code` value of one of the following:

* ✅ `games_feed_built` - The video games & bundles data feed was returned without issues.
* ✅ `consoles_feed_built` - The consoles & gaming gear data feed was returned without issues.
* ❌ `invalid_api_key` - Please provide your API key or contact us for one.