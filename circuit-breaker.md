# Circuit Breaker

The circuit breaker provides automatic failover when the primary CAPTCHA provider, such as Turnstile, reCAPTCHA, or hCaptcha, becomes unavailable.

When enabled, it:

1. Enables a liveness probe on the CAPTCHA provider. It periodically sends HEAD requests to the provider's JavaScript file every `periodSeconds` and counts validation responses below 200 or at least 500 as failures. HEAD checks count network errors, 404, and responses outside 200–499 as failures.
2. Detects failures by counting consecutive health check failures.
3. Opens the circuit after `failureThreshold` consecutive failures, switching to proof-of-javascript fallback.
4. Falls back to PoJ, which ensures the user is loading JavaScript and requires revalidating in one hour.
5. Automatically recovers by returning to the primary provider when health checks succeed.

## Proof-of-javascript fallback

- Requires browsers to submit a form.
- Is self-contained and has no external dependencies.

## Configuration

The circuit breaker is enabled by setting both `periodSeconds` and `failureThreshold`:

=== "Structured (YAML)"

    ```yaml
    periodSeconds: 30
    failureThreshold: 3
    ```

=== "Structured (TOML)"

    ```toml
    periodSeconds = 30
    failureThreshold = 3
    ```

=== "Labels"

    ```yaml
    labels:
      - "traefik.http.middlewares.captcha-protect.plugin.captcha-protect.periodSeconds=30"
      - "traefik.http.middlewares.captcha-protect.plugin.captcha-protect.failureThreshold=3"
    ```

=== "Tags"

    ```json
    [
      "traefik.http.middlewares.captcha-protect.plugin.captcha-protect.periodSeconds=30",
      "traefik.http.middlewares.captcha-protect.plugin.captcha-protect.failureThreshold=3"
    ]
    ```

To disable it, set both `periodSeconds: 0` and `failureThreshold: 0`, which is the default configuration.

The `poj` provider can also be used directly as the primary provider. In that mode, no circuit breaker is needed, and successful verification uses the configured `window` instead of the fallback's one-hour lifetime.

## Proof-of-javascript delay

Set `pojDelaySeconds` to add a browser delay before PoJ invokes the challenge callback. It defaults to `0` and applies whether PoJ is the primary provider or the fallback. For example, to add three seconds:

=== "Structured (YAML)"

    ```yaml
    pojDelaySeconds: 3
    ```

=== "Structured (TOML)"

    ```toml
    pojDelaySeconds = 3
    ```

=== "Labels"

    ```yaml
    labels:
      - "traefik.http.middlewares.captcha-protect.plugin.captcha-protect.pojDelaySeconds=3"
    ```

=== "Tags"

    ```json
    [
      "traefik.http.middlewares.captcha-protect.plugin.captcha-protect.pojDelaySeconds=3"
    ]
    ```

The default challenge template adds a one-second wait after the callback, so this example submits after roughly four seconds once the page is ready. This delay runs in the browser and can be bypassed by clients; it is not server-enforced.

For an interstitial on the first protected visit from each IP, use PoJ directly:

```yaml
captchaProvider: poj
siteKey: placeholder
secretKey: placeholder
protectRoutes:
  - "/"
pojDelaySeconds: 3
window: 86400
```

After the browser submits the form, the server records the IP as verified for `window` seconds and redirects to the original destination. Subsequent protected requests from that IP pass through until verification expires. This is one interstitial per cache window, rather than a pause on each of the first X requests. A separate Traefik rate-limit middleware can limit requests after verification.
