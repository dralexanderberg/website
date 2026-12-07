# Website alexanderberg.ch – Anleitung zur Pflege

Diese Website wird von GitHub Pages aus den Dateien in diesem Repository erzeugt. Fast alles, was sich ändert, steht in einfachen Textdateien im Ordner **`_data/`**. Nach jeder Änderung baut GitHub die Seite selbst neu; nach **etwa ein bis zwei Minuten** ist sie online sichtbar.

## Wo steht was?

| Datei | Inhalt | erscheint auf |
|---|---|---|
| `_data/diary.yml` | Work Diary (In progress – Under review / in press – Recently published) | Startseite, Work Diary |
| `_data/publications.yml` | alle Publikationen, jede nur einmal; auch Rezensionen der Bücher | Publications, Work Diary, Conferences |
| `_data/talks.yml` | Vorträge | Talks |
| `_data/conferences.yml` | Tagungen: in Vorbereitung, die Reihe „Wittgenstein & Hegel“, weitere Tagungen und Workshops | Conferences |
| `_data/research.yml` | Texte der Forschungsseite (zwei Forschungsfelder, Habilitation) und die dort gezeigte Auswahl | Research |
| `_data/motto.yml` | Motto (Hegel, Wittgenstein und Schlegel) | Startseite |
| `_data/selected_texts.yml` | ausgewählte Texte zum Herunterladen (solange leer, ist die Rubrik unsichtbar) | Startseite, Publications |
| `_data/cv.yml` | Lebenslauf: Stationen, Abschlüsse, Forschungsaufenthalte, Lehre, Förderung, Gremien, Vermittlung, Sprachen (siehe Abschnitt 8) | CV |
| `_data/memberships.yml` | Mitgliedschaften | CV |
| `images/portrait.jpg` | Porträtfoto | Startseite |
| `files/conferences/` | PDFs der Tagungen | Conferences |
| `images/posters/` | Vorschaubilder der Tagungsplakate | Conferences |
| `texts/` | PDFs der „Selected texts“ | Startseite, Publications |
| `_tools/texts/` | Quellen und Satzprogramm der drei vorhandenen PDFs in `texts/` (siehe Abschnitt 4); erscheint nicht auf der Website | – |
| `berg-publications.bib` | BibTeX-Datei aller Publikationen, wird automatisch aus `publications.yml` erzeugt (siehe Abschnitt 7) | Publications (Download) |
| `_data/i18n.yml` | Menü, Überschriften und kurze Hinweise auf Englisch und Deutsch (siehe Abschnitt 9) | alle Seiten |
| `_data/prose.yml` | längere Texte in beiden Sprachen: Vorstellung auf der Startseite, Einführung zur Tagungsreihe, Impressum, Datenschutz | Startseite, Conferences, Contact |
| `de/` | die deutschen Seiten (nur Kopf mit Titel und Beschreibung; der Inhalt kommt aus denselben Daten wie die englischen); bis zur Abgabe der Habilitation ausgeschaltet (Abschnitt 9) | alexanderberg.ch/de/ |

Am Anfang jeder Datei in `_data/` steht eine **Vorlage** für einen neuen Eintrag (die Zeilen mit `#` sind Kommentare und erscheinen nicht auf der Seite).

**Deutsche Fassung:** Die Website gibt es auch auf Deutsch, unter alexanderberg.ch/de/; sie ist fertig, aber bis zur Abgabe der Habilitation ausgeschaltet. Für die deutschen Seiten bekommt ein Text ein zweites Feld mit `_de` am Ende, z. B. `note_de:` neben `note:`. Fehlt es, erscheint dort der englische Text; man muss also nichts doppelt schreiben. Einzelheiten in Abschnitt 9.

## So bearbeitet man eine Datei (am Rechner und auf dem iPhone)

1. Auf **github.com** anmelden und das Repository **dralexanderberg/website** öffnen.
2. Den Ordner (z. B. `_data`) und dann die Datei (z. B. `diary.yml`) antippen.
3. Oben rechts auf das **Stift-Symbol** („Edit this file“) tippen. Auf dem iPhone ist es in Safari ebenfalls sichtbar; falls nicht, unten im Menü „Desktop-Website anfordern“ wählen.
4. Den Text ändern.
5. Oben rechts auf **„Commit changes…“** und im Fenster noch einmal auf **„Commit changes“** tippen.
6. Ein bis zwei Minuten warten, dann alexanderberg.ch neu laden.

**Drei Regeln für diese Dateien (YAML):**

- **Einrückung mit Leerzeichen**, nie mit Tabulator. Ein neuer Eintrag beginnt mit `- ` am Zeilenanfang; die Zeilen darunter sind mit zwei Leerzeichen eingerückt – genau wie bei den vorhandenen Einträgen.
- Enthält ein Text einen **Doppelpunkt mit Leerzeichen** (`: `) oder beginnt er mit einem Anführungszeichen, den ganzen Text in gerade Anführungszeichen setzen: `title: "Hegel: Eine Einführung"`.
- Am einfachsten ist es immer, einen **vorhandenen Eintrag zu kopieren** und abzuändern.

**Wenn etwas schiefgeht:** Im Repository oben auf **„Actions“** tippen. Ein rotes Kreuz zeigt, dass der letzte Bau fehlgeschlagen ist (meist ein Einrückungsfehler). Die alte Fassung der Seite bleibt online, bis der Fehler behoben ist. Über die Datei → „History“ sieht man jede frühere Fassung und kann sie zurückholen.

## 1. Einen Eintrag im Work Diary eine Stufe weiterschieben

Datei `_data/diary.yml` öffnen und beim betreffenden Eintrag zwei Zeilen ändern:

```yaml
- stage: review          # vorher: progress
  date: 2026-12-01       # Datum der Änderung, Form Jahr-Monat-Tag
```

Die Stufen heißen:

- `stage: progress` → „In progress“
- `stage: review` → „Under review / in press“
- `stage: published` → „Recently published“ (als `date` dann das Erscheinungsdatum)

Bei Bedarf auch die Zeile `status:` anpassen (z. B. `status: accepted, awaiting publication`) oder löschen, ebenso `status_de:` (z. B. `status_de: angenommen, im Erscheinen`).

Unter „Recently published“ zeigt die Startseite immer die **drei neuesten** Einträge; ältere wandern von selbst ins Archiv auf der Seite „Work Diary“. Die Zahl drei lässt sich in `_config.yml` bei `diary_recent_count` ändern.

**Neuer Eintrag:** die Vorlage am Dateianfang kopieren, unter die passende Überschrift setzen, das `# ` am Zeilenanfang entfernen und ausfüllen. Ist die Arbeit schon in `publications.yml` eingetragen, genügt `pub: kennung` statt `title:`; Titel und Link kommen dann von dort. Ebenso bei einer Tagung aus `conferences.yml`: `conf: kennung` (so beim Eintrag der geplanten Tagung).

**Erscheint eine Arbeit:** in `publications.yml` beim Eintrag die Zeile `status: forthcoming` löschen, Datum, Seitenzahlen und Link (`url:`) ergänzen.

## 2. Einen neuen Vortrag eintragen

Datei `_data/talks.yml` öffnen. Direkt unter dem Kommentarblock (also **ganz oben**, da die neuesten zuerst stehen) einfügen:

```yaml
- title: Titel des Vortrags
  venue: Name der Tagung, Universität – Nov. 2026
  year: 2026
```

Optional: `url:` (Link zur Veranstaltung), `video:` (Link zur Aufzeichnung, z. B. YouTube; nur verlinkt, nie eingebettet) und `note:` (ein Satz zum Inhalt, erscheint unter dem Eintrag; Beispiel beim Live Talk des Burgtheaters 2021).

## 3. Eine neue Publikation eintragen

Datei `_data/publications.yml` öffnen. Den neuen Eintrag **oben in der passenden Gruppe** einfügen (Monographs, Edited volumes, Articles, Translations), z. B.:

```yaml
- id: kant-und-wittgenstein
  type: article
  title: Titel des Aufsatzes
  in: Titel des Bandes oder der Zeitschrift
  in_editors: Vorname Name & Vorname Name (eds.)
  publisher: Verlag, Ort
  date: 2027
  pages: 11–35
  url: https://doi.org/10.xxxx/xxxxx
```

- `id`: eine kurze, eindeutige Kennung in Kleinbuchstaben ohne Leerzeichen.
- `type`: `monograph`, `edited`, `article` oder `translation`.
- Noch nicht erschienen? Angenommen: Zeile `status: forthcoming` hinzufügen. Eingereicht, aber noch in der Begutachtung: `status: submitted`; der Eintrag erscheint dann mit „submitted“, zählt im Lebenslauf nicht mit und fehlt in der BibTeX-Datei. Nach der Zusage auf `forthcoming` ändern (und im Work Diary den Status anpassen).
- Abstract: Zeile `abstract: |-` und darunter den Text, eingerückt (Absätze durch eine Leerzeile trennen, Werktitel mit `*…*` kursiv); optional `keywords:` mit Schlagwörtern, durch Semikolon getrennt. Das Abstract erscheint eingeklappt unter dem Eintrag auf „Publications“, auf der Forschungsseite und im Work Diary (Beispiel beim Goethe-Kapitel).
- Links nur auf Verlagsseite oder DOI, nicht auf Amazon.
- Rezension eines Buches: beim Buch unter `reviews:` einen Eintrag ergänzen (Beispiele bei „Wittgensteins Hegel“ und „Wittgenstein and Hegel“): `by:` Rezensent (Universität), `source:` Zeitschrift, Jahr, Seiten, optional `url:` (Link zur Rezension) und `quote:` (ein kurzes Zitat). Ist das Zitat nicht englisch, `lang: de` oder `lang: fr` und `translation:` mit der englischen Übersetzung dazuschreiben. Die Rezensionen erscheinen unter „Reviews and endorsements“ auf der Publications-Seite, für jedes Buch in einem eigenen Kasten mit Cover, Titel und Verlag; beim Buch steht ein Link dorthin. Die PDFs der Rezensionen selbst nicht hochladen: Die Rechte liegen bei den Verlagen.
- Geht eine Rezension eines Sammelbandes eigens auf Dein Kapitel ein: beim Kapitel unter `discussed:` die Stelle eintragen (gleiche Felder wie bei `reviews:`, Beispiel bei „Identity in Difference“). Sie erscheint bei den Rezensionen des Bandes.
- Blurbs eines Buches: beim Buch unter `endorsements:` mit `by:` und `quote:` (Beispiel bei „Wittgenstein and Classical German Philosophy“). Stammen sie nicht vom Buchrücken, sondern z. B. von der Verlagsseite, zusätzlich `endorsements_source:` mit `label:` und `url:`; die Überschrift lautet dann „Endorsements, as on the …“ statt „From the back cover“. Nur Fassungen übernehmen, die öffentlich erschienen sind (Buchrücken oder Verlagsseite), keine Entwürfe aus der Korrespondenz.
- Für die BibTeX-Datei sind außerdem `isbn:`, `doi:` und bei Zeitschriftenaufsätzen `journal:`, `volume:`, `issue:` nützlich (siehe Abschnitt 7).

## 4. Einen Text mit PDF unter „Selected texts“ ergänzen

1. Das PDF hochladen: im Repository den Ordner **`texts`** öffnen → **„Add file“** → **„Upload files“** → PDF auswählen → **„Commit changes“**. Dateinamen ohne Leerzeichen und Umlaute, z. B. `berg-2019-identity-in-difference.pdf`.
2. Datei `_data/selected_texts.yml` öffnen und nach der Vorlage einen Eintrag anlegen:

```yaml
- pub: identity-in-difference
  file: /texts/berg-2019-identity-in-difference.pdf
  version: accepted manuscript
  cite: "Alexander Berg, Identity in Difference – Wittgenstein’s Hegel, in: Wittgenstein and Hegel – Reevaluation of Difference, ed. Jakub Mácha & Alexander Berg (De Gruyter 2019), 349–364."
  open_access: https://…
```

- `pub`: die Kennung (`id`) aus `publications.yml`.
- `version`: `preprint`, `accepted manuscript`, `author’s corrected version` oder `publisher's version` – bitte die Bedingungen des Verlags beachten.
- `open_access` nur, wenn es eine frei zugängliche Fassung beim Verlag gibt; sonst die Zeile weglassen.

Die Texte erscheinen oben auf der Seite **Publications** unter „Selected texts to read“ (mit eigenem Reiter), die ersten drei auch auf der Startseite. Einen eigenen Menüpunkt gibt es dafür nicht mehr; die frühere Adresse alexanderberg.ch/texts/ leitet auf die Publications-Seite weiter.

**Die drei vorhandenen PDFs korrigieren oder neu erzeugen.** Die PDFs von *Identity in Difference*, *Wittgenstein und die Begriffe des Psychischen bei Hegel* und *Wittgenstein’s photo album* werden nicht von Hand bearbeitet, sondern aus Quellen im Ordner `_tools/texts/` gesetzt (der Ordner erscheint nicht auf der Website):

- `src/*.html` – der Text jedes Aufsatzes mit Hinweiskasten, Seitenzahlen der Druckfassung `[NNN]` und den Anmerkungen als Liste am Ende. Korrekturen am Text gehören hierher.
- `build.sh` – setzt daraus die PDFs in `texts/` mit dem Satzprogramm Typst. Dabei wird jede Anmerkung zur Fußnote auf der Seite ihres Verweises; eine lange Fußnote läuft oben auf der nächsten Seite weiter. Ein Prüfprogramm (`fncheck.py`) kontrolliert danach jede Fußnote und bricht mit einer Fehlermeldung ab, wenn eine Note später beginnt als ihr Verweis oder Text fehlt.
- `html2typ.py` – die Umwandlung; `fonts/` – die Schriften (P052, für griechische Wörter FreeSerif) mit ihren Lizenzen.

Das Neuerzeugen geschieht am Rechner (oder durch Claude in einer neuen Sitzung): `pip install -r _tools/texts/requirements.txt`, dann `sh _tools/texts/build.sh` im Hauptordner des Repositorys; die neuen PDFs danach wie üblich committen. Mit `sh _tools/texts/build.sh /anderer/ordner` lassen sie sich zuerst an anderer Stelle ansehen.

## 5. Das Porträt austauschen

1. Ordner **`images`** öffnen → **„Add file“** → **„Upload files“**.
2. Das neue Foto hochladen; es muss genau **`portrait.jpg`** heißen (die alte Datei wird ersetzt). Am besten ein Foto mit mindestens 800 Pixel Breite und unter 1 MB.
3. Datei **`_config.yml`** öffnen und die Zeile `portrait_crops: true` in `portrait_crops: false` ändern → „Commit changes“.

4. In derselben Datei bei `portrait_credit:` den Namen der Fotografin oder des Fotografen eintragen (erscheint klein als „Photo: …“ unter dem Porträt; leer lassen, wenn kein Credit nötig ist). Derzeit: Iveta Ryšavá.

Die Seite schneidet das Foto dann selbst hochkant zu (Gesicht etwa in der Mitte, etwas oberhalb). Die Dateien `portrait-400.jpg`, `portrait-600.jpg` und `portrait-800.jpg` sind fertig zugeschnittene, kleinere Fassungen des jetzigen Fotos; sie werden mit `portrait_crops: false` nicht mehr benutzt und können bleiben.

## 6. Tagungen, Forschungsseite und Motto

- **Geplante Tagung konkretisieren:** In `_data/conferences.yml` unter `in_preparation:` beim Eintrag den Titel ändern und die Zeilen `dates:`, `place:` und `with:` ergänzen (Vorlage am Dateianfang). Die Tagung steht nur dort: Die Seite Conferences, das Work Diary (Eintrag mit `conf: literary-form-conference`) und die Forschungsseite (über `field: literary-form`) übernehmen die Angaben von selbst. Nach der Tagung den Eintrag samt `id:` unter `further:` verschieben und im Work Diary den Eintrag auf `stage: published` setzen.
- **Weitere Tagung oder Workshop eintragen:** in `_data/conferences.yml` unter `further:` ganz oben, nach der Vorlage am Dateianfang.
- **Forschungsseite:** Texte und Auswahl stehen in `_data/research.yml`. Eine Publikation erscheint dort, wenn ihre Kennung (`id` aus `publications.yml`) in der Liste `publications:` steht. Ein Vortrag erscheint, wenn er in `talks.yml` eine Zeile `id:` hat und diese Kennung unter `talks:` steht.
- **Plakat einer Tagung der Reihe:** Vorschaubild (480 Pixel breit) in den Ordner `images/posters/`, das PDF in `files/conferences/`. In `_data/conferences.yml` beim Eintrag `poster:` mit dem Pfad des Bildes ergänzen, unter `files:` das PDF mit `label: Poster` und, wenn jemand anderes das Plakat gestaltet hat, unter `poster_by:` deren oder dessen Namen (erscheint unter dem Plakat); `poster_photo:` nennt bei Bedarf die Fotografin oder den Fotografen. Das geht auch bei einem Eintrag unter `further:`.
- **Buchcover:** Bild (440 Pixel breit) in den Ordner `images/covers/`, dann in `_data/publications.yml` beim Buch `cover:` mit dem Pfad und `cover_height:` mit der Höhe des Bildes in Pixeln ergänzen; `cover_credit:` nennt bei Bedarf, wer das Coverbild gemacht hat, oder einen vorgeschriebenen Bildnachweis (so bei *Wittgensteins Hegel* der Vermerk für Wittgensteins Manuskript Ms 131, S. 154, um den Trinity College Cambridge bei der Erlaubnis gebeten hat); er erscheint neben dem Cover und im Kasten bei den Reviews. Das Cover erscheint rechts neben dem Eintrag auf Publications, Research und Conferences (auf breiten Bildschirmen am rechten Rand neben der Liste); bei einem Kapitel ist es das Cover des Sammelbandes.
- **PDFs von Tagungen:** vor dem Hochladen prüfen, dass keine privaten Kontaktdaten darin stehen (E-Mail-Adressen, Telefonnummern, Anschriften). Im Abstract-Heft von Zagreb 2024 sind die E-Mail-Adressen deshalb entfernt.
- **ORCID-iD, PhilPeople und Google Scholar:** stehen in `_config.yml` bei `orcid:`, `philpeople:` (der Profilname aus philpeople.org/profiles/…) und `google_scholar:` (die Kennung nach „user=“ in der Profiladresse) und erscheinen auf der Contact-Seite, ORCID mit dem grünen iD-Symbol. Wird eine Zeile geleert, verschwindet der jeweilige Link.
- **Motto:** in `_data/motto.yml`, drei Zitate (Hegel, Wittgenstein, Schlegel). Auf breiten Bildschirmen stehen die ersten beiden nebeneinander und das dritte mittig darunter, auf dem Handy alle untereinander. Um weniger Zitate zu zeigen, einen Eintrag löschen (von „- text“ bis vor das nächste „- text“); ohne Einträge verschwindet das Motto.

## 7. Bibliographie-Datei (BibTeX)

Die Datei **`berg-publications.bib`** (online unter alexanderberg.ch/berg-publications.bib, verlinkt oben auf der Seite „Publications“) entsteht bei jedem Bau **automatisch aus `_data/publications.yml`**. Sie wird nie von Hand bearbeitet: Wer eine Publikation in der yml einträgt oder ändert, hat sie auch in der BibTeX-Datei. Geplante und eingereichte Titel (`status: planned`, `status: submitted`) und die Online-Edition fehlen darin, Titel mit `status: forthcoming` sind als solche markiert.

Diese Felder nutzt vor allem die BibTeX-Datei:

- `isbn:` – auf der Website nur bei Büchern ohne DOI sichtbar, in der BibTeX-Datei immer (bei Kapiteln die ISBN des Bandes).
- `doi:` – nur nötig, wenn `url:` nicht auf doi.org zeigt (z. B. beim Anthem-Kapitel, das auf die Verlagsseite verlinkt).
- `journal:`, `volume:`, `issue:` – bei Aufsätzen in Zeitschriften; dann erscheint der Eintrag in der BibTeX-Datei als Zeitschriftenaufsatz statt als Beitrag in einem Sammelband.
- `url_label:` – eigener Text für den Link, z. B. `Preview (PDF)` bei den Leseproben von Bautz. Solche Links kommen nicht in die BibTeX-Datei.

**Import in andere Dienste:**

- **Zotero:** Datei herunterladen, dann in Zotero „Datei → Importieren…“.
- **ORCID:** im Bereich „Works“ auf „+ Add“: Werke mit DOI am besten über „Add DOI“ (dann kommen die Daten direkt von Crossref), den Rest über „Import BibTeX“. ORCID zeigt vorher eine Liste, aus der man auswählt (forthcoming-Titel besser erst nach Erscheinen). Die Übersetzungen besser von Hand als „Translation“ anlegen.
- **PhilPapers:** zuerst unter „My works“ prüfen, was PhilPapers schon über den Namen zugeordnet hat, und Fremdes mit „not mine“ markieren; dann „Submit material → Upload a bibliography“ und die Datei hochladen. Vorhandene Einträge werden zugeordnet, nur fehlende neu angelegt.

## 8. Lebenslauf (CV)

Die Seite **CV** (alexanderberg.ch/cv/) entsteht aus **`_data/cv.yml`**; sie ersetzt die frühere Seite „About“ (alte Links auf /about/ führen automatisch zur CV-Seite).

**Derzeit ausgeschaltet** (seit November 2026, bis zur Einreichung der Habilitation): In `cv/index.html` und in der deutschen Fassung `de/lebenslauf/index.html` steht oben die Zeile `published: false`. Solange sie dort steht, wird die Seite nicht erzeugt, fehlt im Menü und in der Sitemap, alexanderberg.ch/cv/ zeigt „Seite nicht gefunden“, und /about/ führt zur Startseite. **Zum Einschalten** die Zeile `published: false` in beiden Dateien löschen und speichern; nach ein bis zwei Minuten sind die Seiten und die Menüpunkte „CV“ und „Lebenslauf“ wieder da. Danach in der Google Search Console unter „URL-Prüfung“ für `https://alexanderberg.ch/cv/` und `https://alexanderberg.ch/de/lebenslauf/` „Indexierung beantragen“ (und einen etwaigen Entfernungsantrag unter „Entfernen“ abbrechen). Die Daten in `_data/cv.yml` bleiben unverändert erhalten und können weiter gepflegt werden; sie stehen allerdings, wie das ganze Repository, öffentlich auf GitHub. Die Zahlen unter „Publications and talks“ zählt die Seite selbst aus `publications.yml` und `talks.yml`, die Mitgliedschaften kommen aus `memberships.yml`.

**Bis zur Abgabe der Habilitation** erscheint sie überall als Projekt und ohne Universität, weil die Fakultät noch kein Verfahren eröffnet hat: im Lebenslauf und auf der Forschungsseite „Habilitation project“ („Habilitationsprojekt“), im Work Diary „Habilitation thesis“ („Habilitationsschrift“), auf der Startseite „I am completing my habilitation thesis“ („Zurzeit schließe ich meine Habilitationsschrift ab“). Auch die strukturierten Daten für Suchmaschinen (`_includes/person-jsonld.html`) nennen keine heutige Zugehörigkeit, nur die Universitäten der Abschlüsse (TU Dresden, Karls-Universität). **Nach der Abgabe:**

1. `_data/cv.yml`, erster Eintrag unter `education`: `years: "2027"` (das Jahr der Abgabe; die Zeile `years_de: laufend` löschen), `title: Habilitation thesis submitted to the Faculty of Arts and Social Sciences, University of Zurich` und `title_de: Habilitationsschrift eingereicht bei der Philosophischen Fakultät der Universität Zürich`; die Vorlage steht als Kommentar darüber.
2. `_data/research.yml`, unter `habilitation:`: `note: Habilitation thesis, submitted to the Faculty of Arts and Social Sciences, University of Zurich (2027)` und `note_de: Habilitationsschrift, eingereicht bei der Philosophischen Fakultät der Universität Zürich (2027)`.
3. `_data/diary.yml`, Eintrag der Habilitation: `stage: review`, `date:` auf das Datum der Abgabe, `note:` etwa „Submitted to the Faculty of Arts and Social Sciences, University of Zurich.“ und `note_de:` etwa „Eingereicht bei der Philosophischen Fakultät der Universität Zürich.“
4. `_data/prose.yml`, unter `home_intro:`: im englischen Text „I am completing my habilitation thesis.“ ersetzen, etwa durch „In 2027 I submitted my habilitation thesis to the University of Zurich.“, im deutschen „Zurzeit schließe ich meine Habilitationsschrift ab.“ etwa durch „2027 habe ich meine Habilitationsschrift an der Universität Zürich eingereicht.“
5. Den Lebenslauf einschalten (siehe oben).
6. Die deutsche Fassung einschalten: in `_config.yml` unter `exclude:` die Zeile `- de/` löschen (Abschnitt 9). Der deutsche Lebenslauf erscheint nur, wenn beides geschehen ist.

- **Neuer Eintrag:** in der passenden Liste (`positions`, `education`, `research_stays`, `teaching`, `grants`, `service`, `outreach`) **ganz oben**, nach der Vorlage am Dateianfang. Die Postdoc-Stipendien (Lynen, DAAD) stehen unter `positions` (mit Gastinstitution und Betreuer), damit die Laufbahn lückenlos erscheint; der Satz `grants_note:` verweist unter „Grants and scholarships“ darauf. Unter `grants` steht eine **Auswahl**: kompetitive Förderungen mit bekanntem Namen (VG Wort, DAAD, Graduiertenakademie/Exzellenzinitiative), ohne Beträge; mehrere Förderungen desselben Gebers in einem Eintrag. Kleinere Förderungen (Mobilitäts- und Reisestipendien, das reguläre Doktorandenstipendium) bleiben außen vor; die Forschungsaufenthalte selbst stehen unter `research_stays`. Die vollständige Liste liegt privat, nicht im Repository: Das Repository ist öffentlich, auch nicht angezeigte Einträge in `cv.yml` wären für jeden lesbar. `years:` ist der Zeitraum, wie er erscheinen soll; ohne `years:` bleibt die Datumsspalte leer (so bei den Gutachten für *Topoi*, deren Jahr noch fehlt).
- **Lehrveranstaltung ergänzen:** beim Eintrag der Universität unter `courses:` einen Kurs mit `term:` (z. B. `Winter semester 2014/15`), `kind:` (z. B. `Seminar`) und `title:` (offizieller Titel, erscheint in Anführungszeichen; ist er nicht bekannt, stattdessen `topic:` mit einer Beschreibung, ohne Anführungszeichen); optional `text:` (ein, zwei Sätze), `sessions:` (Sitzungsplan) und `readings:` (Literatur). Sitzungsplan und Literatur erscheinen eingeklappt; Beispiel: das Seminar zu den *Philosophischen Untersuchungen* (Winter 2013/14). Für eine neue Universität einen neuen Eintrag unter `teaching:` anlegen.
- **Nur Berufliches:** keine Geburtsdaten, Adressen, Familienangaben und keine Namen von Studierenden (es genügt z. B. „Supervision of two MA theses“). Seminarpläne vor dem Übernehmen auf private Kontaktdaten prüfen.
- **Als PDF:** Die Seite ist für den Druck eingerichtet. Im Browser „Drucken“ und dann „Als PDF sichern“ wählen: Es entsteht ein Lebenslauf von etwa drei Seiten mit Webadresse, ORCID und Stand (Monat und Jahr); Menü und Fußzeile fallen weg, bei den Lehrveranstaltungen stehen nur Semester und Titel (Beschreibungen und Sitzungspläne bleiben auf der Website).

## 9. Deutsche Fassung

**Derzeit ausgeschaltet** (seit Dezember 2026, bis zur Einreichung der Habilitation): In `_config.yml` steht unter `exclude:` die Zeile `- de/`. Solange sie dort steht, werden die deutschen Seiten nicht erzeugt, der Knopf „Deutsch“ fehlt, und die Website sieht aus wie vorher. **Zum Einschalten** diese eine Zeile löschen und speichern; nach ein bis zwei Minuten sind die deutschen Seiten und der Knopf da. Danach in der Google Search Console unter „URL-Prüfung“ für `https://alexanderberg.ch/de/` „Indexierung beantragen“. Die deutschen Texte können schon jetzt gepflegt werden; sie erscheinen, sobald die Fassung eingeschaltet ist.

Die englische Website bleibt die Hauptseite (alexanderberg.ch). Jede Seite gibt es auch auf Deutsch, unter alexanderberg.ch/de/: Startseite `/de/`, Forschung `/de/forschung/`, Arbeitstagebuch `/de/arbeitstagebuch/`, Publikationen `/de/publikationen/`, Vorträge `/de/vortraege/`, Tagungen `/de/tagungen/`, Kontakt `/de/kontakt/` und, sobald eingeschaltet, Lebenslauf `/de/lebenslauf/`. Oben rechts im Kopf jeder Seite führt ein kleiner Knopf („Deutsch“ bzw. „English“) zur selben Seite in der anderen Sprache. Es gibt keine automatische Umleitung nach der Sprache des Browsers. Suchmaschinen erfahren über unsichtbare Angaben im Seitenkopf (`hreflang`), welche Seiten zusammengehören.

**Wo die deutschen Texte stehen:**

- **Menü, Überschriften und kurze Hinweise** („Aktualisiert“, „Rezension“, „im Erscheinen“ …): `_data/i18n.yml`, unter `en:` und `de:`.
- **Längere Texte** – die Vorstellung auf der Startseite, die Einführung zur Tagungsreihe, Impressum und Datenschutz: `_data/prose.yml`, jeweils unter `en:` und `de:`. Links in den deutschen Texten führen auf die deutschen Seiten (`/de/…`).
- **Texte einzelner Einträge** stehen in ihrer eigenen Datei, die deutsche Fassung in einem zweiten Feld mit `_de` am Ende: z. B. `note_de:` im Work Diary, `text_de:` und `title_de:` auf der Forschungsseite, `title_de:`, `place_de:`, `note_de:` im Lebenslauf, `note_de:` bei einem Vortrag oder einer Publikation. **Fehlt ein `_de`-Feld, erscheint auf der deutschen Seite der englische Text.**
- In Feldern mit einer Adresse (`link:`, `url:`) genügt die englische Adresse, etwa `/research/#habilitation`; die deutsche Seite setzt die deutsche Adresse selbst ein.

**Von selbst übersetzt** werden Datumsangaben („9–11 Sept. 2024“ wird „9.–11. Sept. 2024“, „Monday“ wird „Montag“), Semesterbezeichnungen im Lebenslauf, „(eds.)“ als „(Hg.)“ und „pp.“ als „S.“ in Literaturangaben sowie einige Städte in Klammern hinter Namen („(Zurich)“ wird „(Zürich)“).

**In der Originalsprache bleiben** die Titel von Publikationen, Vorträgen und Tagungen, die Orte der Vorträge, Zitate aus Rezensionen und die Abstracts englischer Texte.

**Technisch:** Der Inhalt jeder Seite steht einmal in `_includes/pages/` und wird von beiden Sprachfassungen benutzt; die Dateien `research/index.html` und `de/forschung/index.html` enthalten nur Titel, Beschreibung, Sprache (`lang: en` bzw. `lang: de`) und dieselbe Kennung (`ref: research`), über die der Sprachknopf die Gegenseite findet. Eine neue Seite braucht deshalb beide Dateien mit derselben `ref`.

## Technisches (nur zur Information)

- Jekyll über GitHub Pages, ohne eigenen Build-Schritt. Seitenlayout in `_layouts/` und `_includes/`, Gestaltung in `assets/css/main.css`.
- Farben: das Nachtblau des Porträt-Hintergrunds, das Stahlblau der Bänder auf dem Cover von *Wittgenstein and Classical German Philosophy* und das Karminrot des Titels auf dem Cover von *Wittgensteins Hegel*. Sie stehen als Variablen oben in `assets/css/main.css` (`--accent`, `--steel`, `--crimson`) und lassen sich dort an einer Stelle ändern.
- Handschrift im Kopfband (jede Seite) und hinter den Motti (Startseite): ein Ausschnitt aus Wittgensteins Notizbuch Ms 131, S. 154, mit Erlaubnis der Trinity College Library Cambridge (E-Mail vom 3. November 2026). Die Erlaubnis gilt so, wie es angefragt war: nur als blasser, getönter Hintergrund, in niedriger Auflösung, nicht zum Herunterladen angeboten, mit dem Vermerk „The Master and Fellows of Trinity College Cambridge“ (steht in der Fußzeile jeder Seite und im Impressum). Die beiden Bilder liegen in `assets/images/ms131-154-*.png` und werden nur in `assets/css/main.css` verwendet; bitte nicht verlinken, vergrößern oder an anderer Stelle verwenden. Der hochaufgelöste Scan gehört nicht in dieses öffentliche Repository.
- Schrift: P052 (URW, Palatino-ähnlich), lokal eingebunden unter `assets/fonts/` (Lizenz: `assets/fonts/LICENSE-URW.txt`; Quelle: github.com/ArtifexSoftware/urw-base35-fonts).
- Keine Cookies, kein Tracking, keine externen Skripte oder Schriften; Videos nur verlinkt.
- `CNAME` enthält die Domain alexanderberg.ch; `sitemap.xml` wird automatisch erzeugt.
- Google Search Console: Die Inhaberschaft ist über die Datei `google1775e1ebabd7fa35.html` im Hauptordner bestätigt. Sie muss **dauerhaft** dort bleiben, sonst erlischt die Bestätigung; in der Sitemap erscheint sie nicht. (Alternativ ginge ein Bestätigungscode in `_config.yml` bei `google_site_verification:`, nur der Wert aus `content="…"`; er fügt ein unsichtbares Meta-Tag ein.) Beides setzt weder Cookies noch Tracking. In der Search Console unter „Sitemaps“ die Adresse `sitemap.xml` einreichen.
- Lokale Vorschau (optional, am Rechner): `jekyll serve`, dann http://localhost:4000 öffnen.
