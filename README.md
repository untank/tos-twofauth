# 2FAuth for TOS 7 · Docker application

TOS 7 Docker application package for 2FAuth (package version `9.1.0-1`).
App Center installs it through DockerEngine and runs the upstream `2fauth/2fauth:9.1.0` image.

## Package

```text
twofauth_<arch>.tar.gz
├── config.ini
├── twofauth.lang
├── twofauth.svg
└── docker-compose.yml
```

- `application_type`: `docker`
- `compose_project`: `twofauth`
- `depend`: `["DockerEngine"]`
- Web UI: `x-app-meta.web` port `18000`, protocol `http`
- Web: host `18000` → container `8000`
- Data: /Volume1/DockerAppData/twofauth/data:/2fauth
- Container user: `1000:1000`

## Requirements

- TOS 7.1, x86_64 (`amd64`) or aarch64 (`arm64`)
- DockerEngine installed and enabled in App Center
- Host port `18000` free

## Build

```bash
./build.sh x86_64
./build.sh aarch64
```

## Install

Docker applications are installed by App Center from the online package; the
local `/app/install/manual` path does not support Docker applications. For
local functional validation, extract the package and run `docker compose up -d`.

## Notes

- AGPL-3.0
-  首次打开请创建账户；APP_KEY 首次启动自动生成并保存在 /2fauth/app_key；请备份数据卷。
- Upstream: https://github.com/Bubka/2FAuth

## License

AGPL-3.0. Upstream: https://github.com/Bubka/2FAuth
