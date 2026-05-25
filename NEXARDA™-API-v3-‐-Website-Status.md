# Endpoint Details

| &nbsp; | Value / Description |
| -------------: | :------------- |
| **Endpoint Description:** | Fetches the service status of NEXARDA™. |
| **Endpoint URL:** | <a href="https://www.nexarda.com/api/v3/status" target="_blank">https://www.nexarda.com/api/v3/status</a> |
| **Example Usage:** | I want to check if the service is currently operational. |
| **Example Request:** | <a href="https://www.nexarda.com/api/v3/status" target="_blank">https://www.nexarda.com/api/v3/status</a> |
| **Request Methods:** | `GET` |
| **Response Formats:** | `JSON` |
| **API Restrictions:** | 🌎 Public (No API Key Required) |
| **CORS Supported:** | ✅ Yes |

# Try It Yourself

You can run this endpoint with a <a href="https://www.postman.com" target="_blank">Postman</a> account in our <a href="https://www.postman.com/nexarda/nexarda-public-api-examples/collection/43991332-86a4ac66-4954-4d7a-81b9-1b540e410c7f" target="_blank">Public API Examples</a> collection.

<a href="https://www.postman.com/nexarda/request/43991332-5f6b69c5-ae97-4e53-a693-e9f86d30b14a" title="Run in Postman" target="_blank"><img src="https://imgcdn1.nexarda.com/main/static/extra/api-postman-button.png" alt="Run in Postman"></a>

# Example Response

This is an example response from the provided example request. The actual response may differ - please refer to the Postmark test for this endpoint to see live response formats, as this endpoint may have changed or added new data since documentation was written.

```jsonc
{
    "success": true,
    "code": "status_found", //See below for possible codes.
    "online": true,
    "under_development": false,
    "reason": "..."
}
```

# Response Codes

Each response will return a JSON `code` value of one of the following:

* ✅ `status_found` - The website status was returned without issues.