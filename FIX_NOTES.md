# Fix Notes

## Where

- `lib/adapters/http.js`
- `tests/unit/adapters/http.test.js`

## Problem

When a request used an authenticated proxy from environment variables and then followed a redirect to a URL that should bypass the proxy, the existing `Proxy-Authorization` header could remain on the redirected direct request.

## Fix

When proxy resolution decides not to use a proxy, remove any `Proxy-Authorization` header from the request options before the redirected request is sent. A regression assertion was added to the existing proxy redirect test.

## Why this was the most serious issue

This can leak proxy credentials to an origin server controlled by a redirect target. It crosses a security boundary and exposes credentials without application code explicitly sending them, so I judged it more severe than ordinary request failures or compatibility bugs.
