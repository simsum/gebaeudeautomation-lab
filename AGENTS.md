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
- Bei jeder Änderung eines Labs dessen Versionsnummer und Stand (Datum der Änderung, nicht Aufrufdatum) auf der Portal-Startseite aktualisieren. Portal-Version und Stand bei Portaländerungen aktualisieren; geplante Labs erhalten keine Versionsnummer. Versionsangaben und CHANGELOG im selben Pull Request pflegen.
