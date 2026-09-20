# Endpoint Details

| &nbsp; | Value / Description |
| -------------: | :------------- |
| **Endpoint Description:** | Fetches the list of website development changelog entries. |
| **Endpoint URL:** | <a href="https://www.nexarda.com/api/v3/changelog" target="_blank">https://www.nexarda.com/api/v3/changelog</a> |
| **Example Usage:** | I want to get the full list of changelog entries to see new features and bug fixes on the platform. |
| **Example Request:** | <a href="https://www.nexarda.com/api/v3/changelog" target="_blank">https://www.nexarda.com/api/v3/changelog</a> |
| **Request Methods:** | `GET` |
| **Response Formats:** | `JSON` |
| **API Restrictions:** | 🌎 Public (No API Key Required) |
| **CORS Supported:** | ✅ Yes |

# Try It Yourself

You can run this endpoint with a <a href="https://www.postman.com" target="_blank">Postman</a> account in our <a href="https://www.postman.com/nexarda/nexarda-public-api-examples/collection/43991332-86a4ac66-4954-4d7a-81b9-1b540e410c7f" target="_blank">Public API Examples</a> collection.

<a href="https://www.postman.com/nexarda/nexarda-public-api-examples/request/re8t5t3" title="Run in Postman" target="_blank"><img src="https://imgcdn1.nexarda.com/main/static/extra/api-postman-button.png" alt="Run in Postman"></a>

# Example Response

This is an example response from the provided example request. The actual response may differ - please refer to the Postmark test for this endpoint to see live response formats, as this endpoint may have changed or added new data since documentation was written.

```jsonc
{
    "success": true,
    "code": "changelog_displayed", //See below for possible codes.
    "message": "Here are the website changelog entries.",
    "entries": [
        {
            "id": 142,
            "type": "ADDED",
            "text": "Studio pages now suggest other companies below, so you can continue browsing other game studios. These are randomised results.",
            "timestamp": 1789930018
        },
        //This list will continue...
    ],
    "types": [
        {
            "id": "NEW FEATURE",
            "text": "🚀 New Feature"
        },
        //This list will continue...
    ],
    "url": "https://www.nexarda.com/pages/website-changelog"
}
```

# Response Codes

Each response will return a JSON `code` value of one of the following:

* ✅ `changelog_displayed` - The list of changelog entries were returned without issues.