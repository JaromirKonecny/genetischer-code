# Claim-Schema (schema_version 1)

Eine JSON-Zeile je Claim in `claims/<id>.jsonl`. Nie überschreiben oder löschen: Eine Korrektur ist eine neue Zeile mit `supersedes`.

## Pflichtfelder

| Feld | Inhalt |
|---|---|
| `claim_id` | `<id>#c001`, fortlaufend |
| `statement` | ein Satz, Deutsch, englische Fachbegriffe bleiben |
| `source_id` | `<id>` |
| `locator` | Seite und Abschnitt, bei Zahlen mit Tabelle oder Abbildung: `S. 412, Tab. 2` |
| `quote` | wörtliche Stützpassage in Originalsprache |
| `evidence_type` | `experiment`, `genome_analysis`, `simulation`, `theory`, `review_statement`, `own_replication` |
| `claim_origin` | `own_result` (Befund dieses Papers) oder `cited` (dort nur berichtet) |
| `level` | `code_property`, `present_day_selection`, `historical_cause`, `background` |
| `scope` | `{"system": "…", "setting": …, "era": …}`; setting: `in_vitro`, `in_vivo`, `in_silico`, `theoretical`, `not_applicable`; era: `prebiotic`, `pre_LUCA`, `present_day`, `era_independent`, `unspecified` |
| `topics` | Liste aus `vocab/topics.tsv` |
| `entities` | Liste aus `vocab/entities.tsv` |
| `extracted_by` | Modell und Datum |
| `schema_version` | `1` |

## Optionale Felder

| Feld | Inhalt |
|---|---|
| `value`, `unit` | Zahl und Einheit. Zahl verlangt Fundstelle mit Nummer und `verified_by` |
| `null_model` | `{"ensemble": "…", "measure": "…", "error_model": "…"}` bei Optimalitätsaussagen |
| `stance`, `target_id` | `supports`, `contradicts`, `qualifies`, `replicates`, `fails_to_replicate` gegenüber einem älteren Claim |
| `bears_on` | Liste `{"hypothesis": "<id aus vocab/hypotheses.tsv>", "direction": "supports" \| "weakens" \| "neutral", "why": "ein Satz"}` |
| `supersedes` | `claim_id`, die dieser Eintrag ersetzt |
| `verified_by` | wer die Zahl oder Aussage an der PDF-Seite gegengelesen hat, mit Datum |
| `note` | Einschränkung, Lesehinweis, OCR-Zweifel |

## Beispiel

```json
{"claim_id": "autor-2005-beispiel#c007", "statement": "Unter Polar Requirement als Maß liegt der Standardcode bei Fehlern an der dritten Codonposition besser als alle bis auf 1 von 10.000 Zufallscodes.", "source_id": "autor-2005-beispiel", "locator": "S. 240, Abb. 2", "quote": "…", "value": 0.0001, "unit": "Anteil besserer Codes", "evidence_type": "simulation", "claim_origin": "own_result", "level": "code_property", "scope": {"system": "Standardcode", "setting": "in_silico", "era": "era_independent"}, "null_model": {"ensemble": "Permutation der Aminosäuren über feste Codonblöcke", "measure": "Polar Requirement", "error_model": "Punktmutationen, gewichtet nach Position"}, "topics": ["code-optimality", "error-minimization"], "entities": ["standard-genetic-code", "randomized-codes", "polar-requirement"], "bears_on": [{"hypothesis": "H3-error-minimization", "direction": "supports", "why": "Eigenschaft belegt, Ursache nicht"}], "extracted_by": "claude-fable-5-2, 2026-12-12", "verified_by": "Prüfpass 2026-12-12", "schema_version": 1}
```
