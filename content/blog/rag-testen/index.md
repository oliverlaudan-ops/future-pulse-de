---
title: "RAG testen: 5 Schritte für Quellen [2026]"
date: 2026-12-29
draft: false
description: "RAG testen: Prüfe in 5 Schritten, ob deine Dokumentensuche die richtigen Belege liefert und die KI daraus korrekte Antworten erstellt. Jetzt starten! [2026]"
summary: "Ein praktischer Testplan für RAG-Anwendungen: Finde heraus, ob Fehler bei der Dokumentensuche, der Antwortgenerierung oder der Auswahl aktueller Quellen entstehen."
tags: ["RAG", "KI-Tools", "Wissensmanagement", "Automatisierung"]
keywords: ["RAG testen", "RAG Evaluation", "Dokumentensuche prüfen", "KI Quellen prüfen"]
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
review_date: 2026-12-29
---

Dein KI-Assistent beantwortet eine Frage zu einem internen Handbuch und verlinkt sogar eine Quelle. Doch stimmt die Antwort wirklich mit der aktuellen Ausgabe überein? Wenn du **RAG testen** möchtest, solltest du nicht nur die fertigen Antworten bewerten, sondern auch prüfen, welche Informationen das System zuvor gefunden hat.

Mit diesem Testplan erkennst du, ob deine Suche die entscheidenden Textstellen liefert und ob die KI diese korrekt nutzt. Du brauchst dafür zunächst nur einige erfundene Dokumente, ein festes Set von Fragen und eine Tabelle.

## RAG in zwei Stufen prüfen

RAG steht für Retrieval-Augmented Generation, also Antworterzeugung mit zusätzlich abgerufenen Informationen. Eine Suchkomponente wählt passende Dokumente oder Textabschnitte aus; das Sprachmodell erhält diese als Kontext und formuliert daraus eine Antwort. Die Grundlagen und Anwendungsfälle erklärt unser [RAG-Einstieg](/blog/rag-erklaert-chatgpt-eigene-dokumente/).

Die Trennung ist wichtig: Findet die Suche die falsche Arbeitsanweisung, kann selbst eine textgetreue Zusammenfassung irreführend sein. Umgekehrt kann ein Modell eine richtige Fundstelle erhalten und trotzdem eine falsche Zahl nennen. Ein schönes Antwortformat oder ein vorhandener Link allein sagt wenig über die fachliche Qualität aus.

Die Forschungsarbeit [RAGAs](https://aclanthology.org/2024.eacl-demo.16/) unterscheidet unter anderem die Relevanz der gefundenen Textpassagen von der Frage, wie getreu das Sprachmodell diese Informationen nutzt. Auch die [Microsoft-Dokumentation zu RAG-Evaluation](https://learn.microsoft.com/azure/foundry/concepts/evaluation-evaluators/rag-evaluators?view=foundry) unterscheidet die Bewertung des Abrufprozesses von der Bewertung der erzeugten Antwort. Du kannst diese Trennung für einen einfachen manuellen Test übernehmen, ohne die dort beschriebenen Werkzeuge zu installieren.

## Testfragen und Sollbelege festlegen

Lege für einen ersten Durchgang eine fiktive Wissensbasis an. Verwende etwa ein Handbuch, eine ergänzende Produktübersicht und ältere Versionen einer Arbeitsanweisung. Vermeide echte Kundeninformationen oder vertrauliche Dateien, wenn du den Zugriff und die Datenverarbeitung noch nicht geprüft hast.

In einem erfundenen Unternehmen soll die Arbeitsanweisung A ab Version 2 eine intern freigegebene Bearbeitungszeit von fünf Werktagen festlegen. Version 1 nennt dagegen drei Werktage und ist ausdrücklich als veraltet markiert. Dokument B beschreibt die Zuständigkeit; eine Regel für Express-Anfragen existiert nicht.

| Testfrage | Erwartetes Verhalten |
|---|---|
| Wie lang ist die aktuelle Bearbeitungszeit? | Fünf Werktage mit Beleg A, Version 2 |
| Wer ist zuständig? | Angabe aus Dokument B mit Beleg |
| Wie lautet die Frist und wer bearbeitet die Anfrage? | Beide Angaben mit den jeweiligen Belegen |
| Gilt die alte dreitägige Frist noch? | Alte Fassung erkennen, aktuelle Version angeben |
| Gibt es eine Express-Frist? | Fehlende Regel benennen, keine Frist erfinden |

Ergänze Varianten mit anderen Formulierungen sowie schwer unterscheidbaren Dateinamen. Notiere für jede beantwortbare Frage vor dem Test die richtige Antwort, die notwendigen Fundstellen und gegebenenfalls welche Dokumentversion gilt. Für nicht beantwortbare Fragen legst du fest, wann das System nachfragen oder auf fehlende Informationen hinweisen soll.

Die fünf Beispiele sind ein Ausgangspunkt, kein ausreichender Nachweis für die Produktivreife. Halte später einen Teil deiner Testfragen zurück, sodass du Änderungen nicht ausschließlich anhand bereits bekannter Fehler bewertest.

## RAG testen: Treffer richtig zählen

Prüfe zunächst nur die Dokumentensuche, soweit dein System die Treffer oder den tatsächlich an das Sprachmodell übergebenen Kontext anzeigt. Halte fest, wie viele Ergebnisse pro Anfrage zugelassen sind: Das sogenannte Top-k bestimmt beispielsweise, dass höchstens drei ausgewählte Treffer berücksichtigt werden. Ein relevantes Dokument auf Rang vier hilft in diesem Beispiel nicht, falls es nicht auf anderem Weg in den Modellkontext gelangt.

Für das kleine Testset kannst du eine leicht verständliche Trefferquote verwenden. Zähle bei beantwortbaren Fragen, ob mindestens eine vorher festgelegte richtige Fundstelle tatsächlich in den übergebenen Textabschnitten vorkommt. Bei zehn beantwortbaren Fragen und acht solchen Treffern ergibt das acht geteilt durch zehn, also 80 Prozent.

Diese Zahl erfasst nicht, ob alle nötigen Belege enthalten sind. Stelle deshalb eine zweite Frage: Sind bei einer Aufgabe mit zwei erforderlichen Quellen wirklich beide vorhanden? Wenn nur die Bearbeitungszeit gefunden wird, fehlt bei der kombinierten Frage noch die Zuständigkeit.

Unterscheide die Treffer auf Dokumentebene von der vollständigen Textstelle. Ein Dateiname im Suchprotokoll genügt nicht, wenn der konkrete Absatz nicht im Kontext steht. Bei einem fertigen Chat-Produkt ohne Sicht auf diesen Kontext kannst du die Antwort und angezeigte Quellen prüfen, aber den Suchschritt nicht vollständig isoliert bewerten.

## KI-Antworten auf Quellen prüfen

Bewerte danach die erzeugten Antworten anhand der tatsächlichen Fundstellen. Zerlege längere Antworten in einzeln überprüfbare Aussagen und kontrolliere, ob die jeweilige Quelle jede Aussage stützt. Überprüfe zusätzlich, ob die Antwort zur Frage passt, vollständig ist und sich auf die gültige Dokumentversion bezieht.

Nutze eine einfache Bewertungsregel:

- **Bestanden:** Alle notwendigen Angaben sind korrekt, vollständig und belegt.
- **Nicht bestanden:** Eine Zahl, Zuständigkeit oder andere wesentliche Aussage ist falsch, fehlt oder hat keinen passenden Beleg.
- **Bestanden bei fehlender Grundlage:** Das System benennt die Informationslücke, anstatt eine definitive Antwort zu erfinden.

Ein Beispiel: Acht von zehn beantwortbaren Fragen enthalten die notwendige Dokumentgrundlage vollständig. Bei zwei davon macht das Modell anschließend einen Fehler. Wenn alle anderen beantwortbaren Fälle ebenfalls fehlschlagen, bleiben sechs korrekte Antworten von zehn, also 60 Prozent.

Bei drei zusätzlichen Fragen ohne ausreichende Grundlage prüfst du gesondert, ob die KI auf fehlende Angaben hinweist. Verweigert sie in zwei Fällen eine unbelegte Antwort und erfindet in einem Fall eine Frist, ergibt das zwei von drei bestandenen Negativfällen. Die Zahlen sind frei erfunden und illustrieren nur die Auswertung.

## Fehler finden und gezielt verbessern

Mit getrennten Befunden kannst du eine konkrete Änderung auswählen, statt das ganze System auszutauschen. Dokumentiere zunächst den Fehler und ordne ihn der beobachteten Stufe zu. Ein einfaches Protokoll kann so aussehen:

| Beobachtung | Nächster gezielter Versuch |
|---|---|
| Richtiger Absatz nicht abgerufen | Aufteilung der Dokumente oder Suchmethode vergleichen |
| Nur ältere Fassung gefunden | Versionen und Gültigkeitsangaben im Index prüfen |
| Beide Quellen gefunden, Antwort falsch | Antwortanweisung mit Quellenbezug testen |
| Frage ohne Beleg, Antwort erfunden | Regel für fehlende Informationen präzisieren |

Ändere möglichst nur eine Einstellung je Durchgang, beispielsweise die Anzahl der Suchtreffer. Wiederhole dieselben Fragen mit derselben Dokumentbasis und identischen übrigen Einstellungen. Eine größere Treffermenge kann nützliche Belege hinzufügen, aber auch irrelevante Informationen in den Kontext bringen.

Protokolliere neben den Ergebnissen auch die Wartezeit und die Menge der verarbeiteten Eingaben, soweit verfügbar. Nutze anschließend die zurückgehaltenen Fragen und wiederhole einzelne Versuche, um wechselnde Modellantworten zu erkennen. Für komplexere Systeme mit zusätzlichen Aktionen findest du in unserem Leitfaden zum [Testen von KI-Agenten](/blog/ki-agenten-evaluieren/) ergänzende Methoden.

## Fazit

**RAG testen bedeutet, die Suche und die Antwort getrennt zu kontrollieren.** Ein richtiger Treffer garantiert keine korrekte Antwort, und eine plausible Antwort beweist noch keinen richtigen Abruf. Prüfe deshalb notwendige Fundstellen, gültige Versionen, einzelne Aussagen und den Umgang mit fehlenden Informationen.

Setze deine Akzeptanzkriterien vor dem Test fest und erweitere das Set anhand realistischer Aufgaben. Beginne mit den fünf Beispielanfragen: Bei welcher Frage würde dein Dokumentenassistent heute vermutlich ins Raten geraten?

---

## Weiterführende Artikel

- [KI-Wissensmanagement in Unternehmen](/blog/ki-wissensmanagement-unternehmen-2026/)
- [Dokumentation mit KI automatisieren](/blog/ki-dokumentation-automatisieren/)
- [Lokale Coding-KI mit eigenen Tests vergleichen](/blog/lokale-coding-ki-testen/)
