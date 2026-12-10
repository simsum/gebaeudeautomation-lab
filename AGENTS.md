# Entwicklungsrichtlinien

- Deutsch, herstellerneutral; Begriff Gebäudeautomation verwenden.
- Normative Anforderungen, Herstellerabhängigkeiten und Praxisempfehlungen klar trennen. Quellen verlinken.
- Jede Fachanwendung in `labs/<name>/index.html`; nur tatsächlich vorhandene Module verlinken.
- Offline-Funktion erhalten; keine externen Bibliotheken ohne Absprache.
- Berechnungen mit bekannten Referenzwerten und Grenzfällen testen; Browserprüfung dokumentieren.
- Änderungen in separaten Branches mit Pull Requests vornehmen; bestehende Funktionen erhalten.
- Keine Zugangsdaten oder personenbezogenen Projektdaten veröffentlichen.
- Änderungen im CHANGELOG dokumentieren.
- Interaktive Werkzeuge in aufsteigender, lückenloser Reihenfolge nummerieren. Die Inbetriebnahme-Checkliste steht immer als letztes Werkzeug; neue Werkzeuge davor einfügen und Nummerierung sowie Navigation entsprechend aktualisieren.
- Jedes veröffentlichte Lab verwaltet Versionsnummer und Änderungsdatum ausschließlich in seiner eigenen HTML-Seite (`meta name="lab-version"` und `meta name="lab-updated"`, Datum YYYY-MM-DD). Die Portal-Karte liest diese Metadaten automatisch per Fetch; keine duplizierten Lab-Versionsangaben auf der Startseite. Bei Lab-Änderungen die Metadaten und den CHANGELOG im selben Pull Request pflegen. Portal-Version nur bei Änderungen am Portal aktualisieren. Nur tatsächlich verfügbare Labs als Karten anzeigen. Neue Labs einmalig als Karte mit Link und `data-lab-version` registrieren. Bei nicht abrufbaren Metadaten einen neutralen Hinweis statt erfundener Versionsdaten anzeigen.
