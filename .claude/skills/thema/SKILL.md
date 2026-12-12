---
name: thema
description: Erzeugt oder erneuert eine Themenseite als Synthese aus Claims. Verwenden bei "/thema <name>" oder wenn Jaro einen Überblick über einen Themenbereich verlangt.
---

# Themenseite

Themenseiten sind wenige und entstehen nur auf Auftrag. Sie werden aus Claims geschrieben, nie aus anderen Themenseiten oder Karten.

1. `./kb claims --topic <thema> --limit 200`, dazu `./kb cross tension` und `./kb cross gaps`.
2. Schreibe `topics/<thema>.md` mit Frontmatter `topic: <thema>`, `claims_seen: <Zahl der Claims zum Thema>`, `updated: JJJJ-MM-TT`.
3. Gliederung: Stand in fünf Sätzen. Was ist belegt (nach Ebene getrennt: Eigenschaft des Codes, Selektion heutiger Sequenzen, historische Ursache). Was ist umstritten (beide Seiten mit Claim-IDs). Was gilt nur für heutige Organismen. Lücken. Bedeutung für die Hypothesen.
4. Jede Aussage zitiert mindestens eine Claim-ID in der Form `<id>#c001`. Aussagen ohne Claim sind als [ABLEITUNG] oder [IDEE] markiert.
5. `./kb validate`. Die Seite bleibt unter 200 Zeilen.

`./kb status` meldet eine Themenseite als veraltet, sobald es mehr Claims zum Thema gibt als `claims_seen`.
