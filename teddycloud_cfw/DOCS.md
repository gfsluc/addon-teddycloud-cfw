# Home Assistant Add-on: TeddyCloud CFW

Dieses Add-on führt [TeddyCloud CFW (`Oaradla/teddycloud_cfw`)](https://github.com/Oaradla/teddycloud_cfw) direkt auf Home Assistant OS aus – inklusive Unterstützung für die Toniebox Custom Firmware (CFW, CC3200 & ESP32-S3), Home Assistant Ingress, MQTT-Integration und persistenten Datenpfaden.

Die Add-on-Architektur basiert auf [`mrueg/addon-teddycloud`](https://github.com/mrueg/addon-teddycloud).

## 1. Custom-Firmware-Funktionen aktivieren

Nach dem ersten Start sind die CFW-Funktionen aus Kompatibilitätsgründen standardmäßig deaktiviert:

1. Öffne **TeddyCloud CFW** über die Home-Assistant-Seitenleiste (Ingress).
2. Wechsle zu **Einstellungen → Custom Firmware**.
3. Aktiviere **`cfw.enabled`** (und bei Bedarf `cfw.remote_control`, `cfw.show_battery`, `cfw.battery_log`).
4. Starte TeddyCloud über die Web-Oberfläche neu (wird vom s6-Service automatisch sauber wieder hochgefahren).

## 2. Home Assistant Integration über MQTT

1. Stelle sicher, dass ein MQTT-Broker (z. B. das offizielle **Mosquitto broker** Add-on) läuft und ein MQTT-Benutzer eingerichtet ist.
2. Trage in der TeddyCloud-CFW-Oberfläche unter **Einstellungen → MQTT** Broker-Host, Port (`1883`), Benutzername, Passwort und Topic-Präfix (z. B. `teddyCloud`) ein und aktiviere `mqtt.enabled`.
3. Auf den Tonieboxen mit CFW muss die **Fernsteuerung** aktiviert sein.

Danach erscheinen in Home Assistant automatisch unter dem jeweiligen Toniebox-Gerät die CFW-Entitäten:

| Entität | Typ | Funktion |
| --- | --- | --- |
| `CfwPause` | `button` | Wiedergabe pausieren |
| `CfwContinue` | `button` | Wiedergabe fortsetzen |
| `CfwStop` | `button` | Wiedergabe stoppen |
| `CfwNext` | `button` | Nächstes Kapitel |
| `CfwPrev` | `button` | Vorheriges Kapitel |
| `CfwVolume` | `number` | Lautstärke setzen / lesen |
| `CfwPlay` | `text` | Tag-UID abspielen |
| `CfwState` | `sensor` | Wiedergabestatus |
| `CfwChapter` | `sensor` | Aktuelles Kapitel |
| `CfwBattery` | `sensor` | Akkustand (%) |
| `CfwBatteryVoltage` | `sensor` | Akkuspannung (V) |
| `CfwBatteryRemaining` | `sensor` | Geschätzte Restlaufzeit (min) |
| `CfwResumeConflict` | `sensor` | Resume-Konflikt-Status |

### Beispiel-Dashboard-Karte (Lovelace YAML)

Ersetze `${BOX_ID}` durch die ID deiner Box aus den Home-Assistant-Gerätedetails:

```yaml
type: entities
title: Toniebox (CFW)
entities:
  - entity: sensor.teddycloud_box_${BOX_ID}_cfwstate
    name: Status
  - entity: sensor.teddycloud_box_${BOX_ID}_cfwchapter
    name: Kapitel
  - entity: sensor.teddycloud_box_${BOX_ID}_cfwbattery
    name: Akku
  - entity: sensor.teddycloud_box_${BOX_ID}_cfwbatteryvoltage
    name: Akkuspannung
  - entity: sensor.teddycloud_box_${BOX_ID}_cfwbatteryremaining
    name: Restlaufzeit
  - entity: number.teddycloud_box_${BOX_ID}_cfwvolume
    name: Lautstärke
  - entity: button.teddycloud_box_${BOX_ID}_cfwprev
    name: Vorheriges Kapitel
  - entity: button.teddycloud_box_${BOX_ID}_cfwpause
    name: Pause
  - entity: button.teddycloud_box_${BOX_ID}_cfwcontinue
    name: Fortsetzen
  - entity: button.teddycloud_box_${BOX_ID}_cfwstop
    name: Stopp
  - entity: button.teddycloud_box_${BOX_ID}_cfwnext
    name: Nächstes Kapitel
  - entity: text.teddycloud_box_${BOX_ID}_cfwplay
    name: Tag-UID abspielen
```

## 3. Ingress & Ports

- **Home Assistant Ingress (Standard):** Die Web-Oberfläche läuft intern über NGINX auf Port `8099` und ist ohne zusätzliche Portfreigaben direkt in der Home-Assistant-Seitenleiste erreichbar.
- **Port `443/tcp` (Standard aktiv):** TLS-API für die Tonieboxen. Falls Home Assistant selbst oder ein Reverse Proxy (z. B. NGINX Proxy Manager) Port `443` belegt, muss einer der Dienste auf einen anderen Port umgestellt werden.
- **Ports `80/tcp` und `8443/tcp` (Standard deaktiviert):** Können in den Add-on-Netzwerkeinstellungen aktiviert werden, wenn direkter HTTP-/HTTPS-Zugriff auf die Web-Oberfläche außerhalb von Home Assistant gewünscht ist.

## 4. Persistente Pfade & Backups

| Pfad im Add-on | Pfad in Home Assistant | Inhalt |
| --- | --- | --- |
| `/teddycloud/certs` | `/config/teddycloud/certs` | Server- und Client-Zertifikate |
| `/teddycloud/config` | `/config/teddycloud/config` | `config.ini`, `tonies.json`, Web-Auth, CFW-Akku-Logs (`cfw/battery/`), `cfw/resume.json` |
| `/teddycloud/data/content` | `/data/teddycloud/content` | Audio-Inhalte |
| `/teddycloud/data/library` | `/data/teddycloud/library` | Eigene Audio-Bibliothek |
| `/teddycloud/data/firmware` | `/data/teddycloud/firmware` | CFW-Firmware-Pakete & Images |
| `/teddycloud/data/www/custom_img` | `/data/teddycloud/custom_img` | Eigene Cover-Bilder |
| `/teddycloud/data/www/plugins` | `/data/teddycloud/plugins` | Web-Plugins |
| `/teddycloud/data/cache` | `/data/teddycloud/cache` | Cache (**automatisch vom HA-Backup ausgeschlossen**) |
| `/share` | `/share` | Freigegebener HA-Ordner |
| `/media` | `/media` | HA-Medienordner |

> Die eingebauten CFW-Ansagedateien (`event-notice-de.taf`, `event-notice-en.taf`, `event-notice-fr.taf`) liegen direkt im Image unter `/teddycloud/data/www/cfw/`.

## 5. Add-on-Optionen

- **`disable_web_auth`** (`false` als Standard): Wiederherstellungsmodus für den optionalen Web-UI-Login. Setzt `TEDDYCLOUD_WEB_AUTH_DISABLE=1`, um Login und Netzwerkfilter vorübergehend zu umgehen. Nach der Korrektur unbedingt wieder deaktivieren!

## 6. Updates

### Automatische Updates über GitHub-Repository

Wenn dieses Verzeichnis als eigenes GitHub-Repository betrieben wird, prüft der Workflow `.github/workflows/update-upstream.yaml` täglich auf neue `tc_v*`-Releases (inkl. Alpha-/Prerelease-Versionen) von `Oaradla/teddycloud_cfw`, baut `amd64` + `aarch64` und erhöht anschließend `Dockerfile`, `config.yaml` und `CHANGELOG.md`.

### Vorgebaute GHCR-Images aktivieren (optional, schnellere Updates)

Standardmäßig baut Home Assistant das Add-on lokal auf dem Host (funktioniert sofort ohne externe Registry). Sobald du das Repo auf GitHub gepusht und den Workflow **Build** (mit `publish: true`) einmal ausgeführt hast:

1. Stelle in den GitHub-Package-Einstellungen die beiden Pakete `teddycloud-cfw-amd64` und `teddycloud-cfw-aarch64` auf **Public**.
2. Entferne in `teddycloud_cfw/config.yaml` das `#` vor `image:` und ersetze `<GITHUB_USER>` durch deinen GitHub-Benutzernamen in Kleinbuchstaben:
   ```yaml
   image: ghcr.io/<GITHUB_USER>/teddycloud-cfw-{arch}
   ```
3. Ab dem nächsten Update lädt Home Assistant fertige Images direkt aus GHCR herunter, statt auf dem Raspberry Pi / Server selbst zu kompilieren.
