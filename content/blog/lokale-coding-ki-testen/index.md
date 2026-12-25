---
title: "Lokale Coding-KI testen: 5 Schritte 2026"
date: 2026-12-25
draft: false
description: "Lokale Coding-KI testen: Vergleiche 2 Modelle mit Codeaufgaben, Laufzeitdaten und Speicherbedarf. Finde deinen passenden Assistenten. Jetzt lesen! [2026]"
summary: "Vergleiche lokale Code-Modelle mit einem reproduzierbaren Test statt einer allgemeinen Rangliste. Miss Qualität, Wartezeit und Speicherbedarf getrennt."
tags: ["Lokale KI", "Ollama", "KI-Modelle", "Coding"]
keywords: ["lokale Coding-KI testen", "lokale Code-Modelle vergleichen", "Ollama Benchmark", "Tokens pro Sekunde"]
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
review_date: 2026-12-25
---

Welches lokale KI-Modell hilft dir beim Programmieren wirklich? Wenn du deine **lokale Coding-KI testen** möchtest, genügt es nicht, die Geschwindigkeit eines Chats zu messen. Ein Assistent, der rasch falschen Code vorschlägt, kostet dich bei der Korrektur zusätzliche Zeit.

Mit fünf Schritten baust du einen kleinen Vergleich für deinen eigenen Rechner auf. Du prüfst, ob zwei bereits installierte Modelle dieselben Aufgaben zuverlässig lösen, wie lange du auf Antworten wartest und ob der Speicher ausreicht. Das Ergebnis ist keine allgemeine Rangliste, sondern eine Entscheidungshilfe für deine Arbeitsweise.

## Lokale Coding-KI passend auswählen

Beginne mit zwei Modellen, die auf deiner Hardware tatsächlich laufen. Falls du noch keine Kandidaten hast, findest du im Überblick über [lokale KI-Modelle](/blog/lokale-ki-modelle-2026/) einen Einstieg in Modellgrößen und Hardware. Für diesen Vergleich brauchst du weder einen neuen Rechner noch einen kostenpflichtigen Cloud-Dienst.

Halte für beide Kandidaten vor dem ersten Test folgende Informationen fest:

- Vollständiger Modellname mit Tag, Modell-ID und Quantisierung (Speicherdarstellung mit reduzierter Genauigkeit).
- Rechner, Arbeitsspeicher, Grafikkarte, Grafikspeicher und Ollama-Version.
- Eingestellte Kontextlänge, also wie viele Tokens das Modell im Kontext verarbeiten kann.
- Gleiche Testprompts, Ausgabegrenze und Generierungseinstellungen, beispielsweise Temperatur und Seed, soweit unterstützt.

Die Tokenisierung, also die Zerlegung des Textes in kleine Einheiten, kann sich zwischen Modellen unterscheiden. Auch deshalb ist eine hohe Tokenrate nicht automatisch ein schnellerer Weg zur fertigen Lösung. Vermeide während des Tests parallele Generierungen und dokumentiere den Betriebszustand deines Computers, etwa Netzbetrieb oder Energiesparmodus.

## Ein eigenes Testset bauen

Nimm sechs kleine Aufgaben aus synthetischem Code, der keine Kundendaten, Zugangsdaten oder proprietären Projekte enthält. Für jede Aufgabe definierst du vorher ein überprüfbares Soll-Ergebnis und ein Zeitlimit. Verwendest du einen Fehler, dessen Lösung du schon kennst, musst du dem Modell diese Lösung nicht verraten.

| Aufgabe | Erwarteter Nachweis |
|---|---|
| Leere Liste behandeln | Funktion liefert vereinbarten Rückgabewert |
| Datumsformat prüfen | Gültige und falsche Eingaben getrennt |
| Duplikate entfernen | Reihenfolge bleibt unverändert |
| Fehler im Parser finden | Reproduzierbarer Test besteht |
| Kleine Funktion umstrukturieren | Verhalten bleibt in Tests gleich |
| Unklare Anforderung klären | Rückfrage statt erfundener Annahmen |

Die ersten fünf Aufgaben lassen sich mit eigenen Unit-Tests beurteilen. Das sind automatisierte Prüfungen einzelner Funktionen anhand festgelegter Eingaben und Ausgaben. Für die sechste Aufgabe formulierst du eine kurze Bewertungsregel: Der Dialog besteht, wenn das Modell die fehlende Information benennt und keine willkürliche Lösung als sicher darstellt.

Die Autoren von [HumanEval](https://github.com/openai/human-eval) verwenden ebenfalls funktionale Tests, um von Sprachmodellen erzeugten Code zu beurteilen. Dein kleines Set ist davon methodisch inspiriert, aber weder HumanEval selbst noch ein repräsentativer Benchmark. Prüfe erzeugten Code vor der Ausführung und nutze eine getrennte, eingeschränkte Testumgebung ohne Netzwerkzugriff, Geheimnisse oder Schreibrechte auf wichtige Dateien.

## Lokale Coding-KI mit Ollama messen

Wenn Ollama läuft, kannst du die dokumentierte lokale HTTP-Schnittstelle für jede Aufgabe nutzen. Der folgende Aufruf setzt voraus, dass du den Platzhalter durch den exakten Namen eines **bereits lokal installierten** Modells ersetzt (`ollama list`). Wähle keine Cloud-Variante. Für einen fairen Vergleich hältst du die Einstellungen für alle Kandidaten konstant und verwendest jeweils denselben Prompt.

```bash
curl -sS --max-time 120 http://localhost:11434/api/generate \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "DEIN-LOKALES-MODELL",
    "prompt": "Schreibe eine Python-Funktion, die Duplikate einer Liste von Ganzzahlen entfernt und die Reihenfolge beibehält.",
    "stream": false,
    "options": {
      "temperature": 0,
      "num_ctx": 4096,
      "num_predict": 512
    }
  }' > ergebnis.json
```

Der kurze Beispielkontext ist für diese kleinen Aufgaben gedacht, nicht als Empfehlung für umfangreiche Code-Agenten. Die Ausgabegrenze verhindert sehr lange Antworten; erkennst du daran abgeschnittene Lösungen, zähle sie entsprechend der zuvor definierten Testregel als nicht bestanden.

Die [Ollama-API-Dokumentation](https://docs.ollama.com/api/generate) beschreibt unter anderem die Felder `eval_count` für erzeugte Tokens und `eval_duration` für die Generierungszeit in Nanosekunden. Die Rate berechnest du bei positiver Dauer so:

**Tokens pro Sekunde = eval_count / (eval_duration / 1.000.000.000)**

Beispiel mit rein fiktiven Daten: 240 erzeugte Tokens in 12 Milliarden Nanosekunden ergeben 20 Tokens pro Sekunde. Das ist keine Messung eines bestimmten Modells. Zusätzlich interessieren dich die vollständige Wartezeit aus deiner Sicht, die gemeldete Gesamtdauer und die Ladezeit des Modells; letztere ist beim ersten Laden oft anders als bei weiteren Aufrufen.

Führe zunächst einen getrennten Aufwärmversuch durch und danach je drei Durchgänge pro Aufgabe. Nutze den Median, also den mittleren der sortierten Messwerte, für typische Wartezeiten. Halte Zeitüberschreitungen und Fehler getrennt fest, statt sie aus dem Qualitätsvergleich verschwinden zu lassen.

## Kontext und Speicher kontrollieren

Die Zahl der Modellparameter allein verrät nicht, ob dir beim Programmieren ausreichend Speicher bleibt. Ein größerer Kontext kann zusätzliche Speicherkapazität erfordern, etwa für den Zwischenspeicher der bereits verarbeiteten Tokens. Wie du die Kontextlänge und die Verteilung zwischen CPU und GPU kontrollierst, erklärt die [Ollama-Kontextdokumentation](https://docs.ollama.com/context-length).

Nutze dafür während eines geladenen Modells:

```bash
ollama ps
```

Dokumentiere die angezeigte Kontextlänge und die Verteilung unter `PROCESSOR`. Ergänze dazu den Spitzenverbrauch von RAM und Grafikspeicher, soweit dein Betriebssystem diese Werte anzeigt. Wenn ein größeres Modell teilweise auf die CPU ausweichen muss, kann sich seine Laufzeit deutlich ändern; deshalb zählt die tatsächliche Konfiguration.

Teste erst danach mit längeren, aber weiterhin synthetischen Codeausschnitten. Verändere dafür nur eine Einstellung auf einmal und protokolliere sie als eigene Testserie. Wie du Testfälle für komplexere Abläufe strukturierst, vertieft unser Guide zum [Evaluieren von KI-Agenten](/blog/ki-agenten-evaluieren/).

## Das Ergebnis richtig bewerten

Wie könnte eine Auswertung aussehen? Die folgenden Werte sind erfunden und dienen ausschließlich dazu, die Entscheidungsmethode zu erklären. Bei sechs Aufgaben mit drei Durchgängen entstehen pro Modell 18 Versuche.

| Messwert | Modell A | Modell B |
|---|---:|---:|
| Bestandene Versuche | 15/18 | 17/18 |
| Überschrittenes Zeitlimit | 0 | 1 |
| Median erfolgreicher Wartezeiten | 9 s | 24 s |
| Median der Generierungsrate bei Erfolg | 28 Token/s | 13 Token/s |

Modell B hat im Beispiel mehr Aufgaben erfolgreich gelöst, benötigt bei erfolgreichen Versuchen aber mehr Zeit. Hättest du vorab verlangt, dass mindestens 16 von 18 Versuchen bestehen und kein Zeitlimit überschritten wird, wären beide Kandidaten durchgefallen. Modell A verfehlt die Qualitätsgrenze, Modell B die Zuverlässigkeitsgrenze.

Wähle die Kriterien passend zu deinen Aufgaben: Bei kleinen Codevorschlägen können kurze Antwortzeiten entscheidend sein. Für Änderungen an wichtigen Funktionen wiegt eine nachweislich korrekte Lösung schwerer. Miss bei Bedarf zusätzlich, wie viele Minuten du nach der Ausgabe für Überprüfung und Korrekturen benötigst.

## Fazit

**Eine brauchbare lokale Coding-KI findest du durch Tests, nicht allein durch Modellgröße oder Benchmark-Ranglisten.** Beginne mit kleinen, sicheren Aufgaben, prüfe die Antworten funktional und miss Zeit sowie Speicherbedarf unter vergleichbaren Bedingungen. So kannst du entscheiden, ob ein Modell für deine konkreten Aufgaben genügt oder ob ein anderer Kandidat sinnvoll ist.

Starte mit zwei vorhandenen Modellen und den sechs Aufgaben aus diesem Artikel. Welche Qualitätsgrenze müsste dein lokaler Assistent erfüllen, damit du ihm regelmäßig einen Codeentwurf anvertraust?

---

## Weiterführende Artikel

- [Lokale KI-Modelle und Datenschutz mit Ollama](/blog/lokale-ki-privacy-mit-ollama/)
- [KI-Tools für Programmierer](/blog/die-7-besten-ki-tools-programmierer-2026/)
- [Offene KI-Modelle im Überblick](/blog/open-source-ki-modelle-2026/)
