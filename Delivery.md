The above functionality is available through a simple API:

* `POST /api/link` which creates a short URL and a qrcode URL(if specified) from data send by a form. Also checks reachability and security of the link throught Google Safe Browsing API. 
* `GET /tiny-{id}` where `id` identifies the short url, deals with redirects, and logs use (i.e. clicks).
* `GET /qr/{id}` where `id` identifies the qrCode, returns a qrcode containing the short URL.
* `GET /{id}.json` where `id` identifies the short url, returns a json with clicks information.

In addition, `GET /` returns the landing page of the system.
