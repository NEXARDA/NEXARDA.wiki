# Endpoints
* [Search](#search)
* [Product Details](#product-details)
* [Product Prices (Offers)](#product-prices)
* [Website Status](#website-status) (Coming Soon)

# Search
...

# Product Details
To get details for a specific product e.g. the [Dark Souls Remastered](https://www.nexarda.com/games/dark-souls-remastered-(101)) video game by [FromSoftware](https://www.nexarda.com/studios/fromsoftware-(43)) we simply find the ID (#101) and pass it to this endpoint below.

```
$ curl https://www.nexarda.com/api/v3/product?type=game&id=101

//We can then parse the JSON and fetch the product details.
//JSON path for game name: "$.product.name".
```