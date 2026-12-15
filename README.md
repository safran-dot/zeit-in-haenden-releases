# zeit-in-haenden-releases

Signierte Firmware-Updates (OTA) für die Uhr „zeit-in-haenden“ (ESP32-S3).

Jedes Release enthält:

- `firmware.bin` – das Firmware-Abbild
- `manifest.json` – Version, Download-Adresse, SHA-256 und Signatur

Die Uhr lädt nur Firmware mit höherer Versionsnummer, prüft die SHA-256-Prüfsumme
und eine ECDSA-P-256-Signatur über `zeit-in-haenden|<version>|<sha256>` gegen den
eingebauten öffentlichen Schlüssel. Alles andere wird verworfen.
Startet eine neue Firmware nicht sauber, kehrt die Uhr automatisch zur vorherigen zurück.
