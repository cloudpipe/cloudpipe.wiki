Cloudpipe relies on an external service to perform authentication and user management. It expects to find an HTTPS service running at the endpoint specified by the `PIPE_AUTHSERVICE` endpoint that implements the token validation call described here. Cloudpipe will use its configured TLS key and expect the endpoint to be protected by a certificate that's validated by its configured CA certificate.

**GET /validate?username={username}&token={token}**

*Response*

 * 204: Success. The username and token are valid.
 * 404: Failure. The username does not exist or the token is invalid.