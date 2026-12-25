# Home Assistant Add-on: TeddyCloud CFW

Home Assistant OS Add-on für [**Oaradla/teddycloud_cfw**](https://github.com/Oaradla/teddycloud_cfw) (TeddyCloud mit Toniebox Custom-Firmware-Unterstützung), aufgebaut auf der bewährten Vorlage [**mrueg/addon-teddycloud**](https://github.com/mrueg/addon-teddycloud).

## Features

- **Basierend auf `mrueg/addon-teddycloud`**: NGINX-Ingress (`8099`), Healthcheck, `/share`- & `/media`-Mapping, persistente Pfade (`/config/teddycloud/...`, `/data/teddycloud/...`), Backup-Ausschluss für `teddycloud/cache`.
- **Vollständige CFW-Funktionen**: Baut direkt aus `Oaradla/teddycloud_cfw` (inkl. `event-notice-{de,en,fr}.taf`, Firmware-Library mit CA-Zertifikaten für GitHub-Downloads, Akku-Logs, Resume-Status, Remote Control über MQTT).
- **Sauberer Quellcode-Build**: `NO_SANITIZERS=2` auf `ghcr.io/hassio-addons/ubuntu-base/{arch}:12.0.1` für `amd64` und `aarch64`.
- **Zukunftssicher updatebar**: Enthält GitHub-Actions-Workflows für tägliche Upstream-Checks (erkennt auch Alpha-/Prerelease-Tags wie `tc_v0.7.1-cfw.11`), Multi-Arch-Builds und optionales GHCR-Publishing.
- **Recovery-Option**: `disable_web_auth` (`TEDDYCLOUD_WEB_AUTH_DISABLE=1`) direkt über die Add-on-Konfiguration in Home Assistant.

## Installation in Home Assistant OS

### Option A: Als GitHub-Add-on-Repository (empfohlen für Updates)

1. Push dieses Verzeichnis in ein neues öffentliches GitHub-Repository (z. B. `https://github.com/<DEIN_USER>/addon-teddycloud-cfw`).
2. In Home Assistant: **Einstellungen → Add-ons → Add-on-Store → ⋮ (oben rechts) → Repositories**.
3. Füge die URL deines GitHub-Repositories hinzu.
4. Installiere **TeddyCloud CFW** aus dem Store und starte es.

### Option B: Lokal als Local Add-on

1. Kopiere den Ordner `teddycloud_cfw/` nach `/addons/teddycloud_cfw/` auf deinem Home Assistant OS Host (z. B. per Samba/SSH).
2. In Home Assistant: **Einstellungen → Add-ons → Add-on-Store → ⋮ → Nach Updates suchen**.
3. Installiere **TeddyCloud CFW** aus dem Bereich *Lokale Add-ons*.

*(Bei lokalen Add-ons gibt es keine automatische Update-Benachrichtigung – für Updates einfach den Ordner ersetzen und „Neu erstellen“ klicken.)*

## Erste Schritte & Home Assistant Integration

Eine vollständige Anleitung zu:
- Aktivierung von `cfw.enabled`
- MQTT-Anbindung & allen CFW-Entitäten (`CfwPause`, `CfwContinue`, `CfwStop`, `CfwNext`, `CfwPrev`, `CfwVolume`, `CfwPlay`, `CfwState`, `CfwChapter`, `CfwBattery`, ...)
- Beispiel-Dashboard-YAML
- Ports, persistenten Pfaden und GHCR-Aktivierung

findest du in [`teddycloud_cfw/DOCS.md`](teddycloud_cfw/DOCS.md) (wird auch direkt in Home Assistant im Tab **Dokumentation** des Add-ons angezeigt).

## Lizenz

Der Add-on-Wrapper steht unter der MIT-Lizenz (siehe [`LICENSE`](LICENSE), basierend auf `mrueg/addon-teddycloud`). TeddyCloud CFW selbst steht unter der GPL-2.0-Lizenz.
