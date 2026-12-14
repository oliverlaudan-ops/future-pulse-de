# Redaktionsbetrieb – freigegebener Produktivbetrieb

## Geltungsbereich und Regelhierarchie

Dieses Dokument regelt den freigegebenen produktiven Ablauf für neue redaktionelle Beiträge durch NEO. Die frühere Phase-1-Sperre für Zeitplanung, PR-Merge und Veröffentlichung ist aufgehoben. Es ersetzt keine fachlichen Vorgaben: Bei Stil, Format und SEO gelten vorrangig [`../styleguide/00-ARTIKEL-VORLAGE-AKTUELL.md`](../styleguide/00-ARTIKEL-VORLAGE-AKTUELL.md), [`../styleguide/01-content-styleguide-hauptdokument.md`](../styleguide/01-content-styleguide-hauptdokument.md), [`../styleguide/08-seo-checkliste-detailliert.md`](../styleguide/08-seo-checkliste-detailliert.md) und [`../SEO-RULES.md`](../SEO-RULES.md). Für Metadaten, unabhängige Review-Nachweise, SHA-256 und CI gelten [`CONTENT-METADATA.md`](CONTENT-METADATA.md) und [`NEO-PUBLISHING-GUARDRAILS.md`](NEO-PUBLISHING-GUARDRAILS.md); diese maßgeblichen Dateien enthalten die einzelnen Gates, die hier nicht dupliziert werden.

Bei Konflikten gilt: (1) Schutz- und CI-Gates in den genannten Review-/Guardrail-Dokumenten, (2) konkrete SEO-Regeln und aktuelle Styleguides/Vorlage, (3) dieser Betriebsplan, (4) allgemeine oder historische Anleitungen. Widersprüchliche historische Dokumente sind keine aktive Ermächtigung.

## Rollen und Ablauf

NEO arbeitet als unabhängiger redaktioneller Workflow: Recherche mit dokumentierten Primärquellen, Artikelentwurf nach den maßgeblichen Styleguides, unabhängiges Review durch eine andere Instanz und nachvollziehbare PR-/CI-Prüfung. NEO bzw. der Writer darf nicht das eigene Review erteilen oder Review-Nachweise fingieren. Die genauen Metadaten-, Review-, Hash- und CI-Anforderungen stehen ausschließlich in den oben verlinkten Gates.

Beiträge werden ausschließlich in einem Feature-Branch und PR vorbereitet. Direkte Pushes nach `main` bleiben verboten. NEO darf reguläre Artikel-PRs nach bestandenem unabhängigem Schlussreview und grüner GitHub-CI ohne zusätzliche menschliche Einzelfreigabe regulär nach `main` mergen. Ein technischer CI-PASS allein oder ein Draft-Review reicht nicht aus. Nach dem Merge sind GitHub-Pages-Deployment, Erreichbarkeit des Artikels, Inhaltsverzeichnis/Sprunglinks und Anzeige unter „Neueste Artikel“ zu prüfen; erst dann als veröffentlicht melden.

## Zeitplanung und Themenqueue

Der produktive Redaktionslauf ist dienstags und freitags um 09:00 Uhr in `Europe/Berlin` freigegeben. Das zulässige Startfenster reicht von 09:00 Uhr (einschließlich) bis 10:00 Uhr (ausschließlich), Ortszeit `Europe/Berlin`. Die vier Stunden maximale Laufzeit zählen ab dem tatsächlichen Start und sind unabhängig vom Startfenster. Pro Termin höchstens ein neuer Artikel; keine Nachholung verpasster oder abgebrochener Termine. Ein innerhalb des Fensters gestarteter Lauf darf die Prüfung und Veröffentlichung anschließend abschließen.

Für jeden Termin gilt das geplante Datum in `Europe/Berlin`. NEO verwendet genau einen Branch `editorial/YYYY-MM-DD`, setzt `[NEO YYYY-MM-DD]` vor den PR-Titel und hält die Termin-ID `neo-editorial-YYYY-MM-DD` im PR-Text fest. So bleibt der Termin nach dem Löschen des Branches auffindbar.

1. Vor dem Start prüft NEO den Laufstatus, `origin/main`, vorhandene Termin-Branches, offene und geschlossene Artikel-PRs sowie bereits veröffentlichte Beiträge. Abgeschlossene oder abgebrochene Termine bleiben beendet.
2. NEO nutzt die vorhandenen Schutzmechanismen des Schedulers und von GitHub gegen parallele Läufe. Eine eigene persistente Sperrinfrastruktur ist nicht vorgeschrieben. Eine Existenzprüfung allein schließt gleichzeitige Starts nicht aus.
3. Vor der Publikation gleicht NEO den Termin erneut ab. Für einen bestehenden Vorgang gibt es keinen zweiten Publikationsversuch. Bei unklarem Ergebnis prüft NEO ausschließlich den vorhandenen Request, Branch und PR. Bei Konkurrenz, ungeklärtem Status, widersprüchlichen Regeln oder einem ungeeigneten Publikationsweg stoppt NEO und meldet den konkreten Grund.
4. Der Writer hat höchstens zwei redaktionelle Korrekturrunden. Bleiben Mängel offen, endet der Lauf. Keine Wiederholungsschleifen.

Der Abschlussbericht nennt Termin, Artikel, Review-, CI-, Merge- und Deploymentstatus sowie Links zu PR und Artikel, soweit vorhanden. Ausführliche Befunde bleiben im Reviewbericht. Bei Fehlern nennt NEO den betroffenen Schritt und die Fehlermeldung. Ein fehlgeschlagenes Deployment löst keinen neuen Artikel aus.

Die Datei `blog-automation/topics.json` enthält die Themenreserve und bildet den freigegebenen NEO-Zeitplan als Metadaten ab. Vor jeder Auswahl Aktualität, Primärquellen, veröffentlichte Artikel und offene Entwürfe auf Überschneidungen prüfen; `pending` allein ist kein Nachweis eines unverbrauchten Themas. Strategie und Archiventscheidungen stehen in [THEMENSTRATEGIE.md](THEMENSTRATEGIE.md). Die Metadaten starten oder konfigurieren keinen externen Scheduler. Abacus und sein automatischer Refill bleiben deaktiviert.

## Historische Systeme und Anleitungen

Abacus AI ist vollständig deaktiviert. Verweise auf Abacus, den Scheduled Task, autonome Commits/Pushes oder dessen Refill-Ablauf sind ausschließlich historische Dokumentation und dürfen nicht als aktuelle Betriebsanleitung verstanden werden. Auch frühere direkte Push-/Deployment-Schritte in allgemeinen README-Anleitungen gelten nicht für den Agentenbetrieb. Maßgeblich für Agenten ist dieser Plan zusammen mit den verlinkten Style-, SEO-, Review- und CI-Regeln.

## Freigabestand und Änderungshistorie

- **28.11.2026:** Produktionsfreigabe des Betreibers für den automatischen NEO-Redaktionsbetrieb; die zuvor verbliebene Phase-1-Betriebsregel wurde dabei nicht angeglichen.
- **01.12.2026:** Oliver hat nach dem dadurch blockierten 09:00-Uhr-Lauf ausdrücklich die Korrektur der Repository-Regeln beauftragt. Diese Fassung dokumentiert die Freigabe und ersetzt die früheren Phase-1-Sperren. Historische Abnahmeberichte sind keine aktuellen Betriebssperren.
- **04.12.2026:** Das dokumentierte Startfenster an die Betreiberfreigabe vom 28.11. und den bestehenden NEO-Cron-Auftrag angeglichen. Der am 04.12. gestoppte Lauf wird nicht nachgeholt.
- Die Dokumentationskorrektur behauptet keine neue technische End-to-End-Abnahme und verändert keinen externen Scheduler. Für den Duplikatschutz gilt der Abschnitt „Zeitplanung und Themenqueue“. Der gestoppte Lauf vom 01.12. wird nicht automatisch nachgeholt.
