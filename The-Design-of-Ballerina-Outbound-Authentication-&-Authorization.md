# Ballerina Outbound Authentication/Authorization

Ballerina outbound authentication is also abstracted out into 2 layers called `http:OutboundAuthHandler` and `auth:OutboundAuthProvider`.

The `auth:OutboundAuthProvider` is a protocol-independent entity, which only knows how to generate credentials with the necessary information provided by the user. The http:OutboundAuthHandler is a protocol-dependent entity that only knows how to set authentication related information.

Even-though the current focus is on HTTP, the `ballerina/auth` module can operate with other protocols as well.

The `auth:OutboundAuthProvider` is used to create the credentials according to the provided configurations. The http:OutboundAuthHandler is used to get the created credentials from the `auth:OutboundAuthProvider` and perform HTTP-level actions, which are adding the required HTTP headers or body using the received credentials.

In a particular authentication scheme, the implemented instance of the `auth:OutboundAuthProvider` is initialized with required configurations and it is passed to the implemented instance of the `http:OutboundAuthHandler`.

Next, the implemented instance of the `http:OutboundAuthHandler` is passed to the `http:Client` configuration as follows and the client is initialized with authentication.

## APIs

#### OutboundAuthProvider

```ballerina
public function generateToken() returns string|Error;
public function  inspect(map<anydata> data) returns string|Error?;
```

  - BasicAuthInboundAuthProvider
  - JwtAuthInboundAuthProvider
  - OAuth2InboundAuthProvider

#### OutboundAuthHandler

```ballerina
public function prepare(Request req) returns Request|AuthenticationError;
public function inspect(Request req, Response resp) returns Request|AuthenticationError?;
```

  - BasicAuthOutboundAuthHandler
  - BearerAuthOutboundAuthHandler
