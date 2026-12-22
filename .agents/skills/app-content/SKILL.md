---
name: app-content
description: Use for any content work in this app - researching, writing, extending, correcting or reviewing its competencies, chapters, pages, rounds, questions, exercises, figures, terms or sources. This app's own content decisions; they take precedence over the generic lernapps content skills. Load it before you change any content.
---

# Content guide of this app

Explainer „Die Welt im Kalten Krieg“, Strang `geschichte/nachkriegszeit` (Issue lernapps/apps#525, Epic #546). Deutsch und Englisch, Deutsch in einfacher Sprache mit „du“, Englisch in plain English mit „you“. Keine Klassenstufe in Titeln und Texten.

## Language

Gutes Deutsch nach Wolf Schneider (Nachtrag 6): Verständlichkeit und Konsistenz gehen vor Kürze. Zusammenhänge ausschreiben (weil, deshalb, trotzdem), für jede beteiligte Partei Lage und Motive nennen. Ein Gedanke je Absatz. Vor Tabellen, Karten und Schaubildern steht die Frage, die sie beantworten. „Darstellung“ nur neben einer Quelle. Dieselbe Sache heißt auf allen Seiten gleich (der Westen/der Osten, Block, Bündnis, USA, Sowjetunion, Atomwaffen, Kolonie, Kolonialmacht, blockfrei).

## Curriculum

Gemeinsame Inhaltsbereiche der Länder (Kerncurriculum Hessen mit LehrplanPLUS Bayern und Kernlehrplan NRW), Lernlandkarte `https://lernapps.net/apps/map/geschichte.json`. Die Lernlandkarte wird hier nicht geändert. Vorgaben des Epics: Branch `vorgaben`, `konzepte/epic/regeln.md`.

## Competencies

Kapitel `zwei-bloecke`: Seite `vorwissen` (recap `kalter-krieg`, `doppelte-staatsgruendung`), `bloecke` (Ich kann die Bündnisse NATO und Warschauer Pakt beschreiben und erklären, wie die beiden deutschen Staaten in sie eingebunden wurden), `stellvertreter` (Stellvertreterkriege an einem Beispiel erklären), `kuba-lage` und `kuba-tage` (Kubakrise beschreiben und beurteilen). Kapitel `neue-ordnungen`: `vorwissen` (recap `leben-in-den-kolonien`, `welthandel`), `entkolonialisierung`, `einigung` (europäische Einigung), `globalisierung`. Übungs-ids stehen in den Seiten (Abschnitt `uebung`).

## Content structure

Je Seite Abschnitte `einstieg` (Leitfrage oder Ziel), dann Karte/Quellen/Vergleich, `barometer` (nur Kapitel 1), `uebung` (mindestens vier Übungen, gemischte Typen). Ein Kapitel beginnt mit der Seite `vorwissen`, auf der der Zeitstrahl (G-01) steht, und endet mit der offenen Aufgabe auf der letzten Seite. Quellen als `quote` oder `figure` mit Quellenkärtchen (`table` mit `rowHeaders`: Was? Wer? Wann? Für wen? Warum? Überrest oder Tradition?). Ost- und Westsicht stehen nebeneinander.

## Terminology

Begriffe stehen einmal als `definition` (Glossar) und werden auf jeder Seite beim ersten Vorkommen kurz erklärt. „Kalter Krieg“, „Block“, „NATO“, „Warschauer Pakt“ auf `bloecke`. Täter- oder Propagandasprache steht in Anführungszeichen. `ordering` enthält keine Zahl in den Optionen.

## Exercise patterns

Quelle einordnen (`single-choice` mit Quellenkärtchen), Karte lesen (`multiple-choice`), Folge ordnen (`ordering` ohne Zahlen), Aussage prüfen (`true-false`), Krise einstufen (`single-choice` zum Krisenbarometer, G-04), Entscheidung in der Kubakrise (`single-choice` je Tag, ohne Punkte). Falsche Optionen sind typische Fehlvorstellungen, gleich lang. Keine Übung darf ohne den Seitentext lösbar sein. Jedes Kapitel endet mit einem `open-task` (Lage und Beweggründe beschreiben; was hätte sich von außen ändern müssen?) mit Musterantwort; deshalb hat jede Seite ein `scope`, und `src/app.yaml` hat `scope` mit `text` und `out`.

## Figures

Komponenten in `src/components/`: `ZeitstrahlAnzeige` (G-01, Maßstab familie), `KarteAnzeige` (G-02, Daten `welt-grundkarte`, `europa-grundkarte`; Gebiete `kk-welt-gebiete`, `kk-europa-gebiete`, Orte `kk-orte`), `VerlaufskurveAnzeige` (G-04, Krisenbarometer). Gebiete sind Länder aus Natural Earth (gemeinfrei, world-atlas 2.0.2), Farbe und Muster: Blau = Westen, Rot = Osten, Orange = kommunistisch ohne Pakt. Bilder: Originale aus Wikimedia Commons u. a. mit Nachweis (Quelle, Urheber, Lizenz), nie Nachzeichnungen.

## Sources

Nordatlantikvertrag 1949, Warschauer Vertrag 1955, Bundeszentrale für politische Bildung, Natural Earth. Fakten mit Beleg, im Zweifel weglassen.

## Adding a chapter or round

Neue Seite: Datei im Kapitelordner, in `chapter.yaml` unter `pages` eintragen, `competencies` aus der Lernlandkarte, vier Übungen, Glossar nur für neue Begriffe, Deutsch und Englisch, `scope`, `npx vp build`, dann `npx --no -- lernapps check`. 1 bis 3 ihrer Übungen in `selfAssessment` aufnehmen, wie Skill `lernapps-explainer-self-assessment` sagt. Neue Karte: Gebiete in `src/data/kk-*-gebiete.yaml`.

## Rules learned from mistakes

- Ein Glossarbegriff nur einmal definieren (Build bricht sonst).
- Eine Tabelle mit mehr als drei Spalten oder langen Zellen scrollt bei 360 px: kurze Zellen.
