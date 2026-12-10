## Warum die Einstellung für GDT wichtig ist

T2med legt einen Auftrag wie `ana-i.gdt` über eine Windows-Freigabe ab. Der Fragebogenserver verarbeitet ihn lokal, legt die Antwort `ana-o.gdt` an und entfernt den Eingang. In einer Praxis zeigte Windows danach zeitweise noch den alten Verzeichnisinhalt. Dadurch erkannte T2med die Antwort verspätet. Auch bei `wartezimmer-GDT` entfernt der Server abgeholte Aufrufe lokal.

## Globale Einstellungen ab Version 1.7.5

Die Vollinstallation trägt auf dem Hauptserver diese drei Werte in `/etc/samba/smb.conf` ein.

```ini
[global]
   smb2 leases = no
   oplocks = no
   level2 oplocks = no
```

- `smb2 leases = no` schaltet die Aushandlung von SMB2-/SMB3-Leases serverweit ab. Damit entfällt auch eine Voraussetzung für SMB3-Verzeichnis-Leases, über die Windows Verzeichnisinhalte zwischenspeichern kann.
- `oplocks = no` deaktiviert opportunistische Sperren als Standard für die Freigaben. Über solche Sperren kann ein Client Dateizugriffe lokal zwischenspeichern.
- `level2 oplocks = no` schaltet die Variante für gemeinsam gelesene Dateien ausdrücklich ab. Sie setzt aktivierte Oplocks voraus.

Die Vorgaben gelten auch für `GDT` und `wartezimmer-GDT`. Eigene Freigaben können für die beiden Oplock-Optionen abweichende Werte festlegen. Bei großen Dateien oder häufigen Zugriffen kann das geringere Caching zusätzlichen Netzwerkverkehr verursachen. `posix locking` regelt die Zusammenarbeit mit lokalen Dateisperren. `sync always` steuert das synchrone Schreiben auf den Datenträger. Beide Optionen behalten für diese Änderung ihren bisherigen Wert. [Samba-Handbuch](https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html#SMB2LEASES)

## Bestehenden Server umstellen

1. Auf dem Hauptserver die aktuelle Konfiguration sichern und öffnen.

   ```bash
   sudo cp -a /etc/samba/smb.conf "/etc/samba/smb.conf.bak.$(date +%Y%m%d-%H%M%S)"
   sudoedit /etc/samba/smb.conf
   ```

2. Im vorhandenen Abschnitt `[global]` die drei Werte aus dem Beispiel setzen. Vorhandene Einträge für dieselbe Option dort anpassen. Bei einer Bestandsinstallation genügt diese Änderung. Die vollständige Neu-Konfiguration des Installers würde zusätzlich Dienste einrichten und Passwörter neu setzen.
3. Konfiguration prüfen. Bei einer Fehlermeldung die Datei korrigieren. Nach erfolgreicher Prüfung Samba neu laden.

   ```bash
   sudo testparm -s && sudo systemctl reload smbd
   ```

4. Am betroffenen Windows-Arbeitsplatz laufende GDT-Vorgänge abschließen und die Programme mit Zugriff auf diese Freigaben schließen. Die bestehende SMB-Verbindung zum Hauptserver trennen, neu verbinden und T2med wieder öffnen. So werden die Einstellungen für die neue Sitzung ausgehandelt.

## Funktion prüfen

Mit einem Testpatienten einen Fragebogen anfordern und am Tablet abschließen. T2med sollte die Antwort beim nächsten Abruf einlesen. Die Antwortdatei kann im Explorer bereits wieder verschwunden sein, wenn T2med sie abgeholt hat.

Für das Wartezimmer einen einzelnen Testaufruf auslösen und die Anzeige am Bildschirm prüfen. Ein direkter Browseraufruf von `wartezimmer-server.php` holt den nächsten wartenden Auftrag ab und entfernt dessen GDT-Datei.

[Installer und Änderungen in Version 1.7.5](https://github.com/thomaskien/fragebogenpi/releases/tag/v1.7.5)
