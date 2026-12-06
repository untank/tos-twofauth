# 2FAuth 9.1.0-2 for TOS 7

TOS 7 Docker application package (four files) for [2FAuth](https://github.com/Bubka/2FAuth).

Documentation revision: expanded the app-center descriptions with TOTP/HOTP
generation, imports and multi-user features, rewrote the important notes, and
updated the publisher to `Lesmor`. The upstream image and features are
unchanged.

## Assets

| Architecture | File | SHA-256 |
|---|---|---|
| x86_64 | `twofauth_x86_64.tar.gz` | `9f9b327f5df03d3441fa8e6da98373f38b611ee15058510ca43bac8a98f972cb` |
| aarch64 | `twofauth_aarch64.tar.gz` | `42be83e084c5aa7efa26df228b0b54bc4d20e899f12c73e75628659893d75506` |

## Details

- Upstream image: `2fauth/2fauth:9.1.0` (`linux/amd64`, `linux/arm64`)
- `application_type`: `docker`; `compose_project`: `twofauth`; `depend`: `["DockerEngine"]`
- Web UI: host `18000` → container `8000`
- Container user: `1000:1000` (non-root)
- Data: `/Volume1/DockerAppData/twofauth/data` → `/2fauth`, including the
  SQLite database and the generated `app_key`.
- First visit: create the account and set a strong password; registration can
  be disabled afterwards.

## Validation

- x86_64: TOS 7.1.0498-beta, App Center 1.1.0012. Direct `docker compose`
  validation with the package above: cold start and restart both healthy, web
  UI HTTP 200, process running as UID 1000, and the existing `app_key` and
  SQLite database were mounted and persisted.
- aarch64: build and static validation only; no ARM hardware was available.

## License

Upstream 2FAuth is licensed under **AGPL-3.0**. Source:
<https://github.com/Bubka/2FAuth>. This package distributes only the TOS
integration files and does not modify the upstream application.
