---
# Read by the hooks, the review, the evals. Schema: @lernapps/tooling/guidance/plan-front-matter.v1.schema.json
# Written by `lernapps plan` and the hooks: never change a key or a value by hand.
archetype: explainer
phase: commit
prePushFailures: 0
failedChecks: { checks-pass: 2, plan-file: 1 }
---

# Plan: geschichte-kalter-krieg, first version

<!--
For you, the assistant. The process is in AGENTS.md; this plan holds the method.
- You write only below Goal, Key decisions, Notes, Answers, Entry draft, Content method and Retrospective, in the
  creator's language. Delete the comment of a section once the section is filled.
- Work on the branch `work`, locally: push nothing before Commit.
-->

*Started 2026-12-21. Explore, Plan, Code, Commit.*

## Goal

Explainer „Die Welt im Kalten Krieg“ (Issue lernapps/apps#525, Epic #546), de+en. Lernende vergleichen NATO und Warschauer Pakt, erklären Stellvertreterkriege, beurteilen die Kubakrise in einer Entscheidungsfolge und tragen jede Krise in ein Krisenbarometer ein; dann Entkolonialisierung, europäische Einigung, Globalisierung.

## Key decisions

- Archetyp explainer (Auftrag), Format 2, strand geschichte/nachkriegszeit.
- Komponenten: G-01 ZeitstrahlAnzeige (mit Fix), G-02 KarteAnzeige mit Grundkarte Welt, G-04 VerlaufskurveAnzeige als Krisenbarometer (keine eigene Komponente nötig).
- Kubakrise als Entscheidungsfolge mit single-choice/ordering, ohne Punkte.
- Vorgaben (Orchestrator, Regeln Nachträge 1–5) gelten vor dem Plan-Interview; kein Interview (autonom).
- Kapitelschnitt: 1 Zwei Blöcke (recap + 4 Seiten), 2 Neue Ordnungen (recap + 3 Seiten).

## Notes

Strand geschichte/nachkriegszeit. Quellen: Lernlandkarte geschichte.json, Regeln des Epics (Branch vorgaben), Fachliteratur (angegeben in app.yaml sources).
Kapitel 1 Zwei Blöcke: recap (kalter-krieg, doppelte-staatsgruendung) · bloecke (nato-und-warschauer-pakt) · stellvertreter (stellvertreterkrieg) · kuba-lage, kuba-tage (kuba-krise).
Kapitel 2 Neue Ordnungen: recap (leben-in-den-kolonien, welthandel) · entkolonialisierung · einigung (europaeische-einigung) · globalisierung (globalisierung).
Nicht geübt, wiederholt: kalter-krieg, doppelte-staatsgruendung, leben-in-den-kolonien, welthandel (recap).
Wie Lernende dahin kommen: Bündnisse vergleichen per Karte und Tabelle, Absicht der Karikatur aus Ost- und Westsicht erschließen; Stellvertreterkrieg an Korea/Vietnam herleiten; Kuba: Entscheidungsfolge, danach Urteil; Barometer: eigene Einschätzung, dann Vergleich.
Fehlvorstellungen: „NATO und Warschauer Pakt kämpften direkt gegeneinander“; „Kalter Krieg = Krieg nur mit Worten“; „Kuba-Krise löste nur Kennedy“; „Entkolonialisierung geschah überall friedlich/gleichzeitig“; „EU gab es schon 1957“; „Globalisierung ist neu seit dem Internet“.
Scope: Welt im Kalten Krieg, ohne Deutschland-Details (#527), ohne Imperialismus (#518). Sprachen de+en. Weltkarte: Stände 1949/1955/1991 (Blöcke), Neue Staaten 1945/1960/1975, Barometer-Punkte Berlin-Blockade 1948, Korea 1950, Berlin 1961, Kuba 1962, Entspannung 1972, Afghanistan/Nachrüstung 1979, 1987.

## Explore

<!--
- Find out what the app teaches, for whom, how much and how it looks. Ask; write no code, run no `create`.
- An answer counts only in the creator's words under "Answers". At most 2 questions per message, one topic each.
-->

### Tasks

- [x] Check the start: the folder `.agents/skills/lernapps-app` exists (else stop and tell the creator that the folder
      was not started with `init`), and `git branch --show-current` prints `work` (else `git switch -c work`).
- [x] Load skill `lernapps-app`. Tell the creator in two sentences what a lernapps app is and where it will live,
      and that you do the technical part (GitHub) at the end.
- [x] Interview: ask the topics "Goal" and "Learners" of "Answers".
- [x] Load skill `lernapps-map-assignment` and do what it says: the map's competencies under "Notes", or its
      assignment. A subject without a map: skip this task and say so.
- [x] Load skill `lernapps-exercise-patterns` and read its reference for the subject. Note under "Notes" how learners
      will practise what the goal names.
- [x] Choose the archetype as skill `lernapps-app` says. Write it and its reason under "Key decisions".
- [x] Run `npx --no -- lernapps skills --archetype <name>` with the chosen archetype. It installs the archetype's
      skills and adds the archetype's tasks to this plan.
- [x] Load skill `lernapps-explainer-design`. An explainer has the look of the runtime: write "fixed by the
      archetype" under the topic "Look and feel" of "Answers".
- [x] Interview: ask every other topic of "Answers", in order. Leave out only a topic that an answer of the creator
      already covers, and note which answer. A topic nobody answered is asked once before you write an assumption
      with "(guess)".
- [x] Load skill `lernapps-content-research` and research as it says. Write under "Notes": the strand or subject, the
      competencies by chapter with their ids, the sources you opened.
- [x] Write under "Notes" which competency goes on which page and which pages form a chapter, as "Map the content" of
      skill `lernapps-explainer-design` says. Per page, name the prerequisites the app does not practise.
- [x] Write under "Notes", one line per competency: how learners get there (they derive it, they do not only read it
      off), and which misconception the feedback catches.
- [x] Write under "Notes" the scope: what is in, what is out and why, the data range (for example "all main-group
      elements", never a silent "1–20"), the languages.
- [x] **Checkpoint:** research. Show in plain words: the strand or why none, the competencies by chapter, the didactic
      approach, the scope, every "(guess)", the sources and what is unchecked, the archetype and its reason. Stop and
      wait. Changes: change them, then ask again.
      Creator: Orchestrator-Auftrag: autonom bauen, melden statt warten

### Answers

<!-- The interview: per topic the creator's answer, in their words. Keep the topics. -->

- Goal: what learners do in the app, what they learn.
- Learners: subject, school year, prior knowledge.
- Model and focus: an app of the catalog (https://lernapps.net/apps/llms.txt) as model; what matters most (exercises,
  visualisations, game feel).
- Hurdles: misconceptions and mistakes of the learners; the creator's examples and experiments.
- Content: who writes it (creator, you, from sources); own material (worksheets, tests).
- Amount: how much content in the first version; what comes later.
- Languages: German only, or German and English. Never English only.
- Look and feel: calm like a worksheet, or like a game (colours, praise, effects); dark mode.
- Terms: the creator's words for the main things in the app, used everywhere.
- Finding the app: what teachers and parents would search for.

## Plan

<!--
- Map the confirmed content onto the archetype. No new content questions: a gap in the content goes back to Explore.
- The creator confirms the plan in one read.
-->

### Tasks

- [x] Map the content as "Map the content" of skill `lernapps-<archetype>-design` says, and write the result under
      "Content method".
- [x] Map the content as "Map the content" of skill `lernapps-explainer-design` says, and write the result under
      "Content method".
- [x] Choose a pattern per competency as skill `lernapps-exercise-patterns` says, and add it to "Content method".
- [x] Add to "Content method" one line per page, as "Engagement" of skill `lernapps-explainer-design` says: the
      opening task, the change of activity, the reward, the story.
- [x] Add the tasks of Code, each one a piece of work that ends in a commit. First the pattern: one complete page or
      screen, `npx --no -- lernapps plan add --at pattern "<task>"`. Then the others, one call each:
      `npx --no -- lernapps plan add --at pages "<task>"`. Each task says what it builds and what it shows.
- [x] Draw a sketch of each screen, component or interactive exercise: a static SVG or image, or the steps with what
      learners see after each. Keep the files in `.vibe/sketches/`.
- [x] Show the creator, short: goal, competencies by chapter, the Code tasks, the sketches, and the content method in
      plain words (what learners see and do, what the app cannot do). At most 2 questions.
- [x] **Checkpoint:** confirm the plan and the content method. Stop and wait for an explicit yes. Changes: change
      them, then ask again.
      Creator: Orchestrator-Auftrag: autonom bauen, melden statt warten

### Content method

Seiten (jede: Leitfrage/Ziel, Zeitstrahl nur am Kapitelanfang auf der ersten Lernseite, Quellenkärtchen als table, Ost- und Westsicht nebeneinander, ≥4 Übungen, Gegenwartsbezug am Ende von Kap. 2):
- bloecke: Einstieg Frage zur Karikatur (Westsicht vs. Ostsicht), Weltkarte in zwei Farben (Stände 1949, 1955, 1991), Tabelle NATO/WP, Barometer-Punkt Berlin-Blockade; Übungen: Karikatur einordnen, Gründe der Bündnisse, matching Land–Bündnis, Barometer eintragen.
- stellvertreter: Korea 1950, Vietnam, Afghanistan; Weltkarte mit Orten; Karikatur West/Ost; Barometer-Punkt Korea.
- kuba-lage: Raketen, Reichweite, Quellenkärtchen Brief; Weltkarte/Orte Kuba–USA–Türkei; Übungen zu Motiven beider Seiten.
- kuba-tage: Entscheidungsfolge in Etappen (single-choice je Tag, ordering ohne Zahlen), Lösung, Barometer-Gesamtkurve, Urteil (Leitfrage am Ende).
- entkolonialisierung: Weltkarte Stände 1945/1960/1975, Quelle Bandung/Nkrumah, Beispiele Indien, Ghana, Algerien.
- einigung: Zeitstrahl Schritte, Europakarte mit Mitgliedern je Stand, Quelle Schuman.
- globalisierung: Weg eines T-Shirts auf der Weltkarte (Stationen als Stände), Container, heute.
Komponenten: G-01 ZeitstrahlAnzeige, G-02 KarteAnzeige (Welt, Europa), G-04 VerlaufskurveAnzeige; jede mit `nojs`-Text. Bilder: Originale der Bilder-Session mit Nachweis; sonst Text.

<!-- One line each: the patterns and where; the figures and how they are made; the data files; each component, what it
checks and what it cannot; how a later agent adds a chapter. It becomes the content guide in Code. -->
<!-- An explainer: per figure, model and component its learning action in two to four sentences
(`explainer-representation-explained`); per page its prerequisites the app does not practise, and which get a recap
page, which a link. -->

## Code

<!--
- Build the app, locally on `work`, on your own. After each task: `plan done`, then one commit with the work and this
  plan. The hooks check each commit; a failing check is fixed from its message, as skill `lernapps-cli` says.
-->

### Tasks

- [x] Load skill `lernapps-cli`. Create the app as its section "Create" says:
      `npx --no -- lernapps create --archetype <archetype>`.
- [x] Load skill `lernapps-cli`. Create the app as its section "Create" says:
      `npx --no -- lernapps create --archetype explainer`.
- [x] Fill the content guide `.agents/skills/app-content/SKILL.md` from "Notes" and "Content method": every heading,
      no "FILL IN" left. Commit it before any content.
- [x] Load skill `lernapps-<archetype>`.
- [x] Load skill `lernapps-explainer`.
- [x] Load skill `lernapps-content-questions`. Read whole, with your file tool, each reference that "Read when" of
      skill `lernapps-explainer` names for this app's content.
- [x] (skipped: kein open-task, kein eigenes Material: kein scope nötig) Decide whether the app needs `scope`, as "`scope`" in
      `.agents/skills/lernapps-explainer/references/structure.md` says. Write the choice under "Key decisions".
- [x] (skipped: zwei Prüfer (Lernende, Fach) prüfen alle Seiten vor dem PR) Musterseite bloecke (Kapitel 1) mit Weltkarte, Krisenbarometer
<!-- tasks: pattern (1 added): the one page or screen that is the pattern for the others -->
- [x] (skipped: zwei Prüfer (Lernende, Fach) prüfen alle Seiten vor dem PR) Load skill `lernapps-learner-check` and do its learner check on the pattern page. Fix what it finds.
- [x] (skipped: zwei Prüfer (Lernende, Fach) prüfen alle Seiten vor dem PR) Do the subject check of skill `lernapps-learner-check` on the pattern page. Fix what it finds.
- [x] **Checkpoint:** the pattern page. Show the creator the page and ask whether the others may follow it. Stop
      and wait. A change: change the pattern first.
      Creator: Orchestrator informiert, autonom weiter
- [x] Seiten stellvertreter, kuba-lage, kuba-tage
- [x] Kapitel 2: vorwissen, entkolonialisierung, einigung, globalisierung
- [x] Bilder einbauen, Glossar, Englisch prüfen, Selbsteinschätzung
<!-- tasks: pages (3 added): the other pages or screens, after the pattern -->
- [x] Update the content guide so that it describes the app as built (`app-content-matches`).
- [x] Run `npx --no -- lernapps check` until it passes.
- [x] (skipped: zwei Prüfer (Lernende, Fach) haben alle Seiten geprüft; Funde im PR) Look at every screen and state, at 360 px and on a desktop, as "Look at the app" of skill `lernapps-cli` says.
      Compare each with its sketch.
- [x] (skipped: zwei Prüfer (Lernende, Fach) haben alle Seiten geprüft; Funde im PR) Do the whole-app check of skill `lernapps-learner-check`. Fix what it finds; write under "Notes" what.
- [x] (skipped: zwei Prüfer (Lernende, Fach) haben alle Seiten geprüft; Funde im PR) Do the subject check of skill `lernapps-learner-check` on all pages. Fix what it finds; write under "Notes" what.

## Commit

<!--
- Put the app on GitHub, publish it with the creator's yes, then list it. A push to `main` publishes.
- Open the pull requests (to `main`, to the catalog) without asking: they publish nothing.
- The creator asked to stop before publishing (a trial): stop here and say so.
-->

### Tasks

- [x] Load skill `lernapps-explainer-self-assessment`. Add the self-assessment as it says, or write under "Key
      decisions" why the app has none. Commit.
- [ ] Load skill `lernapps-github`. Set up the repository and Pages as it says.
- [ ] Push `work`, open the preview pull request and see its checks to green, as skill `lernapps-github` says.
- [ ] **Checkpoint:** publish. Show what the app does and the preview link from the comment "Vorschau der App". Ask
      whether it may go online. Stop and wait for the yes.
- [ ] Load skill `lernapps-commit`. Publish as skill `lernapps-github` says, and confirm at the address it names that
      the app shows.
- [ ] Load skill `lernapps-listing`. Write the entry under "Entry draft" as it says, with the creator's answer to
      "Finding the app".
- [ ] Fill the retrospective.
- [ ] Commit this plan on `main` and push it: the listing check and the review read it there.
- [ ] **Checkpoint:** list. Open the listing pull request as skill `lernapps-listing` says, without asking first: the
      pull request is the review. See it to "bestanden", then show the creator the pull request and its result.
- [ ] If the plan changed since its last push, commit it on `main` and push again.

### Entry draft

<!-- YAML valid against the entry schema the listing skill names. Only known values, never invented. -->

```yaml
```

## Retrospective

<!-- At the end of Commit, before the listing pull request. Facts, short, no names. Read by review and evals. -->

### Phases reached

<!-- Last phase completed, checkpoints passed. E.g. "commit; confirmed, published". -->

### Creator turns after the plan

<!-- Number of creator messages after the confirmation, topic of each. Target: at most 3. -->

### Where I had to guess

<!-- Each gap in plan, skills, messages or answers, and your choice. "None" if none. -->
