# Client Types

[rfc6749#section-2.1](https://datatracker.ietf.org/doc/html/rfc6749#section-2.1)

## Confidentials

<blockquote>
Clients capable of maintaining the confidentiality of their
credentials (e.g., client implemented on a secure server with
restricted access to the client credentials), or capable of secure
client authentication using other means.
</blockquote>

ex : Application / site web qui se repose sur un serveur

Attention, le "implicit flow" retourne l'access_token dans l'url en fragment (...#access_token=xxxx) qui n'est
accessible qu'au navigateur et pas au serveur.

## Public

<blockquote>
Clients incapable of maintaining the confidentiality of their
credentials (e.g., clients executing on the device used by the
resource owner, such as an installed native application or a web
browser-based application), and incapable of secure client
authentication via any other means.
</blockquote>

ex : SPA, App mobile, desktop app

Ne peut pas utiliser le "grant type" client_credentials 
