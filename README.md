# ha

## Änderungen dokumentieren

Alle Änderungen am Projekt werden in der Datei [`changelog.md`](changelog.md) festgehalten. Ein Eintrag sollte kurz beschreiben, was geändert wurde und, falls hilfreich, warum.

## Architekturentscheidungen dokumentieren

Grundlegende architekturelle Entscheidungen werden als Architecture Decision Records (ADRs) dokumentiert. ADRs halten den Kontext einer Entscheidung, die gewählte Lösung und ihre Auswirkungen nachvollziehbar fest.

### Vorgeschlagene Struktur

```text
docs/
└── adr/
    ├── README.md
    ├── 0001-beispielentscheidung.md
    └── 0002-weitere-entscheidung.md
```

- Jede Entscheidung erhält eine fortlaufende Nummer und einen kurzen, aussagekräftigen Dateinamen.
- `docs/adr/README.md` dient als Index mit Nummer, Titel und Status aller ADRs.
- Ein ADR enthält mindestens Titel, Status, Datum, Kontext, Entscheidung und Konsequenzen.
- Bei Bedarf können betrachtete Alternativen sowie Verweise auf Diskussionen oder verwandte ADRs ergänzt werden.
- Einmal angenommene ADRs bleiben als Entscheidungshistorie erhalten. Änderungen werden durch einen neuen ADR dokumentiert, der den bisherigen Eintrag gegebenenfalls als abgelöst kennzeichnet.

### Vorlage für einen ADR

```markdown
# ADR NNNN: Titel der Entscheidung

- Status: Vorgeschlagen | Angenommen | Abgelehnt | Abgelöst
- Datum: YYYY-MM-DD

## Kontext

Welches Problem oder welcher Bedarf macht eine Entscheidung erforderlich?

## Entscheidung

Welche Lösung wurde gewählt?

## Konsequenzen

Welche Auswirkungen, Vorteile oder Nachteile ergeben sich?

## Betrachtete Alternativen

Welche anderen Optionen wurden erwogen und warum wurden sie verworfen?

## Verweise

Diskussionen, Dokumentation oder verwandte ADRs.
```
