---
sidebar_position: 5
---

# Security Information

## Important Security Considerations

### JWT Tokens Can Be Read

The JWT Token cannot be changed, but **it can be read**.

This implementation saves the JWT into a client cookie. Because of this, **do not store sensible data like passwords in the session**.

:::danger
Never store sensitive information such as passwords, API keys, or personal identifiable information (PII) in the JWT session. The token is signed and encoded, but not encrypted, with both shared secrets and RSA keys.
:::

## Best Practices

### 1. Use HTTPS

Always use HTTPS in production to prevent token interception during transmission.

### 2. Secret Key Management

- **Never commit** secret keys to version control
- Use **environment variables** to store secret keys
- Ensure secret keys are **base64 encoded** and decode to **at least 64 bytes** (HS512); generate them with `random_bytes(64)`
- Rotate secret keys periodically

### 3. Token Timeout

Set appropriate timeout values based on your application's security requirements:

```php
// For high-security applications
->withTimeoutMinutes(15)

// For standard applications
->withTimeoutMinutes(60)

// For low-security or development environments
->withTimeoutHours(24)
```

### 4. Cookie Security

The session cookie is sent with `Secure`, `HttpOnly` and `SameSite=Lax` by default.
Browsers do not return a `Secure` cookie over plain HTTP, so a site that is not served over
HTTPS must call `withSecureCookie(false)`. See [Cookie Security](configuration.md#cookie-security).

When configuring cookies:
- Use specific domain paths to limit cookie scope
- Consider the domain scope carefully (`.example.com` vs `example.com`)
- Keep the `Secure` attribute on outside local development; the JWT signature prevents forgery, not the replay of a captured cookie
- Use `withSameSite('Strict')` if the session is not needed when arriving from other sites

### 5. Session Contexts Are Isolated

The token records the session context it was issued for, and `read()` rejects a token whose
context does not match. A token from one context (e.g. `default`) copied into the cookie of
another (e.g. `admin`) is not accepted, even when both share the same secret and server name.

Tokens issued before 6.0.1 carry no context and are rejected, so existing sessions end once
on upgrade.

### 6. Consider RSA Keys for Enhanced Security

For applications requiring higher security, use RSA private/public keys instead of shared secrets:

```php
->withRsaSecret($privateKey, $publicKey)
```

This provides:
- Asymmetric signing
- Better key distribution security
- Enhanced protection against key compromise

## What JWT Sessions Protect Against

- **Session Fixation**: New token generated on each write
- **Server-side Storage Issues**: No server-side session storage required
- **Scaling Issues**: Works seamlessly across multiple servers
- **Token Tampering**: JWT signature prevents token modification
- **Cross-Context Replay**: A token is only accepted by the session context it was issued for

## What JWT Sessions Don't Protect Against

- **Token Theft**: If an attacker obtains the cookie, they can use it
- **XSS Attacks**: Store only non-sensitive data in sessions
- **Man-in-the-Middle**: Always use HTTPS
- **Token Content Privacy**: Token payload is readable, with shared secrets and RSA keys alike

## Exception Handling

The library throws `JwtSessionException` in the following cases:
- Invalid SessionConfig instance provided
- Session already started when trying to replace handler
- Invalid `SameSite` value passed to `withSameSite()`
- Invalid serialized session data format

Always implement proper exception handling in production code.
