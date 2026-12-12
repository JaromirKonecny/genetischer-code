---
name: ingest
description: Wertet genau ein Paper für die Wissensbasis aus und schreibt Karte, Claims und Manifest-Zeile. Verwenden bei "/ingest", "werte das Paper aus", "nimm die Quelle auf" oder einer neuen Datei unter raw/.
---

# Ingest: ein Paper je Durchlauf

Ein Ingest schreibt genau drei Dinge: `papers/<id>.md`, `claims/<id>.jsonl`, eine Manifest-Zeile über `./kb add`. Keine andere Karte und kein fremder Claim werden angefasst.

## Schritte

1. **Dublette prüfen.** `./kb find "<DOI oder Titelwörter>" --kind card`. Gibt es die Quelle schon: melden und aufhören.
2. **ID vergeben:** `erstautor-jahr-kurzwort`, Kleinbuchstaben. Preprint und begutachtete Fassung sind zwei Einträge, in der Karte über `related` verknüpft.
3. **Metadaten holen** aus Crossref, PubMed oder OpenAlex (DOI, PMID, Autoren, Zeitschrift, Jahr, Status). Nie aus dem Gedächtnis. Prüfe, ob die Arbeit zurückgezogen wurde.
4. **Rohdatei ablegen** unter `raw/<id>.<endung>`. Nie verändern. Strukturierter Volltext (JATS-XML aus PubMed Central, LaTeX von arXiv) hat Vorrang vor PDF.
5. **Volltext erzeugen:** `pdftotext -layout raw/<id>.pdf /tmp/<id>.txt`, dann `./kb convert <id> /tmp/<id>.txt --first-page <erste Druckseite>`. Dann `./kb add <id> --raw raw/<id>.pdf --doi … --pmid … --access fulltext_pdf --date JJJJ-MM-TT`.
6. **Paper vollständig lesen.** Text aus `fulltext/<id>.md`. Tabellen, Abbildungen und jede Zahl am PDF selbst lesen (Read mit `pages`), nicht am Konvertat.
7. **Karte schreiben** nach `vorlage-karte.md`.
8. **Claims schreiben** nach `schema-claims.md`. Richtwert 15 bis 40 je Paper. Aufnehmen: zentrale Befunde, alle für uns wichtigen Zahlen, Methodenentscheidungen (Vergleichsensemble, Maß, Fehlermodell), ausdrückliche Einschränkungen der Autoren, negative Ergebnisse, und was das Paper über andere Arbeiten behauptet (`claim_origin: cited`).
9. **Prüfen:** `./kb validate`. Jeder Fehler wird behoben, nicht umgangen.
10. **Prüfpass.** Ein zweiter Agent (Subagent, nur lesend, stärkstes Modell) bekommt Claims und PDF und prüft je Claim: Deckt das Zitat die Aussage? Ist die Aussage enger oder gleich weit wie das Paper, nie weiter? Stimmen Zahl, Einheit, Fundstelle mit der PDF-Seite? Stimmen `level` und `scope`? Befunde arbeitest du ein. Geprüfte Zahlen bekommen `verified_by`.
11. **Vernetzen.** `./kb cross tension --new <id>` und `./kb find` zu den Kernbegriffen. Wo ein neuer Claim einen älteren stützt, einschränkt oder ihm widerspricht: `stance` und `target_id` im neuen Claim setzen. Den älteren nicht ändern.
12. **Hypothesenbezug.** Für jeden Claim prüfen, ob er eine Hypothese aus `vocab/hypotheses.tsv` stützt oder schwächt, und `bears_on` setzen. Suche aktiv nach dem, was gegen H1 und H1a spricht. Ein Paper, das nur „stützt“ ergibt, ist ein Anlass, noch einmal zu lesen.
13. **Bericht an Jaro** (kurz): Kernaussage, Zahl der Claims, Bestätigungen, Widersprüche, Folgen für frühere Einschätzungen, Kandidaten für Lücken oder Entdeckungen. Neue Kandidaten sofort mit `/fund` ablegen.
14. **Commit:** `ingest: <id> (<n> Claims)`. Rohdatei, Volltext, Karte, Claims und Manifest in einem Commit.

## Regeln für gute Claims

- Ein Claim ist ein Satz mit einer Aussage. „Und“ zwischen zwei Befunden heißt: zwei Claims.
- Formuliere so eng wie das Paper. Kein „zeigt, dass der Code optimal ist“, wenn dort steht „kleiner als bei 10.000 Zufallscodes unter Maß X“.
- `quote` ist eine wörtliche, zusammenhängende Stelle aus `fulltext/<id>.md`, 8 bis 40 Wörter. Der Abgleich ignoriert Zeilenumbrüche, Silbentrennung und Groß- und Kleinschreibung, sonst nichts. Ist die Stelle im Konvertat durch Spaltensatz oder OCR zerrissen, nimm eine saubere Stelle, die dasselbe belegt, und nenne die eigentliche Fundstelle im `locator`.
- Bei Aussagen zur Optimalität immer `null_model` füllen: Vergleichsmenge, Maß, Fehlermodell.
- `level` trennt: `code_property` (berechenbare Eigenschaft der Codetabelle), `present_day_selection` (an heutigen Sequenzen gemessen), `historical_cause` (Behauptung über die Entstehung), `background`.
- `scope.era` sagt, wofür der Befund gilt, nicht wofür die Autoren ihn deuten. Eine Genomanalyse an Retroviren ist `present_day`, auch wenn die Diskussion über die frühe Welt spricht. Die Deutung ist ein eigener Claim mit `level: historical_cause`.
- Nur Abstract gelesen (`access: abstract_only`): höchstens Claims aus dem Abstract, keine Methoden, keine Zahlen aus zweiter Hand. Quelle auf `beschaffung.md` setzen.
