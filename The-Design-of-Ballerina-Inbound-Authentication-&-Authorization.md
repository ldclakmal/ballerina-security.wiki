# Ballerina Inbound Authentication/Authorization

Ballerina inbound authentication is abstracted out into 2 layers called `http:InboundAuthHandler` and `auth:InboundAuthProvider`.

The `auth:InboundAuthProvider` is a protocol-independent entity that only knows how to authenticate a user when the necessary information is provided. The `http:InboundAuthHandler` is a protocol-dependent entity that only knows how to access authentication related information.

Even-though the current focus is on HTTP, the `ballerina/auth` module can operate with other protocols as well.

The `http:InboundAuthHandler` is used to perform HTTP-level actions, which are extracting the required HTTP header or body, extracting the credentials out of it, passing them into the associated `auth:InboundAuthProvider`, and getting the credentials validated. The `auth:InboundAuthProvider` is used to validate the credentials passed by the `http:InboundAuthHandler`.

In a particular authentication scheme, the implemented instance of the `auth:InboundAuthProvider` is initialized with the required configurations and it is passed to the implemented instance of the `http:InboundAuthHandler`.

Next, the implemented instance of the `http:InboundAuthHandler` is passed to the `http:Listener` configuration as follows and the listener is initialized with authentication.

## How does it works internally?
- Starts with the filter engagement.
- There is a chain of filters engaged to a `listener` and `AuthnFilter` is the first filter of the chain and `AuthzFilter` is the second filter.
- `AuthnFilter`
  - Get the all the plugged `AuthnHandler`s
  - Call `canProcess()`
  - Call `process()`
  - Go until a `AuthnHandler.process()` returns `boolean`
  - If `boolean` is `true`, then pass to the next filter (`AuthzFilter`)
  - If the `boolean` is `false`, send 401 response
- `AuthzFilter`
  - Call `canProcess()`
  - Call `process()`
  - If `boolean` is `true`, then pass to the next filter
  - If the `boolean` is `false`, send 403 response

## APIs

### Authentication

#### [AuthnFilter](https://github.com/ballerina-platform/module-ballerina-http/blob/master/http-ballerina/src/http/auth/authn_filter.bal)

```ballerina
public function filterRequest(Caller caller, Request request, FilterContext context) returns boolean;
```

#### [InboundAuthHandler](https://github.com/ballerina-platform/module-ballerina-http/blob/master/http-ballerina/src/http/auth/inbound_auth_handler.bal)

```ballerina
public function canProcess(Request req) returns boolean;
public function process(Request req) returns boolean|AuthenticationError;
```

  - [BasicAuthInboundAuthHandler](https://github.com/ballerina-platform/module-ballerina-http/blob/master/http-ballerina/src/http/auth/basic_auth_handler.bal)
  - [BearerAuthInboundAuthHandler](https://github.com/ballerina-platform/module-ballerina-http/blob/master/http-ballerina/src/http/auth/bearer_auth_handler.bal)


#### [InboundAuthProvider](https://github.com/ballerina-platform/module-ballerina-auth/blob/master/auth-ballerina/src/auth/inbound_auth_provider.bal)

```ballerina
public function authenticate(string credential) returns boolean|Error;
```

  - [BasicAuthInboundAuthProvider](https://github.com/ballerina-platform/module-ballerina-auth/blob/master/auth-ballerina/src/auth/inbound_basic_auth_provider.bal)
  - JwtAuthInboundAuthProvider
  - OAuth2InboundAuthProvider
  - LdapAuthInboundAuthProvider

### Authorization

#### [AuthzFilter](https://github.com/ballerina-platform/module-ballerina-http/blob/master/http-ballerina/src/http/auth/authz_filter.bal)

```ballerina
public function filterRequest(Caller caller, Request request, FilterContext context) returns boolean;
```

#### [AuthzHandler](https://github.com/ballerina-platform/module-ballerina-http/blob/master/http-ballerina/src/http/auth/authz_handler.bal)

```ballerina
public function canProcess(Request req) returns boolean|AuthorizationError;
public function process(Scopes scopes) returns boolean;
```

## Samples

#### Advanced sample with all configurations

```ballerina
import ballerina/auth;
import ballerina/http;

auth:InboundBasicAuthProvider basicAuthProvider = new;
http:BasicAuthHandler basicAuthHandler = new(basicAuthProvider);

listener http:Listener ep = new (9090, config = {
    auth: {
        authHandlers: [ [h1, h2], [h3, h4] ],
        scopes: [ ["s1", "s2"], ["s3", "s4"] ],
        positiveAuthzCache = new(10),
        negativeAuthzCache = new(10),
        mandateSecureSocket = false,
        position = 2
    },
    secureSocket: {
        keyStore: {
            path: "/path/to/keystore.p12",
            password: "ballerina"
        }
    }
});

@http:ServiceConfig {
    auth: {
        enabled = true,
        authHandlers: [ [h5, h6], [h7, h8] ],
        scopes: [ ["s5", "s6"], ["s7", "s8"] ]
    }
}
service hellp on ep {

    @http:ResourceConfig {
        auth: {
                enabled = true,
                authHandlers: [ [h9, h10], [h11, h12] ],
                scopes: [ ["s9", "s10"], ["s11", "s12"] ]
        }
    }
    resource function sayHello(http:Caller caller, http:Request req) {
        checkpanic caller->respond("Hello, World!!!");
    }
}
```
