There are two types of login flows supported by App Service Authentication: **client-directed login** and **server-directed login**. In all cases, the URL for this API is in the form `/.auth/login/{provider}` where `{provider}` is the name of a supported identity provider (Azure AD, Google, etc.).

# Server-Directed Login
Server-directed login means that the server-side App Service Authentication module controls the provider login flow using a web browser, HTTP redirection, and session cookies. No client-side code is required. *This is the easiest option of the two, but is less flexible compared to client-directed logins. It works best for web apps*.

    GET /.auth/login/{provider}

The following query string parameters are also supported.

| Query String Param | Description |
| --- | --- |
| post_login_redirect_uri=*uri* | Specifies a URI to redirect the browser to after a successful login. If not specified, the browser will redirect to /.auth/login/complete. Both absolute and relative URLs are supported. If an absolute URL is specified, it must either match the local domain or the domain must be included in the *allowedExternalRedirectUris* configuration. |
| session_mode=*mode* | Specifies whether to return an auth cookie or a session token in the response. When `cookie` is specified, a `AppServiceAuthSession` cookie is written back to the browser which can be used to authenticate with the web app. When `token` is specified, a session token JWT is returned in the fragment part of the URL which can be used to authenticate with the web app. When neither is specified, App Service will guess which mode to use based on the request's `User-Agent` header and the configuration of the app. |
| completion_origin=*uri* | Used for JavaScript popup-window logins. Specifies the HTTP origin of the JavaScript code which initiated the login. This must be the same origin as the web app or it must be an origin in the *allowedExternalRedirectUris* configuration. |
| completion_type=*type* | Used for JavaScript popup-window logins. Specifies the protocol which should be used to complete the login process. Different browsers support different protocols. Valid values include `iframe` and `post_message`. |
| code_challenge=*challenge* | Used for [PKCE](https://tools.ietf.org/html/rfc7636) logins from mobile devices. |
| code_challenge_method=*method* | Used for [PKCE](https://tools.ietf.org/html/rfc7636) logins from mobile devices. Supported values are `s256` and `plain`. |

Individual identity providers also support a range of query string parameters, as described below.

## Azure Active Directory
TODO

## Microsoft Account
TODO

## Google
TODO

## Facebook
TODO

## Twitter
TODO

# Client-Directed Login
Client-directed login means that the client (e.g. a mobile app, or JavaScript in a browser) controls the provider login flow. The server-side App Service Authentication module is completely unaware of the interaction between the client and the identity provider. Once the login is complete, the client establishes an auth session with App Service by POST'ing the provider OAuth tokens to the login API. *This is the recommended flow for most production applications since it offers the most flexibility*.

## Azure Active Directory
TODO: Protocol details

    POST /.auth/login/aad HTTP/1.1
    Content-Type: application/json

    {"id_token":"<JWT>","access_token":"<JWT>"}

## Microsoft Account
TODO

## Google
TODO

## Facebook
TODO

## Twitter
TODO


