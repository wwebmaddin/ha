# Arbeitsanweisungen für Codex

Lies vor Änderungen am Repository die `README.md` und befolge die dort festgelegten Dokumentationsregeln.

## Änderungen

- Halte jede Projektänderung in `changelog.md` fest. Ergänze einen kurzen Eintrag, der beschreibt, was geändert wurde. Lege die Datei an, falls sie noch nicht existiert.
- Bewahre vorhandene Einträge im Changelog und in der Dokumentation. Ergänze oder aktualisiere sie passend zur Änderung.
- Ändere die Projektarchitektur nicht stillschweigend. Dokumentiere grundlegende architekturelle Entscheidungen als ADR.

## Architecture Decision Records

- Lege ADRs unter `docs/adr/` ab und nummeriere sie fortlaufend, zum Beispiel `0001-kurzer-titel.md`.
- Pflege `docs/adr/README.md` als Index mit Nummer, Titel und Status aller ADRs.
- Jeder ADR enthält Titel, Status, Datum, Kontext, Entscheidung und Konsequenzen. Ergänze bei Bedarf Alternativen und Verweise.
- Verändere angenommene ADRs nicht nachträglich, um eine neue Entscheidung darzustellen. Erstelle stattdessen einen neuen ADR und kennzeichne den früheren als abgelöst, wenn das zutrifft.
- Verwende die ADR-Vorlage und die Statuswerte aus der `README.md`.
