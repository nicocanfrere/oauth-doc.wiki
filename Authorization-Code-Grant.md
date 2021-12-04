# Authorization Code Grant

Used by any type of client. If client is public then PKCE is required.

[rfc6749#section-4.1](https://datatracker.ietf.org/doc/html/rfc6749#section-4.1)
[rfc7636](https://datatracker.ietf.org/doc/html/rfc7636)

## Code request

Http GET request to the authorization endpoint

Query params:

- Required
  - response_type=code
  - client_id
- Optional
  - redirect_uri
  - scope
- Recommended
  - state

With PKCE:

- Required
  - code_challenge (BASE64URL-ENCODE(SHA256(ASCII(code_verifier))))
- Optional (default plain)
  - code_challenge_method=S256 

## Authorization Response

Http GET request to the redirect_uri endpoint

Query params:

- Required
  - code (disposable & sort living, max 10 mn)
  - state required if was présent in code request

With PKCE: ~

## Access Token Request

Http POST request to the token endpoint

Body params:

- Required:
  - grant_type=authorization_code
  - code
  - redirect_uri
  - client_id can be set in Authorization header for confidential clients with client_secret
  - client_secret for confidential type if not in Authorization header (if public type, no client_secret, use PKCE)
  
client_secret: Clients type public have no client secret, use PKCE.

client_i & client_secret set in Authorization header:
```text
Authorization: Basic (BASE64URL-ENCODE(client_id:client_secret))
```

```text
POST /token HTTP/1.1
Host: server.example.com
Authorization: Basic czZCaGRSa3F0MzpnWDFmQmF0M2JW
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&code=xxxxx&redirect_uri=https%3A%2F%2Fmonsite.org%2Fcb
```
```text
POST /token HTTP/1.1
Host: server.example.com
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&client_id=zzz&client_secret=aaaa&code=xxxxx&redirect_uri=https%3A%2F%2Fmonsite.org%2Fcb
```





[see rfc2617](https://datatracker.ietf.org/doc/html/rfc2617)

With PKCE:

- Required:
  - code_verifier

## Access Token Response

In response body as JSON, with Cache-Control: no-store, Pragma: no-cache
Content-Type: application/json;charset=UTF-8

- Required
  - access_token
  - token_type (bearer, mac) [rfc6749#section-7.1](https://datatracker.ietf.org/doc/html/rfc6749#section-7.1)
- Recommended
  - expires_in
- Optional
  - scope required if different from request
  - refresh_token

```text
HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
Cache-Control: no-store
Pragma: no-cache
```
```json
{
    "access_token":"2YotnFZFEjr1zCsicMWpAA",
    "token_type":"example",
    "expires_in":3600,
    "refresh_token":"tGzv3JOkF0XG5Qx2TlKWIA",
    "scope": "profile role",
    "example_parameter":"example_value"
}
```
