# Mein Finanzplaner (PWA)

## Inhalt
- `index.html`: vollständige Anwendung
- `manifest.webmanifest`: PWA-Metadaten
- `sw.js`: Offline-Caching

## Funktionen
- Konten mit frei definierbaren Salden
- Gebuchte und geplante Einnahmen/Ausgaben
- CSV-Import (Datum und Betrag erforderlich; weitere Spalten optional)
- Wiederkehrende Buchungen (wöchentlich, monatlich, jährlich)
- Monatsbudgets
- Spar- und Finanzprojekte
- 3-, 6- und 12-Monats-Liquiditätsvorschau
- JSON-Backup und Wiederherstellung

## Wichtige Hinweise
Die Anwendung speichert Daten lokal in IndexedDB des verwendeten Browsers. Es gibt keine automatische Bankanbindung und keine automatische iCloud-Synchronisierung. Auf dem iPhone kann die Backup-Datei über „Backup herunterladen“ in der Dateien-App unter iCloud Drive gesichert werden. Für die Wiederherstellung die JSON-Datei auswählen.

Eine PWA benötigt für Installation und Service Worker normalerweise HTTPS (oder localhost). Lade den Ordner auf einen HTTPS-Webspace oder verwende einen lokalen Entwicklungsserver. Öffne anschließend die URL in Safari und wähle „Zum Home-Bildschirm“.

## CSV-Import
Unterstützte Kopfzeilen (deutsch oder englisch):
- Datum / date (erforderlich)
- Betrag / amount (erforderlich)
- Verwendungszweck / description
- Kategorie / category
- Konto / account
- Art / type

Semikolon- oder komma-separierte CSV. Datumsformat `YYYY-MM-DD` oder `DD.MM.YYYY`. Dezimal-Komma wird unterstützt.

**Vor dem ersten echten Import:** mit einer Kopie deiner CSV testen. Importierte Umsätze werden als Buchungshistorie gespeichert, verändern aber nicht den von dir hinterlegten aktuellen Kontostand. So wird ein bereits aktueller Bankkontostand nicht versehentlich doppelt verrechnet. Doppelte Importe werden nicht automatisch erkannt. Überprüfe Salden und Dubletten.

## Sicherheits- und Funktionsgrenzen
- Die App ist ein privates Planungswerkzeug, keine Banksoftware.
- Keine Zugangsdaten, PINs oder TANs eintragen.
- Daten bleiben im Browserprofil. Browserdaten löschen kann die Daten entfernen.
- Regelmäßige Backups anlegen und mehrere Versionen behalten.
- Die Prognose ist eine einfache Cashflow-Simulation: Startsaldo plus geplante und wiederkehrende Buchungen. Nicht gebuchte echte Umsätze werden nicht automatisch erkannt.
- Für echte automatische iCloud-Synchronisierung wäre eine native iOS-App mit CloudKit oder ein abgesicherter Backend-Dienst nötig.
