# Vorlage für `papers/<id>.md`

Frontmatter: flache `schlüssel: wert`-Zeilen, Listen als `[a, b]`. Pflicht: id, title, authors, year, venue, doi (`none`, wenn es keine gibt), status, access, one_liner, extracted_by, schema_version.

```markdown
---
id: autor-2005-beispiel
title: Vollständiger Titel
authors: Nachname A, Nachname B
year: 2005
venue: Journal of Molecular Evolution 60(3):233-245
doi: 10.1000/xyz
pmid: 12345678
status: peer_reviewed
access: fulltext_pdf
evidence_types: [simulation]
topics: [code-optimality]
related: []
cites_konecny: false
one_liner: Ein Satz, was die Arbeit zeigt, so eng wie die Arbeit selbst.
extracted_by: claude-fable-5-2, 2026-12-12
schema_version: 1
---

## Frage und Hintergrund
## Methode (Schritt für Schritt, mit Vergleichsensemble, Maß, Fehlermodell)
## Ergebnisse (Verweise auf Claim-IDs, keine Zahlen ohne Claim)
## Kritik (versteckte Annahmen, Nullmodell, Zirkularität, Geltung für die frühe Welt)
## Bedeutung für das Projekt (welche Hypothese stützt oder schwächt es, über welche Claims)
## Offene Fragen und mögliche eigene Analysen
```

Status: `peer_reviewed`, `preprint`, `book`, `thesis`, `other`. Zugriff: `fulltext_structured`, `fulltext_pdf`, `abstract_only`, `secondary_only`. Die Karte bleibt unter 150 Zeilen. Sie ist Navigationshilfe, nie Beleg.
