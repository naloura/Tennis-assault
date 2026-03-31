# Security Policy

## Project Overview

**Tennis Assault** is a single-file, client-side browser game built with HTML5 Canvas and the Web Audio API. It contains no server-side components, no user authentication, no data persistence, and no external network calls.

## Scope

This project runs entirely in the user's browser. There are no backends, databases, APIs, user accounts, or stored credentials. All game state exists in memory for the duration of a session and is discarded on page close.

## Supported Versions

| Version | Supported |
| ------- | --------- |
| Latest (main branch) | Yes |
| Older commits | No |

## Reporting a Vulnerability

If you discover a security issue — even in a client-side-only project like this — I take it seriously.

**To report:** Open a [GitHub Security Advisory](../../security/advisories/new) on this repository.

**What to include:**

- Description of the issue
- Steps to reproduce
- Potential impact (even if theoretical for a client-side game)
- Suggested fix, if you have one

**Response timeline:**

- Acknowledgment within 96 hours
- Assessment and triage within 15 days
- Fix or public disclosure within 30 days, depending on severity

## Security Considerations

Although this is a browser game with no sensitive data handling, the following considerations apply:

**Web Audio API usage** — The game generates audio via the Web Audio API at runtime. No external audio files are loaded. Audio initialization requires a user interaction event (click) per browser autoplay policies.

**No external dependencies** — The game loads zero external scripts, stylesheets, CDNs, or third-party resources. Everything is self-contained in a single HTML file.

**No storage** — The game does not use localStorage, sessionStorage, cookies, IndexedDB, or any other persistence mechanism.

**No network activity** — The game makes no HTTP requests, no WebSocket connections, and no calls to external services.

**Canvas rendering** — All rendering is done via the HTML5 Canvas 2D context. No WebGL or GPU-level access is used.

## Content Security Policy Recommendation

If hosting this game, the following CSP header is appropriate:

```
Content-Security-Policy: default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline'; img-src 'self'
```

Since the game is a single inline HTML file, `'unsafe-inline'` is required for both script and style. No external sources are needed.

## License

This project is provided as-is for personal and educational use. See the repository license file for terms.
