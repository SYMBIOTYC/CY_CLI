# CY-CLI Releases

Бинарные релизы CY-CLI для всех платформ.

## Установка

### macOS / Linux (self-updating installer v2)

```bash
curl -fsSL https://raw.githubusercontent.com/SYMBIOTYC/CY-CLI-releases/main/install-v2.sh | bash
```

### Windows (self-updating installer v2)

```powershell
irm https://raw.githubusercontent.com/SYMBIOTYC/CY-CLI-releases/main/install-v2.ps1 | iex
```

### macOS (.dmg)

Скачайте `.dmg` из [Releases](https://github.com/SYMBIOTYC/CY-CLI/releases) и перетащите `CY-CLI.app` в `/Applications`.

## Поддерживаемые платформы

- Linux: `x86_64-unknown-linux-gnu`, `aarch64-unknown-linux-gnu`
- macOS: `x86_64-apple-darwin`, `aarch64-apple-darwin`
- Windows: `x86_64-pc-windows-msvc`, `aarch64-pc-windows-msvc`

## Проверка

```bash
cy --version
cy m
cy ls
cy hist
```

## Лицензия

Apache-2.0

## SYMBIOTYC Cloud — Documentation & Integration

### Canonical Documentation
- [Public API Wiki](https://github.com/SYMBIOTYC/CLOUD)
- [Public Site](https://symbiotyc.github.io/CLOUD/)

### Component Documentation
- CY / Cyborg release and packaging sector mapping: **UNMAPPED** — no CY-specific sector page is present in the verified Cloud Wiki tree or public component catalog.
- [macOS CY Bridge reference](https://github.com/SYMBIOTYC/CY_CLI/blob/main/packaging/macos/cy_bridge.README.md)

### Ownership
- Public platform API contracts: SYMBIOTYC/CLOUD
- Cross-platform CLI release artifacts: this repository
- CY CLI source implementation: [SYMBIOTYC/cy-cli](https://github.com/SYMBIOTYC/cy-cli)
- Cross-project inventory: SYMBIOTYC/Ecosystem-Registry
