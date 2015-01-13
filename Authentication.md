Cloudpipe relies on an external service to perform authentication and user management. It expects to find an HTTPS service running at the endpoint specified by the `PIPE_AUTHSERVICE` endpoint that implements the token validation call described here. Cloudpipe will use its configured TLS key and expect the endpoint to be protected by a certificate that's validated by its configured CA certificate.

**[required] GET /**

Report which of the optional capabilities described below are supported by this authentication service. The cloudpipe API will, in turn, report these to a UI or other API consumer at the `/v1/auth_service` endpoint along with its address, to allow a frontend to adapt to arbitrary authentication backends.

*Response*

The value of each key is a relative path to the URL that implements each optional capability. Capabilities that are not implemented should omit the respective key.

```javascript
{
  "validate": "/validate", // [required] GET to validate an account name and API key.
  "login": "/login",       // GET to authenticate with a username and password and access current API keys.
  "gentoken": "/token",    // POST here to generate a new API key.
  "deltoken": "/token",    // DELETE here to expire an existing API key.
  "register": "/account",  // POST to register a new account by account name and password.
}
```

Consumers of `/v1/auth_service` should prefer the values of these keys over the paths listed below, which are just suggestions.

**[required] GET /validate?username={username}&token={token}**

*Response*

 * 204: Success. The username and token are valid.
 * 404: Failure. The username does not exist or the token is invalid.