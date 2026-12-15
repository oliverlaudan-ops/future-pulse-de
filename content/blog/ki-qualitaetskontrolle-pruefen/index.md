---
title: "KI-Qualitätskontrolle: 5 Schritte zum Test"
date: 2026-12-15
draft: true
description: "KI-Qualitätskontrolle testen: Miss übersehene Defekte und Fehlalarme in 5 Schritten. Plane einen Pilotversuch für deine eigene Fertigungslinie. [2026]"
summary: "So prüfst du eine KI-Sichtprüfung unter realistischen Bedingungen und entscheidest anhand getrennter Fehlerraten über den nächsten Pilotschritt."
tags: ["KI-Tools", "Automatisierung", "Praxis"]
keywords: ["KI-Qualitätskontrolle", "Computer Vision Fehlerraten", "Defekterkennung Testdaten", "KI-Sichtprüfung Produktion"]
author: "Oliver Laudan"
ai_generated: true
ai_model: "OpenAI ChatGPT (Chatty; Modellversion nicht ausgewiesen)"
human_reviewer: ""
ai_reviewer: "OpenAI ChatGPT / separater Future-Pulse-Reviewer"
ai_review_status: passed_draft_only
review_date: 2026-12-15
cover:
  image: ""
  alt: ""
  caption: ""
  relative: false
ShowToc: true
TocOpen: true
---

Eine KI-Sichtprüfung findet auf dem Demo-Bild jeden Kratzer. Würdest du ihr deshalb die Freigabe am Fließband überlassen? **KI-Qualitätskontrolle** musst du an der Linie beurteilen, an der sie später arbeiten soll. Entscheidend ist, welche Defekte sie übersieht und wie viele gute Teile sie fälschlich aussortieren würde.

Unser [Überblick zu Computer Vision in der Industrie](/blog/computer-vision-industrie-2026/) zeigt verschiedene Einsatzfelder. Hier geht es um eine einzelne Prüfstelle: vom Fehlerkatalog bis zur Entscheidung, ob die bisherige Sichtprüfung unverändert bleiben sollte.

## Eine Prüfstelle abgrenzen

Wähle für den Einstieg eine Produktvariante, eine Kamera und eine klar sichtbare Defektklasse. Für eine lackierte Abdeckung könnte das ein Kratzer im sichtbaren Randbereich sein. Erstelle mit der Qualitätssicherung Referenzbilder für „in Ordnung“, „Defekt“ und „unklar“. Halte fest, wie du mit Grenzfällen umgehst und wer die Entscheidung dokumentiert.

Bestimme auch, was die Bildprüfung nicht leisten soll. Eine Kamera für die Oberfläche beurteilt in diesem Versuch keine verdeckten Innendefekte. Die bestehende Freigabe bleibt unverändert. Damit misst du, ob das System bei einer konkreten Aufgabe unterstützt, nicht ob es die gesamte Qualitätskontrolle ersetzen kann.

## Testbilder getrennt halten

Sammle gute Teile und bestätigte Defekte unter Bedingungen, die an deiner Linie tatsächlich vorkommen: verschiedene Chargen, Schichten, Glanzgrade und zulässige Positionen. Lege fest, welche Abweichungen zur normalen Produktion gehören und welche bereits einen Kamera- oder Prozessfehler anzeigen. Bewahre die Referenzentscheidung zu jedem Teil zusammen mit der Aufnahmesituation auf.

Trenne Training, Schwellwertwahl und Abschlusstest. Wenn mehrere Bilder dasselbe Bauteil zeigen, gehören sie in dieselbe Datenpartition. Sonst kann ein fast identisches Bild im Training und im Test landen. Halte den Abschlusstest bis zur Entscheidung zurück und verwende bei Bedarf getrennte Chargen. Änderst du nach Einsicht in die Ergebnisse den Schwellwert, brauchst du für einen erneuten unabhängigen Vergleich frische Testdaten.

[MVTec AD](https://www.mvtec.com/research-teaching/datasets/mvtec-ad) ist ein öffentlicher Benchmark für industrielle Anomalieerkennung. Die Autoren stellen fehlerfreie Trainingsbilder und Testbilder mit und ohne Defekte bereit. Der Anbieter schließt die kommerzielle Nutzung aus. Nutze für einen betrieblichen Pilotversuch deshalb eigene oder dafür freigegebene Bilder. Auch bei zulässiger Nutzung des Benchmarks lässt sich eine dort gemessene Fehlerquote nicht als Freigabewert für deine eigene Linie übernehmen. Der [NIST AI Risk Management Framework, Measure 2.3](https://airc.nist.gov/airmf-resources/airmf/5-sec-core/) empfiehlt, KI-Leistung unter Bedingungen nachzuweisen, die dem späteren Einsatz ähneln.

## Zwei Fehlerraten getrennt messen

Lege vor dem Abschlusstest fest, wann das System ein Teil markiert. Der Schwellwert ist dabei die Grenze, ab der ein auffälliger Wert einen Prüfhinweis auslöst. Zähle die beiden Fehler getrennt:

- **Übersehene Defekte:** nicht markierte defekte Teile geteilt durch alle bestätigten defekten Teile.
- **Fehlalarme:** markierte gute Teile geteilt durch alle bestätigten guten Teile.

Ein fiktives Beispiel: Von 20 bestätigten Defekten erkennt die Kamera 18. Sie übersieht also 2 von 20, **10 Prozent**. Bei 980 guten Teilen meldet sie 30 Fehlalarme, rund **3,1 Prozent**. Die Gesamtquote richtiger Entscheidungen liegt trotzdem bei 96,8 Prozent. Für die Qualitätssicherung sind die zwei übersehenen Defekte und die zusätzliche Nachprüfung von 30 guten Teilen aussagekräftiger als diese eine Gesamtzahl.

Wenn du seltene Defekte bewusst häufiger in den Test aufnimmst, kennzeichne das im Protokoll. So siehst du mehr Fehlervarianten, darfst aus der Stichprobe aber nicht direkt die Alarmmenge pro Schicht ableiten. Gib neben Prozenten immer die Rohzahlen an. Auch null übersehene Defekte in einer kleinen Stichprobe bedeuten nicht, dass die Fehlerquote im Betrieb null ist.

## Parallel zur Sichtprüfung testen

Lass die KI zuerst mitlaufen, ohne dass ihr Ergebnis Teile freigibt oder den Ausschleuser steuert. Die Qualitätssicherung prüft Stichproben und strittige Fälle. Notiere pro Teil Referenzurteil, KI-Entscheidung, bekannte Aufnahmebedingungen und gegebenenfalls den Grund für eine Eskalation.

Vergleiche danach nicht nur den Durchschnitt. Wenn die Fehlalarme fast alle bei einer glänzenden Variante oder nach einem Wechsel der Beleuchtung auftreten, prüfst du diese Gruppe separat. Auch „kein Bild“ und „Bild unbrauchbar“ brauchen einen eigenen Ausgang zur Nachprüfung; beides ist kein Gutbefund. Ein ähnliches Prinzip der [getrennten Prüfung vor einer Freigabe](/blog/ki-agenten-evaluieren/) hilft auch bei KI-Agenten, obwohl dort andere Fehler gemessen werden.

## Vorab Abbruchregeln vereinbaren

Schreib vor dem Test auf, welche Ergebnisse eine Ausweitung des Piloten ausschließen. Dazu können ein übersehener Defekt einer kritischen Klasse, zu viele Nachprüfungen für die verfügbare Schichtbesetzung oder ein nicht zuverlässig erkanntes Kameraproblem gehören. Welche Grenzen passen, entscheidet die Qualitätssicherung anhand des Produkts und des Prozesses, nicht ein Benchmark.

Halte Modellstand, Kameraeinstellung und Schwellwert im Testprotokoll fest. Dann kannst du nach einer Änderung nachvollziehen, was neu geprüft werden muss. Lass bei einer offenen Abweichung die bisherige Sichtprüfung bestehen, bis Ursache und Auswirkungen geklärt sind. Ein grüner Test für diese eine Prüfstelle ist noch keine Freigabe für weitere Varianten oder Anlagen.

Erfasse zusätzlich, wie oft die Referenzprüfung selbst uneindeutig war. Wenn zwei Prüfer denselben Randkratzer unterschiedlich bewerten, kläre zuerst die Prüfvorgabe und dokumentiere die gemeinsame Entscheidung. Sonst kann ein scheinbarer Modellfehler auf eine unklare Referenz zurückgehen. Halte auch fest, welches Teil nachgeprüft werden muss: Drei Fotos eines Teils sind für die Fehlerquote pro Bauteil kein Ersatz für drei unabhängige Teile.

## Fazit

Eine brauchbare Entscheidung braucht getrennte Zahlen für übersehene Defekte und Fehlalarme, nachvollziehbare Referenzurteile und einen Test unter realistischen Bedingungen. Beginne mit einer Prüfstelle und lass die KI parallel mitlaufen. So findest du heraus, wo sie bei der Sichtprüfung helfen kann und wo die bisherige Kontrolle nötig bleibt.

---

## Weiterführende Artikel

- [Computer Vision in der Industrie](/blog/computer-vision-industrie-2026/)
- [KI-Agenten mit konkreten Fällen evaluieren](/blog/ki-agenten-evaluieren/)
- [Einen KI-Piloten im IT-Support begrenzen](/blog/ki-it-support-sicherer-pilot/)
