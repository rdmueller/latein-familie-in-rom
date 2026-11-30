---
# Read by the hooks, the review, the evals. Schema: @lernapps/tooling/guidance/plan-front-matter.v1.schema.json
# Written by `lernapps plan` and the hooks. Never change a key or a value by hand.
# Archetype, null until chosen in Explore. Allowed values: explainer, interactive, quiz.
archetype: explainer
# Current phase. Allowed values: explore, plan, code, commit.
phase: commit
# prePushFailures: failed pre-push runs, written by the hook.
prePushFailures: 0
# failedChecks: failed rules and runs, written by lernapps check and the hooks.
failedChecks: {}
---

# Plan: Eine Familie in Rom, erste Version

<!--
For you, the assistant. The process is in AGENTS.md; this plan holds the method.
- `npx --no -- lernapps plan next` prints the task to do now, `plan done` ticks it and prints the next one.
- You write only below Goal, Key decisions, Notes, Answers, Entry draft, Content method and Retrospective, in the
  creator's language. Delete the comment of a section once the section is filled.
- Work on the branch `work`, locally: push nothing before Commit.
-->

*Begonnen am 30.11.2026. Explore, Plan, Code, Commit.*

## Goal

Lernende im 1. und 2. Lateinjahr begleiten die (erfundene) Familie des Mārcus Cornēlius durch Rom: Sie lernen wichtige Orte der Stadt, römische Zahlen, den Alltag in Thermen, Circus und Amphitheater, die römische familia und das Verhältnis von patrōnus und cliēns kennen. Auf jeder Seite vergleichen sie das Leben damals mit ihrem Leben heute.

## Key decisions

- Archetyp **explainer**: Lernende brauchen Erklärung, Stadtplan und Hausplan, bevor sie üben (Auftrag #540).
- Strang-App `latein/antike-kultur`, Stufe 5-6 zuerst; Kapitel 3 und 4 kommen später als `increment/7-8` und `increment/9-10` (Auftrag).
- Keine Wiederholungsseite: Alle `requires` der fünf Seiten (`stadt-rom`, `roemische-familie`) liegen in der App selbst (Karte geprüft).
- Reihenfolge Kapitel 1: `stadt-rom` → `roemische-zahlen` → `alltag-und-freizeit` (beide ersten Schritt 1, `alltag` Schritt 2; die Geschichte führt vom Forum über die Bogennummern des Amphitheaters zu den Spielen) (guess).
- Reihenfolge Kapitel 2: `roemische-familie` → `patrone-und-klienten` (Karte, Schritt 1 → 2).
- Zeit der Geschichte: um 110 n. Chr., unter Kaiser Trajan; so stehen Amphitheātrum Flāvium (80 n. Chr.) und Trajansthermen (109 n. Chr.) schon (guess).
- Nur Deutsch; lateinische Wörter mit Makrons. Kein Hören und Sprechen: Für Latein gibt es keine Stimmen, und der Strang ist Kultur (guess).
- Schreibaufgaben verlangen keine Makrons (`accents: ok`), der Aufgabentext sagt das (Auftrag).
- Die Cornēlii sind eine reiche, alte, vornehme Familie (Senatorenstand; Patrizier nur als Herkunft in einem Nebensatz). Sextus Valerius ist ein einfacher Bürger der plēbs urbāna, lebt als cliēns von Mārcus und wohnt mit seiner Familie in einer īnsula. Keine Jahreszahlen der Ständekämpfe (#542). (Creator, Checkpoint a)
- Kein Ehe-Mindestalter in der ersten Version; Gladiatoren nur „nicht jeder Kampf endete tödlich, viele überlebten mehrere Kämpfe“, ohne Zahlen. LIIII: Feedback sagt, dass LIIII und LIV beide vorkamen und heute die Subtraktionsform Standard ist. (Creator, Checkpoint a)
- Bilder: alles selbst gezeichnet als SVG (Stadtplan, Hausplan, Szenen, Bögen, familia-Schaubild); keine fremden Bilder (guess).
- Kein `scope`: Die App hat keine `open-task` und folgt keinem Material des Creators (structure.md). Dafür `tutor.rules` in `app.yaml`: Figuren erfunden, Makrons, keine Politik und keine Jahreszahlen der Ständekämpfe (guess).
- Fünf Code-Aufgaben hatte ich zuerst von Hand eingetragen; das Tool zählt sie nicht. Sie sind mit `plan skip` als doppelt markiert und durch Aufgaben aus `plan add` ersetzt.

## Notes

**Strang:** `latein/antike-kultur` („Antike Kultur und ihr Fortwirken“), Karte `map/latein.yaml` (Status draft). Latein als 2. Fremdsprache; Stufe 5-6 = 1. und 2. Lernjahr. Keine der zehn Bausteine wird schon von einer App geübt (`practisedBy` leer).

**Kompetenzen nach Kapiteln (erste Version):**

- Kapitel 1 „Ein Tag in der Stadt Rom“ (`tag-in-rom`)
  1. `stadt-rom` (Schritt 1, öffnet 2): „Ich kann wichtige Orte der Stadt Rom wie Forum, Kapitol, Kolosseum und Circus Maximus nennen und ihre Aufgabe erklären.“ – Seite `tag-in-rom/stadt`
  2. `roemische-zahlen` (Schritt 1, öffnet 1): „Ich kann römische Zahlen lesen und schreiben, zum Beispiel auf Uhren, Inschriften und in Jahreszahlen.“ – Seite `tag-in-rom/zahlen`
  3. `alltag-und-freizeit` (Schritt 2, braucht `stadt-rom`): „Ich kann beschreiben, wie Römer ihren Alltag und ihre Freizeit verbrachten, zum Beispiel in den Thermen, im Circus und bei Gladiatorenkämpfen.“ – Seite `tag-in-rom/alltag`
- Kapitel 2 „Wer gehört zur Familie?“ (`familie`)
  4. `roemische-familie` (Schritt 1, öffnet 22): „Ich kann die römische familia mit pater familias, Frau, Kindern und Sklaven beschreiben und mit Familien heute vergleichen.“ – Seite `familie/familia`
  5. `patrone-und-klienten` (Schritt 2, braucht `roemische-familie`, öffnet 16): „Ich kann das Verhältnis von Patron und Klient und die Stände der Patrizier und Plebejer erklären.“ – Seite `familie/patron`
- Später: Kapitel 3 „Schule und Sklaverei“ (7-8: `schule-und-erziehung`, `sklaverei`), Kapitel 4 „Wohnen, Werte, Lebensfragen“ (9-10: `wohnen-in-rom`, `roemische-werte`, `philosophie-stoa-und-epikur`).

**Voraussetzungen, die die App nicht übt:** keine. Die Seiten brauchen nur Alltagswissen der Klasse 6/7 (Zahlen bis 3000, eigene Stadt, eigene Familie).

**Didaktik:** Eine erfundene Familie begleitet jede Seite an einen Ort: Mārcus Cornēlius (pater familiās), seine Frau Caecilia (mātrōna), Tochter Cornēlia (11) und Sohn Lūcius (9), dazu Syrus, ein Sklave des Hauses (nur genannt; Sklaverei genauer erst in Kapitel 3). Freundin Valeria (10) ist die Tochter des Klienten Sextus Valerius, der mit seiner Familie in einer īnsula wohnt. Die App sagt auf der Startseite und auf Seite 1: „Die Familie ist erfunden. Was sie erlebt, gab es so in Rom.“ Jede Seite: Einstieg aus dem Leben heute → Erklärung mit wachsendem Bild → Vergleich damals/heute → mindestens 4 Übungen von leicht nach schwer. Der **Stadtplan** wächst in Kapitel 1 (Seite 1: Forum, Kapitol, Palatin, Amphitheater, Circus, Tiber; Seite 3: + Trajansthermen), der **Hausplan** der domus wächst in Kapitel 2 (Seite 4: Eingang, ātrium; Seite 5: + tablīnum, Warteplatz der Klienten vor der Tür); Kapitel 4 vervollständigt ihn später (peristȳlium, culīna) und setzt die īnsula daneben.

**Wie Lernende hinkommen und welcher Fehler abgefangen wird:**

- `stadt-rom`: Sie ordnen Orten auf dem Plan ihre Aufgabe zu, ausgehend von Orten ihrer Stadt (Marktplatz, Stadion). Fehlvorstellung: „Das Kolosseum ist eine Rennbahn“ (Wagenrennen = Circus Maximus) und „Das Forum ist nur ein Markt“.
- `roemische-zahlen`: Sie leiten Zahlen aus Zeichen ab (Addieren, dann Subtraktionsregel), lesen Bogennummern und Jahreszahlen. Fehler: IIX statt VIII, VX statt V, IC statt XCIX, „es gibt eine Null“.
- `alltag-und-freizeit`: Sie bringen einen Tagesablauf in Reihenfolge und ordnen Thermenräumen ihre Aufgabe zu; Vergleich mit Schwimmbad und Stadion. Fehlvorstellungen: „Thermen waren nur für Reiche“, „Jeder Gladiatorenkampf endete mit dem Tod“, „Alle Römer wohnten in Villen“.
- `roemische-familie`: Sie entscheiden, wer zur familia gehört, vergleichen mit der eigenen Familie. Fehlvorstellung: familia = Familie heute (Eltern und Kinder); Sklaven gehörten dazu, verheiratete Töchter oft nicht mehr.
- `patrone-und-klienten`: Sie ordnen zu, was patrōnus und cliēns einander geben, und unterscheiden Patrizier und Plebejer. Fehlvorstellungen: „Klient = Kunde wie heute“; „alle einfachen Bürger waren arm, alle Reichen alter Adel“ → nicht alle einfachen Bürger waren arm, nicht alle Reichen alter Adel. Die Stände: früher Patrizier (alter Adel) und Plebejer (alle übrigen Bürger); um 110 n. Chr. zählen Reichtum und Stand (Senatoren, Ritter, plēbs) mehr.

**Umfang:** Drin: Orte der Stadt, Zahlen I–MMMCMXCIX mit Subtraktionsregel und Grenzen (keine Null; IIII auf Uhren), Alltag und Freizeit, Wohnen nach Schicht nur als Hinweis (domus/īnsula), familia, Patron/Klient, Stände. Draußen: Politik, Ämter, Recht (#542), Götter und Kult (#541; das Kapitol nur als Ort mit dem Tempel des Iuppiter), Nachwirken (#543), Sklaverei im Detail (Kapitel 3), Wohnformen im Detail (Kapitel 4). Nur Übungen, die die App prüft; kein freies Schreiben.

**Quellen:** Karte `map/latein.yaml` (lernapps/apps), dort genannt: KMK-Vereinbarung Latinum/Graecum 2005 (Bildungsstandards Latein gibt es nicht). Wiktionary für alle Makrons (geprüft, Liste im Content-Guide). Wikipedia (de) für Fakten: Kolosseum, Circus Maximus, Forum Romanum, Miliarium Aureum, Kapitol, Trajansthermen, Thermen, Insula, Domus, Römische Zahlschrift, Römische Stundenzählung, Pater familias, Klientel/Salutatio/Sportula, Patrizier, Plebejer, Ständekämpfe, Gladiator, Wagenrennen. Ergebnis der Prüfung unten unter „Faktenprüfung“.

**Faktenprüfung (Wikipedia de/en, geöffnet am 30.11.2026):**

- Bestätigt: Kolosseum eröffnet 80 n. Chr., antiker Name Amphitheātrum Flāvium, „Colosseum“ erst ab dem 8. Jh., etwa 50 000 Plätze; Eingänge nummeriert, erhalten sind XXIII bis LIIII (en: Colosseum). Circus Maximus für Wagenrennen; Platzzahl je nach Quelle 150 000 (Dionysios) bis 250 000 (Plinius) → die App sagt „weit über 100 000“. Forum: Mitte des politischen, wirtschaftlichen und religiösen Lebens. Miliarium Aureum 20 v. Chr. von Augustus. Kapitol: Tempel des Iuppiter Optimus Maximus. Trajansthermen eingeweiht 22. Juni 109 n. Chr. Thermen: caldārium, tepidārium, frīgidārium, palaestra, Eintritt günstig. Rom unter Trajan über eine Million Einwohner. Römische Zahlen: Werte, Subtraktionspaare, keine Null, IIII auf Uhren, Subtraktion in der Antike nur gelegentlich. Römische Stunden: Tag in 12 Teile von Sonnenaufgang bis -untergang, 30–90 Minuten. familia mit Frau, Kindern, Sklaven; vitae necisque potestās im Recht, im Alltag begrenzt. Klient: Morgenbesuch (salūtātiō), Begleitung, Unterstützung bei Wahlen; Patron: Einladung, Geld, Rechtshilfe; erblich. Patrizier = erblicher Adel, Plebejer = alle übrigen Bürger; Ständekämpfe etwa 494–287 v. Chr. (367 v. Chr. Hauptschritt); in der Kaiserzeit nur noch wenige Vorrechte. Cornēlier unter den Patrizierfamilien. Gladiatoren: Sklaven, Kriegsgefangene, Verurteilte, auch Freiwillige; nicht jeder Kampf tödlich, viele überlebten mehrere Kämpfe (App ohne Zahlen). īnsula: mehrstöckig, Augustus begrenzte auf 70 Fuß (≈ 20,7 m), Trajan auf 60 Fuß; Brand- und Einsturzgefahr. Ehe: gesetzliches Mindestalter 12 (Mädchen), 14 (Jungen) – auf Wunsch des Creators nicht in der ersten Version.
- Nicht geprüft und darum nicht in der App: das Wort sportula (Seite nicht erreichbar) → „Geld oder Essen“ ohne Fachwort; Anteil der Menschen in īnsulae → „die meisten“ nur, wenn die Quelle es trägt, sonst „viele“; Alter der toga virīlis → weggelassen.

**Prüfungen in Code (je ein Lernenden-Check und eine fachliche Prüfung als Lehrkraft):**

- Musterseite: Getreidehandel und Volksversammlung auf dem Forum passten nicht zu 110 n. Chr. → „Läden, Gerichte, Reden, Tempel“; Planaufgabe verlangt Wissen statt Form; Farben und Formen des Plans erklärt; „Jupiter“ statt „Iuppiter“ im deutschen Text; richtige Option nicht mehr immer zuerst.
- Seiten 2–5, fachlich: Ehefrau um 110 n. Chr. nicht unter der Gewalt des Mannes (Ehe sine manu) → Text und Schaubild geändert; plēbs = Stand der Plebejer, nicht „einfaches Volk“; „Sklaverei ist heute überall verboten“; Reihenfolge im Bad; IIII als häufigere antike Form; Abziehregel als heutige Regel; C und M nur „erinnern an“ centum und mīlle; Getreide vom Kaiser ergänzt; kleinere Genauigkeiten (meist vier Pferde, fast alle Menschen, viele Römer).
- Ganze App, Lernenden-Check: Geschichte über zwei Tage ohne lose Fäden (kein Circus-Besuch versprochen, Spiele „in ein paar Tagen“, Valerias Vater wartet vor der Tür statt drinnen zu reden, „späteres Kapitel“ statt „3. Kapitel“); Caecilia als Frau und Mutter eingeführt; „Gewalt“, „Senator“, „Stände“, Trajan erklärt; Hausplan-Nummern wachsen wie beim Stadtplan; Schritt „Sorgen erzählen“ im Text; mehr gezielte Fehlermeldungen in Lücken- und Schreibaufgaben.
- Grenzen der Laufzeit, nicht änderbar: Zuordnung und Reihenfolge melden nur „n von m richtig“; Richtig/falsch zeigt bei falscher Antwort nur den Hinweis. Die KI-Tutor-Auswahlliste ragt geschlossen bis 373 px, geöffnet passt sie (Prüfer-Befund, unsichtbar im geschlossenen Zustand).

## Explore

<!--
- Find out what the app teaches, for whom, how much and how it looks. Ask; write no code, run no `create`.
- An answer counts only in the creator's words under "Answers". At most 2 questions per message, one topic each.
-->

### Tasks

- [x] Check the start: the folder `.agents/skills/lernapps-app` exists (else stop and tell the creator that the folder
      was not started with `init`), and `git branch --show-current` prints `work` (else `git switch -c work`).
- [x] Load skill `lernapps-app`. Tell the creator in two sentences what a lernapps app is and where it will live: at
      their own address, free and public, and once listed as a copy on lernapps.net. Say that the technical part
      (GitHub) comes at the end and that you do it.
- [x] Interview: ask the topics "Goal" and "Learners" of "Answers".
- [x] Load skill `lernapps-map-assignment` and read the learning map of the subject as it says. The creator brings
      the content themselves (material, a word list, the pages): note under "Notes" which competencies of the map it
      covers. Else write the skill's assignment, with its story; the creator's yes answers the topics Content and
      Amount. A subject without a map: skip this task and say so.
- [x] Load skill `lernapps-exercise-patterns` and read its reference for the subject. Note under "Notes" how learners
      will practise what the goal names.
- [x] Choose the archetype as skill `lernapps-app` says: read the README of each archetype in question, then tell the
      creator in plain words what the chosen one can and cannot do. Write the archetype and its reason under "Key
      decisions".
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

### Answers

<!-- The interview: per topic the creator's answer, in their words. Keep the topics. -->

- Goal: „Ich weiß, wie Menschen in Rom lebten, arbeiteten und lernten, wer zu einer römischen Familie gehörte und welche Werte sie leiteten.“ (Auftrag #540)
- Learners: „Latein ist die 2. Fremdsprache am Gymnasium; eine Stufe ist ein Drittel des Lehrgangs (5-6 = 1. und 2. Lernjahr).“ Stufen 5-6, 7-8, 9-10.
- Model and focus: „Wiederkehrende Figuren, die Familie des Mārcus Cornēlius, begleiten jedes Kapitel an einen Ort und vergleichen das Leben damals mit dem Leben von Kindern heute. Ein Stadtplan und ein Hausplan wachsen von Kapitel zu Kapitel mit.“
- Hurdles: „Lebensverhältnisse nach Schicht unterscheiden (domus/īnsula, nicht alle Römer reich). … Römische Zahlen mit Subtraktionsregel (IV, IX) und Grenzen (keine Null). Alters- und Geschlechterrollen historisch einordnen, nicht werten.“
- Content: „Alles andere ist belegt“; Quellen: Karte, Lehrpläne der Karte, Wikipedia, Wiktionary. Ich schreibe die Inhalte aus diesen Quellen.
- Amount: „Erste Version = nur die Kapitel der niedrigsten Stufe“ (Kapitel 1 und 2, fünf Bausteine); Kapitel 3 und 4 als spätere Inkremente.
- Languages: nicht genannt → nur Deutsch (guess).
- Look and feel: fixed by the archetype.
- Terms: „familia, pater familiās, patrōnus, cliēns, forum, thermae mit Makrons“; die Familie heißt „Familie des Mārcus Cornēlius“, die Bilder „Stadtplan“ und „Hausplan“.
- Finding the app: nicht genannt → „Latein Klasse 6 römischer Alltag“, „römische Familie“, „römische Zahlen“, „Patron und Klient“, „Stadt Rom Kolosseum Forum“ (guess).

## Plan

<!--
- Map the confirmed content onto the archetype. No new content questions: a gap in the content goes back to Explore.
- The creator confirms the plan in one read. After the yes you work on your own.
-->

### Tasks

- [x] Map the content as "Map the content" of skill `lernapps-<archetype>-design` says, and write the result under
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

### Content method

**Seitenaufbau (alle Seiten):** Abschnitte mit gleichen ids: `einstieg` (Szene + leichte Einstiegsaufgabe), `erklaerung` (Text + wachsendes Bild), `damals-heute` (Vergleich, Tabelle mit 2 Spalten), `woerter` („Wörter für die Übungen“, `vocabulary`), `uebung` (mind. 4 Übungen, leicht → schwer, gemischt). Jede falsche Option nennt in `info` den Grund. Kein Markdown in Übungsfeldern. Übungswörter ≠ Beispiele der Erklärung. Rechte Seiten bei `matching` ≤ 35 Zeichen. Jedes lateinische Wort hat in der ganzen App eine Bedeutung.

**Pro Seite (Einstieg · Wechsel · Belohnung · Geschichte):**

1. `tag-in-rom/stadt` – Einstieg: „Wohin gehst du in deiner Stadt zum Einkaufen, zum Fußball, ins Rathaus?“ (single-choice: welcher Ort heute entspricht dem Forum). Wechsel: Szene ansehen → Stadtplan lesen → zuordnen → schreiben. Belohnung: Der Stadtplan ist „dein“ Plan für den Tag, mit vier Orten beschriftet. Geschichte: Morgens geht Lūcius mit seinem Vater Mārcus aufs Forum; Cornēlia will am Nachmittag in den Circus. Nächster Schritt: Am Amphitheater stehen Zahlen über den Bögen.
2. `tag-in-rom/zahlen` – Einstieg: „Wo hast du schon römische Zahlen gesehen?“ (multiple-choice: Uhr, Buchkapitel, Hausinschrift, Kassenbon). Wechsel: Bögen ansehen → Regel ableiten (erst addieren, dann abziehen) → rechnen → schreiben. Belohnung: Lūcius findet den Bogen mit seiner Nummer; die Lernenden lesen am Ende ihr eigenes Geburtsjahr. Geschichte: Valeria hat eine Platznummer, die Kinder suchen den passenden Bogen. Nächster Schritt: Die Spiele beginnen erst nach den Thermen.
3. `tag-in-rom/alltag` – Einstieg: „Was machst du nach der Schule?“ → Vergleich mit dem römischen Tag. Wechsel: Tagesablauf ordnen → Thermenräume zuordnen → Wahr/Falsch zu Circus und Gladiatoren → Lücken. Belohnung: Der Stadtplan bekommt die Thermen; Rückblick auf das Kapitel („Das kannst du jetzt“). Geschichte: Nachmittags gehen alle in die Trajansthermen, auch Valeria aus der īnsula; Lūcius möchte zu den Gladiatoren, Cornēlia zum Wagenrennen. Nächster Schritt: Am nächsten Morgen kommen Klienten ins Haus – wer gehört eigentlich zur Familie?
4. `familie/familia` – Einstieg: „Wer gehört zu deiner Familie?“ (multiple-choice mit eigener Antwort: jede Antwort richtig, Feedback: so unterschiedlich sind Familien heute). Wechsel: Schaubild der familia → entscheiden wer dazugehört → zuordnen → schreiben. Belohnung: Der Hausplan beginnt mit Eingang und ātrium, die Lernenden kennen alle Personen im Haus. Geschichte: Cornēlia erklärt Valeria, wer im Haus wohnt. Nächster Schritt: Es klopft – Sextus Valerius kommt zur Morgenbegrüßung.
5. `familie/patron` – Einstieg: „Wen fragst du, wenn du Hilfe brauchst – und was gibst du zurück?“ Wechsel: Szene der salūtātiō → Hausplan mit tablīnum → zuordnen (wer gibt was) → Reihenfolge → Wahr/Falsch zu den Ständen. Belohnung: Hausplan mit tablīnum und Warteplatz; Rückblick auf das Kapitel und Ausblick auf Kapitel 3 (Schule und Sklaverei). Geschichte: Sextus wartet mit anderen Klienten vor der Tür, Mārcus empfängt ihn, Sextus begleitet ihn danach aufs Forum.

**Muster pro Kompetenz:**

- Orte zuordnen (`stadt-rom`): `matching` Ort → Aufgabe (rechts ≤ 35 Zeichen); `single-choice` mit Plan als `material` (Marker ohne Legende, Name gesucht); `language-task` `write` (lateinischer Name, `form: { accents: ok, case: ok }`). Fehler: Amphitheater ↔ Circus verwechselt.
- Zahlen lesen (`roemische-zahlen`): `generated` aus Datei `src/data/zahlen.yaml` (Datensätze `roemisch`, `wert`, `nurAddiert`): „Welche Zahl ist {{z.roemisch}}?“, Fehler `nurAddiert` → „Steht ein kleineres Zeichen vor einem größeren, ziehst du es ab.“ Zahlen schreiben: `language-task` `write` mit `cue` (z. B. 49 → XLIX, Fehler IL, XXXXVIIII), `true-false` „Es gibt ein Zeichen für null“. Grenzen: keine Null, IIII auf Uhren als Variante (die `info` sagt es sofort).
- Alltag (`alltag-und-freizeit`): `ordering` Tagesablauf (feste Reihenfolge aus der Geschichte); `matching` caldārium/tepidārium/frīgidārium/palaestra → Aufgabe; `true-false` Thermen nur für Reiche? Gladiatorenkampf immer tödlich?; `language-task` `gap`.
- familia (`roemische-familie`): `multiple-choice` wer gehört zur familia des Mārcus; `matching` Begriff → Person; `single-choice` Vergleich heute; `language-task` `write` mit `cue`.
- Patron/Klient (`patrone-und-klienten`): `matching` wer gibt was; `ordering` Ablauf der salūtātiō; `true-false` zu den Ständen (alter Adel, einfache Bürger) mit Grund; `single-choice` „Was bedeutet cliēns hier?“ (Fehler: Kunde).

**Bilder (alle selbst als SVG, Schrift ≥ 24 bei 640 px, Legende unten links):**

- Stadtplan `src/images/stadtplan-1.svg` (Seite 1) und `stadtplan-2.svg` (Seite 3, + Thermen): schematisch, nicht maßstäblich (sagt die Bildunterschrift), Tiber links, Hügel als Flächen, Orte als Nummern mit Legende. In Übungen eine Fassung mit Nummern ohne Legende (`labelled-figure`, `legend: false`) – zeigt keine Lösung.
- Bögen des Amphitheaters `src/images/boegen.svg` (Seite 2): fünf Bögen mit Zahlen, die in der Erklärung gelesen werden; Übungen nutzen andere Zahlen.
- familia-Schaubild `src/images/familia.svg` (Seite 4): pater familiās oben, darunter alle, die unter seiner Gewalt stehen; Syrus gehört dazu. Keine Übung fragt genau dieses Schaubild ab.
- Hausplan `src/images/hausplan-1.svg` (Seite 4: Eingang, ātrium mit impluvium) und `hausplan-2.svg` (Seite 5: + tablīnum, Klienten vor der Tür). Kapitel 4 baut später `hausplan-3.svg` und die īnsula daran.
- Szenen: je Seite eine einfache Zeichnung der Figuren nach `story-characters.svg`; Aussehen fest im Content-Guide.

**Datendateien:** `src/data/zahlen.yaml` (Römische Zahlen mit Wert und dem Fehlwert bei reinem Addieren).

**Komponenten:** keine; alle Übungen gehen mit eingebauten Blöcken (`prefer-built-in-block`).

**Was die App nicht kann:** Nichts prüft Aussprache; kein freies Schreiben; die Figuren sind erfunden, die App sagt das.

**Wie ein späteres Kapitel anbaut:** Neue Kapitelordner `schule-sklaverei` (7-8) und `wohnen-werte` (9-10) mit denselben Abschnitts-ids; die Figuren altern nicht, Lūcius geht in Kapitel 3 zur Schule, Syrus wird dort zur Hauptfigur der Sklaverei-Seite; der Hausplan wächst als `hausplan-3.svg`. Für 7-8 erzählt die Geschichte als kurze Dialoge statt Szenen (Alter).

**Voraussetzungen und Wiederholung:** keine Seite braucht eine Kompetenz von außerhalb der App → keine Wiederholungsseite, kein Link nötig.

## Code

<!--
- Build the app, locally on `work`, on your own. After each task: `plan done`, then one commit with the work and this
  plan. The hooks check each commit; a failing check is fixed from its message, as skill `lernapps-cli` says.
- What you cannot decide: choose, write it under "Key decisions" with "(guess)", go on.
- The creator asks for a change: say your reading in one sentence first, then change every place it holds for
  (`feedback-applied-everywhere`).
-->

### Tasks

- [x] Load skill `lernapps-cli`. Create the app as its section "Create" says:
      `npx --no -- lernapps create --archetype <archetype>`.
- [x] Fill the content guide `.agents/skills/app-content/SKILL.md` from "Notes" and "Content method": every heading,
      no "FILL IN" left. Commit it before any content.
- [x] Load skill `lernapps-<archetype>`.
- [x] Load skill `lernapps-content-questions`. Read whole, with your file tool:
      `.agents/skills/lernapps-explainer/references/blocks.md` and
      `.agents/skills/lernapps-explainer/references/exercises.md`. A foreign language: also
      `references/language-tasks.md` in the same folder. A component in the plan: also `references/components.md`.
- [x] Decide whether the app needs `scope`, as "`scope`" in
      `.agents/skills/lernapps-explainer/references/structure.md` says. Write the choice under "Key decisions".
- [x] Musterseite tag-in-rom/stadt bauen: Einstieg mit Szene, Stadtplan 1, damals-heute, Wörter, 5 Übungen; Startseite und app.yaml mit Hinweis, dass die Figuren erfunden sind. Zeigt das Muster aller Seiten.
<!-- tasks: pattern (1 added): the one page or screen that is the pattern for the others -->
- [x] (skipped: doppelt: von Hand eingetragen, ersetzt durch die Aufgabe davor) Musterseite `tag-in-rom/stadt`: Einstieg, Stadtplan 1, Vergleich, Wörter, 5 Übungen; Startseite mit Hinweis „Figuren erfunden“. Zeigt das Muster aller Seiten.
- [x] **Checkpoint:** the pattern page. Load skill `lernapps-learner-check` and do its learner check on the page. Fix
      what it finds. Then show the creator the page and ask whether the others may follow it. Stop and wait. A
      change: change the pattern first.
      Creator: Musterseite: Ja, freigegeben – bau die übrigen vier Seiten nach diesem Muster. Kleinigkeit: Beim Kapitol optional „Tempel des Jupiter (zusammen mit Juno und Minerva)“ – nicht abfragen.
- [x] Seite tag-in-rom/zahlen bauen: Bögen-SVG, Datendatei zahlen.yaml mit generated-Übung, Subtraktionsregel und Grenzen.
- [x] Seite tag-in-rom/alltag bauen: Stadtplan 2 mit Thermen, Thermen, Circus, Gladiatoren, Kapitel-Rückblick.
- [x] Seite familie/familia bauen: familia-Schaubild, Hausplan 1, Vergleich mit Familien heute.
- [x] Seite familie/patron bauen: Hausplan 2, salutatio, Patron und Klient, Stände, Kapitel-Rückblick.
<!-- tasks: pages (4 added): the other pages or screens, after the pattern -->
- [x] (skipped: doppelt: von Hand eingetragen, ersetzt durch die Seitenaufgabe aus plan add) Seite `tag-in-rom/zahlen` mit Bögen-SVG und Datendatei `zahlen.yaml` (generated).
- [x] (skipped: doppelt: von Hand eingetragen, ersetzt durch die Seitenaufgabe aus plan add) Seite `tag-in-rom/alltag` mit Stadtplan 2 (Thermen) und Kapitel-Rückblick.
- [x] (skipped: doppelt: von Hand eingetragen, ersetzt durch die Seitenaufgabe aus plan add) Seite `familie/familia` mit familia-Schaubild und Hausplan 1.
- [x] (skipped: doppelt: von Hand eingetragen, ersetzt durch die Seitenaufgabe aus plan add) Seite `familie/patron` mit Hausplan 2 und Kapitel-Rückblick.
- [x] Update the content guide so that it describes the app as built (`app-content-matches`).
- [x] Run `npx --no -- lernapps check` until it passes.
- [x] Look at every screen and state, at 360 px and on a desktop, as "Look at the app" of skill `lernapps-cli` says.
      Compare each with its sketch.
- [x] Do the whole-app check of skill `lernapps-learner-check`. Fix what it finds and write under "Notes" what you
      fixed.

## Commit

<!--
- Put the app on GitHub, publish it with the creator's yes, then list it. A push to `main` publishes.
- Open the pull requests (to `main`, to the catalog) without asking: they publish nothing.
- The creator asked to stop before publishing (a trial): stop here and say so.
-->

### Tasks

- [x] Load skill `lernapps-explainer-self-assessment`. Add the self-assessment as it says, or write under "Key
      decisions" why the app has none. Commit.
- [x] Load skill `lernapps-github`. Set up the repository and Pages as it says. Ask for the repository's name and
      every click only the creator can make, in one message.
- [x] Push `work`, open the preview pull request and see its checks to green, as skill `lernapps-github` says.
- [x] **Checkpoint:** publish. Show what the app does and the preview link from the comment "Vorschau der App". Ask
      whether it may go online. Stop and wait for the yes.
      Creator: Der Merge liegt jetzt beim Menschen (Squash). Nach dem Merge melde ich mich – dann Deploy beobachten, Adresse prüfen, Entry mit commit: schicken, Retro.
- [x] Load skill `lernapps-commit`. Publish as skill `lernapps-github` says: `work` into `main` as one squash commit,
      the run of `Pages` watched to its end.
- [x] Open the address the job `deploy` printed and confirm that the app shows. Never use a derived address.
- [x] Load skill `lernapps-listing`. Write the entry under "Entry draft" as it says, with the creator's answer to
      "Finding the app".
- [x] Fill the retrospective.
- [x] (skipped: main nur per PR; Plan kam mit dem Merge auf main) Commit this plan on `main` and push it: the listing check and the review read it there.
- [x] **Checkpoint:** list. Open the listing pull request as skill `lernapps-listing` says, without asking first: the
      pull request is the review. See it to "bestanden", then show the creator the pull request and its result.
      Creator: Den Listing-PR bereite ich vor. Du bist bis zum Go für Kapitel 3/4 fertig.
- [x] (skipped: main nur per PR; Plan kam mit dem Merge auf main) If the plan changed since its last push, commit it on `main` and push again.

### Entry draft

<!-- YAML valid against the entry schema the listing skill names. Only known values, never invented. -->

```yaml
# yaml-language-server: $schema=https://lernapps.net/apps/schemas/entry.v1.schema.json
title:
  de: Eine Familie in Rom
subject: latein
grades: [6, 7, 8]
summary:
  de: >-
    Du begleitest die erfundene Familie des Mārcus Cornēlius durch Rom um 110 n. Chr.: zu Forum, Kapitol und
    Amphitheater, in die Thermen und in ihr Haus. Du liest und schreibst römische Zahlen, lernst die römische familia
    und Patron und Klient kennen und vergleichst das Leben damals mit deinem Leben heute.
url: https://rdmueller.github.io/latein-familie-in-rom/
strand: latein/antike-kultur
creator:
  name: Ralf D. Müller
  url: https://github.com/rdmueller
keywords: [römischer Alltag, römische Familie, römische Zahlen, Patron und Klient, Stadt Rom, Kolosseum, Forum Romanum, Latein Klasse 6]
source: https://github.com/rdmueller/latein-familie-in-rom
commit: 6737b1bc0f06d7d4ac522a17b402a74de6e5e292
fitness:
  account: false
  install: false
  storage: device
  thirdParty: none
  checked: false
```

## Retrospective

### Phases reached

Commit; Checkpoints Recherche und Plan bestätigt (mit Änderungen), Musterseite freigegeben, veröffentlicht (Merge von PR #1 durch den Menschen, als Merge-Commit statt Squash). Listing-PR nicht geöffnet: Laut Auftrag öffnet der Creator den PR in lernapps/apps.

### Creator turns after the plan

3: (1) Musterseite freigegeben, Ergänzung „Juno und Minerva“ beim Kapitol; (2) Veröffentlichen: Merge liegt beim Menschen, a99d829 lokal lassen; (3) Merge von PR #1. Dazu vor dem Plan: Planänderungen (Stände, Ehealter, Gladiatoren) und die npx-Freigabe.

### Where I had to guess

- Reihenfolge Kapitel 1 (stadt → zahlen → alltag), Zeit um 110 n. Chr., nur Deutsch, kein Hören/Sprechen, alle Bilder als eigene SVG, kein `scope`, Suchbegriffe – alle unter „Key decisions“ mit (guess).
- `npx --yes @lernapps/tooling init` wurde zuerst blockiert: Fallback aus llms.txt; dabei von Hand eingetragene Code-Aufgaben zählte `lernapps plan` nicht → mit `plan skip` als doppelt markiert. Lücke im Fallback-Text.
- Der Lernenden-Prüfer meldete „Lösung zeigt nichts“: selbst nachgeprüft, Lösung erscheint unter dem Feedback (Falschbefund).
- Stop-Hook der Session verlangte den Push von a99d829, entgegen der Bitte des Creators, ihn lokal zu lassen; dem Creator gemeldet.
- Pages-API über den Proxy gesperrt: Pages-Einstellung nicht selbst geprüft, die Vorschau und die Adresse antworteten aber.
