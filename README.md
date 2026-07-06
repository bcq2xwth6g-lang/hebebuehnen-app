# Hebebühnen PWA für iPhone

Diese Version läuft direkt im iPhone-Browser und kann über Safari zum Home-Bildschirm hinzugefügt werden.

## Nutzung auf dem iPhone

1. Ordner auf einen Webserver legen oder lokal über einen kleinen Server starten.
2. Auf dem iPhone in Safari öffnen.
3. Teilen-Symbol antippen.
4. „Zum Home-Bildschirm“ wählen.

## Lokaler Test am Mac

Im Ordner starten:

```bash
python3 -m http.server 8080
```

Dann am Mac öffnen:

```text
http://localhost:8080
```

Für das iPhone im selben WLAN die lokale IP des Macs verwenden, z.B.:

```text
http://192.168.178.25:8080
```

Hinweis: Die Daten werden lokal im Browser gespeichert. Auf dem iPhone also im iPhone-Safari-Speicher. Für mehrere Geräte gleichzeitig bräuchte man eine Server-Version.
