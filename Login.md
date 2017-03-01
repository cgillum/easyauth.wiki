There are two types of login flows supported by App Service Authentication: **client-directed login** and **server-directed login**. In all cases, the URL for this API is in the form /.auth/login/{provider} where {provider} is the name of a supported identity provider (Azure AD, Google, etc.).

# Client-Directed Login
Client-directed login means that the client (e.g. a mobile app, or JavaScript in a browser) controls the provider login flow. The server-side App Service Authentication module is completely unaware of the interaction between the client and the identity provider. Once the login is complete, the client establishes an auth session with App Service by POST'ing the provider OAuth tokens to the login API. *This is the recommended flow for most production applications since it offers the most flexibility*.

TODO: Protocol details

# Server-Directed Login
Server-directed login means that the server-side App Service Authentication module controls the provider login flow using a web browser, HTTP redirection, and session cookies. No client-side code is required. *This is the easiest option of the two, but is less flexible compared to client-directed logins*.

TODO: Request Protocol (GET /.auth/login/{provider})

TODO: Response protocol (302 Redirect)

