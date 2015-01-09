Cloudpipe relies on an external service to perform authentication and user management. It expects to find an HTTPS service running at the endpoint specified by the `PIPE_AUTHSERVICE` endpoint that implements the protocol described here. Cloudpipe will use its configured TLS key and expect the endpoint to be protected by a certificate that's validated by its configured CA certificate.

# Protocol

### [Required] Capability Description

This endpoint provides URLs for the remaining authentication operations, as well as describing which of the optional capabilities are present.

The URLs included here should be relative to the endpoint's root and begin with a `/`.

**GET /**

*Response*

```javascript
{
  "validate": "/validate", // Required
  "tokengen": "/token", // Optional
  "register": "/register", // Optional
}
```

### [Required] Validate

Given a username and an API token, validate that:

 * The username exists
 * The API token is valid and currently associated with that username

**GET /validate?username={username}&token={token}**

*Response*

 * 204: Success
 * 404: Failure

### [Optional] Generate a Token

Given a username and a password, generate a new API token.

**POST /tokengen**

*Request*

```
username={username}&password={password}
```

*Response*

```javascript
{
  "token": "{token}"
}
```

### [Optional] Register a new account

Create a new account with the provided account name and password.

**POST /register**

*Request*

```
username={username}&password={password}
```

*Response*

 * 201: Account created
 * 409: Account already exists