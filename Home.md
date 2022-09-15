# Introduction
<a href="https://www.nexarda.com/"><img src="https://imgcdn1.nexarda.com/main/static/branding/logo.svg" width="420"></a>

Welcome to the official NEXARDA™ API Documentation. Here you will learn how to use our API endpoints and allow your web apps to take full advantage of the vast features and data we have to offer in our database of video game related content. Whether its websites, chat bots or software - you can interact with our RESTful JSON API endpoints in any programming language you wish to use!

# Contents
* [Getting Started](#getting-started)
* [Authentication](#authentication)
* [Rate Limits](#rate-limits)
* [Pagination](#pagination)
* [Examples](#examples)
* [NEXARDA™ API v3](NEXARDA%E2%84%A2-API-v3)

# Getting Started
Our RESTful JSON API is free to use for all. With it you can obtain information about video games, franchises, studios (companies), consoles & gear, users & more! Soon, you will also have the ability to embed products on your own website without knowledge of programming languages. More info will be made available at a later date.

# Authentication
No registration or authentication is required. CORS requests are blocked for security reasons.

# Rate Limits
In terms of rate limits there are no request limits applied, however if we feel our servers are being attacked or flooded by specific IP addresses we will block/limit accordingly.

# Pagination
Results can appear on multiple pages, so you will need to loop through each page until you find the item you want. You can use the "page" query string e.g. "?page={page}" in the URL to specify a page number. In the JSON response you will see the amount of pages returned. You cannot specify the amount of results per page, this is controlled by us and may change.

# Examples
Let's start with an example request to the product search endpoint where we search for all games matching the name "Minecraft Dungeons" and fetch the current price information in the "USD" currency. Please note there may be multiple results and more than 1 video game with that name so we should loop through each result until we find the one we're looking for (e.g. by ID #681 which is [Minecraft Dungeons](https://www.nexarda.com/games/minecraft-dungeons-(681)) by [Mojang](https://www.nexarda.com/studios/mojang-(14))).

```
$ curl https://www.nexarda.com/api/v3/search?type=games&q=Minecraft%20Dungeons&currency=USD

//We can then parse the JSON and fetch the latest price e.g. "$18.00".
//JSON path for lowest price: "$.results.items[0].game_info.lowest_price".
```