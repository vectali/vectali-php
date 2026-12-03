<a href="https://vectali.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/vectali/.github/main/assets/vectali-logo-dark.svg#gh-dark-mode-only">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/vectali/.github/main/assets/vectali-logo-light.svg#gh-light-mode-only">
    <img alt="Vectali" width="240" src="https://raw.githubusercontent.com/vectali/.github/main/assets/vectali-logo-light.svg">
  </picture>
</a>

# Vectali PHP SDK

Official PHP client for converting raster artwork to clean SVG, PDF, EPS, and DXF vectors. Requires PHP 8.1+ (`curl`, `json`, `mbstring`).

[Documentation](https://vectali.com/docs/) · [Code Examples](https://vectali.com/docs/code-examples/) · [API Keys](https://app.vectali.com/api) · [Pricing](https://vectali.com/pricing/#api) · [API Reference](./REFERENCE.md)

## Install

Install from this GitHub release (`v0.3.1`):

```bash
git clone --branch v0.3.1 https://github.com/vectali/vectali-php.git
cd vectali-php && composer install --no-scripts --no-plugins
```

> Every Vectali account includes **3 free hosted API trial conversions** so you can test end-to-end before choosing a plan.

## Quickstart

```php
<?php
require 'vendor/autoload.php';

$client = new Vectali\Client(getenv('VECTALI_API_KEY'));
$result = $client->convert('logo.png');

file_put_contents('logo.svg', $result->getSvg());
file_put_contents('logo.pdf', $client->download($result->getConversionId(), 'pdf'));
```

## Key Methods

- `$client->convert($input, filename: ..., idempotencyKey: ...)` accepts a file path, binary string, `SplFileObject`, or stream resource (borrowed streams remain open).
- `$client->download($conversionId, $format)` returns a binary string in memory for `'svg'`, `'pdf'`, `'eps'`, or `'dxf'`.
- `$client->getAllowance()` and `$client->health()` inspect credits and public API status.
- Optional constructor arguments set `baseUrl` and `timeout`. Failures throw `ApiException` with status, headers, and response body.

## Limits & Billing

| Limit | Value |
| --- | --- |
| Input formats | PNG, JPG, GIF, BMP, WebP |
| Output formats | SVG, PDF, EPS, DXF |
| Max file size | 10 MiB |
| Max resolution | 4,000,000 pixels (4096 px max per side) |
| Billing | 3 free hosted trial conversions included; 1 credit per successful conversion, downloads are free |

- **Idempotent retries:** Every conversion accepts an `Idempotency-Key` (auto-generated UUID v4 if omitted). Reuse the same key and image bytes after an uncertain network error to avoid double-charging.
- **No automatic retries:** Failed requests raise a structured error with HTTP status, `X-Vectali-Request-Id`, and `Retry-After`.
- **Server-side only:** Keep `VECTALI_API_KEY` in server environment variables, never in browser code, prompts, or Git.
- **Safe transport defaults:** 260-second timeout, redirects disabled, and cookies ignored.

---

Apache-2.0 · Source & tests in [vectali/api-tooling](https://github.com/vectali/api-tooling) (`v0.3.1`).
