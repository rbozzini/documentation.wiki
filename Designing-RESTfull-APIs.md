# Designing RESTfull APIs

## Modeling activities to verbs and actions

| resource | HTTP verbs |  |
| --- | --- | --- |
| list items | GET items |  |
| view items | GET item |  |
| create cart | POST cart |  |
| add item to cart | PUT cart |  |
| check out (cart to order) | POST cart |  |
| create an order |  | probably done by checkout |
| view an order | GET order |  |
| cancel an order | POST order | Not delete but change status |

## HTTP headers and response codes

```
$ curl -I https://api.github.com
HTTP/1.1 200 OK
Date: Sat, 15 Feb 2020 17:04:15 GMT
Content-Type: application/json; charset=utf-8
Content-Length: 2308
Server: GitHub.com
Status: 200 OK
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 59
X-RateLimit-Reset: 1581789855
Cache-Control: public, max-age=60, s-maxage=60
Vary: Accept
ETag: "c6bac8870a7f94b08b440c3d5873c9ca"
X-GitHub-Media-Type: github.v3; format=json
Access-Control-Expose-Headers: ETag, Link, Location, Retry-After, X-GitHub-OTP, X-RateLimit-Limit, X-RateLimit-Remaining, X-RateLimit-Reset, X-OAuth-Scopes, X-Accepted-OAuth-Scopes, X-Poll-Interval, X-GitHub-Media-Type
Access-Control-Allow-Origin: *
Strict-Transport-Security: max-age=31536000; includeSubdomains; preload
X-Frame-Options: deny
X-Content-Type-Options: nosniff
X-XSS-Protection: 1; mode=block
Referrer-Policy: origin-when-cross-origin, strict-origin-when-cross-origin
Content-Security-Policy: default-src 'none'
Vary: Accept-Encoding, Accept, X-Requested-With
X-GitHub-Request-Id: FB9E:3AA51:3050E40:399C68C:5E48248F
```

| HTTP response code | info |
| --- | --- | 
| **1XX** | Informational |
| **2XX** | Success |
| 200 | OK |
| 201 | created |
| 202 | accepted |
| 204 | no content |
| **3XX** | redirect |
| 301 | moved permanently |
| 302 | moved temporary |
| **4XX** | client error |
| 400 | bad request |
| 401 | auth is required |
| 403 | forbidden |
| 404 | not found |
| **5XX** | server error |

Don't create your own response code!