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

## Six Constraints

1. **Client-Server architecture**: RESTApi are designed for a client-server architecture
1. **Stateless architecture**: each and every request should be self-contained
1. **Cacheable**: GET, PUT and DELETE should be idempotent, this is cachable. PUSH is not idempotent, so no catchable.
1. **Layered systems**: This architecture gives us the ability to add things like logging, access control, and caching to the system without architecting them in on day one. Basically layers give us flexibility to improve and evolve our system as our requirements and our architecture changes.
1. **Code on demand**: The concept is that when a client requests a resource, it also receives the code to act upon it. 
1. **Uniform interfaces**: 
    - *Identification of resources*: Each resource should be uniquely addressable by a particular URL.
    - Next you need to be to manipulate or interact with those resources through those representations, through those URLs.
    - *Self-descriptive messages*. We've already seen this a little bit with caching but this is important because by making the messages standalone with their own processing and caching information, we can create and use different types of messages very simply.
    - *Hypermedia As The Engine Of Application State*. HATEOAS: *Clients make state transitions only through actions that are dynamically identified within hypermedia by the server. Except for simple fixed entry points to the application, a client does not assume that any particular actions will be available for any particular resources beyond those described in the representations previously received from the server* (Wikipedia)

## Authentication and authorization

Authentication (AuthN) > who you are
Authorization (AuthZ) > what you can do

OAuth 2.0 > standard.

## Versioning

In header is proper, but difficult. In URL is easier.

## Media type

Best is Hypertext Application Language (HAL). [Example](http://stateless.co/hal_specification.html):

Application/hal+json

```
{
    "_links": {
        "self": { "href": "/orders" },
        "curies": [{ "name": "ea", "href": "http://example.com/docs/rels/{rel}", "templated": true }],
        "next": { "href": "/orders?page=2" },
        "ea:find": {
            "href": "/orders{?id}",
            "templated": true
        },
        "ea:admin": [{
            "href": "/admins/2",
            "title": "Fred"
        }, {
            "href": "/admins/5",
            "title": "Kate"
        }]
    },
    "currentlyProcessing": 14,
    "shippedToday": 20,
    "_embedded": {
        "ea:order": [{
            "_links": {
                "self": { "href": "/orders/123" },
                "ea:basket": { "href": "/baskets/98712" },
                "ea:customer": { "href": "/customers/7809" }
            },
            "total": 30.00,
            "currency": "USD",
            "status": "shipped"
        }, {
            "_links": {
                "self": { "href": "/orders/124" },
                "ea:basket": { "href": "/baskets/97213" },
                "ea:customer": { "href": "/customers/12369" }
            },
            "total": 20.00,
            "currency": "USD",
            "status": "processing"
        }]
    }
}
```

