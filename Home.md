<a href="https://www.nexarda.com/"><img src="https://imgcdn1.nexarda.com/main/static/branding/logo.svg" width="420"></a>

Welcome to the official <a href="https://www.nexarda.com/">NEXARDA™</a> API Documentation. Here you will learn how to use our API endpoints and allow your web apps to take full advantage of the vast features and data we have to offer in our database. Whether its websites, chat bots, mobile apps or software - you can interact with our API in any programming language you wish! All API requests are to be made using the secure HTTPS scheme (we don't support HTTP requests - they will be upgraded automatically).

# Getting Started
Our RESTful JSON API is free for all to use. With our API endpoints you can obtain information about video games, franchises, studios (companies), consoles & gear, users, & more! Our current API version is <a href="https://github.com/NEXARDA/NEXARDA/wiki/NEXARDA%E2%84%A2-API-v3">Version 3</a>, which has the most stable and efficient endpoints to return data.

# Authentication
Please take note of the following:
* No user account or authentication is required to access the majority of our API endpoints.
* CORS requests are blocked on certain API endpoints for security reasons.
* For API endpoints which require an API key, send the `X-API-Key` HTTP header in your request.
* To request an API key (or change your current one) please contact us via email: <a href="mailto:devteam@nexarda.com">devteam@nexarda.com</a>

# Rate Limits
In terms of rate limits there are no request limits applied, however if we feel our servers are being attacked or flooded by specific IP addresses we will block/limit accordingly.

# Pagination
Results in some API endpoints can appear on multiple pages, so you will need to loop through each page until you find the item you want. You can use the "page" query string e.g. `?page=3` in the URL to specify a page number. In the JSON response you will see the amount of pages returned. You cannot specify the amount of results per page as this is controlled by us.

# Commercial Licence
If you're building an app/website and want to integrate our data directly via custom API endpoints, or plan to use your own affiliate links, you will need a Commercial API Licence - please get in touch <a href="mailto:devteam@nexarda.com">via email</a> with a request outlining your requirements. This is a paid option, where we invoice you via PayPal, with a fixed monthly price (£15.00 GBP) that unlocks exclusive perks.

# API Pricing Tiers
Here is a table outlining the different perks for each tier.

| Feature | Free (No API Key) | Free (With API Key) | Commercial API Licence | 
| :-------------- | :-------------: | :-------------: | :-------------: |
| Access to basic endpoints | ✅ | ✅ | ✅ |
| Unlimited API calls | ✅ | ✅ | ✅ |
| Embed widgets & full customisability | ✅ | ✅ | ✅ |
| Monitor usage & attach to a user account | — | ✅ | ✅ |
| Data feeds endpoint access | — | ✅ | ✅ |
| Your own custom API endpoints | — | — | ✅ |
| Use your own affiliate links | — | — | ✅ |
| One-on-one direct technical API help | — | — | ✅ |