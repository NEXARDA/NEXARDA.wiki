# Available Endpoints
* [Website Status](#website-status)
* [Retailers List](#retailers-list)
* [Product Search](#product-search)
* [Product Details](#product-details)
* [Product Prices (Offers)](#product-prices)
* [Random Product Image](#random-product-image)

***

## Website Status
To get the current website status please use this endpoint below.

```
$ curl https://www.nexarda.com/api/v3/status

//We can then get the website status: "$.online" --> true.
```

## Search
To search for items by search term e.g. all video games matching "call of duty" you can pass the search term to this endpoint below.
The following types are available: games, franchises, studios, consoles, users

```
$ curl https://www.nexarda.com/api/v3/search?type=games&q=call+of+duty&currency=EUR

//We can then loop through the results of all video games matching the search term.
```

## Product Details
To get details for a specific product e.g. the [Dark Souls Remastered](https://www.nexarda.com/games/dark-souls-remastered-(101)) video game by [FromSoftware](https://www.nexarda.com/studios/fromsoftware-(43)) we simply find the ID (#101) and pass it to this endpoint below.

```
$ curl https://www.nexarda.com/api/v3/product?type=game&id=101&currency=GBP

//We can then parse the JSON and fetch the product details.
//JSON path for game name: "$.product.name" --> "Dark Souls Remastered".
```

## Product Prices
To fetch all the prices (offers) of a video game use this endpoint below.

```
$ curl https://www.nexarda.com/api/v3/prices?type=game&id=913&currency=USD

//We can then loop through the list of offers by retailers to show prices directly in your web app.
```