# Implicit Grant

**deprecated, use Authorization Code Grant with PKCE instead**

Used by public type clients. Not by confidential clients, cause access_token is in url fragment, not usable by server. 

[rfc6749#section-4.2](https://datatracker.ietf.org/doc/html/rfc6749#section-4.2)

## Authorization Request

Http GET request to the authorization endpoint

Query params:

- Required
    - response_type=token
    - client_id
- Optional
    - redirect_uri
    - scope
- Recommended
    - state

## Access Token Response

Http GET request to the redirect_uri endpoint, in uri fragment (#...) not in query params !

- Required
  - access_token
  - token_type (bearer, mac) [rfc6749#section-7.1](https://datatracker.ietf.org/doc/html/rfc6749#section-7.1)
- Recommended
  - expires_in
- Optional
  - scope required if different from request
  - state required if was present in code request

```text
HTTP/1.1 302 Found
Location: http://example.com/cb#access_token=2YotnFZFEjr1zCsicMWpAA&state=xyz&token_type=example&expires_in=3600
```
