# MeTime Web 1.0 – kostenlose Version

## Installation ohne laufende Kosten

Die Anwendung besteht aus statischen Dateien. Es gibt keinen Server, kein Konto in der App, keine Werbung, keine Käufe, keine API-Schlüssel und keine externen Bibliotheken.

1. ZIP auf einem Computer entpacken. In GitHub ein neues **öffentliches** Repository (z. B. `metime`) erstellen. Nur die App-Dateien hochladen, niemals persönliche Gesundheitsdaten oder Backups.
2. `index.html`, `app.js`, `sw.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png` in die oberste Ebene des Repositorys hochladen.
3. Unter Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)` → Save wählen. Ein kostenloser GitHub-Account für die Bereitstellung genügt, solange die kostenlose Pages-Funktion verfügbar ist.
4. Sobald GitHub Pages die HTTPS-Adresse anzeigt, diese weitergeben. Auf dem iPhone in Safari öffnen → Teilen → Zum Home-Bildschirm. Die App muss einmal vollständig online geladen werden, bevor der Offline-Modus funktioniert.

Alternativ kann jeder statische HTTPS-Webhost verwendet werden. Keine echten Gesundheitsdaten im Repository speichern. Der App-Code ist bei öffentlichem Hosting öffentlich, die persönlichen Eingaben werden nicht zum Host übertragen.

## Datenschutz und Sicherung

- Speicherung in IndexedDB im Browserprofil, keine automatische Übertragung oder geräteübergreifende Synchronisation.
- Unter Profil → Datenschutz und App-Sperre kann die gesamte lokale Datenbank mit einem Passwort verschlüsselt werden (AES-256-GCM, PBKDF2-SHA-256, 600.000 Iterationen). Standardmäßig ist diese zusätzliche Verschlüsselung nicht aktiviert. Das Passwort kann nicht zurückgesetzt werden.
- Verschlüsselte Backups regelmäßig exportieren. Browserdaten können durch Löschen, Speicherbereinigung, Wechsel des Geräts oder der Website-Adresse verloren gehen. Backups nicht im öffentlichen Repository ablegen.
- Ein Hosting-Anbieter kann gewöhnliche HTTP-Zugriffsdaten erhalten. Es gibt keine integrierte Analyse oder Tracking-Funktion. App-Code und Hosting müssen vertrauenswürdig bleiben; Änderungen am veröffentlichten Code könnten lokale Daten gefährden.
- Anhänge sind auf 12 MB pro Datei begrenzt; der gesamte verfügbare Speicher hängt vom Browser ab.

## Enthaltene Funktionen

Dashboard mit konfigurierbaren Karten; Zyklus und Symptome mit einfacher Schätzung ab drei dokumentierten Periodenstarts; Medikamentenplan mit Uhrzeiten, Intervallen, Wochentagen, Bedarf, Einnahmehistorie und Bestand; Vitalwerte und Labor; Gesundheitsakte und Dokumente; Notfallpass; Arztbericht; Stimmung; Tagebuch; Schlaf; Trinken; Ernährung und Rezepte; Bewegung; Kalender mit Wiederholungen; Schichtstunden; Aufgaben und Einkaufslisten; Gewohnheiten; Selfcare-Timer; Vorsorge; einfache Statistiken; lokaler regelbasierter Assistent; Suchfunktion; fünf Farbthemen und Dark Mode; verschlüsselte Backups.

## Grenzen gegenüber dem nativen Master-Prompt

Keine direkte HealthKit-, EventKit- oder Flo-Anbindung; keine automatische Apple-Watch-Synchronisation. Zyklus-CSV-Import nutzt ein eigenes dokumentiertes Format, nicht das originale Flo- oder Apple-Health-Exportformat. Keine garantierten Erinnerungen bei geschlossener App; Hinweise werden nur bei geöffneter App angezeigt. Keine native Face-ID-Integration. Die Druckfunktion verwendet den Systemdialog; PDF-Speicherung hängt vom Browser ab. Kein automatischer PDF-Dateigenerator. Keine Wechselwirkungsprüfung, medizinische Beratung, Dosierungsänderung oder zuverlässige Verhütung. Keine vollständige Umsetzung aller Unterfunktionen des nativen Master-Prompts (z. B. keine interaktive Körperkarte, keine integrierte Sprachaufnahme, keine Widgets, keine erweiterten Korrelationsanalysen, keine vollständigen komplexen Medikamentenschemata). Keine klinische Validierung oder Sicherheitszertifizierung.

## Prüfung

JavaScript-Syntaxprüfung und isolierte Node-Tests bestanden: Zyklusberechnung, Unterdrückung der Prognose bei hormoneller Verhütung, Medikamentenintervalle und Bestandskorrektur, Schlaf über Mitternacht, Kalenderwiederholung, Trinkmenge, Verschlüsselung/Entschlüsselung, falsches Passwort, Dashboard- und Modul-HTML. Browser-End-to-End-Test war in der Entwicklungsumgebung durch eine Browser-Richtlinie blockiert. Installation, Offline-Betrieb, Speicherverhalten, Benachrichtigungen, Druck und Bedienung müssen auf dem tatsächlichen iPhone getestet werden. Vor Nutzung mit echten Gesundheitsdaten zunächst mit fiktiven Daten prüfen.
