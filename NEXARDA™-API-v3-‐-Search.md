# Endpoint Details

| &nbsp; | Value / Description |
| -------------: | :------------- |
| **Endpoint Description:** | Search for products, users, and more on the NEXARDA™ platform. |
| **Endpoint URL:** | <a href="https://www.nexarda.com/api/v3/search" target="_blank">https://www.nexarda.com/api/v3/search</a> |
| **Example Usage:** | I want to search for all video games matching the term 'DOOM Eternal' to find the video game <a href="https://www.nexarda.com/games/doom-eternal-(71)" target="_blank">DOOM Eternal</a>. |
| **Example Request:** | <a href="https://www.nexarda.com/api/v3/search?type=games&q=DOOM%20Eternal" target="_blank">https://www.nexarda.com/api/v3/search?type=games&q=DOOM%20Eternal</a> |
| **Request Methods:** | `GET` |
| **Response Formats:** | `JSON` |
| **API Restrictions:** | 🌎 Public (No API Key Required) |
| **CORS Supported:** | ✅ Yes |
| **Special Notes:** | Each item in the `results` object can have different keys depending on the `type` filter passed.<br>Each item in the `results.items` list can have different keys depending on the `type` filter passed. |

# Try It Yourself

You can run this endpoint with a <a href="https://www.postman.com" target="_blank">Postman</a> account in our <a href="https://www.postman.com/nexarda/nexarda-public-api-examples/collection/43991332-86a4ac66-4954-4d7a-81b9-1b540e410c7f" target="_blank">Public API Examples</a> collection.

<a href="https://www.postman.com/nexarda/nexarda-public-api-examples/request/43991332-542438db-3877-423b-a825-af7d762adfc7" title="Run in Postman" target="_blank"><img src="https://imgcdn1.nexarda.com/main/static/extra/api-postman-button.png" alt="Run in Postman"></a>

# Example Response

This is an example response from the provided example request. The actual response may differ - please refer to the Postmark test for this endpoint to see live response formats, as this endpoint may have changed or added new data since documentation was written.

```jsonc
{
    "success": true,
    "code": "results_returned", //See below for possible codes.
    "message": "Showing 1 result for \"DOOM Eternal\".",
    "results": {
        "page": 1,
        "pages": 1,
        "shown": 1,
        "total": 1,
        "items": [
            {
                "type": "Game",
                "title": "DOOM Eternal (2020)",
                "text": "Prices start at £4.29 (up to 78% off).",
                "slug": "/games/doom-eternal-(71)",
                "image": "https://imgcdn1.nexarda.com/uploads/handler.gz?compress=v1&width=328&height=440&fit=cover&padding=0&bg=&url=https%3A%2F%2Fimgcdn1.nexarda.com%2Fuploads%2F-%2F2021%2F1612472749-f08bccc256c6c2480324815327d0392b1746b9c38fdcd03eb644d702ecbfb70d.png&default=nexarda.game.cover",
                "game_info": {
                    "id": 71,
                    "name": "DOOM Eternal",
                    "short_desc": "Hell’s armies have invaded Earth. Become the Slayer in an epic single-player campaign to conquer demons across dimensions and stop the final destruction of humanity. The only thing they fear... is you.",
                    "release_date": 1584662400,
                    "upcoming": false,
                    "delisted": false,
                    "cancelled": false,
                    "spotlight": false,
                    "lowest_price": 4.29,
                    "highest_discount": 78,
                    "developers": [
                        44,
                        394
                    ],
                    "publishers": [
                        35
                    ],
                    "platforms": [
                        {
                            "name": "Steam",
                            "slug": "steam",
                            "icon": "fab fa-steam"
                        },
                        {
                            "name": "Xbox",
                            "slug": "xbox",
                            "icon": "fab fa-xbox"
                        },
                        {
                            "name": "PlayStation",
                            "slug": "playstation",
                            "icon": "fab fa-playstation"
                        },
                        {
                            "name": "Xbox Play Anywhere",
                            "slug": "xbox-play-anywhere",
                            "icon": "fak fa-xbox-play-anywhere"
                        },
                        {
                            "name": "Nintendo",
                            "slug": "nintendo",
                            "icon": "fak fa-nintendo"
                        },
                        {
                            "name": "GOG",
                            "slug": "gog",
                            "icon": "fak fa-gog"
                        }
                    ],
                    "age_ratings": [
                        {
                            "id": "esrb-mature",
                            "name": "ESRB Mature (17+)"
                        },
                        {
                            "id": "pegi-18",
                            "name": "PEGI 18"
                        }
                    ]
                }
            },
            //This list will continue...
        ],
        "items_per_page": 50,
        "pagination": "<div class=\"pagination-buttons\" data-animate=\"up\"><button type=\"button\" aria-current=\"page\" class=\"button selected\" >1</button></div>"
    }
}
```

# Response Codes

Each response will return a JSON `code` value of one of the following:

* ✅ `results_returned` - The search results (for a specific type) were returned without issues.
* ✅ `summary_results_returned` - The search results (for a summary search) were returned without issues.
* ✅ `user_game_ideas_returned` - The list of user suggested video games were returned without issues.
* ❌ `invalid_type` - The type of search provided was invalid.
* ❌ `search_term_invalid_length` - The search term provided was an invalid length (must be between 0 and 250 characters).
* ❌ `no_results_found` - No search results were found with the given filters and/or search term.
* ❌ `user_game_ideas_not_enough_followed_games` - The current user must follow more video games to get suggestions.
* ❌ `user_game_ideas_sign_in_required` - The current user must be signed in to use this feature.