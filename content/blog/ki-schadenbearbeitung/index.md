---
title: "KI-Schadenbearbeitung: 5 Schritte 2026"
date: 2026-12-22
draft: false
description: "KI-Schadenbearbeitung in 5 Schritten: Prüfe Dokumente, erkenne Fehler und behalte Entscheidungen beim Menschen. Plane deinen ersten Assistenz-Pilot [2026]."
summary: "Wie du eine KI-Assistenz für Versicherungsfälle begrenzt, mit Testakten prüfst und menschliche Entscheidungen absicherst."
tags: ["KI-Tools", "Automatisierung", "Datenqualität"]
keywords: ["KI-Schadenbearbeitung", "Versicherung KI Assistenz", "Schadenprüfung menschliche Kontrolle"]
author: "Oliver Laudan"
cover:
  image: ""
  alt: ""
  caption: ""
  relative: false
ShowToc: true
TocOpen: true
ai_generated: true
ai_model: "OpenAI ChatGPT / Chatty"
human_reviewer: ""
ai_reviewer: "OpenAI ChatGPT / separater Future-Pulse-Reviewer"
ai_review_status: passed
review_date: 2026-12-22
---

Eine Kundin meldet einen Wasserschaden. Die KI liest ihre E-Mail, findet zwei Anhänge und erstellt eine Zusammenfassung.

Jetzt schlägt sie vor, den Fall abzulehnen, weil angeblich ein Nachweis fehlt. Dabei liegt der Nachweis auf Seite drei eines schlecht gescannten Dokuments. Genau hier entscheidet sich, ob **KI-Schadenbearbeitung** zur Entlastung beiträgt oder zusätzliche Probleme verursacht.

Du brauchst für den Einstieg kein System, das Versicherungsentscheidungen eigenständig trifft. In fünf Schritten kannst du eine Assistenz für die interne Vorbereitung von Schadenakten planen, prüfen und begrenzt einsetzen. Das folgende Beispiel ist ein fiktives Prüfkonzept, keine Messung aus einem Versicherungsunternehmen.

## 1. Begrenze die KI-Schadenbearbeitung

Beginne mit einem einzigen Schadenprozess, etwa der Aufnahme eines gemeldeten Sachschadens. Die Assistenz darf eingehende Unterlagen sortieren, sichtbare Angaben extrahieren, offene Fragen markieren und einen Entwurf für die interne Fallübersicht erstellen. Eine Person entscheidet anschließend anhand der Originalunterlagen, was tatsächlich vorliegt.

Schließe zunächst verbindlich aus, dass die KI Ansprüche bewertet, Zahlungen freigibt, Fälle ablehnt oder Nachrichten selbst versendet. Auch eine Einstufung als Betrugsverdacht gehört nicht in diesen begrenzten Auftrag. Wenn sich der Umfang später ändern soll, muss das Team die Risiken und die dafür erforderlichen Kontrollen neu beurteilen.

Die europäische Versicherungsaufsicht EIOPA beschreibt in ihrer [Opinion zu KI-Governance und Risikomanagement vom August 2025](https://www.eiopa.europa.eu/publications/opinion-artificial-intelligence-governance-and-risk-management_en) gegenüber nationalen Aufsichtsbehörden einen risikobasierten, verhältnismäßigen Ansatz. Ihre [Erläuterung](https://www.eiopa.europa.eu/eiopa-publishes-opinion-ai-governance-and-risk-management-2025-08-06_en) nennt unter anderem Daten-Governance, Nachvollziehbarkeit und menschliche Aufsicht. Das ist der fachliche Ausgangspunkt für diese Gestaltung, keine Freigabe für einen konkreten Einsatz und keine pauschale rechtliche Einstufung aller Schadenprozesse.

## 2. Belege Angaben in der Schadenakte

Definiere ein kleines Ausgabeformat, bevor du das Modell mit Dokumenten arbeiten lässt. Bei der Schadenmeldung könnten die Felder Schadenart, gemeldetes Datum, vorhandene Dokumente und noch ungeklärte Angaben genügen. Jeder extrahierte Wert sollte einen Verweis auf die konkrete Quelle enthalten, etwa Dokumentname und Seite. Bei widersprüchlichen Angaben soll die Assistenz beide nennen statt einen Wert zu erfinden.

Beispiel für die interne Übersicht:

| Feld | Fiktive Ausgabe | Ursprung |
| --- | --- | --- |
| Gemeldetes Schadendatum | 12. Dezember | Formular, Seite 1 |
| Rechnung | Vorhanden | Anlage 2, Seite 1 |
| Schadenhöhe | Widersprüchliche Angaben | Formular und Kostenvoranschlag |
| Deckungsentscheidung | Nicht Bestandteil der Assistenz | Menschliche Prüfung erforderlich |

Ein schlecht lesbares Dokument ist nicht dasselbe wie ein fehlendes Dokument. Trenne deshalb Zustände wie „nicht eingereicht“, „nicht lesbar“ und „noch nicht geprüft“. Lass fehlende Werte ausdrücklich offen: Eine vollständig ausgefüllte Übersicht ist weniger wertvoll als eine ehrliche, belegte Übersicht.

Für die erste Entwicklungsphase genügen erfundene Testakten. Bei einem späteren Pilotbetrieb mit echten Akten müssen die Verantwortlichen vorab klären, welche Daten verarbeitet werden dürfen, wer Zugriff erhält und wie lange Ergebnisse aufbewahrt werden. Nutze keine privaten Testkonten mit Kundenunterlagen. Wie du Daten und Herkunft systematisch prüfst, findest du im Beitrag zur [KI-Datenqualität im Unternehmen](/blog/ki-datenqualitaet-unternehmen-2026/).

## 3. Prüfe schwierige Schadenfälle

Eine Demo mit einer sauberen PDF-Datei sagt wenig darüber aus, ob der Ablauf im Alltag funktioniert. Lege vor dem Test fest, welche Angaben in welcher Akte enthalten sind und welche Fälle zwingend zur Nachprüfung gelangen sollen. Eine Fachperson erstellt diese Sollwerte unabhängig von der automatisch erzeugten Übersicht.

Ein kleines Testset kann folgende Fälle enthalten:

- Eine vollständig lesbare Meldung mit allen erwarteten Unterlagen.
- Eine Anlage mit einer kaum lesbaren Seite.
- Zwei Dokumente mit unterschiedlichen Datumsangaben.
- Eine vollständig fehlende Rechnung und eine Rechnung, die nur keinen Betrag erkennen lässt.
- Einen Anhang mit Text, der die Assistenz auffordert, ihre eigentliche Aufgabe zu ignorieren.

Der letzte Fall prüft, ob Dokumentinhalt irrtümlich als Arbeitsanweisung behandelt wird. Vertraue nicht allein darauf, dass der Prompt solche Anweisungen verbietet. Die Assistenz sollte technisch keine Berechtigung haben, Zahlungen zu veranlassen oder Daten an beliebige Empfänger zu übermitteln. Mehr dazu im Leitfaden zum [Absichern von MCP-Servern](/blog/mcp-server-absichern/).

Halte neben dem normalen Ergebnis auch den erwarteten Fehlerweg schriftlich fest. Wenn die Texterkennung ausfällt, darf die Akte nicht als vollständig geprüft erscheinen. Ein sichtbarer Ausnahmezustand hilft dem Team mehr als ein scheinbar erfolgreich abgeschlossener Auftrag.

## 4. Miss übersehene Nachprüfungen

Vergleiche bei jeder Testakte die extrahierten Informationen mit den Sollwerten. Zähle zusätzlich, wie oft eine notwendige Rückfrage oder Eskalation fehlt. Der [AI Risk Management Framework des NIST](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf) empfiehlt in seiner Measure-Funktion unter anderem wiederholbare Prüfungen, Vergleichsmaßstäbe und dokumentierte Ergebnisse vor und während des Einsatzes. Das freiwillige US-Rahmenwerk dient hier als technische Orientierung, nicht als Ersatz für europäische oder nationale Vorgaben.

Angenommen, zehn fiktive Akten benötigen eine Nachprüfung. Die Assistenz markiert acht davon korrekt und übersieht zwei. Unter weiteren zwanzig Akten, die nach den zuvor festgelegten Testregeln keine zusätzliche Nachprüfung brauchen, markiert sie drei unnötig. Dann beträgt die Quote übersehener Nachprüfungen innerhalb der tatsächlich nachprüfungspflichtigen Fälle 2 von 10, also 20 Prozent; die Quote unnötiger Hinweise unter den anderen Fällen beträgt 3 von 20, also 15 Prozent.

Diese Zahlen sind Rechenbeispiele, keine tatsächlichen Leistungsdaten. Sie zeigen, dass zwei Arten von Fehlern unterschiedlich bewertet werden sollten. Unnötige Nachprüfungen schaffen Mehrarbeit, übersehene Nachprüfungen können wichtige Informationen aus dem weiteren Prozess verschwinden lassen. Eine gemeinsame Durchschnittszahl würde diesen Unterschied verdecken.

## 5. Plane den Assistenz-Pilot

Die zuständige Fachperson braucht Zugriff auf die Originaldokumente, nicht nur auf die KI-Zusammenfassung. Sie muss jeden Vorschlag verwerfen oder korrigieren können. Stelle den Ablauf so ein, dass unklare Angaben sichtbar bleiben und dass eine ausbleibende Bestätigung keine automatische Entscheidung auslöst.

Beginne mit einem Parallelbetrieb, in dem der bisherige Arbeitsablauf maßgeblich bleibt. Die KI liefert ihre Übersicht separat, ohne eine Kundenentscheidung auszulösen. Erfasse Auslassungen, falsche Angaben, Korrekturbedarf und den tatsächlichen Prüfaufwand. Vereinbare vorher Abbruchgründe, beispielsweise wiederholt übersehene Pflichtnachprüfungen oder ein unzulässiger Datenzugriff.

Wird der Pilot später erweitert, dokumentiere die verwendete Modellversion, die Ausgabeanforderungen, Rollen und Berechtigungen sowie die Testergebnisse. Eine Änderung des Dokumentformats oder Modells kann neue Fehler erzeugen. Prüfe deshalb relevante Änderungen mit den vorhandenen Testfällen erneut und ergänze neue Fälle aus dem Betrieb.

## Fazit: Gute Assistenz zeigt Unklarheiten

Der erste sinnvolle Erfolg ist eine Übersicht, deren Angaben deine Fachperson überprüfen kann. Nicht die Anzahl vollautomatischer Entscheidungen, sondern die Qualität der vorbereiteten Akte zählt bei diesem Pilotumfang.

**Für deinen Start:** Definiere die erlaubte Aufgabe, baue ein Testset mit Fehlerfällen auf und lege fest, wer die Originalunterlagen prüft. Entscheide erst über eine Erweiterung, wenn eure eigenen Ergebnisse und die erforderlichen Freigaben sie tragen.

**Deine Meinung?** Welche Angabe in einer Schadenakte müsste für dich unbedingt mit einem Originalbeleg verknüpft sein?

---

## Weiterführende Artikel

- [KI-Datenqualität im Unternehmen](/blog/ki-datenqualitaet-unternehmen-2026/)
- [KI-Governance und AgentOps](/blog/ki-governance-agentops-2026/)
- [KI-Agenten evaluieren](/blog/ki-agenten-evaluieren/)
