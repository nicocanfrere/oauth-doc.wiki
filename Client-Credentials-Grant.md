# Client Credentials Grant

Used only by confidential clients. There is no authorization request nor response 

[rfc6749#section-4.4](https://datatracker.ietf.org/doc/html/rfc6749#section-4.4)

## Access Token Request

Http POST request to the token endpoint

- Required
  - response_type=client_credentials
- Optional
  - client_id if Authorization: Basic is present
  - client_secret if Authorization: Basic is present
  - scope

client_id & client_secret set in Authorization header:
```text
Authorization: Basic (BASE64URL-ENCODE(client_secret:client_secret))
```

## Access Token Response

In response body as JSON, with Cache-Control: no-store, Pragma: no-cache
Content-Type: application/json;charset=UTF-8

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
