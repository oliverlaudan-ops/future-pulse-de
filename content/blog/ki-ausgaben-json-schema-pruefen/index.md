---
title: "KI-Ausgaben mit JSON Schema prüfen [2027]"
date: 2027-01-01
draft: false
description: "KI-Ausgaben mit JSON Schema prüfen: Nutze 5 Schritte, um fehlerhafte Felder und unbelegte Werte in deinem Workflow zu erkennen. Jetzt Testfälle anlegen! [2027]"
summary: "Gültiges JSON ist noch kein verlässliches Ergebnis. Mit einem kleinen Schema und gezielten Testfällen prüfst du die Übergabe zwischen KI und Anwendung."
tags: ["KI-Tools", "Automatisierung", "AI Agents", "Prompt Engineering"]
keywords: ["KI-Ausgaben prüfen", "JSON Schema", "strukturierte KI-Ausgaben", "JSON validieren"]
author: "Oliver Laudan"
cover:
  image: ""
  alt: ""
  caption: ""
  relative: false
ShowToc: true
TocOpen: true
ai_generated: true
ai_model: "OpenAI ChatGPT"
human_reviewer: ""
ai_reviewer: "OpenAI ChatGPT / separater Future-Pulse-Reviewer"
ai_review_status: passed
review_date: 2027-01-01
---

Du lässt eine KI Supportanfragen sortieren. Sie liefert statt einer Kategorie plötzlich einen langen Text, den dein nachgeschalteter Workflow nicht verarbeiten kann. Oder noch schwieriger: Die Antwort ist perfekt formatiert, verweist aber auf das falsche Ticket.

Wenn du **KI-Ausgaben mit JSON Schema prüfen** möchtest, brauchst du deshalb mehrere Kontrollen. JSON (JavaScript Object Notation) ist ein Datenformat. JSON Schema beschreibt, welche Struktur und welche Werte darin zulässig sind.

Dieser Leitfaden zeigt dir anhand eines erfundenen Supportbeispiels fünf Schritte für eine kontrollierte Datenübergabe. Du brauchst dafür keinen produktiven Helpdesk und keinen echten Kundendatensatz.

## KI-Ausgaben prüfen: drei Ebenen

Eine Antwort kann auf drei unterschiedliche Arten fehlschlagen:

- **Syntax:** Der Text lässt sich nicht als JSON lesen, etwa wegen einer fehlenden schließenden Klammer.
- **Struktur:** Das JSON lässt sich lesen, aber ein Pflichtfeld fehlt oder enthält den falschen Datentyp.
- **Inhalt:** Alle Felder entsprechen dem Schema, doch eine Aussage ist falsch oder nicht durch die Eingabe belegt.

Ein Schema kann beispielsweise erzwingen, dass eine Kategorie aus einer festen Liste stammt. Es entscheidet aber nicht selbstständig, welche Kategorie fachlich zur Anfrage passt.

Für deine Anwendung bedeutet das: Eine gültige Struktur erlaubt die nächste Prüfung, noch keine automatische Aktion. Der [Leitfaden zum Bau eigener AI Agents](/blog/ai-agents-selbst-bauen-tutorial/) erklärt den größeren Workflow. Hier konzentrierst du dich auf die Schnittstelle, an der der KI-Vorschlag an deine Anwendung übergeben wird.

## JSON Schema passend entwerfen

**Schritt 1: Lege einen Datenvertrag fest.** Angenommen, eine KI soll für ein bestehendes Ticket die Kategorie „drucker“, „netzwerk“ oder „unklar“ vorschlagen. Sie soll außerdem eine Textstelle aus dem Ticket als Beleg angeben.

Beginne mit diesen drei Feldern:

```json
{
  "type": "object",
  "properties": {
    "ticket_id": {"type": "string"},
    "kategorie": {
      "enum": ["drucker", "netzwerk", "unklar"]
    },
    "beleg": {"type": ["string", "null"]}
  },
  "required": ["ticket_id", "kategorie", "beleg"],
  "additionalProperties": false
}
```

Das Schema verlangt ein Objekt. Die Liste unter `required` macht alle drei Felder verpflichtend, während `additionalProperties: false` zusätzliche Felder ausschließt. `enum` begrenzt die Kategorie auf drei zulässige Werte.

Der Beleg darf eine Zeichenkette oder `null` sein. So kannst du fehlende Belege ausdrücklich darstellen, ohne einen Text erfinden zu müssen. Die offizielle [JSON-Schema-Referenz für Objekte](https://json-schema.org/understanding-json-schema/reference/object) und die [Dokumentation zu enum](https://json-schema.org/understanding-json-schema/reference/enum) erklären diese Regeln.

Das Beispiel ist absichtlich klein. Es beschreibt einen Klassifikationsvorschlag, keine Anweisung, ein Ticket zu ändern.

**Schritt 2: Fordere strukturierte Ergebnisse an.** Manche KI-Schnittstellen unterstützen eine schemaorientierte Ausgabe direkt. Die [OpenAI-Dokumentation zu Structured Outputs](https://developers.openai.com/api/docs/guides/structured-outputs) beschreibt diesen Ansatz und seine Grenzen.

Prüfe für dein konkretes Modell und deine Schnittstelle, welche Schemaelemente unterstützt werden. Eine einfache Aufforderung wie „Antworte als JSON“ ersetzt diese Einschränkungen nicht. Auch bei strukturierter Ausgabe musst du Fehler der Schnittstelle, unvollständige Antworten und Ablehnungen behandeln.

## Struktur und Belege validieren

**Schritt 3: Prüfe die empfangenen Daten.** Die Anwendung liest die Antwort mit einem JSON-Parser und prüft das Ergebnis mit einem Validator gegen das festgelegte Schema. Verwende dafür eine Bibliothek, die den gewählten JSON-Schema-Standard unterstützt.

Eine erfundene Eingabe lautet:

- Ticket-ID: T-104
- Tickettext: „Der Drucker zeigt Papierstau an.“

Ein passender Vorschlag könnte so aussehen:

```json
{
  "ticket_id": "T-104",
  "kategorie": "drucker",
  "beleg": "Papierstau"
}
```

Das Beispiel erfüllt die festgelegte Struktur. Die Anwendung muss jetzt noch feststellen, ob T-104 tatsächlich das bearbeitete Ticket ist.

**Schritt 4: Prüfe den Inhalt getrennt.** Vergleiche die zurückgegebene ID mit der ID aus dem aktuellen Auftrag. Prüfe bei einer konkreten Kategorie, ob der Beleg nicht leer ist und wortgetreu im Originaltext vorkommt. Bei „unklar“ verlangt unser beispielhafter Prozess einen Beleg von `null` und leitet das Ticket an eine Person zur Sichtung weiter.

Diese zusätzlichen Geschäftsregeln liegen außerhalb des gezeigten Schemas. Du kannst einige davon mit einem komplexeren Schema abbilden, aber der Vergleich mit einem konkreten Originalticket benötigt dessen Daten.

Selbst ein wörtlicher Beleg ist noch kein Beweis für die richtige Einordnung. „Kein Papierstau“ enthält beispielsweise ebenfalls das Wort „Papierstau“. Bei widersprüchlichen oder mehrdeutigen Angaben muss eine fachliche Prüfung entscheiden.

Für mehrstufige Anwendungen hilft dir das [Testverfahren für KI-Agenten](/blog/ki-agenten-evaluieren/), solche Fehlerfälle über einzelne Datenübergaben hinaus zu untersuchen.

## KI-Ausgaben mit Testfällen prüfen

**Schritt 5: Teste positive und negative Fälle.** Lege ein kleines Testset an, bevor du den KI-Vorschlag in einem realen Prozess nutzt. Verwende im folgenden Beispiel immer das erfundene Ticket T-104 mit dem oben beschriebenen Text.

| Fall | Abweichung vom passenden Vorschlag | Erwarteter Befund |
|---|---|---|
| A | Keine | Struktur und Beispielregeln erfüllt |
| B | Feld `ticket_id` fehlt | Schema lehnt ab |
| C | Kategorie `hardware` | Schema lehnt ab |
| D | Zusätzliches Feld `schliessen` | Schema lehnt ab |
| E | ID T-999 | Schema erlaubt, ID-Prüfung lehnt ab |
| F | Beleg „WLAN defekt“ | Schema erlaubt, Textprüfung lehnt ab |
| G | Kategorie `unklar`, Beleg `null` | Schema erlaubt, Weiterleitung zur Sichtung |

Die Tabelle zeigt erwartetes Verhalten, keine gemessene Leistung eines KI-Modells. Du kannst diese Fälle direkt als künstliche Antworten an deine eigene Prüfstrecke übergeben. So testest du den Validator unabhängig davon, ob die KI den jeweiligen Fehler heute tatsächlich erzeugt.

Ergänze noch einen syntaktisch ungültigen JSON-Text und eine leere oder abgebrochene Modellantwort. Bei beiden darf deine Anwendung kein verwertbares Klassifikationsergebnis voraussetzen.

Teste außerdem einen neuen Satz realitätsnaher, aber anonymisierter Anfragen, der nicht zur Entwicklung des Prompts verwendet wurde. Hinterlege die fachlich erwartete Kategorie vorab und prüfe sowohl die korrekten Vorschläge als auch die Fälle, die besser an einen Menschen gehen.

## Fehler kontrolliert weiterleiten

Entscheide vorab, was nach einem Fehler passieren darf. Ein fehlendes Pflichtfeld könnte einen begrenzten erneuten Versuch rechtfertigen, sofern dabei keine externen Aktionen ausgelöst werden. Ein nicht belegbarer Inhalt sollte dagegen nicht einfach durch einen plausibel klingenden Ersatzwert repariert werden.

Für unser Beispiel gelten drei mögliche Ergebnisse:

- Struktur ungültig: Verarbeitung stoppen und Fehlergrund festhalten.
- Struktur gültig, Inhalt zweifelhaft oder Kategorie unklar: zur Sichtung vorlegen.
- Struktur und Inhalt geprüft: Vorschlag anzeigen; jede tatsächliche Änderung benötigt die dafür vorgesehene Berechtigung.

Protokolliere den Typ des Fehlers, die verwendete Schema-Version und die Entscheidung der Anwendung. Speichere nicht automatisch sämtliche Tickettexte, wenn für die Diagnose eine Referenz und ein Fehlercode genügen. Wenn du das Schema änderst, führe die alten Testfälle erneut aus und ergänze Beispiele für die neuen Felder.

## Fazit: Form ist nicht Wahrheit

Ein kleiner Datenvertrag legt fest, was deine KI liefern soll. Die Strukturprüfung filtert ungeeignete Antworten heraus, und der Abgleich mit den Eingabedaten erkennt weitere Fehler. Keine dieser Kontrollen allein beweist, dass ein autonomer Workflow sicher oder fachlich zuverlässig ist.

Starte mit einem einzelnen, lesenden Klassifikationsschritt. Definiere die erwarteten Felder, prüfe die sieben Beispielfälle und dokumentiere, welche Antworten tatsächlich akzeptiert oder abgelehnt werden. Erst danach entscheidest du, ob dein Prozess eine weitere Aktion überhaupt unterstützen soll.

---

## Weiterführende Artikel

- [KI im IT-Support: sicherer Pilot](/blog/ki-it-support-sicherer-pilot/)
- [Multi-Agent-Systeme und strukturierte Übergaben](/blog/multi-agent-systeme-orchestrierung-2026/)
- [Idempotenz: doppelte Aktionen vermeiden](/blog/idempotenz-automatisierungen-doppelte-aktionen-vermeiden/)
