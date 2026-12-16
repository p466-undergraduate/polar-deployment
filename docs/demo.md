Final Demonstration

Everything runs in minikube. Edge Service is forwarded to port 9000, Keycloak to 8080 and Catalog
Service to 9001.

1. Through the edge, in a browser

In a private window:

(Step,Address,Expected)

1,http://localhost:9000/books, The books, without logging in

2,http://localhost:9000/user, 401

3,http://localhost:9000/oauth2/authorization/keycloak, Login page; log in as isabelle / password

4,http://localhost:9000/use, Isabelle's name and roles

Result of step 4:

```
{
  "username": "isabelle",
  "firstName": "Isabelle",
  "lastName": "Dahl",
  "roles": [
    "employee",
    "customer"
  ]
}
```

2. Directly against Catalog Service , As Isabelle (employee): 201

```
$ TOKEN=$(curl -s -d grant_type=password -d client_id=polar-test \
    -d username=isabelle -d password=password \
    http://polar-keycloak:8080/realms/PolarBookshop/protocol/openid-connect/token \
    | jq -r .access_token)
$ http POST :9001/books "Authorization: Bearer $TOKEN" isbn=1111111111 \
    title=Atlas author=Polar price:=10 publisher=Polarsophia
```

Output-


```
HTTP/1.1 201 
Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Connection: keep-alive
Content-Type: application/json
Date: Wed, 16 Dec 2026 23:26:41 GMT
Expires: 0
Keep-Alive: timeout=15
Pragma: no-cache
Transfer-Encoding: chunked
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
X-XSS-Protection: 0

{
    "author": "Polar",
    "createdBy": "8c28f79f-942c-4141-9e9a-c1f892b8d2c1",
    "createdDate": "2026-12-16T23:26:41.639893136Z",
    "id": 3,
    "isbn": "1111111111",
    "lastModifiedBy": "8c28f79f-942c-4141-9e9a-c1f892b8d2c1",
    "lastModifiedDate": "2026-12-16T23:26:41.639893136Z",
    "price": 10.0,
    "publisher": "Polarsophia",
    "title": "Atlas",
    "version": 1
}

```

createdBy is the sub claim of the token, an ID that never changes, and not the username.

As Bjorn (customer): 403

```
$ TOKEN=$(curl -s -d grant_type=password -d client_id=polar-test \
    -d username=bjorn -d password=password \
    http://polar-keycloak:8080/realms/PolarBookshop/protocol/openid-connect/token \
    | jq -r .access_token)
$ http POST :9001/books "Authorization: Bearer $TOKEN" isbn=2222222222 \
    title=Atlas author=Polar price:=10 publisher=Polarsophia
```

Output-

```
HTTP/1.1 403 
Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Connection: keep-alive
Content-Length: 0
Date: Wed, 16 Dec 2026 23:27:35 GMT
Expires: 0
Keep-Alive: timeout=15
Pragma: no-cache
WWW-Authenticate: Bearer error="insufficient_scope", error_description="The request requires higher privileges than provided by the access token.", error_uri="https://tools.ietf.org/html/rfc6750#section-3.1"
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
X-XSS-Protection: 0

```

Without a token: 401

```
$ http POST :9001/books isbn=3333333333 title=Atlas author=Polar price:=10 publisher=Polarsophia
```

Output-
```
HTTP/1.1 401 
Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Connection: keep-alive
Content-Length: 0
Date: Wed, 16 Dec 2026 23:28:31 GMT
Expires: 0
Keep-Alive: timeout=15
Pragma: no-cache
WWW-Authenticate: Bearer
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
X-XSS-Protection: 0

```
3.Isabelle's access token

The payload, decoded at <https://jwt.io>:
Isabel token
```
{
  "exp": 1797464040,
  "iat": 1797463740,
  "jti": "2b94f743-388a-4f15-a46d-ac8edda7d93c",
  "iss": "http://polar-keycloak:8080/realms/PolarBookshop",
  "sub": "8c28f79f-942c-4141-9e9a-c1f892b8d2c1",
  "typ": "Bearer",
  "azp": "polar-test",
  "sid": "8fda4d5b-6e17-4a1b-b217-9f8b9ef4da9e",
  "acr": "1",
  "realm_access": {
    "roles": [
      "employee",
      "customer"
    ]
  },
  "scope": "email profile",
  "email_verified": true,
  "roles": [
    "employee",
    "customer"
  ],
  "name": "Isabelle Dahl",
  "preferred_username": "isabelle",
  "given_name": "Isabelle",
  "family_name": "Dahl",
  "email": "isabelle@polarbookshop.com"
}

```

(Claim | Meaning)

iss | Who issued the token: the realm's address in Keycloak 

sub | Who it is about: Isabelle's permanent ID in Keycloak 

exp | When it expires, in seconds since 1970. Five minutes after it was issued 

roles | Her roles, added by the mapper in our realm. Catalog Service authorizes with these 

4. Replacing Edge Service while logged in

```
$ kubectl delete pod -l app=edge-service
$ kubectl get pods -l app=edge-service --watch
```

The port forward stops with the old Pod, so start it again when the new one is ready:

```
$ kubectl port-forward service/edge-service 9000:80
```

Then reload `/user` in the same browser window:

```
{
  "exp": 1797464040,
  "iat": 1797463740,
  "jti": "2b94f743-388a-4f15-a46d-ac8edda7d93c",
  "iss": "http://polar-keycloak:8080/realms/PolarBookshop",
  "sub": "8c28f79f-942c-4141-9e9a-c1f892b8d2c1",
  "typ": "Bearer",
  "azp": "polar-test",
  "sid": "8fda4d5b-6e17-4a1b-b217-9f8b9ef4da9e",
  "acr": "1",
  "realm_access": {
    "roles": [
      "employee",
      "customer"
    ]
  },
  "scope": "email profile",
  "email_verified": true,
  "roles": [
    "employee",
    "customer"
  ],
  "name": "Isabelle Dahl",
  "preferred_username": "isabelle",
  "given_name": "Isabelle",
  "family_name": "Dahl",
  "email": "isabelle@polarbookshop.com"
}
```

Isabelle is still logged in because Edge Service keeps no session in its own memory. The browser holds
only a session cookie, and the session, with her tokens, is in Redis. The new Pod uses the cookie to
find the same session there.
