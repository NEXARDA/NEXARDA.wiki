# Endpoint Details

| &nbsp; | Value / Description |
| -------------: | :------------- |
| **Endpoint Description:** | Checks the current user session (this endpoint is mainly used internally). |
| **Endpoint URL:** | <a href="https://www.nexarda.com/api/v3/session" target="_blank">https://www.nexarda.com/api/v3/session</a> |
| **Example Usage:** | I want to validate my current session and check for any unread notifications. |
| **Example Request:** | <a href="https://www.nexarda.com/api/v3/session" target="_blank">https://www.nexarda.com/api/v3/session</a> |
| **Request Methods:** | `GET` |
| **Response Formats:** | `JSON` |
| **API Restrictions:** | 🔐 Internal (No API Key Required) |
| **CORS Supported:** | ❌ No |

# Try It Yourself

You can run this endpoint with a <a href="https://www.postman.com" target="_blank">Postman</a> account in our <a href="https://www.postman.com/nexarda/nexarda-public-api-examples/collection/43991332-86a4ac66-4954-4d7a-81b9-1b540e410c7f" target="_blank">Public API Examples</a> collection.

<a href="https://www.postman.com/nexarda/nexarda-public-api-examples/request/1hxtn6c" title="Run in Postman" target="_blank"><img src="https://imgcdn1.nexarda.com/main/static/extra/api-postman-button.png" alt="Run in Postman"></a>

# Example Response

This is an example response from the provided example request. The actual response may differ - please refer to the Postmark test for this endpoint to see live response formats, as this endpoint may have changed or added new data since documentation was written.

```jsonc
{
    "success": true,
    "code": "session_refreshed", //See below for possible codes.
    "logged_in": true,
    "form_security_token": "...",
    "unread_notifications": 0
}
```

# Response Codes

Each response will return a JSON `code` value of one of the following:

* ✅ `session_refreshed` - The session was refreshed and validated without issues.