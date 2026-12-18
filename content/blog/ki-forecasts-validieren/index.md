---
title: "KI-Forecasts validieren: 5 Schritte 2026"
date: 2026-12-18
draft: false
description: "KI-Forecasts validieren in 5 Schritten: Vergleiche Prognosen im Controlling fair mit einer Baseline, erkenne Datenlecks und plane deinen ersten Rücktest [2026]."
summary: "Wie du Forecasts mit denselben historischen Daten gegen eine einfache Vergleichsprognose prüfst und entscheidest, ob sich ein Pilot lohnt."
tags: ["KI-Modelle", "Datenqualität", "Controlling"]
keywords: ["KI-Forecasts validieren", "Zeitreihen-Kreuzvalidierung", "Prognosegüte Baseline-Vergleich"]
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
review_date: 2026-12-18
---

Ein Modell sagt den nächsten Monatsumsatz genauer voraus als eure Tabelle. Würdest du deswegen schon eure Planung umstellen? Nicht, wenn das Modell für den Test Daten bekommen hat, die dem Controlling am damaligen Stichtag noch gar nicht vorlagen. Um **KI-Forecasts zu validieren**, brauchst du einen Vergleich, der die echte Entscheidung nachstellt.

In diesen fünf Schritten baust du einen Rücktest auf, misst den Fehler in Euro und legst fest, was passieren muss, bevor du den Forecast im Alltag einsetzt. Das funktioniert auch, wenn dein Team seine bisherige Prognose in einer Tabellenkalkulation erstellt.

## Halte den Auftrag fest

Wähle zuerst eine einzelne Planungsgröße, zum Beispiel den Nettoumsatz einer Produktlinie für den kommenden Monat. Schreibe auf, wann der Forecast erstellt wird, für welchen Zeitraum er gilt und wer später damit arbeitet. „Jeweils am dritten Arbeitstag eine Prognose für den nächsten Kalendermonat“ ist konkret genug, um den Test zu wiederholen. „Möglichst genauer Umsatz“ ist es nicht.

Definiere auch, welchen Istwert du zur Bewertung verwendest. Nimmst du den vorläufigen Monatsabschluss oder den später bereinigten Wert? Beides kann sinnvoll sein, aber entscheide es vorab und wende dieselbe Definition auf alle Methoden an. Eine Korrektur des Istwerts als späterer Bewertungsmaßstab ist etwas anderes, als diesen korrigierten Wert dem Modell schon beim früheren Lauf zu geben.

## Rekonstruiere den damaligen Wissensstand

Lege für jeden historischen Stichtag einen Datenstand fest. Dazu gehören die damals verfügbaren Buchungen, freigegebene Aktionen und gegebenenfalls damalige Versionen externer Prognosen. Ein realisierter Werbeetat ist kein Ersatz für den zum Stichtag bekannten Plan. Ohne archivierten Datenstand kannst du solche Merkmale aus dem Rücktest weglassen oder die Lücke ausdrücklich dokumentieren.

Teste chronologisch: Trainiere mit den Daten, die zum ersten Stichtag nutzbar waren, und erzeuge daraus eine Prognose. Rücke dann zum nächsten Stichtag vor und wiederhole das Verfahren. Diese [Zeitreihen-Kreuzvalidierung](https://otexts.com/fpp3/tscv.html) verhindert, dass du wie bei einer zufälligen Aufteilung aus späteren Monaten für frühere lernst. Achte auch auf vorbereitende Schritte: Ein aus der gesamten Zeitreihe berechneter Mittelwert zum Auffüllen von Lücken kann ebenfalls Zukunftsinformation hineintragen. Mehr dazu, wie du Eingabedaten beurteilst, findest du im Leitfaden zur [KI-Datenqualität im Unternehmen](/blog/ki-datenqualitaet-unternehmen-2026/).

## Vergleiche mit einer einfachen Baseline

Eine Baseline ist eine Vergleichsprognose, die ohne das neue Modell auskommt. Bei deutlich saisonalem Geschäft kannst du beispielsweise den Wert desselben Monats im Vorjahr verwenden, sofern er am Stichtag verfügbar ist. Wenn keine klare Saison erkennbar ist, kann der zuletzt verfügbare Istwert als einfache Alternative dienen. Beide Verfahren beschreiben Hyndman und Athanasopoulos unter [einfachen Prognosemethoden](https://otexts.com/fpp3/simple-methods.html).

Vergleiche, wenn möglich, zusätzlich mit eurem tatsächlich archivierten Plan. Rechne ihn nicht im Nachhinein mit besseren Informationen neu. Alle Verfahren müssen dieselben Zielmonate und denselben Prognosehorizont abdecken. Fehlt bei einem Monat die historische Planversion, markiere die Lücke und weise aus, auf welchen Monaten der Vergleich beruht.

## Miss Fehler und Richtung getrennt

Der [mittlere absolute Fehler (MAE)](https://otexts.com/fpp3/accuracy.html) ist der Durchschnitt der absoluten Abweichungen zwischen Prognose und Ist. In diesem Beispiel bleibt er in Tausend Euro lesbar. Rechne daneben den mittleren vorzeichenbehafteten Fehler als Prognose minus Ist: Ein positiver Wert bedeutet durchschnittliche Überschätzung. Beträge und Vorzeichen sagen dir unterschiedliche Dinge.

| Monat | Ist | Baseline | Modell |
| --- | ---: | ---: | ---: |
| Januar | 100 | 90 | 98 |
| Februar | 110 | 120 | 106 |
| März | 90 | 105 | 84 |

Das fiktive Modell kommt auf einen MAE von 4.000 Euro, die Baseline auf rund 11.667 Euro. Trotzdem liegt das Modell in allen drei Monaten unter dem Istwert. Wenn du auf Basis des Forecasts etwa Personal oder Kapazität planst, kann diese Richtung wichtiger sein als der schönere Durchschnitt. Drei Monate illustrieren die Rechnung, reichen aber nicht als Nachweis, dass das Modell im ganzen Geschäftsjahr besser ist.

Prüfe deshalb Fehler gesondert für Spitzenmonate, gewöhnliche Monate und Zeiträume mit bekannten Sondereffekten. Dokumentiere auch, wenn nur wenige Beobachtungen in eine Gruppe fallen. Schau dir die größten Fehler einzeln an, bevor du aus einer Durchschnittszahl eine Entscheidung machst.

## Lege die Freigabe vorab fest

Schreibe vor der Auswertung auf, wann ein Modell weiterkommt. Euer Team könnte beispielsweise verlangen, dass es die Baseline beim MAE schlägt und keine für die Kapazitätsplanung untragbare Unterschätzung zeigt. Welche Grenze tragbar ist, hängt von eurer Entscheidung und ihren Kosten ab. Nutzt du Rücktests zur Auswahl und Abstimmung des Modells, halte nach Möglichkeit einen späteren Zeitabschnitt für die abschließende Prüfung zurück.

Starte danach mit einem Parallelbetrieb: Das Modell liefert eine Prognose, aber der bestehende Prozess trifft weiterhin die Entscheidung. Halte pro Lauf Stichtag, Datenversion, Modellversion, Vergleichsprognose und menschliche Korrektur mit Grund fest. So kannst du nach dem Monatsabschluss auseinanderhalten, was das Modell vorhergesagt hat und was das Team manuell geändert hat. Wie du einen solchen Pilotbetrieb begrenzt und die Verantwortung klar zuordnest, zeigt auch der Beitrag zum [sicheren KI-Pilot im IT-Support](/blog/ki-it-support-sicherer-pilot/).

## Fazit: Mach den Vergleich wiederholbar

Beginne mit einer Planungsgröße, einem festen Horizont und einer nachvollziehbaren Baseline. Halte fest, was damals bekannt war, und miss nicht nur die Höhe der Fehler, sondern auch ihre Richtung. Wenn sich der Vergleich beim nächsten Abschluss wiederholen lässt, hast du eine belastbarere Grundlage für die Entscheidung, ob das Modell mehr Verantwortung bekommen sollte.

**Für deinen ersten Rücktest:**

- Sichere den historischen Datenstand und die damalige Planversion.
- Bewerte Modell und Baseline für dieselben Zielmonate.
- Notiere vorab, welche Fehler für eure Planung untragbar sind.

**Deine Meinung?** Welche Abweichung wäre für euch problematischer: ein zu niedriger Forecast im Spitzenmonat oder viele kleine Fehler über das Jahr?

---

## Weiterführende Artikel

- [KI-Datenqualität im Unternehmen](/blog/ki-datenqualitaet-unternehmen-2026/)
- [KI im IT-Support: Sicherer Pilot](/blog/ki-it-support-sicherer-pilot/)

- [KI in Buchhaltung und Finanzprozessen](/blog/ki-buchhaltung-finanzprozesse-2026/)
