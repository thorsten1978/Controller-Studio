<p align="center">
  <img src="controller-studio-logo.png" alt="Controller Studio – MLC und MTC4BT" width="720">
</p>

# Controller Studio

**Windows-Anwendung für MattzoLayoutController (MLC) und MTC4BT zur Legobahnautomatisierung.**

Independent Windows application for configuring and managing MattzoLayoutController and MTC4BT.

[Downloads / Releases](https://github.com/thorsten1978/Controller-Studio/releases) · [MattzoBricks](https://mattzobricks.com/) · [Rocrail Wiki](https://www.rocrail-wiki.net/doku.php?id=start-de)

## Deutsch

Controller Studio vereinfacht das Einrichten von ESP8266- und ESP32-Controllern mit MattzoControllers-Firmware. Visual Studio Code ist nicht erforderlich.

### Funktionen
- MLC: Szenarien, Weichen, Signale, Reedkontakte, Servos und Bahnübergänge
- MTC4BT: BLE-Hubs, Lokomotiven, Motoren und Beleuchtung
- Individuelle ESP-Boardprofile, GPIO-Prüfung und Anschlussgrafiken
- Rocrail-Einstellungen, USB-Assistent, OTA-Updates und Backups
- Lokale Netzwerkprofile, BLE-Gerätescanner und ESP8266-Migrationsassistent
- Deutsche und englische Oberfläche sowie PDF-Anleitungen

### Installation
1. Sobald eine öffentliche Version verfügbar ist, die Windows-ZIP unter [Releases](../../releases) herunterladen.
2. ZIP vollständig entpacken und im Ordner Controller Studio die Datei **Installieren.bat** ausführen.
3. Anschließend über die Desktop-Verknüpfung starten. Internet für die erstmalige Einrichtung erforderlich.
4. Bei manuellen Updates die laufende Anwendung schließen und die neue ZIP gleichermaßen installieren.

Controller-Konfigurationen und Zugangsdaten bleiben lokal. Bitte keine Passwörter, Netzwerkprofile oder Flash-Backups in öffentlichen Issues hochladen.

### Versionshistorie
- **V1.21**: Grafischer USB-Assistent mit umschaltbarer Terminalansicht, Firmware-Update-Prüfung beim Programmstart, neues Logo und Rocrail-Wiki-Link.
- **V1.22**: Automatische ESP-Board-Erkennung mit Board-Empfehlungen, erweiterte Anschluss- und Flash-Hinweise, verbesserte Controllerverwaltung und OTA-Serie.
- **V1.23**: Erweiterte und deutsch benannte Signal- und Szenariovorlagen, überarbeitete Programmoberfläche und optimierte Firmware-Auswahl.
- **V1.24**: MLC-Porterweiterungen mit PCA9685 und MCP23017, verbesserte TrixBrix- und Reedkontakt-Anschlussgrafiken, Rocrail-MQTT-Eingabehilfe und erweiterter ESP-Board-Katalog.
- **V1.25**: ESP8266-Flash-Sicherung und betreute Migration, erweiterte MTC4BT-Lok- und Lichtkonfiguration. Noch keine öffentliche Veröffentlichung in diesem Repository.
- **V1.26 (geplant)**: Programmupdate-Prüfung über GitHub Releases, verbesserte Anschlussgrafiken und Stromversorgungshinweise.

Die Wiederherstellung sämtlicher alter Firmware-Einstellungen ist nicht garantiert. Hardwarekompatibilität und Stromversorgung vor dem Flashen prüfen.

## English

Controller Studio helps configure ESP8266/ESP32-based MLC and MTC4BT controllers without Visual Studio Code. Features include wiring diagrams, Rocrail configuration, BLE hub and locomotive configuration, USB/OTA flashing, backups and supervised ESP8266 migration.

### Installation
Download the Windows ZIP from [Releases](../../releases) when available, extract it, run **Installieren.bat**, then launch via the desktop shortcut. Internet access is required for initial setup. Close the application before manual updates.

### Updates
Firmware updates and application updates are separate. Application update checks through this repository are planned for V1.26. No automatic application updates are available yet. Local credentials and controller data are not published.

## Credits / Bildquellen und Lizenzen

Eigenständiges, inoffizielles Community-Projekt von thorsten1978, inspiriert durch MattzoBricks und Legobahnautomatisierung. Original firmware documentation: [MattzoBricks](https://mattzobricks.com/). Third-party firmware, images, trademarks and documentation remain subject to their respective rights and licenses. No affiliation with MattzoBricks, LEGO, TrixBrix or Rocrail is implied.

Material from third parties will be published only where redistribution is permitted. For troubleshooting and suggestions, please use the Issues tab without sharing sensitive data.
