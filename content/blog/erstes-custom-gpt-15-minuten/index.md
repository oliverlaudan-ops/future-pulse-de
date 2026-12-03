---
title: "Custom GPT erstellen: 2 Alternativen"
date: 2026-04-09
lastmod: 2026-12-03
draft: false
description: "Custom GPT erstellen geht mit ChatGPT Plus nicht mehr. Entdecke 2 Alternativen: Richte ein Projekt ein oder migriere ein bestehendes GPT zum Plugin. [2026]"
summary: "Mit privaten ChatGPT-Konten lassen sich keine neuen Custom GPTs mehr erstellen. So richtest du ein Projekt als Schreibcoach ein oder ziehst ein bestehendes GPT in ein Plugin um."
tags: ["Custom GPT", "ChatGPT", "Tutorial", "KI-Assistent", "No-Code"]
keywords: ["Custom GPT erstellen", "Custom GPT Alternative", "ChatGPT Projekt erstellen", "Custom GPT zu Plugin migrieren"]
author: "Oliver Laudan"
cover:
  image: ""
  alt: "Alternativen zu Custom GPTs: ChatGPT-Projekte und Plugins"
  caption: "Ein Projekt einrichten oder ein bestehendes GPT migrieren"
  relative: false
ShowToc: true
TocOpen: true
ai_generated: true
ai_model: "OpenAI ChatGPT (Dot; Modellversion nicht ausgewiesen)"
human_reviewer: ""
ai_reviewer: ""
ai_review_status: pending
review_date: ""
---

Du willst ein **Custom GPT erstellen** und findest den GPT Builder nicht mehr? Mit einem privaten ChatGPT-Konto, auch mit Plus oder Pro, kannst du keine neuen Custom GPTs mehr erstellen oder veröffentlichen. Wenn du einen Assistenten für deine Texte, Dokumente oder Lernaufgaben brauchst, kannst du stattdessen ein ChatGPT-Projekt einrichten. Für ein bestehendes eigenes GPT kommt die Migration zu einem Plugin infrage.

**Stand: 3. Dezember 2026.** OpenAI plant, bestehende Custom GPTs am **11. Dezember 2026** einzustellen. Für manche Unternehmens-Workspaces gelten andere Fristen; entscheidend ist der Hinweis in deinem Konto oder Workspace. Die Einschränkung für neue GPTs gilt bei privaten Konten bereits. [OpenAI: GPTs erstellen und bearbeiten](https://help.openai.com/en/articles/8554397-creating-and-editing-gpts) · [FAQ zur Umstellung](https://help.openai.com/en/articles/20001519-custom-gpt-retirement-and-migration-faq)

## Alternative 1: Ein ChatGPT-Projekt einrichten

Ein Projekt ist ein Arbeitsbereich mit eigenen Chats, Anweisungen und Dateien. Es eignet sich, wenn du immer wieder an ähnlichen Aufgaben arbeitest und nicht jedes Mal dieselben Vorgaben eintippen willst. Zum Beispiel: Du überarbeitest Blogartikel, lernst für eine Prüfung oder wertest regelmäßig Notizen aus. Ein Projekt erstellt keinen öffentlich gelisteten Assistenten im GPT Store und übernimmt keine Custom Actions aus einem alten GPT. [OpenAI: Projekte in ChatGPT](https://help.openai.com/de-de/articles/10169521-projects-in-chatgpt)

### Beispiel: Ein Schreibcoach für deine Blogtexte

1. **Projekt anlegen.** Wähle in der Seitenleiste **Neues Projekt** und nenne es „Schreibcoach“.
2. **Anweisungen hinterlegen.** Öffne über das Menü des Projekts die Projekteinstellungen. Speichere dort, wie ChatGPT deine Texte bearbeiten soll. Vorgaben, die für jeden Text gelten, gehören hierhin. Den konkreten Auftrag gibst du später im jeweiligen Chat.
3. **Eine Vorlage hinzufügen.** Lade einen eigenen Beispieltext oder einen kurzen Stil-Leitfaden hoch. Ein gutes Beispiel reicht für den Anfang. Verwende nur Dateien, die du dafür verwenden darfst.
4. **In einem neuen Projektchat testen.** Gib ChatGPT einen echten Absatz. Prüfe, ob die überarbeitete Fassung kürzer und klarer ist, ohne Fakten oder Ton zu verändern.

**Projektanweisung zum Kopieren:**

> Überarbeite meine deutschen Blogtexte für Leser ohne Vorwissen. Sprich sie mit „du“ an und erkläre Fachbegriffe beim ersten Auftreten. Lass Zahlen, Zitate und Quellen unverändert. Wenn eine Aussage unklar oder unbelegt ist, markiere sie, statt etwas zu ergänzen. Gib zuerst den überarbeiteten Text aus und nenne danach höchstens drei wichtige Änderungen.

**Erster Testprompt:**

> Überarbeite die folgende Einleitung. Kürze Wiederholungen und sag mir danach, ob der Text klar macht, was Leser im Artikel lernen. Wenn ein Beleg fehlt, markiere die Stelle. Hier ist der Text: …

Teste danach einen Absatz mit Zahlen oder Zitaten. Bleiben die Angaben nicht unverändert, ergänze ein kurzes Gegenbeispiel in deinen Projektanweisungen. So korrigierst du die Regel an einer Stelle, statt sie in jedem neuen Chat zu wiederholen. Ideen für weitere Testaufgaben findest du in den [ChatGPT-Prompts für den Alltag](/blog/chatgpt-prompts-lebensqualitaet/).

## Alternative 2: Ein bestehendes Custom GPT zu einem Plugin migrieren

Wenn du dein GPT selbst erstellt hast, öffne **Meine GPTs** und prüfe, ob beim betreffenden GPT **Zu Plugin migrieren** angeboten wird. Die Option hängt vom Konto oder Workspace ab. Wird sie nicht angezeigt, sichere zuerst deine Anweisungen und Referenzdateien, solange du darauf zugreifen kannst. Für einen persönlichen Schreib- oder Lernablauf kannst du diese Inhalte bei Bedarf von Hand in ein Projekt übernehmen. Alte GPT-Chats lassen sich dabei nicht in das Projekt verschieben. [OpenAI: Migration und Projekte](https://help.openai.com/en/articles/20001519-custom-gpt-retirement-and-migration-faq)

**Prüfe vor der Migration, welche Fassung du übernehmen willst.** Der Umzug verwendet die zuletzt veröffentlichte Version. Änderungen, die nur als Entwurf vorliegen, werden nicht übernommen. Wenn sie wichtig sind und dein Konto das Aktualisieren erlaubt, veröffentliche die Änderungen vor dem Umzug. Dazu musst du das GPT nicht öffentlich teilen. Nach der Migration kannst du das alte GPT nicht mehr bearbeiten. [OpenAI: Migrationsablauf](https://help.openai.com/en/articles/20001519-custom-gpt-retirement-and-migration-faq)

### Was nach dem Umzug zu prüfen ist

- **Anweisungen und Dateien:** Aus den GPT-Anweisungen wird ein Skill im Plugin. Wissensdateien werden als Referenzdateien kopiert. Prüfe mit zwei oder drei vertrauten Aufgaben, ob die Antworten noch zum gewünschten Ablauf passen.
- **Externe Schnittstellen:** Custom Actions kommen nicht automatisch mit. Wenn das alte GPT Daten aus einer externen API abgerufen hat, prüfe diese Anbindung separat. Eine richtige Antwort auf eine einfache Textfrage belegt noch nicht, dass die Schnittstelle funktioniert.
- **Zugriff:** Das Plugin startet privat. Wer das alte GPT verwenden konnte, erhält dadurch nicht automatisch Zugang zum Ersatz. Prüfe die Freigabe erst, wenn der neue Ablauf zuverlässig funktioniert.

Die Details zur Übernahme stehen in der [offiziellen Migrations-FAQ](https://help.openai.com/en/articles/20001519-custom-gpt-retirement-and-migration-faq). Wenn du vor allem wiederkehrende Anweisungen behalten willst, kann eine [eigene Prompt-Bibliothek](/blog/prompt-library-ki-prompt-arsenal-aufbauen/) zusätzlich helfen, deine Vorlagen unabhängig vom GPT Builder griffbereit zu haben.

## Welche Alternative passt zu dir?

**Für einen neuen Assistenten für deine eigenen Texte, Notizen oder Lernaufgaben würde ich zuerst ein Projekt anlegen.** Du kannst die Anweisungen einmal festlegen und sofort mit einem Beispiel testen. **Für ein bestehendes eigenes GPT** lohnt sich zuerst der Blick in „Meine GPTs“. Wenn die Migration angeboten wird, sichere wichtige Inhalte und prüfe anschließend die Antworten, Schnittstellen und Freigaben separat.

## Weiterführende Artikel

- [Die Anatomie eines perfekten Prompts](/blog/anatomie-perfekter-prompt/)
- [10 ChatGPT-Prompts für deinen Alltag](/blog/chatgpt-prompts-lebensqualitaet/)
- [Eine eigene Prompt-Bibliothek aufbauen](/blog/prompt-library-ki-prompt-arsenal-aufbauen/)
