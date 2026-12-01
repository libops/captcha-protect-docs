# Captcha Protect

Captcha Protect is a Traefik middleware that challenges client IPs on protected routes, using a CAPTCHA provider of your choice: Turnstile, reCAPTCHA, hCaptcha, or proof-of-javascript.

It requires Traefik `v3.6` or above.

You may have seen CAPTCHAs added to individual forms on the web to prevent bots from spamming submissions. This plugin extends that concept to your entire site, or to specific routes on your site. By default, the first protected request from a non-exempt IP is challenged. Once the CAPTCHA is successfully completed, that IP is no longer challenged during the configured cache window.

Source repository: <https://github.com/libops/captcha-protect>

## Request flow

```mermaid
flowchart TD
    Client[Client request] --> Method{Protected HTTP method?}
    Method -- No --> Continue[Continue to service]
    Method -- Yes --> Verified{IP verification still cached?}
    Verified -- Yes --> Continue
    Verified -- No --> Bypass{Exempt IP, user agent, or eligible bot?}
    Bypass -- Yes --> Continue
    Bypass -- No --> Route{Route and extension protected?}
    Route -- No --> Continue
    Route -- Yes --> Challenge[Redirect to challengeURL or show challenge on page]
    Challenge --> Provider{PoJ configured or circuit breaker open?}
    Provider -- Yes --> PoJ[PoJ callback after pojDelaySeconds]
    Provider -- No --> External[Turnstile, reCAPTCHA, or hCaptcha]
    PoJ --> Submit[Submit challenge form]
    External --> Submit
    Submit --> Valid{Verification succeeds?}
    Valid -- Yes --> Cache[Cache IP verification and redirect to destination]
    Valid -- No --> Rejected[Reject challenge]
```

SEO bot bypasses apply to query URLs unless `protectParameters: "true"`. UptimeRobot bypasses apply to query URLs regardless of that setting. The default verification window is 24 hours; circuit-breaker fallback verification lasts one hour.

## Documentation

- [Configuration](configuration.md) covers the Docker Compose example and configuration options.
- [Protecting multiple services](multiple-services.md) explains the preferred multi-layer routing topology and memory sizing.
- [Circuit breaker](circuit-breaker.md) explains failover to proof-of-javascript when a CAPTCHA provider is unavailable.
- [Good bots](good-bots.md) covers crawler and monitoring bypasses.
- [Challenge template](challenge-template.md) explains how to theme the challenge page.
- [Monitoring](monitoring.md) and [troubleshooting](troubleshooting.md) cover runtime inspection.
