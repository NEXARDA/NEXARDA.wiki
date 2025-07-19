<a href="https://www.nexarda.com/"><img src="https://imgcdn1.nexarda.com/main/static/branding/logo.svg" width="420"></a>

Welcome to the official NEXARDA™ API Documentation. Here you will learn how to use our API endpoints and allow your web apps to take full advantage of the vast features and data we have to offer in our database. Whether its websites, chat bots, mobile apps or software - you can interact with our API in any programming language you wish! All API requests are to be made using the secure HTTPS scheme (we don't support HTTP requests - they will be upgraded automatically).

# Getting Started
Our JSON-based HTTP REST API is free for all to use. With our API endpoints you can obtain information about video games, franchises, studios (companies), consoles & gear, users & more! Our current API version is Version 3, which has the most stable and efficient endpoints to return data. In future, we may introduce newer and faster endpoints (but please be aware that response formats can change - always check before upgrading in a production environment).

# Authentication
Please take note of the following:
* No user account registration or authentication is required for access to the majority of our API endpoints.
* CORS requests are blocked on certain API endpoints for security reasons.
* For API endpoints which require an API key, please send the `X-API-Key` HTTP header with your request containing your key.
* To request an API key (or change your current one) please contact us via email: <a href="mailto:devteam@nexarda.com">devteam@nexarda.com</a>

# Rate Limits
In terms of rate limits there are no request limits applied, however if we feel our servers are being attacked or flooded by specific IP addresses we will block/limit accordingly.

# Pagination
Results in some API endpoints can appear on multiple pages, so you will need to loop through each page until you find the item you want. You can use the "page" query string e.g. `?page=3` in the URL to specify a page number. In the JSON response you will see the amount of pages returned. You cannot specify the amount of results per page as this is controlled by us.