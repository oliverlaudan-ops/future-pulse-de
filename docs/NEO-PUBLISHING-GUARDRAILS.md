# NEO: GitHub-Veröffentlichungsregeln (aktualisiert 01.12.2026)

NEO arbeitet für neue Future-Pulse-Beiträge ausschließlich über einen Feature-Branch und einen Pull Request. Keine direkten Pushes auf `main`, keine Force-Pushes, keine Änderungen am Ruleset, keine GitHub-Admin-Bypässe. Keine Berechtigungserweiterung, keine zusätzlichen kostenpflichtigen Dienste. Die Betreiberfreigabe vom 28.11.2026 ist im [Redaktionsbetrieb](REDAKTIONSBETRIEB.md) dokumentiert: produktive NEO-Läufe und reguläre Artikel-PR-Merges sind innerhalb dieses Betriebsplans nach allen Gates erlaubt; keine zusätzliche menschliche Einzelfreigabe nötig.

## Verbindliche Gates

1. Researcher recherchiert und dokumentiert Primärquellen. Writer erstellt den Artikel. Ein **unabhängiger** Reviewer prüft den exakten finalen Text nach der letzten Änderung und dokumentiert seine Befunde.
2. Neue Artikel enthalten korrekte KI-Metadaten. `human_reviewer` bleibt leer, solange kein Mensch geprüft hat. `ai_reviewer` benennt den tatsächlichen Reviewer. Keine erfundenen Freigaben.
3. Vor jedem Merge muss jeder neue oder geänderte KI-Artikel einen gültigen, unabhängigen, hashgebundenen Bericht besitzen, unabhängig von PR-/Hugo-Draft-Status. Der Bericht darf nach dem ersten Artikel-Commit nachgereicht werden; vorher bleibt CI rot. Nur für die tatsächliche Veröffentlichung bei vollständigem PASS: `draft: false`, `ai_review_status: passed`, echtes `review_date` und `reviews/<slug>.json` mit SHA-256 der finalen Artikeldatei. Keine Selbstfreigabe durch NEO oder den Writer.
4. Der Reviewer verantwortet die fachliche Freigabe. Der verpflichtende GitHub-Check `pr-validation` prüft Metadaten, Reviewnachweis und SHA-256, führt Regressionstests und Hugo-Builds aus und prüft die gerenderten Inhalte einschließlich der isolierten Vorschau. Lokale Wiederholungen sind zur Fehlersuche optional. Die CI belegt weder die inhaltliche Richtigkeit noch die Urheberschaft des Reviews.
5. Vor dem Merge prüft NEO, dass der aktuelle PR-Head dem geprüften Stand entspricht und `pr-validation` für diesen Head erfolgreich ist. Bei Abweichungen, Fehlern oder unklarem Status stoppt NEO. Nach allen Gates darf NEO im freigegebenen Produktivbetrieb einen Artikel-PR ohne Draft-Status regulär mergen. GitHub löscht danach den Feature-Branch automatisch. NEO meldet die Veröffentlichung erst nach erfolgreichem Pages-Deployment und den Website-Prüfungen gemäß Redaktionsbetrieb.
6. NEO darf weder Validierungsskripte noch GitHub-Workflows, Branchschutz, KI-Policy oder Theme im regulären Artikelbetrieb verändern. Dafür ist ein gesondert genehmigter Wartungs-PR nötig.

## Historischer Testmodus

Der frühere Testauftrag für PR #18 lautete: Draft, `draft: true`, `ai_review_status: passed_draft_only`; kein Merge und keine Veröffentlichung. Dieser historische Testauftrag sperrt den freigegebenen regulären Redaktionsbetrieb nicht. Der Test demonstriert ausdrücklich, dass jeder neue oder geänderte KI-Artikel ohne unabhängigen Reviewer-Nachweis vom Validator abgewiesen wird, auch als Draft. Ein technischer Draft-PASS ist keine Publikationsfreigabe.
