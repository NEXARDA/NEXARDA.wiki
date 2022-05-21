# Introduction
<a href="https://www.nexarda.com/"><img src="https://imgcdn1.nexarda.com/main/static/branding/logo.svg" width="420"></a>

Welcome to the official NEXARDA™ API Documentation. Here we will provide instructions on how to use and implement our API's for your own websites/services - please note this is a work in progress.

# Contents
* [NEXARDA™ API v2 (Deprecated)](NEXARDA%E2%84%A2-API-v2-(Deprecated))
* [NEXARDA™ API v3](NEXARDA%E2%84%A2-API-v3)

# Getting Started
Our APIs are RESTful JSON services and require no registration or authentication. In terms of rate limits there are no request limits applied, however if we feel our servers are being attacked or flooded by specific IPs we will block them accordingly. Unfortunately, you can not make CORS requests client-side to our APIs - this is to protect signed in users from attacks.

Let's start with an example request to the product search endpoint where we search for all games matching the name "Minecraft Dungeons" and fetch the current price information in the "USD" currency. Please note there may be multiple results and more than 1 video game with that name so we should loop through each result until we find the one we're looking for (e.g. by ID #681 which is [Minecraft Dungeons](https://www.nexarda.com/games/minecraft-dungeons-(681)) by [Mojang](https://www.nexarda.com/studios/mojang-(14))).

If we can't find the game on the first page, we can use pagination to check other pages by adding the "?page={page}" query string. You can't modify how many results are shown on each page.

```
$ curl https://www.nexarda.com/api/v3/search?type=games&q=Minecraft%20Dungeons&currency=USD

//We can then parse the JSON and fetch the latest price e.g. "$18.00".
//JSON path for lowest price: "$.results.items[0].game_info.lowest_price".
```