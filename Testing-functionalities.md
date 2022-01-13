* For test qrCode service:

```shell
curl -v -d "url=http://www.unizar.es/" -d "createQR=true" http://localhost:8080/api/link
*   Trying ::1...
* TCP_NODELAY set
* Connected to localhost (::1) port 8080 (#0)
> POST /api/link HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.55.1
> Accept: */*
> Content-Length: 39
> Content-Type: application/x-www-form-urlencoded
>
* upload completely sent off: 39 out of 39 bytes
< HTTP/1.1 201
< Location: http://localhost:8080/tiny-6bb9db44
< Content-Type: application/json
< Transfer-Encoding: chunked
< Date: Tue, 30 Nov 2021 19:02:32 GMT
<
{"url":"http://localhost:8080/tiny-6bb9db44","qr":"http://localhost:8080/qr/6bb9db44","properties":{"safe":true}}* Connection #0 to host localhost left intact
```

And navigate to the qr url:

```shell
curl -v http://localhost:8080/qr/6bb9db44
*   Trying ::1...
* TCP_NODELAY set
* Connected to localhost (::1) port 8080 (#0)
> GET /qr/6bb9db44 HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.55.1
> Accept: */*
>
< HTTP/1.1 200
< Content-Type: image/png
< Content-Length: 8323
< Date: Tue, 30 Nov 2021 19:03:23 GMT   
```

* For test clicksInfo service:

```shell
curl -v http://localhost:8080/6bb9db44.json
*   Trying ::1...
* TCP_NODELAY set
* Connected to localhost (::1) port 8080 (#0)
> GET /6bb9db44.json HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.55.1
> Accept: */*
>
< HTTP/1.1 200
< Content-Type: application/json
< Transfer-Encoding: chunked
< Date: Thu, 02 Dec 2021 12:25:47 GMT
<
{"clicks":0,"users":0,"clicksByDay":{}}* Connection #0 to host localhost left intact
```
* For test reachability
```shell
curl -v -d "url=http://www.unizar.es/" http://localhost:8080/api/link
*   Trying ::1...
* TCP_NODELAY set
* Connected to localhost (::1) port 8080 (#0)
> POST /api/link HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.55.1
> Accept: */*
> Content-Length: 25
> Content-Type: application/x-www-form-urlencoded
>
* upload completely sent off: 25 out of 25 bytes
< HTTP/1.1 201
< Location: http://localhost:8080/tiny-6bb9db44
< Content-Type: application/json
< Transfer-Encoding: chunked
< Date: Thu, 13 Jan 2022 17:36:44 GMT
<
{"url":"http://localhost:8080/tiny-6bb9db44","qr":null,"properties":{"safe":true}}* Connection #0 to host localhost left intact
```

And now, we can navigate to the shortened URL
```shell
curl -v http://localhost:8080/tiny-6bb9db44
*   Trying ::1:8080...
* Connected to localhost (::1) port 8080 (#0)
> GET /tiny-6bb9db44 HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.71.1
> Accept: */*
> 
* Mark bundle as not supporting multiuse
< HTTP/1.1 307 
< Location: http://www.unizar.es/
< Content-Length: 0
< Date: Tue, 28 Sep 2021 17:07:34 GMT
< 
* Connection #0 to host localhost left intact
```

