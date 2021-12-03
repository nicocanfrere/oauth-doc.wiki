# Implicit Grant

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
