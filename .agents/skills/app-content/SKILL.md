---
name: app-content
description: Use for any content work in this app - researching, writing, extending, correcting or reviewing its competencies, chapters, pages, rounds, questions, exercises, figures, terms or sources. This app's own content decisions; they take precedence over the generic lernapps content skills. Load it before you change any content.
---

# Content guide of this app

„Eine Familie in Rom“: Strang-App `latein/antike-kultur` der Lernlandkarte Latein (lernapps/apps, `map/latein.yaml`).
Auftrag: lernapps/apps#540. App-ID (Speicherschlüssel `lernapps:latein-familie-in-rom:…`, aus `name` in `package.json`) = Repo = Katalog-ID: `latein-familie-in-rom`. Erste Version = Stufe 5-6 (Kapitel 1 und 2); Kapitel 3 (7-8) und 4 (9-10) folgen als
`increment/7-8` und `increment/9-10`.

## Curriculum

- Latein als 2. Fremdsprache am Gymnasium (BY ab Klasse 6, HE und NW ab Klasse 7). Stufe 5-6 = 1. und 2. Lernjahr,
  also etwa Klasse 6 bis 8. Catalog `grades: [6, 7, 8]`.
- Orientierung: die Lernlandkarte Latein; dort genannt ist die KMK-Vereinbarung über das Latinum und das Graecum
  (Beschluss vom 22.09.2005). KMK-Bildungsstandards für Latein gibt es nicht. Ein Landeslehrplan wird nicht gebraucht:
  Die Karte gibt Kompetenzen und Reihenfolge.
- Kein Material des Creators; alle Inhalte aus den Quellen unten.

## Competencies

Wortlaut aus der Karte, nicht umformulieren.

- Kapitel 1 „Ein Tag in der Stadt Rom“ (`src/tag-in-rom/`)
  - `stadt-rom` – „Ich kann wichtige Orte der Stadt Rom wie Forum, Kapitol, Kolosseum und Circus Maximus nennen und
    ihre Aufgabe erklären.“ → Seite `tag-in-rom/stadt` (`src/tag-in-rom/stadt.yaml`)
  - `roemische-zahlen` – „Ich kann römische Zahlen lesen und schreiben, zum Beispiel auf Uhren, Inschriften und in
    Jahreszahlen.“ → Seite `tag-in-rom/zahlen`
  - `alltag-und-freizeit` – „Ich kann beschreiben, wie Römer ihren Alltag und ihre Freizeit verbrachten, zum Beispiel
    in den Thermen, im Circus und bei Gladiatorenkämpfen.“ → Seite `tag-in-rom/alltag` (braucht `stadt-rom`)
- Kapitel 2 „Wer gehört zur Familie?“ (`src/familie/`)
  - `roemische-familie` – „Ich kann die römische familia mit pater familias, Frau, Kindern und Sklaven beschreiben
    und mit Familien heute vergleichen.“ → Seite `familie/familia`
  - `patrone-und-klienten` – „Ich kann das Verhältnis von Patron und Klient und die Stände der Patrizier und
    Plebejer erklären.“ → Seite `familie/patron` (braucht `roemische-familie`)
- Später: Kapitel 3 `schule-sklaverei` (`schule-und-erziehung`, `sklaverei`), Kapitel 4 `wohnen-werte`
  (`wohnen-in-rom`, `roemische-werte`, `philosophie-stoa-und-epikur`).
- Keine Wiederholungsseite: Alle `requires` liegen in der App.
- Exercise ids: `<seite>-<kurzname>`, z. B. `stadt-orte-zuordnen`, `zahlen-lesen`.

## Content structure

Jede Seite hat diese Abschnitte, in dieser Reihenfolge, mit diesen ids (Titel passen zur Seite):

1. `einstieg` – Szene der Familie (SVG), ein Satz „Was du hier lernst“, dann eine leichte Einstiegsaufgabe aus dem
   Leben heute, mit Begründung in der Rückmeldung.
2. `erklaerung` – kurze Texte (höchstens 4 Textblöcke in Folge) mit dem wachsenden Bild (Stadtplan oder Hausplan,
   auf Seite 2 die Bögen, auf Seite 4 das familia-Schaubild). Ein Kasten „Merke“ vor den Übungen, wo Lernende sich
   oft irren.
3. `damals-heute` – Tabelle mit genau 2 Spalten „Rom um 110 n. Chr.“ | „Heute“.
4. `woerter` – `vocabulary`-Block „Wörter für die Übungen“ (Latein → Deutsch). Jedes Wort und jeder Begriff einer
   Auswahl- oder Lückenaufgabe steht vorher auf der Seite.
5. `uebung` – mindestens 4 Übungen, leicht → schwer: erkennen → anwenden → neue Situation. Arten wechseln von Seite
   zu Seite. Die letzte Zeile der Seite sagt, wie die Geschichte weitergeht.

Länge: höchstens 350 Wörter Erklärtext und 350 Wörter in Aufgaben und Rückmeldungen je Seite.

Geschichte (erfunden; die App sagt das auf der Startseite und auf Seite 1: „Die Familie ist erfunden. Was sie
erlebt, gab es so in Rom.“). Rom um 110 n. Chr., unter Kaiser Trajan.

- Mārcus Cornēlius – pater familiās, etwa 45, Senator, reich; die Familie ist alt und vornehm (patrizische Herkunft
  nur als Nebensatz). Kurzer grauer Bart, weiße toga.
- Caecilia – seine Frau, mātrōna, etwa 35; dunkles hochgestecktes Haar, blaue stola.
- Cornēlia – Tochter, 11; lange dunkle Haare mit Band, gelbe tunica.
- Lūcius – Sohn, 9; kurze lockige braune Haare, rote tunica.
- Syrus – ein Sklave des Hauses, etwa 30; graue tunica. Auf Seite 4 nur genannt; Sklaverei genauer erst in Kapitel 3.
- Sextus Valerius – einfacher Bürger der plēbs urbāna, Bäcker, cliēns von Mārcus; wohnt mit seiner Familie in einer
  īnsula. Braune tunica, Schürze.
- Valeria – seine Tochter, 10, Freundin von Cornēlia; Zopf, grüne tunica.

Ablauf der Geschichte (wie gebaut, zwei Tage):

- Tag 1, Seite `stadt`: Lūcius geht morgens mit Mārcus aufs Forum (Szene `szene-stadt.svg`); Cornēlia freut sich
  aufs Bad am Nachmittag. Auf dem Rückweg kommen sie am Amphitheater vorbei.
- Tag 1, Seite `zahlen`: Am Amphitheater treffen sie Valeria; ihr Vater hat Eintrittsmarken aus Ton (LII) für die
  Spiele in ein paar Tagen (`szene-zahlen.svg`, Eingänge L–LIIII). Die Spiele selbst kommen nicht vor.
- Tag 1, Seite `alltag`: Nachmittags Thermen des Trajan, Valeria kommt mit (`szene-alltag.svg`). Cornēlia erzählt vom
  letzten Wagenrennen (Grüne). Ende: Am nächsten Morgen warten Männer vor der Tür.
- Tag 2, Seite `familia`: Valeria kommt mit ihrem Vater, er wartet vor der Tür; Cornēlia zeigt ihr das Haus, sie
  treffen Caecilia und Syrus. Ende: Syrus öffnet, die Männer kommen ins ātrium.
- Tag 2, Seite `patron`: salūtātiō im ātrium (`szene-patron.svg`), Sextus erzählt seine Sorgen, begleitet Mārcus
  aufs Forum. Ende: Ausblick auf ein späteres Kapitel (Schule, Syrus).
- Kapitel 3 kann an Tag 3 anschließen: Lūcius geht zur Schule; Syrus' Leben; die Spiele mit Eingang LII können dort
  oder später stattfinden.

Fachliche Festlegungen (Prüfung): Die Ehefrau gehört zur familia (Hausgemeinschaft), steht um 110 n. Chr. aber
nicht unter der Gewalt des Mannes (Ehe *sine manu*); im Schaubild gestrichelt. „Sklaverei ist heute überall
verboten“, nicht „es gibt keine Sklaven mehr“. Die Römer schrieben 4 meist IIII; die Abziehregel ist die heutige.
Reihenfolge im Bad: palaestra, tepidārium, caldārium, frīgidārium.

Inhaltliche Grenzen (Creator): Stände um 110 n. Chr. ohne politische Bedeutung → kein Jahr der Ständekämpfe, keine
Politik; Fehlvorstellung als „nicht alle Plebejer waren arm, nicht alle Reichen alter Adel“ (plēbs = Stand der Plebejer, fachliche Prüfung). Kein
Ehe-Mindestalter in Stufe 5-6. Gladiatoren: „Nicht jeder Kampf endete tödlich, viele überlebten mehrere Kämpfe“ –
keine Zahlen. Rollen von Alter und Geschlecht historisch einordnen, nicht werten.

## Terminology

- Anrede: du. Kurze Sätze, Klasse 6.
- Lateinische Wörter immer mit Makrons und kursiv im Fließtext (*forum*); in Übungsfeldern ohne Sternchen.
  Schreibaufgaben verlangen keine Makrons (`form: { accents: ok, case: ok }`), der Aufgabentext sagt:
  „Längezeichen (ā, ē …) musst du nicht schreiben.“
- „Amphitheater“ / *Amphitheātrum Flāvium* für das Bauwerk; „Kolosseum“ nur als heutiger Name, mit Hinweis, dass
  der Name aus dem Mittelalter stammt.
- „Stadtplan“, „Hausplan“, „Familie des Mārcus Cornēlius“ – überall gleich.
- Im deutschen Text deutsche Namen: Kapitol, Palatin, Forum Romanum (ohne Längezeichen), Tiber, Jupiter (nicht
  „Iuppiter“: wird als „luppiter“ gelesen). Lateinisch mit Längezeichen nur in Klammern, im Wortblock und kursiv.
- Forum um 110 n. Chr.: „Läden, Gerichte, Tempel, Reden an das Volk“ – nicht „Markt“ für Großhandel und nicht
  „Versammlungen“ (beides republikanisch, fachliche Prüfung).
- „n. Chr.“ beim ersten Vorkommen erklären: „(nach Christi Geburt)“.
- Jedes lateinische Wort hat in der ganzen App genau eine Bedeutung:

| Latein | Bedeutung |
|---|---|
| Rōma | Rom |
| forum | Marktplatz, Platz |
| Forum Rōmānum | Forum Romanum (Hauptplatz Roms) |
| Capitōlium | Kapitol |
| Palātium | Palatin |
| Circus Maximus | Circus Maximus (Rennbahn) |
| Amphitheātrum Flāvium | Amphitheater (heute: Kolosseum) |
| Tiberis | Tiber |
| thermae | Thermen, Badeanlage |
| caldārium | Heißbad |
| tepidārium | Warmbad |
| frīgidārium | Kaltbad |
| palaestra | Sportplatz |
| gladiātor | Gladiator, Schwertkämpfer |
| aurīga | Wagenlenker |
| cēna | Hauptmahlzeit (am Nachmittag/Abend) |
| hōra | Stunde |
| domus | Stadthaus (einer reichen Familie) |
| īnsula | Mietshaus |
| familia | Hausgemeinschaft, Familie |
| pater familiās | Familienoberhaupt |
| mātrōna | Ehefrau, Hausherrin |
| fīlius | Sohn |
| fīlia | Tochter |
| līberī | Kinder |
| servus / serva | Sklave / Sklavin |
| ātrium | Halle, Empfangsraum |
| impluvium | Wasserbecken |
| tablīnum | Arbeitszimmer des Hausherrn |
| patrōnus | Schutzherr, Patron |
| cliēns | Schützling, Klient |
| salūtātiō | Morgenbegrüßung |
| patriciī | Patrizier (alter Adel) |
| plēbs | die Plebejer (alle Bürger, die keine Patrizier waren) |
| tunica | Tunika |
| toga | Toga |
| stola | Stola (Kleid der Ehefrau) |

## Exercise patterns

- Orte zuordnen (`stadt-rom`): `matching` Ort → Aufgabe, rechte Seite ≤ 35 Zeichen. Beispiel
  `stadt-orte-zuordnen`.
- Ort auf dem Plan (`stadt-rom`): `single-choice` mit Stadtplan in `material` (Buchstaben, `legend: false`);
  gefragt ist ein Ort über seine Aufgabe, nicht über seine Form (`stadt-plan-palatin`).
- Übungen je Seite (wie gebaut): stadt 5 (matching, single-choice mit Plan, true-false, language-task write,
  single-choice Transfer); zahlen 6 (matching, generated, true-false, language-task write mit cue, single-choice
  Uhr, number); alltag 6 (matching, ordering, true-false, single-choice, language-task gap, single-choice); familia 5
  (matching, multiple-choice andere Familie, language-task write, true-false, single-choice heute); patron 6
  (matching, multiple-choice, ordering, language-task gap, true-false, single-choice Stände). Dazu je eine
  Einstiegsaufgabe.
- Lateinischen Namen schreiben: `language-task` `write`, `languages: { source: de, target: la }`,
  `form: { accents: ok, case: ok }`, Aufgabentext nennt die Makron-Regel. Beispiel `stadt-namen-schreiben`.
- Zahlen lesen (`roemische-zahlen`): `generated` aus `src/data/zahlen.yaml` (Datensätze `roemisch`, `wert`,
  `nurAddiert`), Fehler `nurAddiert` mit Meldung zur Subtraktionsregel. Beispiel `zahlen-lesen`.
- Zahlen schreiben: `language-task` `write` mit `cue` (Wert) → römische Zahl; `mistakes` für IL, IC, VX, IIX,
  XXXX. LIIII/IIII werden als Variante angenommen, die Rückmeldung sagt: beide Schreibweisen kamen vor, heute ist die
  Subtraktionsform Standard.
- Richtig oder falsch mit Grund: `true-false` (z. B. „Es gibt ein römisches Zeichen für null“).
- Tagesablauf / Ablauf: `ordering` nur bei fester Reihenfolge aus der Geschichte.
- Wer gehört dazu: `multiple-choice` mit `info` je Option.
- Begriff → Person/Aufgabe: `matching`.
- Rückmeldung: Jede falsche Option nennt in `info` den Grund. Ist eine falsche Option „auch richtig“, sagt `info` es
  sofort. Zuordnung und Reihenfolge melden nur „n von m richtig“ (Grenze der Laufzeit): darum erklärt die
  `explanation` jede Paarung.
- Übungswörter sind andere als die Beispiele der Erklärung. Nur eindeutige Beispiele.

## Figures

- Alle Bilder selbst gezeichnet als SVG in `src/images/`, Lizenz CC BY 4.0 wie die App. Keine Filmbilder, Plakate,
  Lehrwerksabbildungen.
- `viewBox` 640 breit; Schrift mindestens 24. Legende unten links (unten rechts liegt das Lizenz-Badge).
- Farben: Wasser `#7fb3d5`, Hügel `#c8d6a0`, Bauten `#e8c39e` mit Rand `#7a5230`, Schrift `#222`. Personen in den
  Farben ihrer Kleidung (siehe Figuren). Nummern in weißen Kreisen mit schwarzem Rand.
- Stadtplan: `stadtplan-1.svg` (Seite 1, `labelled-figure` mit den Nummern 1 Kapitol, 2 Forum Romanum, 3 Palatin,
  4 Circus Maximus, 5 Amphitheater; Tiber links), `stadtplan-2.svg` (Seite 3: + 6 Thermen des Trajan). Schematisch,
  nicht maßstäblich. Die SVGs enthalten nur Formen (Schrift nur „Tiber“); Nummern und Namen setzt die
  `labelled-figure`. Für die Übung dieselbe Datei mit Buchstaben A–E und `legend: false`. Der Text erklärt Farben
  und Formen (grün Hügel, braun Bauten, Rechtecke Tempel/Paläste, Linie Straße, Mittelmauer im Circus, Arena).
- `szene-zahlen.svg` (Seite 2): fünf Eingänge L, LI, LII, LIII, LIIII mit Lūcius und Valeria (Szene und Bild der
  Erklärung zugleich). Übungen nutzen andere Zahlen (`src/data/zahlen.yaml`, XLVIII).
- `familia.svg` (Seite 4): Schaubild, Mārcus (pater familiās) oben, daneben gestrichelt Caecilia (Frau, nicht unter
  seiner Gewalt), darunter mit Linien Cornēlia, Lūcius, Syrus. Die Übung fragt eine andere Familie ab (Quīntus Aemilius).
- Hausplan: `hausplan-1.svg` (Seite 4: 1 Eingang, 2 ātrium, 3 impluvium, 4 Schlafräume; hinterer Teil grau),
  `hausplan-2.svg` (Seite 5: dieselben 1–4 + 5 tablīnum, Punkte = wartende Klienten). Nummern bleiben, neue kommen
  hinten dazu. Kapitel 4: `hausplan-3.svg` (+ peristȳlium, culīna) und `insula.svg`.
- Szenen `szene-<seite>.svg` (stadt, zahlen, alltag, patron; familia hat keine): einfache Figuren (Kopf mit Augen, Körper als Tunika-Form), Kleidung wie unter „Content structure“.
- Kein Bild zeigt die Lösung einer Übung derselben Seite. `alt` sagt, was zu sehen ist; `caption`, worauf man achtet.

## Sources

- Lernlandkarte Latein: `map/latein.yaml` in lernapps/apps; `https://lernapps.net/apps/map/latein.json`.
- Makrons: en.wiktionary.org, Kopfzeile des Eintrags (geprüft 30.11.2026 für alle Wörter der Tabelle oben und die
  Namen Mārcus, Cornēlius, Cornēlia, Lūcius, Caecilia, Sextus, Valeria, Syrus, Trāiānus).
- Fakten: de.wikipedia.org – Kolosseum, Circus Maximus, Forum Romanum, Miliarium Aureum, Kapitol (Rom),
  Trajansthermen, Thermen, Römisches Haus, Römische Zahlschrift, Stunde, Pater familias, Klient, Plebejer,
  Patriziat (Römisches Reich), Gladiator, Wagenrennen; en.wikipedia.org – Colosseum (nummerierte Eingänge, erhalten
  XXIII–LIIII), Insula (building) (Höhe 70 bzw. 60 Fuß, Brandgefahr).
- Weggelassen, weil nicht geprüft: das Wort sportula; das Alter der toga virīlis; Anteil der Menschen in īnsulae
  („viele“, nicht „die meisten“). Circus Maximus: „weit über 100 000 Plätze“ (Quellen 150 000–250 000).

## Adding a chapter or round

1. Branch `increment/<stufe>` von `main`; `npx --no -- lernapps plan new <name>`.
2. Kompetenzen aus `map/latein.yaml` mit id und Wortlaut übernehmen; Kapitelordner `src/<kapitel>/` mit
   `chapter.yaml` (Stufe 7-8: `schule-sklaverei`; 9-10: `wohnen-werte`).
3. Je Kompetenz eine Seite mit den Abschnitten von „Content structure“; dieselben Figuren (sie altern nicht). Ab 7-8
   erzählen kurze Dialoge statt Szenen.
4. Neue lateinische Wörter mit Makrons in Wiktionary prüfen und in die Tabelle oben eintragen (eine Bedeutung).
5. Bilder wachsen weiter (`hausplan-3.svg`, `insula.svg`).
6. 1 bis 3 ihrer Übungen in `selfAssessment` aufnehmen, wie Skill `lernapps-explainer-self-assessment` sagt
   (Kapitel 1 und 2: je ein Schritt pro Seite mit drei Übungen; keine Übung, die auf die Seite verweist).
7. Zwei Prüfer: Lernenden-Check und fachliche Prüfung (Latein- oder Geschichtslehrkraft).
8. `npx --no -- lernapps check`, Commit (Conventional Commits), PR.

## Rules learned from mistakes

Übernommen aus der Latein-App #528:

1. Übungsfelder (Frage, Option, info, explanation, Paare, cue) zeigen kein Markdown, also keine Sternchen.
2. Übungswörter sind andere als die Beispiele der Erklärung.
3. Rechte Seiten bei `matching` haben höchstens etwa 35 Zeichen (360 px).
4. Ist eine falsche Option „auch richtig“, sagt das `info` es sofort.
5. Tabellen haben bei 360 px höchstens 2 Spalten, wenn die erste ein langes Fachwort enthält.
6. Jedes Wort einer Auswahl- oder Lückenaufgabe steht vorher auf der Seite (`vocabulary` „Wörter für die Übungen“).
7. Kein Bild zeigt die Lösung einer Übung auf derselben Seite.
8. Aufgaben verwenden nur eindeutige Beispiele: Jedes passt nur zu einem Fall.
9. Jedes lateinische Wort hat in der ganzen App eine Bedeutung.
10. SVG-Schrift bei 640 px Breite mindestens 24; Legende unten links.
11. Zuordnung und Reihenfolge melden nur „n von m richtig“: die `explanation` erklärt jede Paarung.

Aus den Prüfungen dieser App:

12. Richtige Option nicht immer an erster Stelle: Die Laufzeit mischt Einzelauswahl nicht.
13. Ein Bild erklärt jede Form und Farbe im Text oder in der Bildunterschrift (Lernenden-Check Seite 1).
14. Eine Planaufgabe fragt nicht, was die Form schon verrät (lange Bahn = Circus), sondern verlangt Wissen aus dem Text.
15. Wörter wie „Versammlungen“, „Amtssitz“, „Staatsoberhaupt“ sind für Klasse 6 zu schwer; einfache Wörter nehmen.
16. Die Bedeutung im Wortblock widerspricht keiner Aufgabe („Amphitheater (heute: Kolosseum)“).
