# Endpoint Details

| &nbsp; | Value / Description |
| -------------: | :------------- |
| **Endpoint Description:** | Fetches the details of a specific NEXARDA™ user. |
| **Endpoint URL:** | <a href="https://www.nexarda.com/api/v3/user" target="_blank">https://www.nexarda.com/api/v3/user</a> |
| **Example Usage:** | I want to fetch the details (e.g. followers and online status) of the <a href="https://www.nexarda.com/users/NEXARDA" target="_blank">NEXARDA</a> user. |
| **Example Request:** | <a href="https://www.nexarda.com/api/v3/user?username=NEXARDA" target="_blank">https://www.nexarda.com/api/v3/user?username=NEXARDA</a> |
| **Request Methods:** | `GET` |
| **Response Formats:** | `JSON` |
| **API Restrictions:** | 🌎 Public (No API Key Required) |
| **CORS Supported:** | ✅ Yes |

# Try It Yourself

You can run this endpoint with a <a href="https://www.postman.com" target="_blank">Postman</a> account in our <a href="https://www.postman.com/nexarda/nexarda-public-api-examples/collection/43991332-86a4ac66-4954-4d7a-81b9-1b540e410c7f" target="_blank">Public API Examples</a> collection.

<a href="https://www.postman.com/nexarda/nexarda-public-api-examples/request/wall8fv" title="Run in Postman" target="_blank"><img src="https://imgcdn1.nexarda.com/main/static/extra/api-postman-button.png" alt="Run in Postman"></a>

# Example Response

This is an example response from the provided example request. The actual response may differ - please refer to the Postmark test for this endpoint to see live response formats, as this endpoint may have changed or added new data since documentation was written.

```jsonc
{
    "success": true,
    "code": "user_found", //See below for possible codes.
    "message": "Here are the details of this user.",
    "info": {
        "id": "EE3DXqg2iR1GoOJ4uaWJEvbsKHtUjw8Hx6pTPAq6ea7fgR3n",
        "username": "NEXARDA",
        "custom_title": "Game more, for less!",
        "rank": {
            "id": "STAFF_NEXARDA",
            "label": "NEXARDA",
            "name": "NEXARDA (Staff)",
            "hex": "#32a0ac",
            "staff": true
        },
        "profile_page": "https://www.nexarda.com/users/NEXARDA",
        "join_date": 1536697323,
        "followers": 7,
        "reviews_published": 0,
        "blog_posts_published": 19,
        "games_in_wish_list": 0,
        "games_in_library": 0,
        "verified": true,
        "suspended": false,
        "online_status": "Online"
    }
}
```

# Response Codes

Each response will return a JSON `code` value of one of the following:

* ✅ `user_found` - The details of the user were returned without issues.
* ❌ `user_not_found` - The user could not be found from the given identifier.