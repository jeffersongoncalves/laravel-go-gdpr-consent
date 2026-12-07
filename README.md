![Laravel Go GDPR Consent](banners/laravel-go-gdpr-consent.png)

# Laravel Go GDPR Consent

[![Release](https://img.shields.io/github/v/release/jeffersongoncalves/laravel-go-gdpr-consent?style=flat-square)](https://github.com/jeffersongoncalves/laravel-go-gdpr-consent/releases)
[![Tests](https://img.shields.io/github/actions/workflow/status/jeffersongoncalves/laravel-go-gdpr-consent/tests.yml?branch=main&label=tests&style=flat-square)](https://github.com/jeffersongoncalves/laravel-go-gdpr-consent/actions/workflows/tests.yml)
[![License](https://img.shields.io/github/license/jeffersongoncalves/laravel-go-gdpr-consent?style=flat-square)](LICENSE.md)

GDPR consent (Art. 6(1)(a) and Art. 7) for [Laravel for Go](https://go.laravel.com): a `POST gdpr/consent` endpoint for cookie banners that records a user's or a visitor's choice in the append-only ledger of [laravel-go-privacy](https://github.com/jeffersongoncalves/laravel-go-privacy), the GDPR `marketing` purpose, and claiming a visitor's choices when they log in. Purposes are declared on [laravel-go-gdpr](https://github.com/jeffersongoncalves/laravel-go-gdpr).

Go port of [jeffersongoncalves/laravel-gdpr-consent](https://github.com/jeffersongoncalves/laravel-gdpr-consent).

> Laravel for Go is in beta (0.x). This module follows it and may break with it until 1.0.

## Installation

```bash
go get github.com/jeffersongoncalves/laravel-go-gdpr-consent
```

```go
import (
	"github.com/jeffersongoncalves/laravel-go-gdpr"
	"github.com/jeffersongoncalves/laravel-go-gdpr-consent"
	"github.com/jeffersongoncalves/laravel-go-privacy"
)

laravel.Options{
	Packages: []laravel.Package{
		gdpr.New(func(cfg *privacy.Config) {
			cfg.Purposes = map[string]privacy.Purpose{"marketing": gdprconsent.Marketing()} // 2026-11, 1 year
		}),
		gdprconsent.New(),
	},
}
```

| Env | Default | |
|---|---|---|
| `GDPR_CONSENT_ROUTE` | `gdpr/consent` | Path of the endpoint (web group, named `gdpr.consent`) |

`gdprconsent.New(func(cfg *gdprconsent.Config){ cfg.UserKind = "Customer" })` sets the subject kind recorded for logged-in users (default `User`; the id is `auth.ID`).

## Usage

The banner posts JSON:

```js
fetch('/gdpr/consent', {method: 'POST', headers: {'Content-Type': 'application/json'},
  body: JSON.stringify({purpose: 'marketing', granted: true})})
// {"purpose": "marketing", "action": "granted", "version": "2026-11", "expires_at": "..."}
```

A visitor gets an anonymous id in the `gdpr_consent_id` cookie. After a login, carry their choices over:

```go
gdprconsent.ClaimVisitor(r, privacy.NewSubject("User", user.ID))

privacy.From(r).Has(r, privacy.ForUser(subject), "marketing", "") // current terms, unexpired
```

A bad body or an undeclared purpose answers `422`; other errors come back as `error`. Differences from the PHP package: no middleware or Blade banner (bring your own markup), claiming at login is a function call, and the ledger is the engine's.

## Testing

```bash
go test ./...
```

## License

The MIT License (MIT). See [LICENSE](LICENSE.md).
