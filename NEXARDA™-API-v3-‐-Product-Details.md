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
coming soon
```

# Response Codes

Each response will return a JSON `code` value of one of the following:

* ✅ `game_found` - The details for the video game or bundle product were returned without issues.
* ✅ `console_found` - The details for the console or gaming gear product were returned without issues.
* ❌ `invalid_type` - The type of product filter specified is invalid.
* ❌ `game_not_found` - The video game or bundle with the given id was not found.
* ❌ `console_not_found` - The console or gaming gear with the given id was not found.