# Changelog

## 0.7.1-cfw.11-1 (2026-12-26)

- **Fix (HA Ingress / Reverse Proxy):** `proxy_request_buffering on;` in `nginx.conf` aktiviert, damit eingehende `Transfer-Encoding: chunked`-`POST`-Requests mit bekanntem `Content-Length` an TeddyCloud (CycloneTCP) weitergeleitet werden (behebt `400 invalid value` beim Speichern von Einstellungen und Abbrüche bei Firmware-ZIP-Uploads).
- **Fix (Upstream-Logs):** `upstream backend` von `localhost:80` auf `127.0.0.1:80` umgestellt, um unnötige IPv6-`[::1]`-`Connection refused`-Einträge im Add-on-Log zu vermeiden.

## 0.7.1-cfw.11 (2026-12-25)

- Erstveröffentlichung des Home Assistant OS Add-ons **TeddyCloud CFW** auf Basis von `mrueg/addon-teddycloud`
- Build-Quelle umgestellt auf [`Oaradla/teddycloud_cfw`](https://github.com/Oaradla/teddycloud_cfw) (Tag `tc_v0.7.1-cfw.11`)
- Kompilierung direkt aus dem Quellcode mit `NO_SANITIZERS=2` für `amd64` und `aarch64`
- NGINX-Ingress (Port `8099`), Healthcheck, `/share`- und `/media`-Mapping, persistente Pfade (`/config/teddycloud/...`, `/data/teddycloud/...`) und Backup-Ausschluss für `teddycloud/cache`
- Automatische Übernahme von Default-`tonies.json` / `tonieboxes.json` nur, falls noch nicht vorhanden
- Add-on-Option `disable_web_auth` (`TEDDYCLOUD_WEB_AUTH_DISABLE=1`) zur Notfall-Wiederherstellung des Web-UI-Logins
- GitHub-Actions-Workflows für Multi-Arch-Builds und tägliche Upstream-Updates (inkl. Prerelease-/Alpha-Releases)
