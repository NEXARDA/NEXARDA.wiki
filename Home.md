# Introduction
<a href="https://www.nexarda.com/"><img src="https://imgcdn1.nexarda.com/main/static/branding/logo.svg" width="420"></a>

Welcome to the official NEXARDA™ API Documentation. Here we will provide instructions on how to use and implement our API's for your own websites/services - please note this is a work in progress.

# Contents
* [NEXARDA™ API v2 (Deprecated)](NEXARDA%E2%84%A2-API-v2-(Deprecated))
* [NEXARDA™ API v3](NEXARDA%E2%84%A2-API-v3)

# Getting Started
Our APIs are RESTful JSON services and require no registration or authentication. In terms of rate limits there are no request limits applied, however if we feel our servers are being attacked or flooded by specific IPs we will block them accordingly. Unfortunately, you can not make CORS requests client-side to our APIs - this is to protect signed in users from attacks.

```
# GET /users/defunkt
$ curl https://api.github.com/users/defunkt

> {
>   "login": "defunkt",
>   "id": 2,
>   "node_id": "MDQ6VXNlcjI=",
>   "avatar_url": "https://avatars.githubusercontent.com/u/2?v=4",
>   "gravatar_id": "",
>   "url": "https://api.github.com/users/defunkt",
>   "html_url": "https://github.com/defunkt",
>   ...
> }
```