# Fix Notes

- Location: `lib/adapters/http.js` Node HTTP adapter redirect handling.
- Finding: `beforeRedirect` runs after the redirect implementation has stripped sensitive request data. A hook could re-add `Authorization`, `Cookie`, `Proxy-Authorization`, or `auth` before a cross-origin redirect, causing credentials to be sent to an attacker-controlled redirect target.
- Fix: track the effective redirect URL across redirects and, after `beforeRedirect` runs, remove those sensitive values whenever the redirect target is not the same origin as the previous request. `Proxy-Authorization` is preserved only when the redirected request still uses the configured proxy.
- Coverage: added unit tests in `tests/unit/adapters/http.test.js` that re-add the sensitive values in `beforeRedirect` and verify they are not received by the redirected cross-origin server, while proxy auth still reaches the proxy when the redirected request remains proxied.
