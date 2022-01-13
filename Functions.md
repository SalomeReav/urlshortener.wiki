# Implemented functions 

The project offers a set of functionalities:
* **Create a short URL**. See in `core` the use case `CreateShortUrlUseCase` and in `delivery` the REST
  controller `UrlShortenerController`. Also inside the case `CreateShortUrlUseCase` is checked the  reachability and security(Google Safe Browsing) of the link. 

* **Redirect to a URL**. See in `core` the use case `RedirectUseCase` and in `delivery` the REST
  controller `UrlShortenerController`.

* **Log redirects**. See in `core` the use case `LogClickUseCase` and in `delivery` the REST
  controller `UrlShortenerController`.

* **Create a QrCode URL**. See in `core` the use case `CreateQrCodeUseCase` and in `delivery` the REST
  controller `UrlShortenerController`.

* **Get QrCode Image**. See in `core` the use case `GetQrImageUseCase` and in `delivery` the REST
  controller `UrlShortenerController`.

* **Get Clicks Number**. See in `core` the use case `GetClicksNumberUseCase` and in `delivery` the REST
  controller `UrlShortenerController`.

* **Get Clicks By Day**. See in `core` the use case `GetClicksDayUseCase` and in `delivery` the REST
  controller `UrlShortenerController`.

* **Get Users Clicks**. See in `core` the use case `GetUsersCountUseCase` and in `delivery` the REST
  controller `UrlShortenerController`.

The objects in the domain are:

* `ShortUrl`: the minimum information about a short url
* `Redirection`:  the remote URI and the redirection mode
* `ShortUrlProperties`: a handy way to extend data about a short url
* `Click`: the minimum data captured when a redirection is logged
* `ClickProperties`: a handy way to extend data about a click
* `QrCode`:  the minimum information about a qrcode

