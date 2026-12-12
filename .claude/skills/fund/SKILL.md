---
name: fund
description: Legt eine Lücke, eine Entdeckung oder einen bisher unbenannten Widerspruch in findings.jsonl ab. Verwenden, sobald bei Recherche, Ingest oder Analyse etwas Neues auffällt, auch wenn es gegen Jaros Hypothese spricht, und bei "/fund".
---

# Fund ablegen

Melde von dir aus und sofort. Ein Fund gegen die eigene Hypothese ist genauso wichtig wie einer dafür.

Eine JSON-Zeile in `findings.jsonl`:

- `finding_id`: `F-JJJJ-MM-TT-nn`
- `date`
- `kind`: `gap` (ungetestete oder unbeantwortete Frage), `discovery` (neue Beobachtung), `contradiction` (Widerspruch zwischen Arbeiten, den niemand benannt hat), `combination` (Verbindung zweier Befunde aus verschiedenen Quellen)
- `statement`: was genau neu ist, ein bis drei Sätze
- `claims`: Liste der beteiligten Claim-IDs
- `bears_on`: wie bei Claims, mit Richtung
- `novelty_check`: wo und mit welchen Begriffen gesucht wurde, ob es schon publiziert ist (PubMed, Google Scholar, bioRxiv, Zitationen der beteiligten Arbeiten), mit Datum und Ergebnis
- `confidence`: `low`, `medium`, `high`, mit einem Satz Begründung
- `next_step`: kleinster Schritt, um den Fund zu sichern
- `publishable`: `blog`, `preprint`, `short_note`, `part_of_larger`, `no`
- `status`: `open`, `confirmed`, `rejected`, `published`

Regeln:

- Ohne `novelty_check` ist es kein Fund, sondern eine Vermutung. „Nicht gefunden“ heißt nicht „gibt es nicht“: Suchorte und Begriffe nennen.
- Ein Kandidat aus `./kb cross` wird erst zum Fund, wenn beide Stellen im Original gelesen sind.
- Status ändern heißt: neue Zeile mit derselben `finding_id` und neuem `status`, dazu `note`. Die jüngste Zeile gilt.
- Sag Jaro den Fund in einem Absatz: was, wie sicher, nächster Schritt.
