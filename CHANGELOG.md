# Änderungen

Was sich seit der letzten Veröffentlichung angesammelt hat, und was in jeder
früheren drin war. Deutsch wie die Commits — das Repository ist privat, es
liest niemand mit, für den Englisch die Brücke wäre. Der kundenseitige Text
(„Neuigkeiten in dieser Version" im Store) entsteht **aus** dieser Datei und
wird in alle sieben Sprachen übersetzt; er ersetzt sie nicht.

## Versionsregel

Das Paket trägt vier Stellen, die vierte gehört dem Store und bleibt `0`.
Nutzbar sind also drei:

| Stelle | Wofür | Beispiel |
|---|---|---|
| **1.0.x** | nur Fehlerbehebungen, keine neuen Funktionen | falsche Buchstaben in der Werkzeugleiste |
| **1.x.0** | neue Funktionen, neue Sprache, sichtbare Änderungen | ein weiteres Exportformat |
| **x.0.0** | das Produkt wird ein anderes | |

**Die Nummer wird nicht bei jedem Fix hochgezählt.** Fixes sammeln sich auf
`main`, jeder mit eigenem Commit, und stehen hier unter „Unveröffentlicht".
Die Version in `desktop/package.json` ändert sich **genau einmal**, als
letzter Commit vor dem Bauen. So kann sie nicht auseinanderlaufen: Es gibt
immer genau einen Commit, der sie anfasst.

## Ablauf einer Veröffentlichung

1. `desktop/package.json` → neue Version, eigener Commit („Setze die Version auf 1.0.1").
2. `cd desktop` und `npm.cmd run dist:store`
   — in PowerShell **`npm.cmd`**, nicht `npm`: die Ausführungsrichtlinie blockiert `npm.ps1`.
3. **Nachzählen, dass ZWEI `.appx` in `desktop/release/` liegen**, eines davon `arm64`.
   Dieser Rechner ist ARM64; ein CLI-Argument wie `--win appx` würde die
   arch-Liste aus der Konfiguration überschreiben und nur die eigene
   Architektur bauen. Seit ff3b65a nennen die Skripte beide ausdrücklich,
   aber der Build meldet den Ausfall nicht — er endet mit Code 0.
4. Beide Pakete in **eine** Einreichung im Partner Center.
5. „Neuigkeiten in dieser Version" in **sieben** Sprachen eintragen, aus den
   Einträgen unten destilliert. Aufzählung mit `•`, nicht Fließtext.
6. Nach der Veröffentlichung taggen: `git tag -a v1.0.1 <commit> -m "…"`, dann
   `git push origin main` und `git push origin v1.0.1`.
7. Hier die Überschrift „Unveröffentlicht" durch `## 1.0.1 — <Datum>` ersetzen
   und darüber eine neue leere anlegen.

---

## Unveröffentlicht

## 1.7.2 — freigegeben 2026-12-02

### Behoben

- **Markierte leere Tabellenzellen waren unsichtbar** (Tom, 2026-12-01):
  Wer mit der Maus über leere Zellen zog, sah nur zwei dünne Striche an den
  Absatzmarken — markiert waren die Zellen trotzdem (Verbinden ging), man
  sah es nur nicht. Jetzt wird eine gezogene Auswahl über mehrere Zellen
  flächig hinterlegt wie in Word, mit derselben Überlagerung wie Zeile/
  Spalte/Tabelle per Randklick (`zellZugZellen()` in `zellAuswahlZeichnen()`);
  die Browsermarkierung in der Tabelle blendet `#paper.zellzug` dabei aus.
  Innerhalb einer Zelle und von außen in die Tabelle hinein bleibt die
  normale Textmarkierung.

- **Lücke zwischen zwei Aufzählungen nach der Rücktaste** (Tom, 2026-12-01):
  Rücktaste am Anfang eines Eintrags nimmt erst den Punkt weg (wie Word),
  die zweite hängt den Text an den Eintrag davor. Übrig blieben zwei Listen
  direkt untereinander, im Editor mit dem Abstand nach einer Liste — beim
  Speichern und Laden fügt `listenOrdnen()` sie ohnehin zu einer zusammen,
  die Lücke wäre nach dem nächsten Öffnen weg gewesen. Jetzt zeigt der
  Editor gleiche Aufzählungen direkt untereinander schon ohne Abstand (nur
  CSS, dieselbe Bedingung wie `listenOrdnen()`: gleicher Stil;
  Nummerierungen bleiben getrennt). Ein eigener Rückgängig-Schritt, der die
  Listen sofort zusammenfügt, wurde verworfen: `schrittEnde` setzt Listen an
  einer Überschrift als Rand falsch ein, Strg+Z brachte den Text doppelt.
  *Nachgezogen, nachdem `schrittEnde` das kann (unten):* `listenVerbinden()`
  übernimmt die Rücktaste am Anfang eines Absatzes zwischen zwei Listen
  gleicher Art (und Entf am Ende des letzten Punkts davor) als einen
  Rückgängig-Schritt — Absatz an den innersten letzten Punkt, Listen
  sofort eins nach den Regeln von `listenOrdnen()` (Aufzählung und
  Nummerierung bleiben getrennt, Nummerierung nur, wenn sie weiterzählt),
  Schreibmarke an der Nahtstelle. Das CSS bleibt für Listen, die auf
  anderem Weg untereinander geraten. `listen-tasten.cjs` V1–V7, darunter
  Toms Beispiel mit echter Rücktaste.

- **Tabellenzeile länger als eine Seite lief durch Fußzeile und
  Seitenabstand** (Tom, 2026-12-01: lange Liste in eine Zelle eingefügt,
  der Text verschwand unter dem Seitenende — „das darf nie passieren“). Der
  Umbruch verschob nur Zeilen, die auf eine Seite passen; eine längere blieb
  stehen. Jetzt teilt `zeileTeilen()` sie wie Word über die Seiten: in jeder
  Zelle rückt der erste Listenpunkt oder Absatz, der über das Seitenende
  ragt, an den Anfang der nächsten Seite (reine Anzeige wie `pgli`, neue
  Klasse `pgzell`, `pgliWeg()` räumt beide ab). Der Druck geht mit: Absätze
  in Zellen zählen jetzt zu `seitenAnfaenge`. Neue Prüfung
  `werkzeuge/pruefen/tabelle-lang.cjs` (echtes Einfügen per Strg+V, jede
  Textzeile gegen Kopf-/Fußband und Seitenabstand, Druck gegen Bildschirm):
  der alte Stand fällt in allen 10 Fällen durch (bis 44 verdeckte Zeilen),
  der neue besteht alle, Seitenzahlen Druck = Bildschirm.

- **Überschrift blieb klein; Listenpunkt → Überschrift kaputt** (Tom,
  2026-12-01): Absatzformat „Überschrift 2“ ließ feste Schriftgrößen im Text
  stehen (aus eingefügtem Web-Text, aus Chromes Verbinden) — der Text blieb
  Fließtextgröße. Jetzt fallen beim Zuweisen einer Überschrift, eines Titels
  oder Untertitels feste Größen weg, wie in Word; Farbe, Fett, Kursiv
  bleiben. Ein Listenpunkt wurde zu `<h2><ul><li>…` (Liste in der
  Überschrift), das Speichern zerlegte es zu einer leeren Überschrift; jetzt
  verlässt er erst die Liste (Unterpunkte ganz hinaus) und wird dann
  Überschrift. Mehrere markierte Absätze wurden über formatBlock zu EINER
  Überschrift mit Zeilenumbrüchen; jetzt jeder Absatz eine
  (`absatzTagSetzen()`). Nach formatBlock stand die Auswahl außerhalb des
  Textes — Textstelle wird gemerkt und wieder gesetzt. 18 Ausgangslagen
  geprüft (Fließtext, Spans aus Paste/Web/Chrome, fett, zentriert, erster/
  mittlerer/Unterpunkt, Nummerierung, Überschrift, Titel, Zelle,
  Dokumentanfang, Toms Fall), je Größe, Struktur, Marke und Rückgängig.

- **Enter und Rücktaste in Listen durchgeprüft** (Tom, 2026-12-01): neue
  Prüfliste `werkzeuge/pruefen/listen-tasten.cjs` mit echten Tasten
  (Electron sendInputEvent), 29 Fälle gegen das Verhalten von Word, je mit
  Strukturprüfung und Strg+Z. Gefunden und behoben:
  - **„Punkt weg“ und Ausrücken per Rücktaste waren kein Rückgängig-Schritt**
    (`listenPunktWeg` änderte den Text direkt): Strg+Z sprang darüber und
    nahm das davor Getippte zurück. Jetzt `listenPunktSchritt()` über
    `einSchritt`; die Marke wird danach über den Pfad zum neuen Absatz
    gesetzt — über die Textstelle landete sie am Ende des Punkts davor, und
    die zweite Rücktaste löschte dessen letzten Buchstaben.
  - **Enter in einem leeren Unterpunkt** legte die Unterliste direkt in die
    Liste (`<ul><li/><ul>`, ungültig). Jetzt rückt er wie in Word eine Ebene
    hinaus (`listenEnterLeer()`).
  - **Chrome schrieb beim Verbinden über eine Listengrenze die Grundschrift
    als Inline-Stil in den Text** (`color:var(--ink)`,
    `font-size:calc(var(--fs,12pt) * var(--zoom))`), bis ins gespeicherte
    Dokument. `chromeStilWeg()` nimmt genau diese Werte nach jeder Eingabe
    und beim Speichern wieder heraus.
  Nachgezogen (beide Einträge unten bzw. hier): das Rückgängig am ersten
  Punkt unter einer Überschrift oder am Dokumentanfang, und das
  **überzählige `<br>` vor der Unterliste** (Fall E11): Enter am Ende eines
  Punkts mit Unterpunkten legt `<li><br><ul>…` an, tippt man dort, bleibt
  `X<br><ul>` stehen. Unsichtbar, aber Ballast im Dokument. `listenOrdnen()`
  nimmt ein `<br>` direkt vor einer Unterliste jetzt heraus, wenn davor
  Inhalt steht (ein `<br>` allein hält den leeren Punkt offen, eines nach
  einem `<br>` ist eine gewollte Leerzeile) — also beim Speichern und
  Laden. Im Editor bleibt es bewusst stehen: dort live entfernt, nahm
  Strg+Z Enter und den ersten Buchstaben zusammen zurück (gemessen).
  `listen-tasten.cjs` 29/29, `check-umlauf` 54/54.

- **Rückgängig an Listen mit Überschrift davor (oder am Dokumentanfang/
  -ende)** (2026-12-01): `schrittEnde` ersetzt den geänderten Bereich per
  `insertHTML` und braucht dafür Ränder, die Chrome nicht verbiegt — bisher
  nur Absätze, feste Blöcke, Tabellen und einzelne Überschriften. Lag eine
  Liste am Rand und davor eine Überschrift, fand es keinen und ließ den
  Befehl ganz ohne Rückgängig-Schritt („kein passender Rand“); Strg+Z nahm
  dann den vorigen Schritt auf dem veränderten Text zurück — der Text stand
  doppelt oder das davor Getippte verschwand statt der Änderung. Jetzt gilt
  als zweite Wahl auch eine Liste als Rand: markiert wird vom Anfang ihres
  ersten bis zum Ende ihres (innersten) letzten Eintrags, nicht die Liste
  selbst — so ersetzt Chrome sauber. Ebenso ein Absatz, an dessen Stelle
  eine Liste tritt. Beginnt die Markierung in einer Liste, muss sie auch in
  einer enden (sonst hängt Chrome die folgenden Absätze in die Liste).
  Liegen zwischen den Listen neue Absätze (mittlerer Punkt wird Absatz),
  gilt das nicht — Chrome nähme sie in die erste Liste.
  **Liste wird Absatz am Rand** (Aufzählung aus, Rücktaste am ersten
  Punkt; davor Überschrift oder Dokumentanfang, dahinter Überschrift oder
  Dokumentende): dafür gibt es keine Markierung, die Chrome sauber ersetzt
  (sechs gemessen). Jetzt setzt `schrittEnde` erst einen leeren
  Hilfsabsatz neben die Liste — mit Befehlen, die Chrome selbst sauber
  ausführt: Enter am Ende der Überschrift davor; am Dokumentanfang Enter am
  Anfang des ersten Punkts und den leeren Punkt entfernen (wird Absatz,
  auch mit Farbe/Schrift — Ausrücken scheiterte daran); hinten Enter am
  Ende des letzten Punkts, bis die Liste verlassen ist — und ersetzt von
  ihm aus wie von einem gewöhnlichen Absatz. `schrittGruppen` bündelt die
  Browserschritte zu einem. Dafür erkennt `schrittSig` Zwischenstände jetzt
  an allen Elementen, nicht nur an Blockfolge und Text: der leere
  Hilfspunkt sah sonst aus wie der Stand vor dem Befehl, und Rückgängig
  lief einen Schritt zu weit (nahm das davor Getippte mit).
  Ist der erste Punkt eingefärbt, spielt Chrome beim Wiederholen das
  Entfernen des Hilfspunkts mit `<font>` und einem leeren `<span>` ab;
  darum zählt `schrittSig` Zeichenformate (span, font, b, i …) nicht mit,
  nur Blöcke, Umbrüche und Text — sonst blieb Wiederholen dort stehen.
  Neue Prüfliste `werkzeuge/pruefen/undo-alle.cjs` (39 Fälle, je
  Rückgängig, Wiederholen und das davor Getippte): mit dem Stand vor dem
  Fix 34 Fehler in den ersten 23 Fällen, jetzt keiner;
  `listen-tasten.cjs` 36/36.

## 1.7.1 — freigegeben (gemeldet 2026-12-02)

1.7.0 wurde gebaut und hochgeladen, aber nie veröffentlicht: im Manifest
fehlte tr-TR, das Partner Center nimmt dieselbe Nummer nicht zweimal.

### Neu

- **Silbentrennung** (Tom, 2026-11-27): Schalter je Dokument unter
  **Format › Seite › Silbentrennung** (Symbol hervorgehoben, wenn an). Ist
  sie an, wird schon im Schreibfenster getrennt — Druckvorschau, Druck,
  PDF und Leseansicht sehen genauso aus (Toms Vorgabe: nichts darf beim
  Drucken plötzlich anders aussehen). Alle sieben Sprachen, nach der
  Sprache der Rechtschreibprüfung; Überschriften werden nicht getrennt.
  Die Engine der App trennt selbst in keiner Sprache (gemessen), darum
  eigene Trennung nach Liang mit den TeX-Mustern aus hyph-utf8
  (`dict/hyph-<sprache>.txt`, Lizenzen MIT/BSD/frei, je eine
  `.LICENSE.txt` daneben; Ausnahmelisten für en/pl/pt). Jede Trennstelle
  ist ein `span.sh` mit weichem Trennstrich — nur Anzeige, `flush()` und
  Kopieren nehmen sie heraus, weiche Trennstriche aus RTF bleiben
  unterscheidbar. Der Absatz mit der Schreibmarke bleibt beim Schreiben
  ungetrennt (sonst stolpern Pfeiltasten und Rücktaste über die
  unsichtbaren Zeichen) und wird für Druck/PDF/Vorschau mitgetrennt.
  Während Suche, Rechtschreibprüfung und Bereinigen ruht die Anzeige —
  die Trennstellen gehen vor dem Suchen heraus (sonst fand die Suche ein
  getrenntes Wort nicht, gemessen) und kommen beim Schließen zurück; die
  Wortwiederholungen zählen ohne weiche Trennstriche. Fehlen die Muster
  (Browser-Fassung ohne `dict/hyph-*`), sagt eine Meldung es einmal.
  Geprüft mit `werkzeuge/pruefen/silben-pruefen.cjs` und `-pruefen2.cjs`
  (Schreibfenster, Vorschau, PDF erste Zeile je Seite = Bildschirm, alle
  Formate, echtes Word liest `AutoHyphenation`, LibreOffice trennt ODT und
  DOCX, 1500 Absätze in 0,3 s).
  Word: `w:autoHyphenation` folgt dem Schalter (Speichern und Öffnen),
  ODT: `fo:hyphenate` an der Grundvorlage. Zeichenzählung zählt weiche
  Trennstriche nicht mit. Die Desktop-Pakete nehmen die Muster mit
  (`prepare.mjs`); für die Browser-Fassung müssen `dict/hyph-*` mit auf
  den Server.

- **„Keine Silbentrennung“ je Absatz** (Tom, 2026-11-27, für englische
  Zitate in deutschen Texten — die deutschen Regeln trennen dort falsch,
  etwa „th-roug-hout“): im Dialog **Absatz** unter „Zeilen- und
  Seitenumbruch“, wie in Word. Gespeichert als `data-nosilben` am Absatz
  (über `absatzFormat`/`absatzFormatSetzen`, ein Rückgängig-Schritt); Word
  `w:suppressAutoHyphens`, ODT `fo:hyphenate="false"` an der Absatzvorlage,
  RTF `\hyphpar0` — jeweils geschrieben und gelesen, .doc liest
  sprmPFNoAutoHyph. Dazu schreibt und liest RTF jetzt auch die
  Silbentrennung des Dokuments (`\hyphauto1`). Geprüft mit
  `werkzeuge/pruefen/silben-absatz.cjs`; echtes Word meldet den Absatz als
  „nicht trennen“, LibreOffice trennt ihn in ODT, DOCX und RTF nicht.

- **Türkische Oberfläche und Hilfe** (Tom, 2026-11-27): achte Sprache in
  `UI_LANGS` mit Flagge, `I18N.tr` (alle Einträge), `PL()` mit achtem
  Argument (fehlt eine Fassung, gilt jetzt Englisch statt Deutsch), Hilfe mit
  allen 40 Themen; im Thema „Sayfa biçimi“ steht schon die Silbentrennung,
  die andere Sprachen noch nicht erwähnen. **Suchfelder falten İ/I/ı/i**
  (`suchKlein()`, Hilfe-Suche, Index, Befehlspalette): „İÇİNDEKİLER“ fand
  vorher nichts, weil `toLowerCase` aus İ ein i mit Kombinationspunkt macht.
  Der Hilfe-Index schreibt den Anfangsbuchstaben nach der Hilfesprache groß
  („İçindekiler“ statt „Içindekiler“). **„Wortformen zusammenfassen“ ist
  für Türkisch ausgegraut** (`REP_STAMM_UNBRAUCHBAR`): Das Wörterbuch führt
  „kalemin“, „kalfa“, „kalite“, „kalıp“ alle auf „kal“ zurück, „önce“ und
  „öyle“ auf „ö“ — die Leiste fasste Unverwandtes zusammen (aufgefallen
  beim Aufnehmen der türkischen Store-Bilder). Eigene Begründung im Panel.

- **Türkisch als Prüfsprache** (Tom, 2026-11-27): Rechtschreibung mit dem Wörterbuch aus LibreOffice (TDD, MPL 2.0,
  `dict/tr.*`, 38 MB) — **nicht im Paket**, wie das deutsche beim ersten
  Prüfen einmal von suvantra.eu/dict/ geholt und behalten (der Server packt
  es mit Brotli). Gemessen mit `werkzeuge/pruefen/woerterbuch-messen.cjs`:
  0,35–0,42 s Aufbau, 107 MB Speicher, 2.360 Wörter in 0,02 s, Vorschläge
  ~1,3 s je Fehler. Silbentrennung Türkisch (`dict/hyph-tr.txt`, LPPL).
  Anführungszeichen “ ” wie im Englischen. **Groß/Klein nach der Sprache
  des Wörterbuchs** (`LANG` in der .aff, `SP_LOC` in `spMake`): mit der
  allgemeinen Regel wurde aus „İstanbul“ ein i mit Extrapunkt und aus
  „IŞIK“ „işik“ — beides galt als Fehler. Für die übrigen Sprachen
  unverändert (de/pl nachgemessen). Das Wörterbuch ist aus Textsammlungen
  gewonnen und kennt vereinzelt Tippfehler als Wort („bilgisyar“).

### Nebenbei gefunden, noch nicht behoben

- **Polnisch: „ciekway“ gilt als richtig**, erster Vorschlag „Ciekway“
  (gemessen 2026-11-27 mit `woerterbuch-messen.cjs`) — sieht nach der
  Großschreib-Behandlung der Engine aus, nicht nach dem Wörterbuch.

- **Portugiesisch gemischt**: Die Oberfläche ist überwiegend brasilianisch
  („Salvar tudo“, „você“, „arquivo“), einzelne ältere Einträge sind
  europäisch („ficheiro“, „guardado“, „definições“), etwa „Não foi possível
  criar o ficheiro EPUB.“, „Escolher ficheiro de cópia“, „Não guardado“.
  Einmal geschlossen durchsehen.

- **Wortformen-Gruppierung fasst Fremdes zusammen** — Kandidat für 1.2.
  `stem()` nimmt bei mehrdeutigen Wörtern *eine* Herleitung, nicht
  unbedingt die gemeinte (gemessen 2026-10-03): Französisch
  `abord`/`d’abord` → `bord` (Vorsilbe, nicht die Elision); Portugiesisch
  `pela`, `pelo`, `pele`, `peles` → alle `pelar` („schälen“).
  Idee: bei mehreren Herleitungen das Wort selbst bevorzugen, wenn es ein
  eigener Wörterbucheintrag ist. **Nicht ohne Vergleichslauf** über längere
  Texte in allen sieben Sprachen — dieselbe Regel könnte Zusammengehöriges
  trennen (im deutschen Bild stehen „Bögen“ und „Bogen“ schon heute getrennt).
  Den sichtbaren Folgefehler (Füllwörter rutschen durch) behebt der Eintrag
  unter „Behoben“.
- **Italienisch kann Wortformen nicht zusammenfassen** (das Wörterbuch kennt
  sie nicht, siehe CLAUDE.md). Das Ladenbild zeigt darum den ausgegrauten
  Haken samt Hinweis — ehrlich, aber kein Werbebild.

- **Statusnamen der Gliederung in der Hilfe weichen ab** (gefunden nach
  dem Bau von 1.6.0): Die Hilfe nennt den Status „fertig“ auf Spanisch
  „Terminado“ und auf Italienisch „Finito“, die Oberfläche zeigt „Listo“
  und „Fatto“. Hilfetext an die Oberfläche angleichen.
  *Erledigt (nachgemessen 2026-12-01):* Die Hilfe nennt in allen sieben
  Sprachen dieselben Namen wie die Oberfläche (es „Listo“, it „Fatto“);
  „Terminado“/„Finito“ stehen nirgends mehr in `index.html`.


## 1.6.2 — freigegeben 2026-11-17

Gebaut aus `ff56a0c` (Versions-Commit „Setze die Version auf 1.6.2“),
Tag `v1.6.2`.

### Offen, noch nicht entschieden

Derzeit nichts.

### Neu

- **Rücktaste löscht markierte Zeile, Spalte oder Tabelle** (Tom, wie Word):
  per Klick links neben der Zeile, über der Spalte oder am Anfasser
  markiert, nimmt die Rücktaste sie weg (ein Rückgängig-Schritt, die Marke
  steht danach im Absatz an der Stelle der Tabelle); Entf leert wie bisher
  nur den Inhalt.
- **Rechtsklickmenü: „Überschriftenzeile“ mit Häkchen** statt „Kopfzeile
  umschalten“ (Words Name; daneben „Überschriften wiederholen“, ebenfalls
  mit Häkchen). „Zellen verbinden/teilen“ stehen dort schon, sobald mehrere
  Zellen markiert sind bzw. die Zelle verbunden ist.
- **Fett, Kursiv, Unterstrichen mitten im Wort gilt fürs ganze Wort**
  (wie Word): ohne Markierung mit der Marke in einem Wort formatieren
  Strg+B/I/U und die Knöpfe das ganze Wort, die Marke bleibt stehen. Am
  Wortrand weiter nur fürs Weiterschreiben.
- **„Wort - Wort“ wird zu „Wort – Wort“** (Autokorrektur Gedankenstrich,
  wie Words AutoFormat): beim Weiterschreiben nach dem folgenden Wort.
- **Zeile, Spalte oder Tabelle per Klick markieren** (Tom, wie Word): links
  neben einer Zeile (Zeiger als Pfeil nach rechts oben), über einer Spalte
  (Pfeil nach unten) oder am Anfasser oben links an der Tabelle. Die
  Markierung ist eine eigene Zellauswahl, als Überlagerung im Blatt
  gezeichnet — nichts davon landet im Dokument. Entf, Rücktaste und
  Ausschneiden leeren die Zellen, Kopieren nimmt sie als Tabelle mit,
  Schattierung, Rahmen und Ausrichtung wirken auf alle, „Zeile/Spalte
  löschen“ löscht alle markierten. Ein Klick in den Text hebt sie auf.
- **Tabelleneigenschaften…** (Tom, wie Words Reiter „Zeile“): im
  Rechtsklick-Menü und in der Tabellenleiste. Für die markierten Zeilen
  bzw. die Zeile der Schreibmarke: Höhe (mindestens, in der Lineal-
  Einheit), „Zeile darf über Seiten umbrechen“ und „Als Überschrift auf
  jeder Seite wiederholen“ (nur ab der ersten Zeile). Word speichert und
  liest `w:cantSplit`, OpenDocument `fo:keep-together`; die Ansicht teilt
  eine Zeile ohnehin nie. Ein Rückgängig-Schritt; Umlauf 54/54.
- **Text in Tabelle umwandeln, Tabelle in Text** (Tom, wie Word): unter
  Einfügen und im Rechtsklick-Menü einer Markierung bzw. einer Tabelle.
  Jeder markierte Absatz wird eine Zeile, getrennt wird bei Tabstopp,
  Semikolon, Komma oder einem eigenen Zeichen (Vorschau „3 Zeilen,
  3 Spalten“); Auszeichnung innerhalb einer Zelle bleibt. Zurück wird
  jede Zeile ein Absatz, die Zellen durch Tabulatoren getrennt.
- **Tabelle sortieren…** (Tom, wie Word): im Rechtsklick-Menü einer
  Tabelle. Nach einer Spalte (mit Überschrift im Auswahlfeld), auf- oder
  absteigend, Überschrift bleibt oben (vorgewählt bei wiederholter oder
  fetter erster Zeile). Die Art erkennt es selbst: Daten (3.2.2026,
  2026-02-03), Zahlen (1.200,50) oder Text nach der Prüfsprache mit
  „Kapitel 9“ vor „Kapitel 10“; leere Zellen ans Ende. Mit senkrecht
  verbundenen Zellen lehnt es ab, wie Word.

### Geändert

- **Tinte ist das Farbschema für neue Nutzer** (Tom): gilt nur beim
  ersten Start (`STANDARD_THEMA`); wer schon ein Schema hat, behält es.
  Vorher Wolke.

### Behoben

- **Browser-Fassung: nach zwei, drei Bildern wurde nichts mehr gespeichert**
  (Tom, 2026-11-11: jemand wollte mehrere Fotos für ein PDF einfügen). Der
  Browser hält im localStorage nur rund 5 MB, ein Foto belegte 0,4 MB, ein
  PNG bis 3 MB — danach kam nur „Speicher voll“, und alles Weitere ging beim
  Neuladen verloren. Jetzt zieht der Text eines Dokuments ab 200.000 Zeichen
  (also sobald Bilder drin sind) nach IndexedDB um, wie seit 1.6.0 die
  Zwischenstände; dort ist Platz für Hunderte MB. Erst wenn er dort
  nachweislich liegt, verlässt er localStorage; beim Start wird er vor dem
  ersten Zeichnen zurückgeholt, Sicherungen warten darauf. Reine
  Textdokumente bleiben, wo sie waren. Gemessen: acht Fotos (je 4–10 MB)
  bei simulierter 5-MB-Grenze gespeichert, nach dem Neuladen alle wieder da.
- **Große PNG-Fotos werden als JPEG eingebettet**, wenn sie keine
  durchsichtige Stelle haben — rund ein Siebtel so groß. Kleine PNGs
  (Bildschirmfotos von Text, Grafiken) und alles mit Transparenz bleiben PNG.
- **Absatz an Überschrift gehängt blieb klein** (Editor-Test 2026-11-10):
  Rücktaste am Absatzanfang, Entf am Absatzende oder eine Markierung über
  mehrere Absätze löschen — Chrome packte den hinteren Text in einen
  `<span style="font-size:16px">`, mitten in der Überschrift stand er dann
  in Fließtextgröße (und so ging er auch nach Word). Jetzt verbindet
  PureQuill die Absätze selbst, wie Word: der hintere Text nimmt das Format
  des vorderen an, eigene Formatierung (fett, Farbe) bleibt; ist der
  vordere Absatz leer, bleibt der hintere (die Leerzeile vor einer
  Überschrift verschwindet, die Überschrift bleibt). Ein Rückgängig-Schritt.
- **Gedankenstrich der Autokorrektur war der lange (—)**, obwohl die
  Einstellungen „–“ versprechen; jetzt „–“, nur Englisch „—“ (wie
  „Bereinigen“).
- **Tastatur an den Rändern einer Tabelle wie in Word** (Tom: „so
  benutzerfreundlich wie Windows“):
  - Rücktaste am Anfang des Absatzes unter einer Tabelle zerriss diesen
    Absatz (sein Text stand danach lose, ohne Formatierung). Jetzt springt
    die Marke in die letzte Zelle; ein leerer Absatz verschwindet dabei.
  - Unter einer Tabelle am Dokumentende gab es keinen Absatz: Pfeil nach
    unten oder ein Klick darunter, und Getipptes stand lose im Dokument.
    Jetzt entsteht dort ein Absatz, sobald die Marke hinwill.
  - Über einer Tabelle ganz oben konnte man nicht schreiben. Enter am
    Anfang der ersten Zelle setzt jetzt einen Absatz darüber.
- **Tabellen mit verbundenen Zellen bekamen Löcher** (Tabellentest
  2026-11-10): Zeile/Spalte einfügen und löschen, Tab in der letzten Zelle
  und Überschriftenzeile zählten die Zellen der HTML-Zeile statt der
  Spalten — neben einem colspan oder unter einem rowspan entstanden zu
  viele oder zu wenige Zellen, die Überschriftenzeile verlor ihr colspan.
  Jetzt über das Raster wie Word: eine verbundene Zelle, über die die neue
  Zeile/Spalte hinweggeht, wird größer; beim Löschen wird sie kleiner oder
  rückt in die nächste Zeile; Löschen nimmt alle Zeilen/Spalten, die die
  Zelle bedeckt. Verbinden, das eine Zeile leert, kürzt jetzt auch die
  Zellen, die über diese Zeile reichten.
- **Spaltenbreite ziehen ließ sich am Dokumentende nicht rückgängig
  machen**: wie bei den übrigen Tabellenbefehlen kommt dort ein leerer
  Absatz hinter die Tabelle.
- **Tabelle löschen oder in Text umwandeln am Dokumentanfang/-ende ohne
  Rückgängig**: leerer Absatz als Rand (`tabRandAbsaetze`).
- **Kurze Tabellen sprangen als Ganzes auf die nächste Seite** (Tom): die
  Ansicht teilte eine Tabelle nur, wenn sie länger als eine Seite war —
  Word teilt jede zwischen den Zeilen, und der Druck tat das auch, die
  Ansicht wich davon ab. Jetzt zeilenweise wie Word; passt schon die erste
  Zeile nicht, wandert die Tabelle. Druck gegen Schirm: Word-Pruefung 26/26,
  gemischt 41/41 Seiten, check-export 302/302.
- **Scrollleisten blieben in jedem Farbschema hellgrau** (Tom, in der
  installierten Fassung): sie waren nirgends gestaltet, Windows zeichnete
  den Standard. Jetzt `scrollbar-color` auf `:root` — Rinne in der
  Leistenfarbe, Schieber in der gedämpften Schrift; gemessen in allen 18
  Schemata 3,0 bis 4,7:1.
- **Tabelle über das Rechtsklick-Menü landete am Anfang des Dokuments**
  (Tom): Die Größenauswahl ist ein eigenes Menü; der Klick ins Raster nahm
  dem Text die Auswahl, und `insertTable()` setzte die Marke beim
  Fokussieren an den Anfang. Die Einfügestelle wird jetzt beim Rechtsklick
  bzw. beim Öffnen der Auswahl gemerkt und vor dem Einfügen
  zurückgesetzt; die Auswahl öffnet sich an der Klickstelle statt an der
  Werkzeugleiste.
- **Untermenüs des Rechtsklick-Menüs ohne Symbole** (Tom): „Zeile
  darunter einfügen“ usw. standen ohne Symbol, während das Menü selbst
  farbige hat. `openSubMenu()` zeigt jetzt ein Symbol (`ico`, sonst das
  Tabellensymbol gleichen Namens) — bei Einfügen und Löschen in Tabellen
  (Löschen mit drei neuen roten Symbolen) und bei „Element einfügen ›“.
- **„- “ und „1. “ machten in Tabellenzellen keine Liste** (Tom): die
  Autokorrektur wirkte nur in einem <p>, in einer Zelle steht der Text
  meist direkt. Jetzt auch dort — umgewandelt wird die Zeile bis zum
  ersten Umbruch, Strg+Z macht daraus wieder Text in der Zelle.
- **Listen in Tabellenzellen gingen beim Öffnen von Word-Dateien
  verloren**: der Export schrieb sie richtig, der Leser machte aus ihren
  Absätzen gewöhnliche. Jetzt mit Art, Ebenen und Startnummer; die Regeln
  für Words Grundlisten liegen dafür in `docxListenStilEbene()`, eine
  Stelle für Fließtext und Zellen. Umlauf Word/ODT 54/54 mit dem neuen
  Merkmal „Liste in Zelle“ im Prüfdokument.
- **Listen in Tabellenzellen auch bei .doc und RTF** (Tom: „ja mach“):
  beide Leser suchten Listen nur außerhalb von Tabellen (`tief<1`), der
  gemeinsame Satzbau `wortSatz()` legte Zellabsätze ohne Liste an, und
  `rtfBlob()` filterte Listen in Zellen ganz heraus. Jetzt Listen in
  Tabellen der ersten Ebene, `wortSatz` baut sie wie der Word-Leser
  (`zellListenHtml`), RTF schreibt sie als Listenabsätze mit `intbl`.
  Umlauf: Word, ODT, .doc und PQ-RTF 54/54, LO-RTF 50/54 wie vorher.
- **Tabelle rutschte nach „Zeile einfügen“ in eine Überschrift** (Tom, an
  einem Goethe-Arbeitsblatt): sprang auf die nächste Seite, wurde fett, und
  beim Speichern als Word blieb nur Überschriftentext mit
  zusammengeklebtem Zellinhalt — die Tabelle war weg. `tabUndo()`
  markierte die ganze Tabelle und setzte sie per `insertHTML` neu ein;
  Chrome setzte die Marke dabei in den Block danach. Jede neue Zeile
  fraß so einen leeren Absatz unter der Tabelle, und stand sie dann
  direkt vor einer Überschrift, landete sie darin. `tabUndo` läuft jetzt
  über `schrittStart`/`schrittEnde` wie alle anderen Befehle; am
  Dokumentende bekommt die Tabelle einen leeren Absatz dahinter (wie in
  Word), damit der Schritt rückgängig machbar bleibt.
- **Kopierte Aufzählungspunkte verloren ihren Punkt** (Tom: aus einer Zelle
  in die nächste): kopiert wurde nur der Inhalt der Auswahl, bei einem
  Punkt also bloßer Text, bei mehreren die <li> ohne Liste.
  `listeUmAuswahl()` nimmt die Liste mit, wenn ganze Punkte markiert sind
  — ein Wort mitten aus einem Punkt bleibt Text, wie in Word.
- **Tab in der letzten Zelle ließ sich nicht rückgängig machen**: die neue
  Zeile entstand direkt im DOM, Strg+Z sprang darüber und nahm das davor
  Getippte zurück. Jetzt über `tabUndo`; verbundene Zellen der letzten
  Zeile geben ihre Breite an die neue weiter.
- **Entf über mehrere markierte Zellen löschte die ganze Tabelle** (bei ganz
  markierter Tabelle, ein leerer Rest blieb stehen): Entf, Rücktaste und
  Ausschneiden leeren jetzt wie in Word nur die markierten Zellen
  (`zellenLeeren()`), ein Rückgängig-Schritt.
- **Spaltenbreiten wie in Word** (Tom): Ziehen an der Spaltenlinie gab es
  schon; neu sind Marken im Lineal über den Spaltengrenzen der Tabelle mit
  der Schreibmarke (ebenfalls ziehbar) und beim Ziehen eine Hilfslinie über
  die Seite mit beiden Breiten in der Lineal-Einheit. Die erste
  colgroup misst jetzt die tatsächlichen Breiten (vorher gleich verteilt —
  die Tabelle sprang beim ersten Ziehen), und bei verbundenen Zellen
  greift die Linie die richtige Rasterspalte.

---

## 1.6.1 — freigegeben 2026-11-10

Gebaut aus `d5721a0` (Versions-Commit auf `a1ca595`). Nach der Freigabe:
Datum statt „eingereicht“, Tag `v1.6.1` auf `d5721a0`.

### Neu

- **Kurze Führung für neue Nutzer** (Tom): sechs Karten über der echten
  Oberfläche, der Rest gedimmt, die gezeigte Stelle hell umrandet:
  Losschreiben (laufend lokal gesichert), Datei (Word/OpenOffice, PDF,
  EPUB), Ansicht (Farbschema, Gliederung, Fokusmodus), Tools, die
  Zeitmaschine und Notizen/Glossar. Texte von Tom, in allen sieben
  Sprachen. Startet nie von selbst: angeboten im Willkommensfenster
  („Neu hier? Kurze Führung (1 Minute)“ statt „Beginne mit Über
  PureQuill Writer“), als Knopf unten im Hilfefenster (auf jeder Seite
  der Hilfe; Tom: dort, nicht unter Datei) und in der Befehlspalette. Menüs werden nur hervorgehoben, nicht aufgeklappt.
  Bedienung mit Pfeiltasten, Tab bleibt in der Karte, Esc beendet. Ist
  ein Ziel nicht zu sehen, zeigt die Karte auf den Menüknopf (Handy) oder
  steht in der Mitte. Aus dem Willkommensfenster heraus wird vorher das
  leere Dokument gezeigt, sonst fehlte die Werkzeugleiste mit der Uhr.
- **Farbschema „Tiefsee“** (Tom, nach Rewrite PDF): dunkle Leisten in
  Petrol mit türkisem Akzent, aber das Blatt bleibt weiß — das einzige
  Schema mit dunkler Oberfläche und hellem Dokument. Im Blatt (`.paper`)
  gelten eigene helle Werte, der Akzent ist dort dunkler (Türkis auf Weiß
  läge bei 2:1). Gemessen: Oberfläche ab 7:1, Blatt ab 5,4:1 für Text.
  Der HTML-Export misst seine Farben jetzt im Blatt statt an body, sonst
  bekäme er bei Tiefsee ein dunkles Blatt. Steht in der Reihe zwischen
  Aquamarin und Enzian; die Hilfe sagt in allen Sprachen „achtzehn“.
  Website und Store nennen noch 17 Farbschemata — beim nächsten Release
  nachziehen.

### Geändert

- **Neues Symbol „Feder schreibt“** (Tom): eine Seite mit Zeilen, die
  Feder schreibt die letzte — statt der einzelnen Feder. Terrakotta mit
  Verlauf und weichen Schatten, im Stil der Rewrite-PDF-Bilder. Ein
  Skript zeichnet alle Größen aus einer Vorlage
  (`werkzeuge/bilder/symbole.js`): icon.svg, icon.png, icon.ico (16–256),
  die Store-Kacheln in `desktop/build/appx/`, das Symbol im
  Willkommensfenster, StoreDisplay und die Symbole der Website.
- **Tinte mit weißem Blatt** (Tom): dunkle Oberfläche wie bisher, das
  Papier ist jetzt weiß mit dunkler Schrift statt in der Farbe des
  Schemas — wie bei Tiefsee über eigene Werte im Blatt. Der
  Terrakotta-Akzent ist im Blatt dunkler (#9E4F3F, 5,8:1 statt 3,6:1).
  Seitenrand dunkel statt hell schimmernd, Vorschaufarbe im Farbschema-
  Dialog und Willkommensfenster weiß.

### Behoben

- **Sprache und Farbschema im Willkommensfenster: Liste mit Bildern**
  (Tom): Die Listen der beiden <select> zeichnet das System — sie hingen
  44px eingerückt und schmaler unter dem Kasten, und sie können nur Text,
  Flaggen und Farbvorschauen fehlten darin. Jetzt eine eigene Liste im
  Stil der Menüs, genau so breit wie der Kasten, jede Zeile mit Flagge
  bzw. Farbvorschau. Bedienung wie ein <select> (Pfeile, Pos1/Ende,
  Bild auf/ab, Anfangsbuchstabe, Enter, Esc schließt nur die Liste). Die
  lange Schemaliste bleibt unter dem Kasten und scrollt, statt über ihn
  zu rutschen. Die Farbvorschauen haben einen kräftigeren Rahmen, damit
  außen weiße Schemata sich vom weißen Fenster abheben.
- **Tabellentext in der Druckvorschau dunkler Schemata hell auf Weiß**:
  Die Seite läuft im Quirks-Modus, dort erben Tabellen die Schriftfarbe
  von body statt vom Blatt — bei Tinte, Enzian usw. stand der Text in
  Tabellen der Druckvorschau hell auf dem weißen Vorschaublatt. Gefunden
  beim Bau von Tiefsee; `.paper table{color:inherit}` behebt beides.
- **Papier stand im Farbschema-Dialog unter „Dunkel“**, sobald ein dunkles
  Schema aktiv war: Die Sonde in `themeIsDark()` trägt
  `data-theme="papier"`, aber Papier ist das Grundschema auf `:root` und
  hatte keinen eigenen Selektor — die Sonde erbte die Werte des aktiven
  Schemas. Jetzt `:root,[data-theme="papier"]`.
- **Vorschaukarten von Tiefsee und Tinte** im Farbschema-Dialog zeigten
  noch ein dunkles Blatt; sie zeigen jetzt das weiße.

---

## 1.6.0 — 2026-11-04

Gebaut aus `ff98dff` (Versions-Commit auf `779f5c3`). Browser-Fassung,
Linux-Pakete und Website am 2026-11-03 live, am 2026-11-04 im Store
freigegeben. Store-Texte und Neuigkeiten dazu neu, „wie Word“ auf
„hohe Kompatibilität“ zurückgenommen (suvantra-site 07aa0b2, 84c1932).

### Neu

- **Gliederung mit Karten** (Tom: verschieben wie WordPress-Blöcke; Name
  bleibt „Gliederung“, „Kapitelkarte“ war ihm missverständlich, Platz bleibt
  links wie bei Word/LibreOffice): je Abschnitt eine Karte mit Überschrift,
  erster Zeile (bis Ebene 2) und Wortzahl, oben die Summe — dieselbe Zählung
  wie Statusleiste und „Wörter zählen“. Zusätzlich zum Ziehen Pfeile ▲▼ beim
  Überfahren, die einen Abschnitt samt Unterabschnitten am Nachbarn
  derselben Ebene vorbei verschieben (`moveOutlineSection`). Ein Punkt vor
  der Überschrift setzt den Status Entwurf / In Arbeit / Fertig; er liegt
  als `data-kstat` an der Überschrift, wandert beim Verschieben mit, bleibt
  im Dokument und geht nicht in Word-Dateien. Ein Klick auf eine Karte
  springt hin und hebt den ganzen Abschnitt im Text kurz farbig hervor
  (Tom) — als eigene Ebene über dem Blatt (`abschnittZeigen`), die weder
  Dokument noch Rückgängig-Verlauf berührt, nach knapp 3 s ausgeblendet.
  Hilfe in allen sieben Sprachen ergänzt. Nebenbei gefunden (schon vorher so): das Verschieben
  des allerersten Abschnitts am Dokumentanfang ist nicht rückgängig zu
  machen, weil `schrittEnde` dort keinen passenden Rand findet — als eigene
  Aufgabe vorgemerkt.
- **Einstellungen › Zwischenstände: belegter Speicher** (Tom): Summe
  („156 KB · 15 Zwischenstände · 2 Dokumente“) und darunter je Dokument
  eine Zeile mit Anzahl, Größe und ältestem Stand, dazu Zwischenstand
  anlegen (geöffnetes Dokument), Zeitmaschine öffnen (auch für ein anderes
  Dokument) und Löschen; oben „Alle löschen“. Gelöscht werden nur die alten
  Fassungen, nie der Text. Löschen fragt im Knopf selbst nach („Wirklich
  löschen?“, rot, 4 s) statt in einem zweiten Fenster über den
  Einstellungen. Ersetzt den Kasten, der nur das geöffnete Dokument zeigte.
- **Zwischenstände im großen Speicher (IndexedDB)**: localStorage fasst je
  Adresse nur rund 5 Mio. Zeichen für alles, und jeder Zwischenstand ist
  eine volle Kopie — drei Romane à 250 Seiten ließen nur etwa 7 Stände für
  alle zusammen, ein Foto belegt so viel wie 150 Textseiten (Toms Frage
  nach der Grenze). Jetzt liegen sie in der vorhandenen Datenbank
  `pqw.files` (Ablage `hist`, Fassung 3), je Dokument ein Eintrag. Im
  Arbeitsspeicher bleibt `d.history` wie bisher; `save()` lässt sie nur für
  Dokumente weg, deren Stände nachweislich geschrieben sind (`histSicher`)
  — ohne IndexedDB bleibt alles beim alten Weg, und der Umzug bestehender
  Stände ist gefahrlos. Beim Start führt `histLaden()` beide Quellen
  zusammen. Schließen löscht den Eintrag, eine geladene Sicherung gleicht
  ab, „Alle Daten löschen“ leert auch diese Ablage; .pqw-Sicherungen
  enthalten die Stände weiter. Bei vollem localStorage opfert `commit()`
  nur noch Stände, die dort noch liegen. Geprüft über mehrere Neustarts im
  selben Profil: Altbestand zieht um und verlässt localStorage, kommt nach
  dem Neustart aus IndexedDB, Zeitmaschine sieht alle, drei Romane à 250
  Seiten mit je 19 Ständen speichern ohne Fehler (localStorage 1,06 Mio.
  Zeichen statt über 20), Schließen räumt den Eintrag ab.
  Dazu eine Obergrenze (Tom): Einstellungen › Zwischenstände › „Höchstens
  belegen“ 50 MB/100 MB/**200 MB**/500 MB/1 GB, die Summe zeigt „x von y“.
  Wird sie überschritten, fallen die ältesten Stände quer über alle
  Dokumente weg, der neueste jedes Dokuments bleibt, der Text nie
  (`histGrenze`, nach jedem Zwischenstand, beim Start und beim Ändern der
  Grenze) — mit einem Hinweis je Sitzung statt einer Rückfrage mitten im
  Schreiben. Größe als Zeichenzahl (≈ Bytes), damit das Zählen bei jedem
  Zwischenstand billig bleibt. Geprüft: 65 MB bei Grenze 50 MB → 49,2 MB,
  älteste zuerst, jedes Dokument behält mindestens einen Stand.
- **„Zurücksetzen“ in Einstellungen › Allgemein** sah seit dem Abschnitt
  „Belegter Speicher“ rot gefüllt und klein aus: dessen Rückfrage-Klasse
  hieß ebenfalls `gefahr` und überschrieb den Knopf. Umbenannt in
  `zwfrage`; „Zurücksetzen“ ohne Auslassungspunkte (Tom).
- **Menüs eine Stufe luftiger**: 28 px je Eintrag mit Schrift 13,5 statt
  24 px/13 (Tom: gequetscht ist nicht gut fürs Auge; die 31 px von vor den
  Symbolen waren zu groß). Gilt für alle Menüs, oben und beim Rechtsklick.
- **Zeitmaschine** (Toms Wahl aus acht Ideen für „Premium, 2026“): der
  Versionsverlauf ist keine Liste mehr, sondern ein Zeitstrahl unten über
  dem Dokument, ein Punkt je Zwischenstand plus „Jetzt“. Das Blatt zeigt
  den gewählten Stand mit Umbruch; was gegenüber dem Stand davor neu ist,
  grün hinterlegt, Gestrichenes rot durchgestrichen, ganze neue/weggefallene
  Absätze mit Randmarke. Pfeiltasten gehen Stand für Stand, „Abspielen“
  lässt den Text entstehen und blättert jeweils zur ersten Änderung,
  „Änderungen zeigen“ schaltet die Farben ab (gemerkt). Verlassen über „Schließen (Esc)“ (vorher „Zurück zu jetzt“ — Tom: missverständlich). Vergleich erst
  blockweise, dann in geänderten Absätzen Wort für Wort je Textknoten — der
  Aufbau (fett, Links) bleibt; reine Formatänderungen zählen nicht.
  „Diesen Stand wiederherstellen“ legt den jetzigen Text vorher als
  Zwischenstand ab und setzt den alten per insertHTML ein — ein Schritt,
  Strg+Z nimmt ihn zurück (alsSchritt fasst einen ganz ausgetauschten Text
  nicht). Solange sie offen ist, ist der Editor gesperrt und `flush()`
  schreibt nichts zurück; jede andere Ansicht (`render`), Drucken, PDF und
  Vorschau beenden sie. Esc kehrt zurück. Hilfe in allen Sprachen
  angepasst. Nach einer UX-Durchsicht (Tom) dazu: heißt jetzt auch im
  Menü, an der Uhr, in „Alle Befehle“ und in den Einstellungen
  „Zeitmaschine“ (vorher nur „Versionsverlauf“ — das Aushängeschild war
  nicht zu finden); ohne Zwischenstände statt einer kurzen Meldung eine
  Leiste mit Erklärung und „Jetzt Zwischenstand anlegen“; oben auf dem
  Blatt „Sa., 14:00 · nur ansehen“, und Tippen erklärt per Hinweis, dass
  zum Bearbeiten geschlossen werden muss; Neues zusätzlich unterstrichen
  (Rot/Grün allein unterscheidet nicht jeder); Platz unter dem Blatt, damit
  die Leiste das Seitenende nicht verdeckt; Leertaste spielt/hält an,
  Pos1/Ende springen zum ersten/letzten Stand; Kopieren aus einem alten
  Stand nimmt Gestrichenes und Markierungen nicht mit (der Weg, einen
  einzelnen Satz zurückzuholen — steht in der Hilfe). Zweite Runde:
  Tagesmarken unter dem Zeitstrahl („Fr“, „Gestern“, „Heute“, ältere mit
  Datum) — die Punkte liegen gleichmäßig, erst die Marken zeigen, wo Tage
  dazwischen liegen; Punktgröße nach Änderungsmenge, im Hintergrund ein
  Vergleich pro Takt gerechnet (Roman mit 2000 Absätzen und 19 Ständen:
  0,8 s, die Leiste ist sofort bedienbar), Tooltip mit „+x −y“; statt des
  Hakens „Änderungen: zum Stand davor | zu jetzt | Aus“ — „zu jetzt“ zeigt
  vor dem Wiederherstellen, was zurückkäme (grün) und was verloren ginge
  (rot). Nichts davon wird gespeichert außer der Wahl (`zmBezug`). Ein kurzer
  Absatz, der fast ganz im längeren steckt, gilt jetzt als erweitert statt
  als gestrichen und neu (Ähnlichkeit ohne Satzzeichen). Die Auswahl „Änderungen: …“
  war nicht verständlich (Tom) und liegt jetzt hinter einem Zahnrad in der
  Leiste: „Farbig markieren — Unterschied zur vorherigen Version |
  Unterschied zur jetzigen Version | Nichts markieren“ (Toms Wortlaut,
  „jetzigen“ statt „aktuellen“, weil man gerade einen alten Stand ansieht
  und „aktuell“ den meinen könnte); Esc schließt zuerst diese
  Auswahl. „Schließen“ ohne „(Esc)“ im Namen, die Taste steht im Tooltip. Geprüft: Markierungen landen nie im Dokument, Rückgängig nach
  Wiederherstellen, check-export 302/302.
- **Alle Dokumente schließen**: der Rechtsklick auf ein Dokument oben hat
  jetzt „Schließen“ und „Alle Dokumente schließen“ (Toms Wahl gegen „Andere
  Dokumente schließen“ — Aufräumen am Ende einer Sitzung, danach kommt der
  Startbildschirm mit „Zuletzt verwendet“). Bewusst nicht im Datei-Menü
  (Word und LibreOffice haben es dort auch nicht): Schließen nimmt ein
  Dokument samt Zwischenständen aus dem Programm, ein Fehlklick räumte
  sonst alles ab. Die Dokumente gehen nacheinander durch `closeDoc()`, jedes
  mit seiner Rückfrage, das aktive zuletzt; „Abbrechen“ hält die Reihe an
  (`alleSchliessen`). In der deutschen Hilfe heißt es jetzt „Tabs“ statt
  „Reiter“ — das Wort kennen viele nicht (Tom).
- **Mods: Schreibmaschine** (Toms Idee, das Aushängeschild der Mods; im
  Farbschema-Fenster unter der Beschreibung eine eingeklappte Zeile
  „Mods ›“): eine Szene aus Ebenen — Schreibtisch aus dunklem Holz,
  warmes Papier mit Fasern und Schatten, oben die Walze als Gummizylinder
  mit gerillten Knöpfen und Papierhalter aus Chrom (ein klebendes
  `::before` an der Papierspalte; das Lineal wird darunter zur Skala der
  Maschine). Schrift „Special Elite“ (Astigmatic, Apache 2.0 — darf
  eingebettet mitverkauft werden; Toms Wahl aus fünf Kandidaten, vorher
  Courier New): die beiden Teile von Google Fonts (latin, latin-ext) als
  woff2 eingebettet, 78 KB, eigener Familienname „PQ Special Elite“. Alle
  Zeichen der sieben Sprachen geprüft, auch die polnischen. Nach dem
  Entpacken der Schrift wird neu umbrochen. Lizenzen von Schrift und
  Klängen stehen im Über-Fenster. Rechts oben am Schreibtisch ein runder
  Knopf wie die Walzenknöpfe mit ×, „Schreibmaschine beenden“ (Tom) —
  bleibt beim Blättern stehen (`modAusKnopf`); darunter ein zweiter Knopf
  „Schreibmaschine im Vollbild“ — Fokusmodus ohne Leisten plus echtes
  Vollbild (`smVollbild`), Esc oder derselbe Knopf beenden beides. Beide
  halb durchsichtig, beim Überfahren voll sichtbar (Tom). Farbband: ein SVG-Filter lässt die
  Tinte ausfransen und ungleich decken, Regler „Farbband“ von frisch bis
  abgenutzt. Tippgeräusche aus Aufnahmen einer echten Schreibmaschine
  (Tom: die im Programm erzeugten Klänge blieben unecht, auch nach zwei
  Runden Hörproben). Quellen auf Freesound, alle CC0 und damit auch beim
  Verkauf frei: Anschlag yottasounds #380138, Wagenrücklauf ramsamba
  #318686, Glocke ramsamba #318687 — aufbereitet zu Mono, 32 kHz, 16 bit,
  eingebettet (192 KB), nichts wird nachgeladen. Abwechslung wie an der
  Maschine: jeder Anschlag minimal anders in Tonhöhe und Stärke, nie
  zweimal gleich; Großbuchstaben tiefer und schwerer; Leertaste dumpf und
  kurz; schnelles Tippen flacher; kleiner Raumklang. Kein wandernder
  Stereoklang — die Typenhebel schlagen immer in der Mitte an. Leise
  voreingestellt (25 %), damit es nicht ablenkt; die Glocke (einmal je
  Zeile im letzten Achtel, `smGlockePruefen`) ist ein eigener Schalter und
  aus (Tom). Wer die Mods schon an hatte, wird einmal auf diese Vorgaben
  gesetzt. Schalter „Tippgeräusche“, „Glocke“, Regler „Lautstärke“.
  Nur am Bildschirm: `modSchriftPause()` gibt Drucken, PDF, dem Schriftfeld
  und `schriftNormalisieren` die echte Schrift. Auch die Druckvorschau
  (`modVorschauPause`) zeigt ohne Mod: sonst teilte sie mit Courier New auf,
  zeigte aber die echte Schrift — Umbrüche passten nicht, eine Überschrift
  rutschte in die Kopfzeile, das Papier war gelblich (Tom). Geprüft: gleiche
  Seiten und Positionen mit und ohne Mod. Im Druck ist die Walze nicht nur
  unsichtbar, sondern weg — sonst hielte sie ihren Platz und schöbe Seite 1
  nach unten. Geprüft an echten PDFs mit und ohne Mod: Zeile für Zeile
  gleich. Vor Druckvorschau, Drucken (Menü, Palette) und PDF erscheint
  ein kleiner Hinweis (`modHinweis`): die Vorschau zeigt das Dokument in
  der echten Schrift mit deren Umbrüchen, „ohne den Mod „…““ — allgemein
  formuliert, damit er für jeden künftigen Mod passt. „Nicht mehr
  anzeigen“ merkt sich `S.settings.modHinweisAus`. Strg+P läuft ohne
  Hinweis, dort öffnet der Browser seinen Dialog sofort. Ein Röhrenbildschirm-Mod war zwischendurch gebaut und ist auf
  Toms Wunsch wieder entfernt (zu anstrengend für die Augen). Gemessen beim Tippen 22 ms je Bild (ohne Mod 16).
  Solange die Schreibmaschine an ist, ist das Schriftfeld gesperrt
  (`smSchriftfeld`, auch nach jedem Neuaufbau der Symbolleiste): es zeigt
  weiter die echte Schrift, ein Hinweis erklärt, dass sie im Dokument
  bleibt und beim Drucken und Speichern gilt. Die Größe bleibt frei (Tom).
  `S.settings.sm` {an, farbband, ton, laut}. Mods-Fenster neu geordnet: je
  Mod Hauptschalter, darunter Regler mit Wert, dann Schalter.
- **„Alle Befehle“ überarbeitet** (Toms Wahl „alles“): Vorher fehlten
  Rechtschreibprüfung, Schreibziel, Wortwiederholungen, Text bereinigen,
  Hilfe, Unterschrift und „Speichern als“ ganz, die Namen wichen von den
  Menüs ab („Als PDF exportieren“), leer geöffnet standen die ersten 40 von
  112 Einträgen in Code-Reihenfolge da (17 davon „Schema: …“), und die
  Suche fand „odt“ in „Fokusmodus umschalten“, weil sie verstreute
  Buchstaben gelten ließ. Jetzt:
  - Leer geöffnet oben „Zuletzt benutzt“ (fünf, `S.befehleZuletzt`), darunter
    alles nach den Menüs gruppiert: Datei, Bearbeiten, Einfügen, Format,
    Ansicht, Tools, Notizen, Glossar.
  - Namen wie im Menü, darunter klein der Menüpfad, wo er mehr sagt als die
    Gruppe („Datei › Speichern als“ bei „PDF-Dokument“).
  - 123 Befehle; lange Unterlisten (Farbschemata, Zeilenabstände, Notizen,
    Glossarbegriffe, zuletzt verwendete Dateien, andere Reiter) erscheinen
    nur beim Suchen.
  - Suche über Name, Suchwörter (deutsch und englisch, z. B. „dunkel“,
    „export“, „spell“) und Pfad; Treffer am Namensanfang zuerst, mehrere
    Wörter müssen alle treffen, der getroffene Teil fett. `befehlTreffer`
    ersetzt `fuzzy`.
  - Schalter zeigen „an“/„aus“, Fußzeile mit der Tastenbedienung, die Liste
    hat eine feste Höhe, damit das Fenster beim Tippen nicht springt.
- **Zuletzt verwendet** (Tom, wie Word und LibreOffice): Dateien, die man
  geöffnet oder gespeichert hat, stehen im Startfenster (alle Reiter
  geschlossen) und unter Datei › Zuletzt verwendet ›. Das Startfenster wird
  dann zweispaltig — links „Neues Dokument“ und „Datei öffnen…“, rechts die
  Liste mit Dateityp, Name, Ordner (die letzten zwei Stufen, ohne den
  Benutzerordner) und einem Datum wie „heute 14:20“, „gestern“, „28.10.“;
  Sprache und Farbschema als kleine Zeile darunter. Ohne Liste (allererster
  Start, Firefox) bleibt es beim bisherigen Fenster. Einträge einzeln (×,
  Entf) oder alle entfernen, Suche ab neun Einträgen, Pfeiltasten und
  Eingabe; im Menü die neun jüngsten, die Ziffer öffnet. Fehlende Dateien
  stehen durchgestrichen da („Nicht gefunden – verschoben oder gelöscht?“).
  Eine schon offene .docx/.odt/.rtf öffnet keinen zweiten Reiter.
  - Desktop: Pfad, gelesen über zwei neue Brückenaufrufe `readPath` und
    `pathsExist` — main.js lässt nur Dokument-Endungen und echte Dateien zu.
  - Browser (Chrome/Edge): Datei-Handle in der IndexedDB (`zuletzt:<id>`),
    beim Öffnen einmal die Frage nach dem Lesezugriff.
  - `S.zuletzt` höchstens 15 Einträge; Sicherungen (.pqw) zählen nicht,
    Dateien, die sich nicht laden ließen, auch nicht.
  - Das Willkommensfenster des allerersten Starts trägt dieselbe Kopfzeile
    mit Programmsymbol („Willkommen bei PureQuill Writer“, `ST_LOGO`) und
    dieselben Knopfsymbole; seine Links bleiben blau, damit „Einstellungen ›
    Speichern“ und die Hilfe beim ersten Start auffallen. Abstände dort
    vereinheitlicht (Tom): Sprache und Farbschema hatten über dem Feld 8,
    darunter 12 Pixel und dazu Außenabstände von 12 und 14 — jetzt 14 über
    und unter jedem Feld, 16 an den Linien zu Frage und Fußtext. Die
    Auswahl von Sprache und Farbschema ist gleich breit und steht bündig
    übereinander, beide bis zur Kante der Knöpfe und gleich hoch; die
    Farbvorschau sitzt im Kasten des Farbschemas vor dem Namen (Toms Wahl
    gegen „dahinter“; die Namen beginnen so genau untereinander). Auch der längste Name
    („Neblina ensolarada“) passt ganz hinein. Im Sprachkasten steht davor im
    selben Format (36×21) die Flagge der Sprache (`FLAGGE`, eingebettete
    SVG); Englisch, Spanisch und Portugiesisch nach unserer Fassung und den
    Store-Einträgen: USA, Spanien, Brasilien.

### Geändert

- **Rechtsklick-Menü so dicht wie Word, mit farbigen Symbolen** (Tom): An
  Toms Bildschirmfotos gemessen hat Word 24 px je Eintrag, LibreOffice
  20 px; unseres hatte 31 px mit 14-px-Schrift und Trennlinien von 9 px —
  das Menü war 405 px hoch, jetzt 302 px. `.menu.ctx` (auch die
  Untermenüs): 24 px je Eintrag, 13-px-Schrift, Trennlinien 5 px. Jeder
  Eintrag hat ein Symbol im Stil der Tabelleneinträge (`KTX_ICO`): Kontur in
  der Farbe des Schemas, Akzent nach Bedeutung — blau bearbeiten, rot
  wegnehmen, gelb Ablage und Notizen, lila Absatz, grün hinzufügen, türkis
  Glossar. Ausgegraute Einträge zeigen das Symbol blass. Auf Toms Wort
  dieselbe Dichte und ebensolche Symbole auch in den Menüs oben
  (`MENU_ICO`, `menuSymbole()`); eingeschaltete Einträge (Seitenränder,
  Notizen am Rand, Schreibziel, automatische Zwischenstände …) zeigen statt
  des Häkchens einen Rahmen ums Symbol wie LibreOffice (Datei, Ansicht, Einfügen, Format,
  Tools), damit es nicht zwei Menügrößen gibt.
- **Schreibziel mit „Ziel starten“ und „Ziel beenden“ statt Häkchen** (Toms
  Wahl „A“): Bisher schaltete ein Häkchen „Ziel aktiv“ das Ziel ein — wer
  nur eine Zahl wählte, hatte kein Ziel und merkte es nicht. Ohne Ziel
  stehen unten „Schließen“ und „Ziel starten“; läuft es, trägt der Titel
  das Schildchen „läuft“, unten stehen links abgesetzt „Ziel beenden“,
  rechts „Neu beginnen“ (vorher „Zurücksetzen“ neben dem Fortschritt) und
  „Fertig“. Die Knöpfe nehmen dem Zahlenfeld den Fokus nicht und lesen die
  getippte Zahl selbst — sonst baute das change beim Verlassen des Feldes
  den Dialog neu, bevor der Klick ankam. Texte und Hilfe in sieben Sprachen.
- **Klick auf die Zeichenzahl öffnet „Wörter zählen“**, wie schon die
  Wortzahl.
- **Notizenzahl in der Statuszeile zählt nur dieses Dokument und führt zu
  seinen Notizen** (Toms Wahl): Bisher stand dort die Zahl aller Notizen
  aus allen Dokumenten, neben Wort- und Seitenzahl dieses Dokuments las sie
  sich wie dessen Notizen. Jetzt zählt sie die hier angehefteten
  (`notizHinweis`), mit Einzahl („1 Notiz“, polnisch auch 2–4/5+), und ein
  Klick öffnet die Notizen-Ansicht mit „Im ausgewählten Dokument“ — bei 0
  mit „Alle“.

### Behoben

- **Abschnitt verschieben am Dokumentanfang ließ sich nicht rückgängig
  machen**: Zog man in der Gliederung das erste Kapitel nach unten (oder
  ein anderes an den Anfang), nahm Strg+Z nur das davor Getippte zurück.
  `schrittEnde()` setzt den neuen Stand per `insertHTML` ein und braucht
  dafür einen Absatz als Rand; am Dokumentanfang steht aber die
  Überschrift, und Chrome legt an einer Überschrift als Rand alles in sie
  hinein (`<h1><p>…</p></h1>`) — gleich, wie man markiert (am 2026-11-02 rund
  zwanzig Varianten durchgemessen, auch vorübergehend gesperrte Ränder; vor
  einem gesperrten ersten Block verweigert Chrome den Befehl ganz). Eine
  einzelne Überschrift ersetzt Chrome dagegen sauber. Jetzt werden die
  Überschriften am Rand einzeln ersetzt, bis der Rest einen Absatz als Rand
  hat; die so entstehenden Browserschritte bündelt `schrittGruppen`:
  landet Rückgängig oder Wiederholen auf einem Zwischenstand, geht es gleich
  weiter — mit Strg+Z/Strg+Y wie über das Menü. Gilt für jeden Befehl,
  betrifft auch Unterabschnitte ohne Absatz davor (zwei H2 direkt unter
  der H1 tauschen). Weiter ohne Rückgängig, wie bisher: wenn zwischen den
  Überschriften gar kein Absatz steht (leere Kapitel) oder Liste/Tabelle
  den Rand bilden.
- **Überschriften aus Webseiten kamen als Fließtext an** (Tom, Goethe-
  Onlinekurs): Der Kapiteltitel war dort ein Absatz mit `font-size:large`
  und Fett, „Schritt 1:“ ein `<h5>` mit abgeschaltetem Fett — das Programm
  kennt nur Überschrift 1–4. Weil das Einfügen fremde Schriftgrößen verwirft,
  blieb fetter Fließtext. `pasteUeberschriften()` läuft jetzt, solange die
  Stile noch dastehen: h5/h6 werden Überschrift 4, Schriftstärke und -stil
  der Quelle fallen an Überschriften weg; ein kurzer Block ohne Satzende
  wird Überschrift, wenn er `role="heading"` trägt, deutlich größer ist als
  der Fließtext der Quelle (ab 1,3-fach, fett ab 1,1-fach) oder fett ist
  und eine Klasse wie „title“ hat. Nur fett in normaler Größe bleibt fett.
  Die Ebene liegt eine Stufe über der höchsten echten Überschrift des
  Ausschnitts, sonst nach Größe 2 oder 3. Am echten Goethe-Text geprüft:
  Titel → Überschrift 3, „Schritt 1–3“ → Überschrift 4.
  Dieselbe Regel jetzt auf allen Wegen (`ueberschriftenKappen`): Beim
  Öffnen von HTML blieben h5/h6 stehen — ohne Formatvorlage, nicht in
  Gliederung und Verzeichnis —, und Markdown erkannte `#####`/`######` gar
  nicht, „##### Titel“ stand wörtlich als Absatz da. Word, .doc und .odt
  kappten schon auf 4.
- **Startfenster auch mit Notizen** (Tom): Wer Notizen oder ein Glossar
  hatte, alle Reiter schloss und das Programm beendete, bekam beim nächsten
  Start statt des Startfensters ein leeres, unbenanntes Dokument —
  `isTrulyEmpty()` zählte Notizen und Glossar mit. Jetzt zählt nur, ob ein
  Dokument offen ist; wer zuletzt in der Notizen- oder Glossaransicht war,
  landet weiter dort.
- **Klicks in der Statuszeile kamen nicht an** (Tom: Zielbalken öffnet das
  Schreibziel nicht): Der Klick nimmt dem Text den Fokus, das baut die
  Statuszeile neu, und Chrome schickt keinen click, wenn das gedrückte
  Element beim Loslassen nicht mehr im Dokument steht. Betraf Zielbalken,
  Wort- und Zeichenzahl, solange die Schreibmarke im Text stand. Die Zeile
  merkt sich jetzt beim Drücken das Element und gibt den Klick beim
  Loslassen an dessen Nachfolger mit derselben id weiter.
- **Zahlenfeld der Kopf-/Fußzeilenleiste in dunklen Schemata unsichtbar**
  (Tom): „Von oben“/„Von unten“ hatte keinen eigenen Hintergrund, der
  Browser malte es weiß, und die helle Schrift von Enzian, Tinte, Zyan,
  Bernstein und Phosphor stand mit Kontrast 1,1–1,8 darauf. Eingabefelder
  aller Kontextleisten (`.imgbar`) nehmen jetzt Papier, Tinte und Linie des
  Schemas; gemessen über alle 17 Schemata mindestens 9,35:1.

---

## 1.5.0 — 2026-10-28

Gebaut aus `3142a8e` (Versions-Commit `1ce1679` plus die Übersetzung der
Notizkarten-Knöpfe). Browser-Fassung, Linux-Pakete und Website am
2026-10-28 live, am selben Tag im Store freigegeben. Store-Texte,
Bildunterschriften und Bilder dazu neu (suvantra-site dd24e52, 3940897).

### Behoben (Tabellen und Kopfzeilen wie in Word)

- **Zellfarben und Zellrahmen wie in Word** (Toms Goethe-Checkliste, ein
  echtes .doc): Bisher las PureQuill aus keinem Format Schattierung oder
  Rahmenfarbe. Die Kopfzeile der Tabelle hatte weiße Schrift auf Grün, das
  Grün fehlte, also war sie unsichtbar. Jetzt kommen Schattierung, Rahmen
  je Zellseite (Breite, Art, Farbe, „keine Linie“) und die Tabellenbreite
  aus .doc, .docx (direkt und aus Tabellenvorlagen mit Kopfzeile und
  gebänderten Zeilen samt deren Schriftfarbe), .odt und .rtf an. Beim
  Speichern schreiben alle drei Exporter sie zurück. Neue Zeilen und
  Spalten übernehmen das Format der Nachbarzelle, wie in Word.
- **Zeilenhöhe in Tabellen wie in Word**: Zellabsätze behalten Abstand vor
  und nach, Ausrichtung und Zeilenabstand (vorher stand Zelltext immer
  links und ohne Abstand). Formatierte Zellen haben Words Innenabstand
  (oben/unten 0, seitlich 0,19 cm). Der letzte Absatz einer Zelle ohne
  eigenen Abstand geht beim Speichern mit 0 hinaus, so wie PureQuill ihn
  zeigt.
- **.doc: ohne Angabe 0 pt nach dem Absatz**, wie Word. Vorher galt dort
  PureQuills eigener Abstand, und Leerzeilen standen weiter auseinander.
- **Kopf- und Fußzeile mit Logo und Format aus .doc, .odt und .rtf**:
  Bisher kam nur der nackte Text an, ausgerichtet nach dem ersten Absatz
  (beim rechtsbündigen Goethe-Logo stand deshalb aller Text rechts). Jetzt
  kommen Bilder im Text und frei verankerte Bilder (Blatt-, Rand- oder
  Absatzbezug) sowie Fett, Kursiv, Farbe und Größe je Zeile an, gerechnet
  wie beim Word-Leser (`hfAusAbsaetzen`). Beim Speichern als .odt oder .rtf
  bleiben Logo und Format jetzt erhalten; vorher ging das Logo verloren.
- **Kopf- und Fußzeile in der Dokumentschrift, schwarz** (Toms Wahl „immer
  wie in Word“): bisher immer Georgia 9 pt in Grau. Jetzt Schrift des
  Dokuments in 85 % seiner Größe, so wie Leser und Exporter ohnehin rechnen
  (`hfGroessePx`, `hfSchrift`) — auch im Bearbeitungsfeld und bei der
  Bandhöhe.
- **Keine Leerzeile mehr um Kopf-/Fußzeilen mit Tabulator**: Eine Zeile mit
  Tab (etwa „Copyright … ⇥ Seitenzahl“) ist ein eigener Block; das <br>
  davor und danach ergab je eine leere Zeile, die es in Word nicht gibt.
  Die Unterstrich-Linie der Goethe-Fußzeile lief in Georgia über den
  rechten Rand hinaus; in der Dokumentschrift endet sie dort wie in Word.
- **Formatierung entfernen ohne Auswahl wie in Word** (Toms Frage): steht
  die Schreibmarke mitten in einem Wort, verliert das ganze Wort seine
  Zeichenformatierung, die Marke bleibt an ihrer Stelle. Eine Meldung
  „kein Text ausgewählt“ gibt es bewusst nicht — der Befehl wirkt ohne
  Auswahl auch auf den Absatz, wie in Word. Hilfe in 7 Sprachen.
- **„Notiz einfügen“ neu gestaltet** (Toms Wahl „A“, bisher Rechtsklick ›
  „Notiz anheften“): Das Fenster hatte ein einziges Feld „Notiz suchen oder
  neue anlegen“ — man wusste nicht, ob man sucht oder schreibt, der Text
  wurde nur der Titel, Knöpfe fehlten. Jetzt wie „Kommentar einfügen“ in
  Word: oben die markierte Stelle, darunter ein Schreibfeld, Farbwahl,
  Abbrechen/Notiz einfügen (auch Strg+Enter); eine vorhandene Notiz wählt
  man über den aufklappbaren Teil „Vorhandene Notiz mit dieser Stelle verknüpfen“. „1 Stelle“
  statt „1 Stellen“. Hilfe in 7 Sprachen.
- **Notiz anheften zerstörte Tabellen** (Toms Goethe-Checkliste): Ließ sich
  die Markierung nicht in einem Stück umschließen (etwa bis in die nächste
  Zelle, wie nach einem Dreifachklick), schnitt der Rückfall den Inhalt
  heraus und setzte ihn samt Zellen in die Markierung. Jetzt bekommt jedes
  Textstück im Bereich seine eigene Markierung, der Text bleibt, wie er war;
  Fortsetzungsstücke (data-forts) zählen nicht als eigene Stelle.
- **Angeheftete Stellen nur beim Zeigen farbig** (Toms Wunsch: viele
  Notizen machten den Text unübersichtlich): Mit Notizen am Seitenrand ist
  eine Stelle nur farbig, solange die Maus auf ihrer Notiz steht oder die
  Notiz gewählt ist. „Ansicht › Markierungen immer zeigen“ (`S.anchImmer`)
  färbt sie dauerhaft; ohne Randspalte sind sie wie bisher immer zu sehen.
  Ersetzt „Markierungen im Text“. Hilfe in 7 Sprachen.
- **Randnotizen: „Lösen“ und „Löschen“ in der Oberflächenschrift** statt
  Schreibmaschinenschrift (wirkte alt), mit Großbuchstaben und dezenter
  Hover-Fläche.
- **Schreibmaschinenschrift überall durch die Oberflächenschrift ersetzt**
  (Tom: „durchgehend“): Tastenkürzel in Menüs, Zähler, Abschnittstitel in
  Einstellungen und Menüs, Seitenzahlen im Inhaltsverzeichnis, Notizangaben
  u. a. — über die Variable `--mono`, die jetzt die Oberflächenschrift
  trägt. Zahlen in gleicher Breite (tabular-nums), wo sie hochzählen; echte
  Festbreite (`--code`) nur noch für Code in der Hilfe.
- **Kopf- und Fußzeile bearbeiten wie in Word** (Tom: „fummelig“): Man
  schreibt direkt auf der Seite statt in einem gerahmten Kasten, der Text
  tritt grau zurück, eine gestrichelte Linie mit Schildchen „Kopfzeile“/
  „Fußzeile“ zeigt die Grenze. Eine feste Leiste unter der Symbolleiste
  ersetzt die schwebende: Seitenzahl (auch „Seite X von Y“), Datum, Titel,
  Bild, Erste Seite anders, Gerade Seiten anders, Abstand von oben/unten,
  Zur Fußzeile/Kopfzeile, Weitere Einstellungen und „Kopf- und Fußzeile
  schließen“. Die zwei Ziehkanten sind weg. Fett, Kursiv, Unter-/Durch-
  gestrichen und Ausrichtung gehen über die normale Symbolleiste, der Rest
  ist ausgegraut. Enter = neue Zeile, Umschalt+Enter = Umbruch, Tab =
  Tabulator; beenden mit Esc, Doppelklick in den Text oder Schließen — ein
  einfacher Klick in den Text beendet nicht mehr versehentlich.
- **Felder in der Kopf-/Fußzeile zeigen beim Schreiben ihren Wert** (Tom:
  „wieso wird das nicht ausgefüllt?“): Seitenzahl, Gesamtseiten, Titel und
  Datum erscheinen wie Felder in Word mit dem Wert der Seite statt als
  `{page}` — wie gedruckt, grau nur beim Zeigen oder Markieren; Felder
  nehmen Fett, Farbe usw. an wie Text (auch gespeichert), Getipptes davor
  oder dahinter bleibt außerhalb, ein überschriebener Wert wird Text; gespeichert bleibt der Platzhalter. Die
  Symbolleiste zeigt in der Kopfzeile Fett, Ausrichtung usw. der Stelle an
  (vorher blieb „Linksbündig“ markiert).
- **Doppelklick auf die Kopf-/Fußzeile trifft immer** (Tom): Der Bereich
  zählte nur bis zum Seitenrand aus dem Seitenformat; reichte die Kopfzeile
  (etwa mit Logo) tiefer, traf ein Doppelklick auf ihren Text daneben. Jetzt
  gilt ihre tatsächliche Höhe (hfRandPx), und der Doppelklick wird am ganzen
  Blatt statt nur am Textkörper abgefangen.
- **Fußzeile springt beim Öffnen nicht mehr** (Tom): Das Bearbeitungsfeld
  war durch Innenabstand und Chromes Wortumbruch in bearbeitbaren Feldern
  schmaler als die gezeichnete Zeile — die Unterstrichlinie brach um, alles
  rutschte eine Zeile tiefer. Jetzt deckt es die Zeile genau ab und richtet
  sich an ihr aus (hfFeldAnZeile); Zeilen mit Tabulator stehen auf einer
  Grundlinie wie in Word (vorher oben bündig, beim Bearbeiten wirkte der
  Zeilenabstand dadurch größer).
- **Schriftart, Schriftgröße, Schriftfarbe und „Formatierung entfernen“ in
  Kopf- und Fußzeile** (Tom): über die normale Symbolleiste, die Felder
  zeigen die Werte der Stelle; Größe in em der Kopfzeilenschrift. Lesen
  (.docx/.doc/.odt/.rtf) und Schreiben (alle drei) mit Schriftart.
  Felder bleiben bei „Formatierung entfernen“ Felder.
- **Leere Zeilen am Ende der Kopf-/Fußzeile halten Abstand wie in Word**
  (Tom: „ja, wie in Word“); bisher wurden sie beim Lesen und Bearbeiten
  entfernt, die Tabelle auf Seite 2 klebte an der Kopfzeile. Das
  Abschluss-Absatzzeichen jedes .doc-Teiltextes zählt nicht mit.
- **Seitenaufteilung wie Word** (Toms Checkliste: eine Tabellenzeile fehlte
  auf Seite 1): leere Absätze haben die Größe ihrer Absatzmarke (alle Leser,
  alle Exporter); Kopf-/Fußzeile mit natürlicher Zeilenhöhe der Schrift
  statt 1,3, Zeilen in einheitlicher Größe so hoch wie diese Schrift, leere
  Zeilen in ihrer Größe; ohne 2-mm-Zuschlag unter einer tiefen Kopfzeile;
  Druck/PDF in Dokumentschrift statt Georgia 9 pt. Gemessen gegen
  LibreOffice: Titel 47,9 (48,7) mm, Tabelle 71,1 (70,8) mm, letzte Zeile
  auf Seite 1 gleich.
  Umlauf-Prüfung: das Gelesene wird jetzt mit seinen eigenen Fußnoten
  umbrochen (vorher mit denen des Originals, deren Kennung nicht passte —
  der Fußnotenplatz fehlte, ein freies Bild landete 11 mm daneben).
- **Handy: Symbolleiste zeigt, dass sie weitergeht** (Toms Wahl „A“): am
  Rand verblasst die Leiste mit „›“ bzw. „‹“, Antippen schiebt weiter; die
  Pfeile erscheinen nur, wo noch Symbole verborgen sind.
- **Notizkarten auf Französisch und Spanisch: zwei gleiche Knöpfe**: „lösen“
  (nur die Textstelle trennen) und „löschen“ (Notiz weg) hießen dort beide
  „supprimer“ bzw. „eliminar“. Jetzt „détacher“ und „desvincular“; dazu
  „1 endroit“ statt „1 emplacement“, das in der Kartenzeile umbrach.
  Aufgefallen bei den neuen Store-Bildern.
- **Tabellenvorlage: „Erste Spalte hervorheben“ wie in Word** (Tom fragte,
  ob die Kopfzeile fetter oder größer sein sollte): Word setzt die Kopfzeile
  seiner Vorlagen fett (auf Farbe weiß), aber nicht größer — so war es hier
  schon. Gefehlt hat Words Häkchen „Erste Spalte“, dort standardmäßig an:
  jetzt im Vorlagenmenü zwischen Kopfzeile und Bänderung, standardmäßig an,
  erste Spalte fett ohne eigene Farbe (data-tvs, als direkte Formatierung,
  bleibt in .docx/.odt/.doc). Bestehende Tabellen ändern sich erst beim
  erneuten Wählen einer Vorlage. Hilfe in 7 Sprachen.
- **Kopf-/Fußzeile: Tab springt beim Bearbeiten nicht mehr** (Tom: „vor
  dem Klick ist die Seitenzahl zentriert, nach dem Klick linksbündig“):
  Das Bearbeitungsfeld zeigte einen Tab als rohes Zeichen. Jetzt wird er
  dort wie im Fließtext ein Platzhalter (.wtab) mit der Breite bis zum
  Stopp (hfTabsImFeld, tabsSetzen) — dieselben Stopps wie in der Anzeige,
  eigene aus Word oder sonst Mitte und rechter Rand. Ein neu getippter Tab
  wird sofort umgewandelt, die Schreibmarke steht danach hinter ihm (im
  nicht bearbeitbaren Platzhalter ging das Getippte sonst verloren).
  Gespeichert wird weiter der schlichte Tab. Gemessen: Seitenzahl vor und
  im Feld an derselben Stelle (±1 px), auch zentriert ohne Tab.
- **Einstellungen: Zurücksetzen an seinem Platz und klar benannt** (Tom):
  „Auf Werkszustand zurücksetzen“ stand in der Fußleiste jeder Seite und
  war leicht mit „Standardwerte wiederherstellen“ unter Neue Dokumente zu
  verwechseln. Jetzt am Ende von Allgemein als „Alle Einstellungen
  zurücksetzen“ mit Erklärung (die Sätze des Bestätigungsfensters) und
  rotem Knopf; das Bestätigungsfenster heißt ebenso. Unter Neue Dokumente
  „Vorgaben für neue Dokumente zurücksetzen“ mit den Werten darunter.
  Die Fußleiste trägt nur noch „Schließen“. Zwei Namen neu in 6 Sprachen,
  die alten Einträge ersetzt.
- **Einstellungen: Ein/Aus-Zeilen wie in Words Optionen** (Tom: „sieht
  etwas komisch und nach links gestaucht aus“, Wahl „A“): Kästchen vorn,
  Titel fett, Erklärung darunter über die ganze Breite, die ganze Zeile
  anklickbar. Vorher standen Kästchen und Satz zusammen in der 210 px
  schmalen rechten Spalte, die Mitte blieb leer. Gilt für Autokorrektur und
  die Haken unter Allgemein; Auswahllisten bleiben rechts. Die Ausnahmen der
  Großschreibung stehen als Kasten direkt darunter und treten zurück, wenn
  die Großschreibung aus ist. Keine neuen Texte.
- **Tabelleneinzug wie in Word**: Im Goethe-Dokument stand die Tabelle
  5,4 pt zu weit rechts. Word rückt Tabellen älterer Dateien um den
  Zellabstand nach links, damit der Zelltext auf der Linie des
  Fließtexts beginnt. Mit echtem Word geprüft: In Dateien mit
  Kompatibilitätsstufe 15 (ab Word 2013) misst tblInd bis zur Kante,
  davor bis zum Zelltext; PureQuills eigene .docx öffnet Word mit Stufe 12.
  Neu als margin-left an der Tabelle (pt mit Zoom, auf 0,1 pt gerundet).
  - Lesen: .doc und .rtf aus der linken Zellkante (rgdxaCenter[0] bzw.
    \trleft), .odt aus fo:margin-left, .docx aus tblInd je nach
    Kompatibilitätsstufe (settings.xml) und linkem Zellabstand.
  - Schreiben: .docx mit tblInd plus Zellabstand und erstmals mit
    tblCellMar — bis dahin hatten PureQuills Tabellen in Word nur 0,5 pt
    Zellabstand. .odt mit fo:margin-left, .rtf mit \trleft samt
    verschobenen Zellgrenzen.
  Ergebnis Goethe, Zelltext Spalte 1/2/3: Word 70,9/250,6/315,6 pt,
  PureQuill 71,6/250,5/315,2 (vorher 77,0/255,9/320,6). Die übrigen
  0,7 pt in Spalte 1 sind der halbe Pixel der aufgerundeten Rahmenlinie.
  Umlauf je 53/53 (neues Merkmal „Tabelleneinzug“). LibreOffices eigener
  RTF-Export rechnet die halbe Rahmenbreite in \trleft ein (−99 statt −108),
  LO-RTF deshalb 49/53.
- **Tabstopps in Kopf- und Fußzeile wie in Word**: Die Seitenzahl der
  Goethe-Fußzeile stand 14 pt neben Words Stelle — PureQuill setzte den
  Teil nach dem Tab immer in die Mitte der Zeile, Word an den Stopp der
  Vorlage „Fußzeile“ (zentriert bei 8 cm). Neu `v.tabs` (wie data-tabs,
  „c4536 r9540“ in Twips). Gelesen aus .docx (w:tabs samt Vorlagenkette,
  „clear“), .doc (sprmPChgTabs, neu), .odt (style:tab-stops) und .rtf
  (\tqc/\tqr/\tx); angezeigt und gedruckt an genau dieser Stelle; geschrieben
  in .docx, .odt und .rtf — ODT und RTF schrieben in Kopf-/Fußzeilen bisher
  gar keine Stopps, LibreOffice nahm dort die Standardstopps alle 1,25 cm.
  Stopps, die der bisherigen Regel entsprechen (Mitte, rechter Rand), werden
  nicht gemerkt, damit der Umlauf zeichengleich bleibt. Goethe: Seitenzahl
  bei x = 295,4 pt, Word 295,6. Umlauf je 52/52 (neues Merkmal
  „Fusszeile Tabstopps“, auch über LibreOffices .doc), Hilfe in 7 Sprachen.
- **Druck bricht Tabellen wie Bildschirm und Word um**: Den echten Druckweg
  der Desktop-Fassung nachgebildet (paginate, stripScreenPagination,
  printFrame, setPrintPage, printToPDF mit den Optionen aus main.js) und
  mit Words PDF verglichen. Chromium zerteilte eine Tabellenzeile am
  Seitenende (Goethe-Dokument: Seite 1 mit 15 statt 14 Zeilen, die letzte
  halb abgeschnitten), der Bildschirm nicht — jetzt `tr{break-inside:avoid}`
  im Druck, wie Word bei einzeiligen Zellen. Damit entfällt auch der 6-px-
  Spielraum des Tabellenumbruchs: an 24 Tabellen gemessen, 12 davon knapp an
  der Grenze — ohne Spielraum Bildschirm und Druck überall gleich, mit ihm
  zeigte der Bildschirm dort eine Zeile weniger als der Druck. Goethe .doc
  und .odt: Bildschirm, Druck und Word je 14/17/3.
- **Tabellen: Überschriften wiederholen wie in Word** (Tom am Goethe-
  Dokument: Word und LibreOffice zeigen die Kopfzeile der Tabelle auf jeder
  Seite wieder, PureQuill fing Seite 2 mit „Aufgabe 49“ an). Gelesen und
  geschrieben in .docx (w:tblHeader), .odt (table:table-header-rows), .doc
  (sprmTTableHeader, nur lesen) und .rtf (\trhdr); am Bildschirm eine
  Anzeige-Kopie nach jedem Seitenwechsel in der Tabelle (tr.pgzeile.pgkopf,
  wird nie gespeichert), im Druck über ein <thead>, das Chromium selbst
  wiederholt. Schalter: Rechtsklick › „Überschriften wiederholen“ (mit
  Häkchen, ein Rückgängig-Schritt); eingefügte Zeilen innerhalb der
  Überschrift gehören dazu. Gegen Word gemessen: Überschrift auf Seite 2
  bei 137 pt wie dort. Umlauf je 51/51 (neues Merkmal im Prüfdokument);
  LibreOffices eigener RTF-Export lässt die Markierung weg (LO-RTF 48/51),
  gelesen wird sie von LibreOffice aus unserer RTF richtig.
- **Seitenumbruch wie Word: Zeilenhöhe, Fußzeile, ODT-Abstände** (Tom: „wie
  können zeilenhöhen anders sein, wenn wir überall dieselben werte setzen“).
  Goethe-Dokument jetzt 14/17/3 Tabellenzeilen je Seite wie Word und
  LibreOffice (vorher 14/16/4, die .odt 12/16/6). Gefunden, gegen Words
  eigene Angaben (COM) und Verdanas Metriken nachgerechnet:
  (1) natürliche Zeilenhöhe bei 100 px gemessen — Chromium rundet Ober- und
  Unterlänge auf ganze Pixel, Verdana ergab 1,22 statt 1,2153; jetzt bei
  1000 px. (2) Ein 0,5-pt-Zellrahmen (0,67 px) wird bei 100 % Skalierung als
  ganzer Pixel gezeichnet; `randAusgleich()` nimmt den Überschuss in der Zelle
  wieder zurück (data-rk, nur Anzeige, nie gespeichert). Zeile jetzt
  37,863 pt, Word 37,86. (3) Das Seitenzahlfeld der Fußzeile stand ohne
  Format neben dem 7-pt-Text; die Zeile galt als gemischt und wurde in der
  Grundgröße gesetzt — Fußzeile 2,9 pt höher als in Word. Die Leser für
  Word, .doc und ODT geben dem Feld jetzt das Format seines Ergebnisses,
  und ein bloßer Platzhalter ohne eigene Größe nimmt die der Zeile (hilft
  auch schon geöffneten Dokumenten). (4) ODT: ohne fo:line-height gilt
  „einfach“ (war 1,15), ohne Abstand danach 0 pt, und Absätze in
  Tabellenzellen zählen nicht für den Abstand des Dokuments (wie beim
  .doc-Leser) — jede Zeile war 2 pt zu hoch, die Leerabsätze vor der
  Tabelle hatten je 12 pt zu viel.
- **Rückgängig und Wiederholen greifen bei jeder Änderung** (Tom: „vor und
  zurück sollte bei allen änderungen greifen“): gemessen fielen 18 von 30
  Befehlen durch — Strg+Z übersprang sie und nahm das davor Getippte
  zurück: Absatzformat, Zeilenabstand, Abstand vor/nach, Einrücken,
  Aufzählung/Nummerierung, Titel, Linie, Fußnote, Endnote, Inhalts- und
  Abbildungsverzeichnis, Bildlage, Bildunterschrift, Bild löschen,
  Ersetzen; Schriftart und -größe ließen sich weder sauber zurücknehmen
  noch wiederholen, Hervorhebung brauchte zwei Strg+Z. Jetzt ist jeder
  Befehl genau ein Schritt, auch Link bearbeiten/entfernen, Notiz anheften,
  Listenstil, Rechtschreibung und Bereinigen (Ersetzen), Block löschen,
  „/“-Befehle sowie Ziehen mit der Maus (Spaltenbreite, Zeilenhöhe,
  Bildgröße, freies und umflossenes Bild). Eine eben angelegte und leer
  verworfene Fußnote/Endnote hinterlässt keinen Schritt. Prüfung: 36 Fälle
  je Rückgängig, Wiederholen und das davor Getippte.
- **Tabellenvorlagen, farbige Tabellensymbole, Rechtsklick wie Word** (Tom:
  „die tabelle ist ja grün in den zellen. so was sollten wir auch
  hinbekommen“): neue Galerie „Tabellenvorlage“ (Gitternetz, Grün, Blau,
  Orange, Grau, Schlicht — Farben aus Words Gitternetztabelle 4) mit den
  Häkchen „Kopfzeile hervorheben“ und „Gebänderte Zeilen“. Geschrieben als
  direkte Zellformatierung, bleibt also in .docx/.odt/.doc erhalten. Die
  Tabellensymbole tragen jetzt Farbakzente (Plus grün, Verbinden blau,
  Löschen rot …). Im Kontextmenü stehen die Tabellenbefehle wie in Word
  direkt da statt hinter „Tabelle ›“; Verbinden/Teilen nur, wenn möglich.
  Druck: eine Kopfzelle mit eigener Farbe behält sie.
  Alle Tabellenbefehle (Vorlage, Einfügen, Löschen, Verbinden, Teilen,
  Schattierung, Rahmen, Ausrichtung, Spaltenbreite, Kopfzeile) sind jetzt
  ein normaler Rückgängig-Schritt — vorher übersprang „Zurück“ sie (Tom).
- **Tabellen wie Word** (Tom: „was fehlt, was Word hat“): Zellen verbinden
  und teilen, Schattierung, Rahmen (alle/außen/innen/keine, Stärke, Farbe;
  ohne Markierung für die ganze Tabelle), Ausrichtung in der Zelle (oben/
  Mitte/unten — neu im Datenmodell, gelesen und geschrieben in .docx/.doc/
  .odt/.rtf), Spalten gleichmäßig verteilen, an Seitenbreite anpassen.
  Word-Innenabstand nur noch für Tabellen aus Dateien (data-wz), damit eine
  selbst schattierte Zelle nicht springt. Umlauf je 50/50, Hilfe in 7
  Sprachen.
- **Bild-, Unterschrift- und Tabellenleiste im festen Streifen** (Tom, wie
  die Kopfzeile und Words Registerkarten): unter der Symbolleiste mit Namen
  links, statt über bzw. unter dem Objekt zu schweben und Text zu verdecken.
  Erscheint bei Auswahl, verschwindet beim Klick daneben; die Anfasser am
  Objekt bleiben. Liegt das Ausgewählte unter dem Streifen, rollt die Seite
  es hervor. Immer nur eine Kontextleiste zugleich.
- **Neues Menü „Einfügen“, Format gruppiert** (Tom, 2026-10-27; wie Word
  und LibreOffice): Bild, Tabelle, Link, Seitenumbruch, Fußnote, Endnote,
  Inhalts-/Abbildungsverzeichnis, Kopf- und Fußzeile (öffnet sie auf der
  Seite), Seitenzahlen. Format nur noch Formatierung, in Gruppen Zeichen ·
  Absatz · Listen und Zitat · Seite; Tools nur Werkzeuge, „Unterschrift
  hinzufügen“ bleibt dort (Toms Wunsch). Auch im ☰-Menü am Handy, Hilfe in
  7 Sprachen.
- **Ausrichtung je Zeile in Kopf- und Fußzeile** (wie Word, `v.za`):
  lesen aus .docx/.doc/.odt/.rtf, schreiben in alle drei Formate, Umlauf
  geprüft.
- Umlauf-Prüfung um Zellfarbe, Zellrahmen, Tabellenbreite, Kopfzeile fett
  und Kopfzeilenbild erweitert: Word, OpenDocument, RTF und .doc je 48/48.
  LibreOffice verliert beim RTF-Neuspeichern die Farbe dünner Zellrahmen;
  unsere eigene RTF hat sie.

---

## 1.4.0 — 2026-10-26

Gebaut aus `de869ec` (Versions-Commit). Browser-Fassung, Linux-Pakete und
Website am 2026-10-26 live, am selben Tag im Store freigegeben.

### Geändert

- **Suchen und Ersetzen neu gestaltet** (Toms Wahl „B“, wie Google Docs):
  runde Felder mit Lupe und Zähler im Feld, runde Pfeil-/Schließen-Knöpfe,
  oben Reiter „Suchen | Ersetzen“ wie im Word-Dialog (Toms Wahl „A“; vorher
  klappte ein unauffälliger Textknopf „Ersetzen ▾“ die Zeile auf). Der
  Reiter Ersetzen blendet ein Feld und die Knöpfe „Einmal ersetzen“ und
  „Alle ersetzen“ ein (Toms Benennung; vorher „Ersetzen“/„Alle“), der zweite
  hervorgehoben (Schrift in Papierfarbe, hält in allen 17 Schemata 4,5:1).
  Strg+F öffnet Suchen, Strg+H Ersetzen. Gleitet beim Öffnen herein.
  Treffer-Marken neben dem Rollbalken (`fdMarken`). Behoben: die
  allgemeine `.hit`-Regel der Trefferlisten gab auch den Treffern im Text
  Innenabstand und Linie — der Text rutschte beim Suchen; aktueller Treffer
  jetzt orange mit Rand wie in Chrome.
- **Einstellungen-Symbol als Zahnrad, das sich dreht** (Toms Wahl „D“ aus
  vier Entwürfen): echtes Zahnrad mit acht Zähnen wie in Windows und Word
  statt der Sonne mit Strahlen, Nabe gefüllt in der Farbe des Symbols (erst blau wie die Lupe, Tom wollte schwarz). Beim
  Darüberfahren oder Ansteuern mit der Tastatur dreht es sich einmal um
  45° — eine Zahnteilung, danach steht es wieder gleich da. „Bewegung
  reduzieren“ schaltet die Drehung über die allgemeine Regel ab.
- **Seitenumbruch-Symbol mit Farbakzent** (Toms Wahl „A“ aus drei
  Entwürfen): die gestrichelte Schnittlinie zwischen den zwei Blättern in
  Koralle `#E07052`, wie der Radierer — das Symbol stand als einziges der
  Einfügen-Gruppe ganz grau neben dem farbigen Bild. Der Ton hält 3:1 auf
  hellen und rund 5:1 auf dunklen Leisten.
- **Lupe (Suchen und ersetzen) mit Farbakzent** (Toms Wahl „C“): ein kleiner
  Lichtreflex in `#4A90D9` macht die Lupe als Glas lesbar. Die blaue
  Tönung des Glases ist wieder heraus (Tom: sprang zu sehr heraus, Fassung
  „B · nur Glanz“), auch bei der Lupe im Suchfeld.
- **Rückgängig/Wiederholen als geschwungene Pfeile mit voller Spitze**, wie
  in Word (Toms Wahl „A“; eine Uhr im Pfeilbogen war im Gespräch), und
  beide in einem gemeinsamen Kasten im Rahmen der Felder für Schrift und
  Größe (`.tbkasten`).
- **Zitate wie in Word: „Zitat“, „Intensives Zitat“, „Typografisches
  Zitat“** (Toms Wunsch, Vorbild sollte Google Docs sein — das hat aber gar
  keine Zitatvorlagen, also Word). „Zitat“ mittig, kursiv, gedämpft und
  beidseitig eingerückt; „Intensives Zitat“ in Akzentfarbe zwischen zwei
  Linien; das typografische bleibt links mit großem Anführungszeichen.
  Vorher Akzentlinie links und getönter Block — in der Vorschau des
  Absatzformats kaum zu unterscheiden. Die Schlüssel (`data-qs`) sind
  geblieben, alte Dokumente sehen nur neu aus. Unter den Namen „Quote“ und
  „Intense Quote“ gingen die Zitate schon nach Word; jetzt tragen diese
  Vorlagen dort auch Words Aussehen (mittig, Farbe, Linien, Abstände), in
  OpenDocument ebenso. Beim Öffnen gilt die Mitte als Grundstellung
  (`zitatAusrichtung`), damit nach dem Umlauf kein `text-align:center`
  hinzukommt; ein ausdrücklich linksbündiges Zitat bleibt links. Menüs,
  Meldung, Hilfe (7 Sprachen) nennen die Word-Namen statt „Zitat 1/2/3“.
  Kontrast der Zitatfarben in allen 17 Schemata über 5:1; Umlauf Word und
  ODT 38/38 mit Fixpunkt, Export 302/302. `check-umlauf` prüft jetzt alle
  drei Zitatarten und ein linksbündiges Zitat (Merkmal „Zitatart“); dabei
  fiel auf, dass der ODT-Export ausdrückliches Linksbündig gar nicht
  schrieb (`ausr` kannte nur Mitte, Rechts, Blocksatz) — jetzt
  `fo:text-align="start"`. Das typografische Zitat hat in Word und
  LibreOffice kein großes Anführungszeichen (dort gibt es kein Gegenstück
  zum `::before`), nur Einzug und Kursiv.

### Neu

- **Schließen-Dialog wie Word** (Toms Wahl): eine Form für beide Fälle, die
  Frage als Überschrift („Änderungen an „X“ speichern?“ bzw. „„X“ vor dem
  Schließen speichern?“ ohne Datei), darunter ein Satz zur Folge (mit Uhrzeit
  des letzten Speicherns), Knöpfe in Words Reihenfolge Speichern · Nicht
  speichern · Abbrechen. Speichern ist der Standard (Enter) — vorher war es im
  Fall ohne Datei „Schließen“, ein schnelles Enter entfernte das Dokument.
  Nebenbei: das gerade schließende Anführungszeichen ist weg (es stand „X").
  Oben rechts ein Kreuz wie in Word (wirkt wie Abbrechen).
- **Seitenumbruch löschen wie in Word** (Toms Prüfauftrag): Rücktaste am
  Anfang des Absatzes danach löste bisher diesen Absatz auf (der Text hing lose
  hinter dem Umbruch), statt den Umbruch zu entfernen. Jetzt entfernen ihn die
  Rücktaste dort, Entf am Ende des Absatzes davor und ein Klick auf die Linie
  mit Entf/Rücktaste; über execCommand, damit Strg+Z ihn zurückholt. Die
  Markierung steht wie bei Word mit eingeblendeten Formatierungszeichen mittig
  auf der gestrichelten Linie („--- Seitenumbruch ---“), gewählt in der
  Akzentfarbe; im Druck unsichtbar wie bisher. Hilfe in 7 Sprachen.
- **Enter auf leerem Listenpunkt verlässt die Liste wieder zuverlässig**
  (Toms Fund im Lebenslauf: man blieb endlos in der Liste). Chrome legte den
  neuen Absatz mit der Schriftfarbe als <font> an; die Aufräumroutine nach
  der Eingabe setzte die Marke danach über die Zeichenposition zurück — ein
  leerer Absatz hat keine, die Marke landete am Ende des letzten Punkts und
  das nächste Enter legte wieder einen an. Jetzt bleibt sie im leeren Absatz.
  Betraf jede farbig formatierte Liste, nicht nur aus Word.
- **Rückgängig, Wiederholen und Verlauf dezenter** (Toms Wahl „B“): Symbole
  17 statt 20 px mit schlankeren Pfeilspitzen, Rahmen heller, Farbe voll. Ein
  Versuch mit weniger Deckkraft wirkte wie gesperrt und ist verworfen.
- **„Absatz…“ im Rechtsklick-Menü**, wie in Word (Toms Wunsch): mit
  Markierung für die markierten Absätze, sonst für den angeklickten. Hilfe in
  7 Sprachen erwähnt es.
- **Zeilen- und Absatzabstand je Absatz, wie in Word** (Toms Fund: Format ›
  Zeilenabstand änderte immer das ganze Dokument; „exakt wie Word“). Neuer
  Knopf „Zeilen- und Absatzabstand“ neben Blocksatz mit Words Liste: 1,0 bis
  3,0, „Zeilenabstandsoptionen…“, Abstand vor/nach dem Absatz hinzufügen bzw.
  entfernen; dasselbe im Format-Menü. Neu Format › „Absatz…“ wie Words Dialog
  (Einzüge und Abstände): Ausrichtung, Einzug links/rechts, Sondereinzug
  erste Zeile/hängend, Abstand vor/nach in pt, Zeilenabstand einfach, 1,5
  Zeilen, doppelt, mindestens, genau, mehrfach mit Maß, Vorschau, OK vor
  Abbrechen, „Als Standard festlegen“ (nur dieses Dokument oder alle neuen).
  Übernommen wird nur, was im Dialog geändert wurde. Wirkt auf die markierten
  Absätze, ohne Markierung auf den mit der Schreibmarke, in Listen auf die
  Einträge; fürs ganze Dokument Strg+A. In der App Words Kürzel Strg+1/5/2
  und Strg+0 (Abstand vor ein/aus); im Browser gehören sie dem Fenster.
  Technisch: absatzFormat()/absatzFormatSetzen(), Zeilenabstand als data-zab
  plus line-height über --lhn (natürliche Zeilenhöhe der Schrift). Word, ODT
  und RTF schreiben und lesen es je Absatz (w:spacing line/lineRule, w:ind
  right; fo:line-height, style:line-height-at-least; \sl\slmult \sb \ri),
  ebenso der .doc-Leser (Abstand vor, Einzug rechts, Genau/Mindestens). Ohne
  Angabe gilt in allen Lesern „einfach“ wie in Word. check-umlauf prüft das
  neue Merkmal mit (43/43 in allen vier Wegen, auch mit LibreOffice).
  Hilfe „Absätze und Überschriften“ und Tastenkürzel in 7 Sprachen.
  Nachgebessert (Toms Fund: über Format › Zeilenabstand tat sich nichts):
  stand die Schreibmarke nicht in einem Absatz (nach dem Laden, oder
  gemerkt am Dokument selbst), fand der Befehl keinen und meldete irreführend
  „Nur im Schreibmodus“. Jetzt gilt wie in Word die zuletzt gemerkte Stelle,
  sonst der Absatz dort bzw. der erste; sonst „Zuerst in einen Absatz klicken.“
- **Word-Dateien sehen aus wie in Word: Symbole in der Zeile, eigene
  Tabstopps, Absatzlinien, Laufweite, Listeneinzug, Abstände** (Toms Fund an
  seinem Lebenslauf: „viele Formatoptionen, die Word korrekt anzeigt, werden
  nicht korrekt angezeigt — ein gravierendes Problem“; alle sechs Punkte, Toms
  Wahl). Gemessen gegen Words PDF und LibreOffice:
  1. Kleine Bilder im Text (wp:inline, ≤ 12 mm, Text im Absatz) bleiben in
     der Zeile in ihrer Größe (img.inlbild) statt als große Figur darunter;
     nach Word geht genau der alte Lauf zurück (data-roh), nach ODT als
     Zeichenrahmen, nach RTF als \pict.
  2. Eigene Tabstopps: data-tabs am Absatz, tabsSetzen() gibt jedem Tab beim
     Umbruch die Breite bis zum nächsten Stopp (links, rechts, mittig; vom
     Seiten- bzw. Zellrand gemessen, hängender Einzug zählt als Stopp). Bisher
     galten nur die Standardstopps alle 1,27 cm.
  3. Absatzränder (direkt oder aus der Vorlage, etwa die Linie unter jeder
     Überschrift) als CSS-Rand; nach Word als bewahrtes w:pBdr (data-wbdr).
  4. Zeichenabstand (w:spacing im rPr) als letter-spacing, hin und zurück.
  5. Listen mit eigenem Einzug und Zeichenfarbe (Striche bündig unter dem
     Jobtitel, blau): padding-left/--marker, beim Speichern eine eigene
     Listendefinition (data-wind).
  6. Zeilenabstand: ohne Angabe gilt wie in Word „einfach“ (vorher der
     eigene, luftigere Wert); Abstand vor/nach je Absatz, wo er vom Dokument
     abweicht (vor als padding-top, weil Word Abstände addiert). PureQuills
     eigene Vorlagenabstände bleiben außen vor, damit der Umlauf stabil ist.
  Nebenbei behoben: Überschriften mit eigener Größe (9,5 pt im Lebenslauf)
  gingen in Word, ODT und RTF in der Größe der Überschriftvorlage hinaus —
  verglichen wurde mit der Grundgröße. w:pPr wird jetzt in Schema-
  Reihenfolge geschrieben (pPrOrdnen). Umlauf Word/ODT/RTF/.doc 42/42,
  Export 302/302. ODT und RTF schreiben Tabstopps, Ränder, Laufweite und
  Listeneinzug noch nicht mit (Word schon).
- **Statusleiste im Fokusmodus halb ausgegraut** (Toms Wunsch): 50 %
  Deckkraft, beim Überfahren mit der Maus wieder voll; beim Tippen so blass
  wie außerhalb des Fokusmodus.
- **Strg + Mausrad zoomt das Dokument wie in Word** (Toms Wunsch; in der App
  geschah bisher nichts, im Browser wuchs die ganze Seite): 10 % je Rastung,
  die Anzeige unten läuft mit, Menüs und Leisten bleiben gleich groß.
  Touchpad-Zusammenziehen wirkt genauso (kommt als Strg + Rad mit kleinen
  Werten, wird gesammelt). Umbruch und Speichern folgen gebündelt, sobald
  das Rad kurz ruht. Nur in der Schreibansicht und ohne offenen Dialog.
  Hilfe „Zoom und Seitenbreite“ in 7 Sprachen ergänzt.
- **Takt der Zwischenstände direkt im Datei-Menü** (Toms Wunsch): Fährt man
  über „Automatisch“, klappt ein Untermenü auf — Aus, alle 30 Sekunden bis
  alle 15 Minuten, der aktuelle mit Häkchen. Bisher schaltete ein Klick nur
  an/aus, der Takt ging nur in den Einstellungen. Der Eintrag zeigt weiter
  den Takt („alle 30 Sekunden ›“); armHoverSubs kennt dafür data-hover.
- **Werkzeugleiste bricht beim Schmalziehen ohne Lücke rechts um** (Toms
  Hinweis): die Lupe hing mit Rückgängig/Wiederholen/Verlauf in einem Block
  und rutschte mit ihm nach unten, die erste Zeile endete dann mit einer
  breiten Lücke. Jetzt steht sie für sich; Reihenfolge und Abstände bleiben.
  Ein erster Versuch, die rechte Ecke fest oben zu halten, sah für Tom nach
  geänderter Reihenfolge aus und ist verworfen.
- **Reitermenü ohne Häkchen-Spalte** (Toms Hinweis): Einträge, „Farbe“ und
  Farbpunkte stehen bündig; die übrigen Menüs behalten die Spalte für Häkchen.
- **„E-Book vorbereiten“ nicht mehr im Werkzeuge-Menü** (Toms Wunsch).
  Erreichbar ist der Assistent über Datei › Speichern als › E-Book, dort
  oben unter der Ampel. Ein eigener, als Kasten hervorgehobener Eintrag am
  Ende von „Speichern als“ war Tom zu auffällig und ist wieder entfernt.
  Hilfe in 7 Sprachen auf diesen Weg umgestellt.
- **Reiter duplizieren** (Toms Wunsch): Rechtsklick auf einen Reiter ›
  „Duplizieren“, ebenso im Datei-Menü und in der Befehlspalette. Die Kopie
  „Titel (Kopie)“ (dann „Kopie 2“ usw., nie „(Kopie) (Kopie)“) öffnet sich
  gleich rechts daneben, aktiv, mit einer kurzen Einblend-Animation (bei
  reduzierter Bewegung ohne), und eine Meldung sagt, dass sie noch keine
  eigene Datei hat. Alles kommt mit, nur keine Dateiverknüpfung — sonst
  schriebe „Speichern“ in die Datei des Originals — und keine Zwischenstände
  (dokKopie, die der E-Book-Assistent jetzt mitbenutzt). Hilfe in 7 Sprachen.
- **Dateiformat in der Titelleiste, .odt und .rtf bleiben beim Speichern,
  was sie sind** (Toms Frage „sollte nicht das aktuelle Dateiformat
  stehen?“). Erst als Kennung DOCX/ODT/RTF in der Statusleiste gebaut — das
  war Tom zu aufdringlich; jetzt wie in LibreOffice in der Titelleiste (Toms
  Wahl „A“): der echte Dateiname mit Endung, „anschreiben.docx — PureQuill
  Writer“, bei Formaten, die PureQuill nur lesen kann (.doc, .dot, .docm,
  .dotx, .dotm, .ott, .fodt), wie in Word „Brief.doc [Kompatibilitätsmodus]“
  (d.herkunft, d.herkunftName). Ohne Datei nur der Titel; Kopien tragen
  keine Herkunft. Die Statusleiste zeigt wieder nur Punkt und Dateiname
  einer verbundenen Datei. In der Browser-Fassung steht derselbe Text im
  Browser-Reiter. Neu dazu, wie in LibreOffice: eine geöffnete .odt oder
  .rtf schreibt „Speichern“ wieder in ihr eigenes Format zurück
  (d.ziel.art), statt nach einer .docx zu fragen — ohne Schreibzugriff
  (Drag & Drop, einfacher Dateidialog) fragt es im eigenen Format nach dem
  Ort —, und „Speichern als › ODT/RTF“ macht die gewählte Datei zur Datei
  des Dokuments wie bei Word. .docm bewusst nicht (Makros gingen verloren).
  Hilfe „Speichern als“ in 7 Sprachen ergänzt. Geprüft mit nachgestelltem
  Desktop-Schreibzugriff: .odt/.rtf/.docx kommen je im richtigen Format an,
  Öffnen von .odt/.rtf setzt das Ziel, .doc zeigt den Kompatibilitätsmodus.
  Dazu: die Statusleiste zeigt „Gesichert“ mit Uhrzeit auch nach einem
  Neustart (Zeitpunkt in localStorage, an einem anderen Tag mit Datum) —
  vorher stand bis zum ersten Sichern „Alles gesichert“ (Toms Hinweis).
- **E-Book vorbereiten** (Werkzeuge-Menü; Toms Wunsch nach einem
  „funktionalen Converter, um Textdateien E-Book-fertig zu machen“, Entwurf
  mit drei Schritten, Toms OK). 1. Kapitel: Zeilen wie „Kapitel 3“,
  „Prolog“, ein zentriertes „II“ werden als Überschrift 1 vorgeschlagen,
  unsichere (Datum, bloße Zahl) nicht vorgehakt, ein Klick zeigt die Stelle.
  Ausgebaut (Toms Wünsche): drei Gruppen — Erkanntes, vorhandene
  Überschriften (Ü1 vorgehakt; ohne Häkchen wird sie Ü2, Ü2–4 mit Häkchen
  Ü1) und kurze Zeilen, die Zwischenüberschriften sein könnten (fett, oder
  kurz vor einem langen Absatz; nicht vorgehakt) —, seitenweise je zehn wie
  Blogseiten statt einer endlosen Liste, „Alle auswählen/abwählen“ über
  alle Seiten. Findet sich gar nichts, erklärt der Schritt, wie man
  Kapitel selbst setzt (Absatzformat-Feld oder „/“), mit Knopf „Kapitel
  selbst setzen“; bewusst ohne neue Tastenkürzel (Tom).
  2. Aufräumen mit Zählung vorab: Leerzeilen als Absätze, Umbrüche mitten
  im Satz (auch über zwei Absätze, Silbentrennung am Zeilenende),
  Szenenwechsel einheitlich als zentriertes „* * *“ (data-szene), gerade
  Anführungszeichen nach der Dokumentsprache, -- und „ - “ als
  Gedankenstrich, doppelte Leerzeichen. 3. Buchsatz nur fürs E-Book
  (d.epub.buchsatz, epubBuchsatzCss): Einzug statt Abstand, jedes Kapitel
  auf neuer Seite, großer Anfangsbuchstabe, mit Vorschau aus dem eigenen
  Text. Ohne Assistent bleibt der EPUB-Export wie bisher. Vor dem
  Übernehmen legt der Assistent eine **Kopie** an (Toms Frage „was, wenn ich
  das Ursprungsdokument nicht ändern will?“, Lösung A): „Titel (E-Book)“
  mit allem vom Original — Format, Schrift, Abstände, Kopf-/Fußzeilen,
  Fußnoten, EPUB-Angaben —, aber ohne Dateiverknüpfung, sodass „Speichern“
  nie in die .docx des Originals schreibt. Ins E-Book und in den Dateinamen
  kommt der ursprüngliche Titel (d.epub.titel; der EPUB-Dialog hat dafür
  ein Titelfeld). Wer im Original ändern will, hakt es im letzten Schritt
  an; dann legt commit() den Stand davor als Zwischenstand ab. Aus dem
  EPUB-Dialog gestartet, geht es danach dorthin zurück. Nebenbei: der
  EPUB-Dialog schrieb d.epub als Ganzes neu und hätte den Buchsatz vor dem
  Export gelöscht — er ergänzt jetzt nur. Oben im EPUB-Dialog zeigt eine
  Ampel, ob das E-Book passt (Toms Wunsch statt „Noch keine Kapitel?“):
  grün „12 Kapitel, mit Inhaltsverzeichnis“ / rot „Keine Kapitel – das
  E-Book wird ein einziger langer Abschnitt …“, dazu „Text aufgeräumt“ oder
  „Text noch roh: 15 Leerzeilen, 25 Umbrüche mitten im Satz“ (ab 5);
  darunter immer „E-Book vorbereiten…“, auch bei Grün (Toms Hinweis: sonst
  kam man vom Dialog nicht mehr in den Assistenten). Neues Hilfethema „E-Book
  erstellen“ (nach „Speichern als“, 7 Sprachen): Anleitung in vier Schritten
  (öffnen, vorbereiten, exportieren, lesen), dann Kapitel und ihre drei
  Gruppen, Aufräumen, Buchsatz, die Kopie, die Ampel und Tipps (Cover,
  Teile, Verlagsangaben); „Speichern als“ verweist nur noch darauf. Texte verständlicher
  (Tom): Gruppen „Sieht aus wie ein Kapitelanfang“, „Bereits als
  Überschrift formatiert“, „Vielleicht eine Zwischenüberschrift“; statt
  „das Original“ nennt der Assistent beide Dokumente beim Namen („„X“
  bleibt unverändert, im Programm und als Datei“). Schreibweise bleibt
  „E-Book“ (Duden) bzw. „e-book“. Hilfe in 7 Sprachen. Geprüft an einer rohen .txt (Kapitel,
  Umbrüche, *** , Anführungszeichen, Striche): Ergebnis und EPUB-CSS wie
  erwartet; Export 302/302.
- **Word- und OpenDocument-Vorlagen, Word mit Makros, flaches ODT**
  (Toms Wahl „Stufe 1“): .dotx, .dotm, .docm gehen den .docx-Weg, .dot den
  .doc-Weg, .ott den .odt-Weg; .fodt (OpenDocument als eine XML-Datei)
  liest fodtLesen(), das die Base64-Bilder aus <office:binary-data> vorab
  zu Verweisen umhängt und dann odtLesen nimmt. Makros kommen nicht mit.
  Eine Vorlage öffnet wie in Word als neues Dokument und wird nicht zum
  Ziel von „Speichern“. Öffnen-Dialog, Windows-Dateitypen für „Öffnen mit“
  und die Hilfe (7 Sprachen, dort fehlte auch .doc) nennen die Formate.
  Alle sechs, aus dem Prüfdokument von LibreOffice erzeugt, bringen
  dieselben Merkmale wie das Original.
- **Word-Listen aus LibreOffice zerfielen** (gefunden beim Prüfen der
  Vorlagen): LibreOffice schreibt den ersten Eintrag einer Liste über eine
  w:num mit startOverride, alle weiteren über die Grund-w:num derselben
  Definition. Der Word-Leser zählte und gruppierte je w:num — aus einer
  Liste wurden zwei, „Vier“ hieß „2.“. Jetzt wie Word: gezählt und
  zusammengefasst je abstractNum, eine w:num mit startOverride beginnt bei
  ihrem ersten Gebrauch neu. Dateien aus Word und PureQuill bleiben gleich
  (alle Umläufe 42/42).
- **RTF neu: lesen und „Speichern als › RTF“** (Toms Frage „wie steht es um
  RTF?“). Der alte Leser arbeitete mit Textersetzungen und kannte keine
  Gruppen: Fett, das RTF mit der schließenden Klammer beendet, blieb bis zum
  Absatzende hängen; \uN kam samt Ersatzzeichen an („Gröößße“, „5 €€“);
  Bilddaten standen als Hexkolonnen im Text, Listendefinitionen als
  Steuerzeichen-Salat; Schrift, Größe, Farbe, Ausrichtung, Listen,
  Tabellen, Links, Fußnoten, Kopfzeilen fehlten. Jetzt rtfLesen(): erst ein
  Gruppenbaum, dann ein Durchlauf mit Zustand je Gruppe, Codepage je Schrift
  (\fcharset) bzw. Datei (\ansicpg), Zielgruppen eigens (Vorlagen, Listen,
  Fuß-/Endnoten auch als {\*\footnote}, Kopf-/Fußzeilen samt erster/gerader
  Seite, Bilder PNG/JPEG/DIB, schwebende Formen \shp mit Lage und Umlauf,
  Felder/Links, Kommentare mit Bereich, verborgener und gelöschter Text,
  Tabellen mit verbundenen Zellen, Breiten und „ohne Rahmen“). RTF-Dateien
  werden als Bytes gelesen, nicht als UTF-8. Die Startnummer einer
  fortgeführten Liste nimmt er aus \listtext — LibreOffice schreibt sie nur
  dort.
  rtfBlob()/exportRtf(): Aufbau wie odtBlob, jeder Absatz wiederholt das
  Format seiner Vorlage (so lesen es Word und LibreOffice), Text außerhalb
  ASCII als \uN. Menü Speichern als › Rich Text Format, Hilfe (7 Sprachen).
  Der Satzbau (Absätze aus Läufen → HTML) ist dafür aus dem .doc-Leser
  herausgelöst: wortSatz() und wortListenStil() gelten jetzt für .doc und
  .rtf. In Links fallen Unterstreichung und Farbe weg, wie beim Word-Leser.
  `check-umlauf --modus rtf`: eigener Umlauf 42/42 mit Fixpunkt, und
  LibreOffice öffnet unsere RTF und speichert sie neu — auch 42/42. Eine
  RTF, die LibreOffice direkt aus der Word-Datei macht, und die Testdatei
  mit Kommentar, Endnote, Änderungen und Abständen kamen ebenfalls richtig
  an. Alle anderen Modi weiter 42/42, Export 302/302.
- **Alte Word-Dateien (.doc, Word 97–2003) öffnen** (Toms Frage, Stufe 1–3
  gewählt): eigener Leser `docLesen()`, ohne Bibliothek, wie der
  Word-Leser. Übernimmt Text samt Sonderzeichen (8-Bit- und Unicode-Stücke),
  fett/kursiv/unterstrichen/durchgestrichen, hoch/tief, Schrift, Größe,
  Farbe, Textmarker, Ausrichtung, Einzug, Überschriften 1–4, Titel,
  Untertitel, die drei Zitate, Listen samt Art, Verschachtelung und Start,
  Tabellen mit verbundenen Zellen, Links, Tabulatoren, Seitenumbrüche,
  horizontale Linien und das Seitenformat; Grundschrift und -größe wie
  beim Word-Leser aus dem häufigsten Fließtext. Nicht übernommen werden
  Bilder, Fußnoten, Kopf-/Fußzeile und Kommentare — ein Hinweis nach dem
  Öffnen nennt, was davon in der Datei war, und rät, sie in Word als .docx
  zu speichern. Word 6/95 und kennwortgeschützte Dateien bekommen eine
  eigene Meldung. Erkannt am Dateikopf, eine .doc mit RTF oder HTML darin
  geht weiter den bisherigen Weg. Hilfe (7 Sprachen) sagt nicht mehr, .doc
  sei nicht lesbar. `check-umlauf --modus doc`: LibreOffice macht aus dem
  Prüfdokument eine echte .doc, 33/42 — die neun fehlenden sind genau
  Bilder, Fußnoten und Kopf-/Fußzeile. Neu im Prüfdokument aller Modi: eine
  Zeile mit Umlauten, Polnisch, Griechisch, € und Anführungszeichen.
  Mit Toms ersten echten Dateien geprüft (eine .doc mit Aufzählung,
  Fußnote, Comic-Sans-Abschnitten; eine RTF aus WordPad): Text, Format,
  Listen, Fußnote kamen an. Zwei Fehlalarme behoben: die ersten sechs
  Teiltexte der Kopfzeilen sind die Trennlinien der Fußnoten — ein .doc mit
  Fußnote meldete deshalb eine fehlende Kopfzeile; und eine RTF ohne
  Papierangabe (WordPad schreibt keine) bekam US-Letter statt der eigenen
  Voreinstellung.
  **Ausgebaut am selben Tag** (Toms „was fehlt noch“, alle vier Punkte):
  Bilder im Text (PICF im Data-Strom, JPEG/PNG/DIB aus den OfficeArt-
  Sätzen) und schwebende Bilder (FSPA plus Form-Eigenschaften — Word
  schreibt Umlauf und Bezug in die FSPA, LibreOffice nur in die Form:
  0x03BF hinter dem Text, 0x038F/0x0390/0x0392 Ausrichtung und Bezug),
  umflossen oder frei wie beim Word-Leser, Bildunterschrift in die Figur;
  Fuß- und Endnoten; Kopf- und Fußzeile mit Feldern als Platzhalter und
  abweichender erster Seite; Kommentare als Notizen mit Verfasser und
  markiertem Bereich (über die Kommentar-Lesezeichen). Korrektheit:
  verborgener Text und als gelöscht markierte Änderungen erscheinen nicht
  mehr (angenommene Ansicht, wie der Word-Leser w:del weglässt),
  Zeilen- und Absatzabstand der Datei, Spaltenbreiten der Tabellen. Nicht
  übernommen nur noch WMF/EMF-Grafiken und Textfelder — der Hinweis nennt
  sie. `--modus doc`: 42/42, also so viel wie der Word-Weg. Kommentare,
  Endnote, verborgener Text, Änderungen, Abstände und Spaltenbreiten an
  einer eigenen Testdatei (von Hand geschriebenes .fodt, von LibreOffice
  zu .doc gewandelt) geprüft.
  Nebenbei: ein frei platziertes Bild, das an einer horizontalen Linie
  hing, machte die Linie beim Öffnen aus Word/ODT zum Absatz; jetzt steht
  das Bild davor und die Linie bleibt.
- **„Öffnen mit“ unter Windows** (Toms Fund): PureQuill Writer erschien
  beim Rechtsklick auf eine .docx nicht unter „Öffnen mit“, weil das
  Store-Paket nur .pqw als Dateityp anmeldete. Jetzt meldet es zusätzlich
  .docx, .doc, .odt, .rtf, .md, .markdown und .txt an
  (`desktop/build/appx-dateitypen.xml`, eingebunden über
  `appx.customExtensionsPath`). Bewusst nicht über `fileAssociations`:
  das gilt auch für den NSIS-Installer, und der schreibt sich als
  Standardprogramm in die Registrierung — PureQuill hätte Word die .docx
  weggenommen. Im Store-Paket heißt die Anmeldung nur „kann öffnen“, das
  Standardprogramm bleibt, wie es ist. Öffnen selbst konnte die App schon
  (`dateienAus`/`desktopDateienLaden`). Wirkt erst mit dem nächsten
  Store-Paket; Testbau geprüft (makeappx nimmt das Manifest an).
  Seit dem .doc-Leser (unten) gehört auch .doc dazu.
- **Horizontale Linie wie in Word** (Toms Wunsch): „---“, „___“, „===“
  oder „***“ allein im Absatz und Eingabe ergeben eine dünne, dicke,
  doppelte bzw. gepunktete Linie (Words AutoFormat „Rahmenlinien“). Der
  Gedankenstrich der Autokorrektur (-- → —) zählt als zwei Bindestriche,
  sonst käme „---“ nie an. Strg+Z direkt danach bringt die Zeichen zurück.
  Abschaltbar unter Einstellungen › Beim Tippen › Linien. Zusätzlich
  Einfügen › Horizontale Linie (Kontextmenü), Befehlspalette und
  Schrägstrich-Menü — „Trennlinie“ ist schon das Füllzeichen im
  Inhaltsverzeichnis, darum der Name aus Google Docs. Im Dokument
  `<hr data-linie>`; in Word wie dort ein leerer Absatz mit unterem Rand
  (`w:pBdr`), in ODT `fo:border-bottom`, beim Öffnen beider wieder eine
  Linie (auch aus Writer, das `fo:border-top="none"` mitschreibt).
  Markdown `---` hin und zurück, Text 40 Bindestriche. `check-umlauf` mit
  allen vier Arten: Word, ODT und LibreOffice 41/41.
- **Titel, Untertitel und Überschrift 4** (Toms Frage nach fehlenden
  Formatvorlagen; Word, Google Docs und LibreOffice haben alle Titel und
  Untertitel). Titel und Untertitel sind Absätze mit Vorlage
  (`<p data-fv="titel|untertitel">`), keine Überschriften: sie zählen
  nicht in Gliederung, Inhaltsverzeichnis und EPUB-Kapitel, wie Words
  „Titel“ ohne Gliederungsebene. Aussehen wie Word/Docs: Titel groß und
  nicht fett (2,3 em), Untertitel gedämpft (1,3 em). Eingabe am Ende geht
  mit Fließtext weiter (Chrome hätte den Absatz samt Vorlage geklont);
  Fließtext und „Formatierung entfernen“ nehmen die Vorlage weg.
  Überschrift 4 kursiv in Grundgröße, wie in Word; Inhaltsverzeichnis mit
  „Bis Ebene 4“, Gliederung bis Ebene 4. Word „Heading 5/6“ kommen jetzt als
  Überschrift 4 statt 3 an. Gespeichert als Words „Title“/„Subtitle“/
  „Heading 4“ bzw. ODT „Title“/„Subtitle“/„Heading 4“, beim Öffnen wieder
  erkannt; das Kursiv der Überschrift 4 gilt beim Öffnen als ihr Aussehen,
  nicht als Textformat (sonst stünde danach `<i>` darin). Absatzformat-
  Feld, Format › Absatzformat, Befehlspalette und Schrägstrich-Menü bieten
  alle neuen Formate, alle über `blockAnwenden`. Hilfe in 7 Sprachen.
  `check-umlauf` mit Titel, Untertitel und Überschrift 4: Word und ODT
  40/40 mit Fixpunkt. Nebenbei: der HTML-Import (`cleanHtml`) warf
  `data-qs`/`data-ls` weg — Zitat- und Listenstile gingen beim Öffnen
  eines eigenen HTML-Exports verloren; jetzt erlaubt, samt `data-fv`.
- **Absatzformat mit Vorschau, wie Words Formatvorlagen.** Das Feld war eine
  Auswahlliste des Systems und zeigte nur Text in einer Größe. Jetzt eine
  eigene Liste (`blockMenue`): Fließtext, Überschrift 1–3 in Größe und fett,
  die drei Zitate mit denselben Regeln wie im Text, alles in der
  Grundschrift des Dokuments und den Farben des Schemas. Pfeiltasten,
  Eingabe und Escape; der Fokus bleibt im Text.
- **Uhr für den Versionsverlauf in der Werkzeugleiste**, im Kasten mit
  Rückgängig/Wiederholen (Toms Idee, Fassung „E“ aus fünf Entwürfen):
  Pfeilbogen um ein Zifferblatt, Zeiger blau wie der Glanz der Lupe. Bisher war der Versionsverlauf nur über
  Datei › Zwischenstände erreichbar.

---

## 1.3.0 — 2026-10-19

Gebaut aus `b6696a5` (Versions-Commit `3ce3e9a`). Browser-Fassung, Linux-
Pakete und Website am 2026-10-17 live.

### Behoben (Schriftliste der Desktop-Fassung, gefunden bei der Prüfung vor 1.3)

- **Portugiesisch der neuen Schriftauswahl war europäisch** („tipo de
  letra“, „Prima Enter“) — die Oberfläche ist brasilianisch: „fonte“,
  „Pressione Enter“. Beim Nachschlagen der Begriffe für die Store-
  Neuigkeiten gefunden.

- **Die App zeigt alle Systemschriften — aber nur bei sichtbarem Fenster.**
  `queryLocalFonts` lieferte in der Projektfassung 266 Familien ohne
  Rückfrage, verweigert aber bei verdecktem Fenster („Page needs to be
  visible“). Die Vorababfrage nach dem Start konnte genau das treffen und
  hielt dann bis zum Neustart die kürzere Namensliste fest. Jetzt gilt so ein
  Rückfall nur vorläufig, beim nächsten Öffnen der Liste wird neu gefragt.
- **Arabische, hebräische und Symbolschriften aus Office** standen noch in der
  Liste (AGA Arabesque, Amiri, DecoType Naskh, Diwani, Kufi, Alef, Frank
  Ruehl, Segoe Fluent Icons, MS Outlook, „Sans Serif Collection“ …) — der
  Filter kannte nur die Windows-eigenen. Gemessen an Toms 356 Schriftnamen:
  übrig bleiben nur Schriften für lateinische Buchstaben.

### Behoben (Bilder in Word und OpenDocument)

- **Freie Bilder wandern mit dem Text, wie in Word („Mit Text
  verschieben“).** Bisher hing ein Bild „hinter/vor dem Text“ an der Seite:
  fügte man davor einen Seitenumbruch ein, rückte der Text weiter, die
  Unterschrift blieb stehen (Toms Fund). Jetzt hängt jedes freie Bild am
  Block direkt nach ihm (Abstand `data-fabsatz`), Seite und Höhe folgen
  bei jedem Umbruch diesem Block; wer das Bild verschiebt, hängt es an den
  Absatz an der neuen Stelle. Bestehende Dokumente bekommen den Anker beim
  ersten Öffnen, ohne dass sich etwas bewegt — verankert wird erst, wenn
  alle Bilder geladen und die Schriften da sind, sonst wäre der Abstand
  falsch gemessen (so beim ersten Versuch im Umlauf gefunden).

- **Frei platzierte Bilder** („hinter dem Text“/„vor dem Text“) gehen jetzt
  in beide Richtungen verlustfrei. Beim Öffnen von Word und .odt wurden sie
  zu Bildern in der Zeile. Beim Speichern als Word stand das Bild an seiner
  Stelle im Text in einem eigenen leeren Absatz: eine Unterschrift von
  Seite 1 (Unterschriften hängen am Dokumentende) landete in Word auf der
  letzten Seite, und der leere Absatz schob den Text um eine Zeile. Grund:
  dieses Programm merkt sich die Seite des Bildes, Word und LibreOffice den
  Absatz, an dem es hängt. Jetzt: verankert am Absatz direkt über dem Bild,
  die Höhe zu diesem Absatz, waagerecht zum Rand (`freiZiele`, Tabellen
  ausgenommen) — so bleibt eine Unterschrift unter ihrem Text, auch wenn
  Word die Seiten etwas anders umbricht (ein erster Versuch mit dem ersten
  Absatz der Seite schob das Bild in Word auf die Vorseite);
  beim Öffnen kommt ein freies Bild zurück, Seite und Höhe rechnet
  `placeFreeFigs()` nach dem ersten Umbruch aus dem Absatz aus, an dem es
  hängt (Bezug Rand, Blatt oder Absatz).
- **Ein Absatz mit umflossenem oder freiem Bild blieb nicht, was er war.**
  Hing in Word oder LibreOffice ein Bild an einer Überschrift (Logo neben dem
  Titel) oder einem Zitat, kam daraus ein einfacher Absatz. Jetzt steht das
  Bild davor, und der Absatz behält Stufe, Zitat oder Unterschrift.

### Geändert

- **Listenstil wie in Word: der zuletzt gewählte gilt für neue Listen.**
  Bisher galt ein im Format-Menü gewählter Stil nur für die eine Liste; jede
  neue begann wieder mit „1.“ bzw. „•“. Jetzt merkt sich das Programm den
  zuletzt gewählten Stil je Art (Aufzählung, Nummerierung), auch über einen
  Neustart (`S.settings.listStil`), und Knopf, Tastenkürzel und Menü legen
  neue Listen darin an — bestehende Listen ändern sich nicht. Getipptes
  gewinnt: „1. “ ergibt „1.“, auch wenn zuletzt Römisch gewählt war. Neu
  beim Tippen, wie Word: „a) “ (Kleinbuchstaben), „A. “ (Großbuchstaben),
  „I. “/„III. “ (römisch, mit Startwert). Nur mit a/A beginnend, damit
  „z. B.“ oder „S. 3“ am Absatzanfang keine Liste werden.

- **Listen eingerückt wie in Word** (Toms Frage: in Word stehen Listen
  weiter rechts). Bisher 1,5 em — bei 12 pt Text bei 0,64 cm, halb so weit
  wie Word, und bei kleinerer Schrift noch weniger. Jetzt wie Word: Text
  bei 1,27 cm, jede Ebene 1,27 cm tiefer, die Nummer davor; fest in cm,
  mit dem Zoom skaliert. Word- und OpenDocument-Export schreiben dieselben
  Werte (Nummer bei 0,63 cm), unsere Listen sehen in Word jetzt aus wie
  Words eigene. Bestehende Listen rücken um gut 0,6 cm nach rechts; lange
  Listen können dadurch anders umbrechen.

### Neu

- **Wolke ist das Farbschema neuer Nutzer** (vorher Azur, Toms Wahl):
  reines Weiß, helle Leisten, Blauakzent, kein grauer Rahmen um die Seite.
  Wer schon ein Schema hat, behält es. Im Schema-Dialog trägt jetzt Wolke
  den Hinweis „Standard“.

- **Speichern als OpenDocument-Text (.odt)** unter Datei › Speichern als,
  direkt unter Word. Bis jetzt konnte das Programm .odt nur öffnen; wer eine
  Datei aus LibreOffice bekam, gab sie als Word zurück. Geschrieben so, wie
  LibreOffice es selbst tut (`odtBlob`): Vorlagen „Heading 1–3“,
  „Quotations“/„Intense Quote“, „Caption“, „Footnote“, „Internet link“;
  automatische Vorlagen für Textformat, Ausrichtung, Einzug und Seiten-
  umbruch („Umbruch davor“ am folgenden Absatz); eine Listenvorlage je
  Liste mit den Ebenen der tatsächlich verschachtelten Listen; Tabellen mit
  Spaltenbreiten, verbundenen und verdeckten Zellen; Bilder eingebettet,
  umflossen (am folgenden Absatz verankert) oder frei; Bildunterschrift;
  Fuß- und Endnoten (dieselbe Note an zweiter Stelle als Verweis);
  Kommentare; Kopf-/Fußzeile mit Seitenzahl, Seitenanzahl, Titel, Datum,
  erste und gerade Seite; Seitenformat; Metadaten mit dem eigenen Namen.
  Das Ziel von „Speichern“ bleibt die Word-Datei. Geprüft: Umlauf ist ein
  Fixpunkt, und LibreOffice öffnet die Datei und speichert sie mit allen
  Merkmalen neu (Umlauf-Werkzeug); `check-export` prüft jetzt auch das
  .odt-Paket (mimetype, Manifest, Wohlgeformtheit, Fixpunkt) — 302 statt
  285 Prüfungen.
- **`tools/check-umlauf.mjs`**: Umlauf-Prüfung für Word und OpenDocument
  (`--modus word|odt|nativ`) — ein Dokument mit jedem Merkmal einmal wird
  gespeichert, geöffnet und mit dem Original verglichen, dazu der Fixpunkt.
  Mit installiertem LibreOffice zusätzlich die Gegenprobe mit dem echten
  Programm. Fand die neun Word-Lücken und den fast leeren .odt-Leser.

### Behoben

- **Unterpunkte kamen aus Word als eigene Aufzählungsart „Kreis“ zurück.**
  Die zweite Ebene einer Grundliste schreibt Word (und dieses Programm) mit
  dem Zeichen „o“, und der Leser hielt das für die Kreis-Liste. Beginnt die
  Liste oben mit einem Punkt, sind „o“ und „▪“/„§“ darunter jetzt die
  Grundpunkte — gilt auch für Words eigene mehrstufige Aufzählung und für
  aus Word umgewandelte .odt.

- **OpenDocument (.odt) öffnen auf dem Stand von Word.** Der Leser war rund
  60 Zeilen lang: Absätze, Überschriften, vier Textauszeichnungen, jede
  Liste als flache Punktliste, einfache Tabellen — gemessen kamen 9 von 37
  Merkmalen an (Bilder, Fußnoten, Kopf-/Fußzeile, Seitenformat, Nummerierung,
  Ausrichtung, Schrift am Text fehlten ganz; Tabulatoren wurden Leerzeichen).
  Neu geschrieben (`odtLesen`): Vorlagen mit Elternkette aus styles.xml und
  content.xml (getrennte Karten für Text und Kopf-/Fußzeile, weil die
  automatischen Vorlagen beider Teile gleich heißen dürfen); Schrift, Größe,
  Farbe, Textmarker, hoch/tief, Großbuchstaben am Text; Ausrichtung, Einzug,
  Seitenumbruch vor/nach; Zitat- und Beschriftungsvorlagen (LibreOffice
  „Quotations“, aus Word „Quote“; „Caption“, „Illustration“ …, auch
  LibreOffices Beschriftungsrahmen); Listen mit Art je Ebene, Startwert und
  Weiterzählen; Tabellen mit Spaltenbreiten, verbundenen Zellen, Zeilenhöhe,
  rahmenlos; Bilder eingebettet oder umflossen; Fuß- und Endnoten;
  Kommentare als Notizen; Links (nur http/https/mailto/ftp); Kopf-/Fußzeile
  mit Seitenzahl, erster und gerader Seite; Seitenformat aus der
  Musterseite. Die Grundfarbe der Vorlage „Standard“ gilt nicht als
  Textfarbe, und Schriftlisten („Georgia, serif“) zählen mit ihrem ersten
  Namen. Gemessen an einer von LibreOffice erzeugten Datei: alle Merkmale
  wie beim Word-Weg, das Ergebnis bis auf zwei leere Absätze (Reste aus der
  Word-Vorlage) zeichengleich.

- **Word-Umlauf: neun Merkmale gingen verloren** (gefunden mit einem neuen
  Umlauf-Prüfwerkzeug, das ein Dokument mit allem als Word speichert, wieder
  öffnet und mit dem Original vergleicht). Beim **Öffnen** jeder Word-Datei
  fehlten Ausrichtung (alles kam linksbündig), Hoch-/Tiefstellung,
  Textmarker (`w:highlight` und `w:shd`) und Linkziele (nur noch blauer,
  unterstrichener Text); beim **Speichern** fehlten Seitenumbrüche (leerer
  Absatz), verbundene Zellen, Bildunterschriften, und Zitate wurden zu
  eingerücktem Kursivtext. Jetzt in beide Richtungen: Ausrichtung an
  Absätzen, Überschriften und Bildern; `<sup>`/`<sub>`; Textmarker; Links
  (nur http/https/mailto/ftp werden klickbar); Seitenumbruch als
  `w:br w:type="page"` bzw. `pageBreakBefore`; colspan/rowspan als
  `gridSpan`/`vMerge`; Bildunterschrift als Vorlage „Beschriftung“
  (caption) unter dem Bild; Zitate als Vorlagen „Zitat“/„Intensives Zitat“
  (und eine eigene für die typografische Art). Verhaltensänderung: Bilder
  aus Word stehen wie ihr Absatz ausgerichtet, ohne Angabe links wie in
  Word — bisher kam jedes zentriert. Umlauf ist ein Fixpunkt, Tom hat die
  gespeicherte Datei in Word geöffnet und alles bestätigt (2026-10-17).

- **Großschreibung nach Abkürzungen, und sie ließ sich nicht zurücknehmen.**
  Die Autokorrektur machte nach jedem „. “ groß, auch mitten im Satz nach
  „z.B.“, „ca.“ oder „bzw.“. Rücktaste und wieder klein getippt ergab sofort
  wieder den Großbuchstaben, nur Abschalten half. Jetzt wie in Word:
  eine eingebaute Liste je Prüfsprache (`AC_ABK`), dazu jedes Wort mit
  Punkt darin (z.B, e.g) und einzelne Buchstaben (Initialen, „z. B.“).
  Im Deutschen und Polnischen bleibt es auch nach einer Ordnungszahl mitten
  im Satz klein („der 3. große Tag“). Wer die Großschreibung mit der
  Rücktaste und demselben Buchstaben oder mit Strg+Z zurücknimmt, behält den
  Kleinbuchstaben, und das Wort vor dem Punkt kommt in `S.capAusnahmen`.
  Das gilt auch, wenn das Wort erst fertig getippt, dann ganz gelöscht
  (Rücktaste, Strg+Rücktaste oder markiert) und klein neu geschrieben wird,
  wie in Word. Aber nur innerhalb dieses ersten Worts: Wer schon ein
  Leerzeichen dahinter getippt hat und später den ganzen Satz neu
  anfängt, verlässt sich auf die Korrektur und bekommt sie (`acImWort`).
  Und mitten in einem bestehenden Wort greift die Großschreibung nie: Wer
  später in „Text weiter“ das „T“ löscht und „t“ tippt, korrigiert von
  Hand. Auch Word korrigiert erst beim Fertigschreiben eines Worts.

- **Kopierte Zitate ließen sich nicht mehr in Fließtext verwandeln.** Aus
  Webseiten kommt ein Zitat als `<blockquote><p>…</p></blockquote>`;
  Absatzformat → Fließtext (`formatBlock("p")`) wandelte nur die inneren
  Absätze um, die schon Absätze waren, und der Zitatrahmen blieb. Man bekam
  ihn nur durch Löschen los. Ebenso `<h2><div>`, aus dem `<h2><p>` wurde.
  `alsFliesstext()` löst Überschriften und Zitate jetzt selbst auf; aus
  einem Zitat treten nur die markierten Absätze heraus, davor und danach
  bleibt es Zitat (wie in Word, wo jeder Absatz seine Formatvorlage hat).
  Listen, Tabellen und Bilder im Zitat bleiben, was sie sind.

- **„Formatierung entfernen“ wirkt jetzt wie in Word auch auf den Absatz.**
  Bisher nahm es nur Fett, Kursiv, Farben und Ähnliches weg. Jetzt werden
  zusätzlich Überschriften und Zitate zu Fließtext, und Ausrichtung und
  Einrückung gehen zurück (`formatierungEntfernen()`). Listen bleiben
  Listen. Hilfe in allen sieben Sprachen ergänzt.

- **Der Autor kam nie im PDF an.** `pdfAuthorMeta()` setzte ein
  `<meta name="author">` in der Annahme, Chromium übernehme es; nachgemessen
  mit Chrome 154: das Info-Verzeichnis trägt nur Title, Creator (die
  Browserkennung), Producer und die Daten. Die Desktop-Fassung trägt Titel,
  Autor, Betreff, Stichwörter und „PureQuill Writer“ als Ersteller jetzt nach
  dem Drucken selbst ein (`desktop/pdf-info.js`, inkrementelle
  Aktualisierung: neues Info-Objekt, Querverweis, Trailer mit `/Prev`; der
  Inhalt davor bleibt Byte für Byte). `check-export.mjs` prüft das an jedem
  Testdokument (285/285). Nicht in der echten Electron-App nachgemessen,
  nur mit Chrome headless und denselben `printToPDF`-Optionen.

- **Listen: Unterpunkte gingen beim Speichern verloren, der Listenknopf
  baute ungültiges HTML.** Durchgang über alle üblichen Wege, eine Liste
  anzufangen (Tippen, Knopf, Menü, Palette, Enter/Tab/Rücktaste,
  Einfügen), 34 Fälle. Gefunden und behoben:
  - Mit **Tab** eingerückte Unterpunkte legte Chrome als `<ol><li>…</li><ol>`
    ab; Word-, Markdown- und Textexport lasen nur `<li>`-Kinder und ließen
    die Unterpunkte **ohne Warnung weg**.
  - Der **Listenknopf** (auch Palette, „/“-Menü, Format › Liste) legte die
    Liste in den Absatz: `<p><ol>…</ol></p>`. Nach dem Neuladen standen
    leere Absätze davor und danach, Ausschalten verschmolz die Einträge zu
    einem Absatz mit `<br>`, die Schreibmarke sprang an den Eintragsanfang.
  - `listenOrdnen()` bringt beides in gültige Form, nach jeder
    Listenaktion, in `flush()` und beim Laden (repariert Altbestand).
    Ausschalten, Art wechseln (ganze Liste, wie Word) und Ausrücken
    (`liAusruecken`) macht das Programm jetzt selbst, weil Chromes
    `outdent` mit richtig verschachtelten Listen `<li>` in `<li>` baute und
    Schriftgrößen-`<span>`s einstreute.
  - **Rücktaste am Anfang eines Eintrags** tat beim ersten nichts (den Punkt
    bekam man nie weg) und verschmolz spätere sofort mit dem vorigen. Jetzt
    wie Word: der Punkt geht, der Text bleibt als Absatz, eine Nummerierung
    danach zählt weiter; ein Unterpunkt rückt eine Ebene hinaus.
  - **Strg+Z direkt nach „1. “** gibt den getippten Text zurück statt einer
    leeren Liste.
  - **„3. “ beginnt bei 3**, „1) “ zählt mit Klammer, „- “ setzt einen
    Strich statt eines Punkts, wie in Word.
  - Gleichartige Listen direkt hintereinander werden zusammengefasst.

- **Listen brechen am Seitenende zwischen den Einträgen um**, wie in Word.
  Bisher war eine Liste für den Umbruch ein Block: passte sie nicht ganz,
  sprang sie komplett auf die nächste Seite (gemessen: 65 mm leer bei zwölf
  kurzen Punkten, die fast alle noch Platz gehabt hätten). Und war sie
  länger als eine Seite, lief sie durch Fußzeile und Seitenabstand; der
  Druck teilte sie richtig und hatte danach eine Seite mehr als die Ansicht
  (8 statt 7, letzte Seite ohne Kopf- und Fußzeile). Jetzt wie beim
  zeilenweisen Tabellenumbruch: der erste Eintrag, der über die Seite ragt,
  bekommt einen Abstand bis zur nächsten Seite (Klasse `pgli`, reine
  Anzeige, `flush()` und der Druck nehmen sie heraus), und der Druck bricht
  vor genau diesem Eintrag um (`seitenAnfaenge`). `check-export.mjs` hat
  dafür eine 70-Punkte-Liste mit Unterliste im Prüfdokument und schlug mit
  dem alten Stand in allen sieben Formaten an (285/285 mit dem neuen).
  Ein einzelner Eintrag länger als eine Seite bleibt stehen wie ein
  überlanger Absatz; Absätze teilen weiterhin nicht zeilenweise.

- **Überschriften blieben allein unten auf der Seite stehen**, der Text dazu
  begann erst auf der nächsten. Jetzt wandert die Überschrift mit, wie in
  Word („Nicht vom nächsten Absatz trennen“ ist dort bei Überschriften
  voreingestellt). Anders als Word über Leerzeilen hinweg: Word bindet die
  Überschrift nur an den nächsten Absatz, ist das eine Leerzeile, stehen
  beide allein unten. Mehrere Überschriften untereinander (H1 + H2) zählen
  als eine Einheit. Vom folgenden Inhalt muss der Anfang mit auf die Seite:
  ein Absatz oder eine kurze Tabelle ganz (beide wandern bisher als
  Ganzes), bei Liste und langer Tabelle der erste Eintrag bzw. die erste
  Zeile, bei einem überlangen Absatz zwei Zeilen. Geprüft je Fall in 30
  Lagen zur Seitengrenze (Absatz, Leerzeilen, H1+H2, Liste, kurze und lange
  Tabelle, überlanger Absatz).

- **Absätze brechen am Seitenende zeilenweise um, mit Absatzkontrolle wie
  in Word.** Bisher wanderte ein Absatz, der nicht ganz auf die Seite
  passte, komplett weiter (gemessen: 22 mm leer bei fünf Zeilen), und einer,
  der länger als eine Seite war, lief durch Fußzeile und Seitenabstand; der
  Druck teilte ihn und hatte dann eine Seite mehr (10 statt 9, letzte Seite
  ohne Kopf- und Fußzeile). Jetzt bricht er zwischen zwei Zeilen um,
  mindestens zwei Zeilen stehen auf jeder Seite, unter vier Zeilen wandert
  er als Ganzes — dieselbe Regel wie `orphans/widows: 2`, mit der Chromium
  druckt, deshalb bricht der Druck von selbst an derselben Zeile.
  Technik (`absatzTeilen`): an den Anfang der ersten Zeile der nächsten
  Seite kommt ein Platzhalter der Breite 0 (`span.pgspalt-h`), der nur diese
  Zeile höher macht. Er steckt mit dem ersten Buchstaben in einer
  `white-space:nowrap`-Hülle (`span.pgspalt`): allein passte er noch ans
  Ende der vorigen Zeile, und dort wanderte eine Zeile zu viel (auch ein
  Wortverbinder U+2060 half nicht, nachgestellt). Reine Anzeige wie
  `tr.pgzeile`: reflow, `flush()`, Kopieren und Druck nehmen ihn heraus, die
  Markierung bleibt über Zeichenpositionen erhalten. Rücktaste am
  Zeilenanfang und Entf am Zeilenende trafen den Platzhalter statt des
  Zeichens und schienen nichts zu tun; sie werden umgelenkt
  (`pgspaltUmgehen`). Geprüft in 90 Lagen (4 bis 20 Zeilen) und an einem
  Absatz über drei Seiten: nie eine Einzelzeile, nie eine Zeile im Rand;
  dazu Schreibmarke beim Neuumbruch, Tippen, Rücktaste, Entf, Speichern,
  Kopieren. `check-export.mjs` hat einen Absatz länger als eine Seite im
  Prüfdokument und schlug mit dem alten Stand in allen Formaten an.
  Überschriften nehmen jetzt nur noch die ersten zwei Zeilen eines solchen
  Absatzes mit auf die Seite. Nicht nachgestellt: echte Mausklicks und
  Pfeiltasten am Platzhalter (die Tastatursimulation hier löst keine
  Eingabeereignisse aus).

- **Fette Zwischentitel blieben allein am Seitenende.** Aus Webseiten kommen
  Zwischentitel oft als fetter Absatz statt als Überschrift („Mehr zum
  Thema“ in Toms Test, mit zwei Testdateien bestätigt). Ein Absatz, der eine
  Zeile lang und ganz fett ist (`istZwischentitel`), hält beim Umbruch jetzt
  wie eine Überschrift zu seinem Text. Über Word hinaus, das nur die
  Formatvorlage kennt; der Absatz bleibt ein Absatz. Teilweise fette und
  mehrzeilige Absätze zählen nicht.

- **Öffnen-Fenster ging immer wieder auf** (im eingebauten Browser der
  Claude-App, Toms Test). Ein einziges `catch` fing alles ab: scheiterte
  erst das Lesen der schon gewählten Datei oder das Laden danach, öffnete
  `loadDocumentFile()` noch einen Dialog. Jetzt nur dann ein Ersatzdialog,
  wenn der Dialog selbst nicht aufging; sonst eine Meldung mit dem Grund.
  Das Ersatz-Dateifeld hängt bis zur Wahl im Dokument, weil `change` an
  einem losen Element nicht in jedem eingebetteten Chromium sicher feuert.
  Nachgestellt mit nachgebildetem Dialog (Lesen scheitert, Dialog geht
  nicht auf, Abbrechen, Normalfall); den echten Dialog der Claude-App kann
  ich nicht bedienen. Chrome, Edge und die Store-App waren nicht betroffen.
  Nachtrag: Dort gibt der moderne Dialog die gewählte Datei gar nicht heraus
  („file could not be read“). Scheitert das Lesen, merkt sich das Programm
  das (`pqwOhnePicker`), bittet um eine neue Wahl und öffnet sofort den
  einfachen Dateidialog; ab dann nur noch diesen.

- **Listen aus Word einfügen.** Word legt beim Kopieren keine
  zusammenhängende Liste ab. Word im Browser und das neue Word liefern jeden
  Punkt als eigene Mini-Liste (`div.ListContainerWrapper`, Ebene nur in
  `data-aria-level`); daraus wurde eine Liste je Punkt, jede begann bei 1
  (aus 1, 2, 3 wurde 1, 1, 1), Unterpunkte standen nicht eingerückt, an
  jedem Punkt hing ein geschütztes Leerzeichen. Word am PC (klassisch)
  liefert Absätze mit `mso-list` und das Zeichen als Text davor; Punkte in
  Symbol/Wingdings kamen als „·“, „o“, „§“ an, Listen gar nicht.
  `wordListen()` baut beim Einfügen daraus eine verschachtelte Liste mit
  Startnummer und Stil (a/b/c, römisch, Klammer, Strich, Kreis, Quadrat,
  Haken). Geprüft mit Toms echter Zwischenablage (Word im Browser) und dem
  bekannten Aufbau von Word am PC (nachgebaut, keine echte Probe); Listen
  aus Webseiten unverändert, Weiterschreiben mit Enter und der Word-Umlauf
  gehen.

- **Verschachtelte Nummerierung zählt wie Word: 1. → a. → i.** Bisher zählte
  jede Ebene 1., 2., 3. (Toms Vergleich mit Word). Jetzt per CSS für Listen
  ohne eigenen Stil, ebenso im HTML-Export und im Nur-Text-Export (der auch
  die Startnummer und die Listenstile übernimmt). Word-Export: die
  Grundstile sind mehrstufig wie Words Standardlisten (Nummern decimal →
  lowerLetter → lowerRoman, Punkte • → o → ▪), und eine Unterliste im
  Grundstil hängt an der numId ihrer Liste. Mit eigener numId zählte Word die
  Unterpunkte über verschiedene Hauptpunkte hinweg weiter (a, b, dann c, d).
  Word-Import und Einfügen aus Word: Words Standardebenen (a., i.) werden zum
  Grundstil statt zu einem eigenen Stil, sonst kam „i.“ als „I.“ an und
  „a.“ beim Speichern als „a)“ zurück. Geprüft: Anzeige, Word-XML,
  Umlauf (unverändert), Text, Einfügen; check-export 285/285.

- **Am Seitenende knapp passende Zeilen: Druck hatte eine Seite mehr.**
  Mit Calibri 12 endete eine Zeile eines geteilten Absatzes am Bildschirm
  0,9 px über der Unterkante; im Druck (andere Rundung) passte sie nicht,
  wanderte weiter, und das PDF hatte 11 statt 10 Seiten, die letzte ohne
  Fußzeile (`check-export.mjs`, Formate „ohne Kopfzeile“). Absatzteilung
  rechnet jetzt mit 3 px Spielraum (wie Tabellenzeilen mit 6 px), Blöcke und
  Listeneinträge mit 2 px statt bisher 1 px Überhang zugunsten des
  Bildschirms. Geprüft mit 11 und 12 pt: 285/285.

### Geändert

- **Schriftauswahl wie in Word.** Statt der festen Liste mit rund 30
  Schriften ein beschreibbares Feld mit eigener Liste: oben „Zuletzt
  verwendet“ (fünf), darunter „Alle Schriftarten“ mit Anzahl, beide
  zuklappbar, jede Schrift größer und in ihrer eigenen Form. Tippen filtert
  (Anfangstreffer zuerst), Pfeiltasten wandern, Eingabe übernimmt, Escape
  bricht ab; ein Name, der nicht in der Liste steht, aber installiert ist,
  lässt sich eintippen. Woher „alle“ kommen: in der App vom System
  (queryLocalFonts), im Browser **ohne Erlaubnisabfrage** (Toms Wunsch) über
  rund 300 bekannte Namen (Windows, Office, macOS, Linux), die einzeln auf
  Vorhandensein geprüft werden — auf Toms Rechner 131 Schriften. Umleitungen
  wie Helvetica → Arial und die Linux-Zwillinge erscheinen nicht doppelt.
  Weggelassen: Schriften für andere Schriftsysteme (CJK, Arabisch,
  Hebräisch, Thai, indische …) und Symbolschriften (Wingdings & Co.); steht
  eine davon im Dokument, erscheint sie trotzdem. Dabei behoben: Kam der
  Fokus aus einem Eingabefeld, setzte `edAuswahlHolen` die Schreibmarke an
  den Dokumentanfang statt auf die Markierung — gilt auch fürs Größenfeld.
  Die Auswahl im Dialog „Neues Dokument“ und in den Einstellungen bleibt
  bei der kurzen Liste.

- **Handy-Ansicht in der Browserfassung** (Bildschirm bis 600 px breit, die
  Store- und Desktopfassung bleibt unberührt). Bisher stand dort die A4-Seite
  in voller Breite, der Text lief rechts hinaus, und vier Werkzeugzeilen
  fraßen den halben Bildschirm. Jetzt wie die Mobilansicht von Word und
  Google Docs: der Text fließt über die Bildschirmbreite, ohne Seitenrahmen,
  Lineal und Seitenumbrüche (Kopf-/Fußzeile und Seiten bleiben im Dokument
  und im Druck). Eine wischbare Werkzeugzeile, die Menüs hinter ☰, die
  Statuszeile zeigt nur Wörter und Sicherung. **Ansicht › Seitenansicht**
  schaltet zur echten Seite zurück, eingepasst (dafür darf der Zoom auf dem
  Handy bis 25 % statt 45 % sinken, sonst ragte die Seite hinaus). Die
  Statuszeile lässt sich auf schmalen Bildschirmen seitlich wischen.
  Technik: Klasse `body.handy` über `handyAnwenden()` (auch beim Drehen),
  `paginate()` räumt dann nur Umbruchspuren ab, `S.handySeiten` merkt die Wahl.

- **Schrift und Größe für markierten Text, wie in Word** (Toms Entscheidung:
  PureQuill soll eine vollwertige Word-/OpenOffice-Alternative sein). Bisher
  galten Schrift- und Größenfeld immer für das ganze Dokument. Jetzt:
  Markierung → nur die Markierung; nichts markiert → das als Nächstes
  Getippte; alles markiert (Strg+A) → Grundschrift/-größe des Dokuments.
  Die Felder zeigen, was an der Schreibmarke gilt, bei gemischter
  Markierung bleiben sie leer. Neu: **Strg+Umschalt+> / Strg+<** (und
  Strg+] / Strg+[) zur nächsten Größe der Word-Liste.
  Technik: Größe am Text absolut als `calc(Npt * var(--zoom,1))` (im Druck
  ist --zoom 1; relativ in em verschachtelte sie sich), Schrift als Stapel
  mit Zwillingen. Gesetzt über execCommand `fontName`/`fontSize 7`, deren
  `<font>`-Zwischenform `schriftNormalisieren()` in Spans mit dem echten Wert
  verwandelt; was der Grundschrift entspricht, entfällt.
  **Word-Import wortgenau:** Schriften am Text kamen bisher gar nicht mit,
  Größen nur relativ und in Überschriften nicht. Jetzt jede abweichende
  Schrift (Word-Name zuerst, damit er beim Speichern erhalten bleibt, auch
  wenn sie hier fehlt) und Größe, auch in Überschriften und Titeln.
  Geprüft an Toms echter Word-365-Datei (Titel Aptos Display 28, Überschrift
  Aptos Display 20 blau, Times 16, Comic Sans 9 rot, Georgia 14, Tabelle
  Arial 10): alles stimmt, und Speichern + Wiedereinlesen ist verlustfrei.
  **Word-Export:** Schriften am Text als `w:rFonts`; die Überschrift-
  Vorlagen stehen jetzt im Verhältnis zur Grundgröße wie in der Anzeige
  (bisher fest 18/15/13 pt). HTML und EPUB bekommen feste pt.
  Die Hilfe-Kürzel schützen < und > jetzt im HTML (`helpKuerzel`), das
  Prüfskript liest sie entsprechend.

- **Standardschrift Calibri 12 statt 11** (Toms Wunsch) für neue Nutzer, für
  „Standardwerte wiederherstellen“ und den Werkszustand. Word 365 und Word
  online nehmen Aptos 12; Aptos gibt es aber nur mit Office, deshalb bleibt
  Calibri (jedes Windows, unter Linux Carlito). Google Docs nimmt Arial 11.
  Bestehende Einstellungen und Dokumente bleiben unverändert.

- **Bilder: „Text umfließt“** (Schritt 2 von 2). Neue Layout-Art: das Bild
  steht links oder rechts, der Text läuft daneben weiter (Words
  „Quadrat“). Im Dokument steht es vor dem Absatz, den es umfließen lässt
  (`figure.fig.umfl`, CSS-float, Breite am Rahmen). Ausrichtung in der
  Leiste nur links/rechts; Verschieben per Ziehen setzt es vor den Absatz
  unter dem Zeiger, die Seite folgt der Zeigerhälfte (`umflZiehen`).
  Word-Export: Anker mit `wrapSquare`, am Rand ausgerichtet, eingesetzt in
  den folgenden Textabsatz statt in einen eigenen (sonst entstünde in Word
  eine Leerzeile; `umflAnkerEinsetzen`, sicher gegen Tabellenzellen).
  Word-Import: bisher kam jedes Bild als zentrierte eigene Zeile an; ein
  umflossenes (Quadrat, Passend, Transparent) bleibt jetzt umflossen, die
  Seite aus der Ausrichtung oder Lage. Geprüft: Umfließen links und
  rechts, Ziehen, Eckanfasser, Word hin und zurück; `check-export.mjs` hat
  ein umflossenes Bild im Prüfdokument, Druck und Ansicht brechen gleich um
  (285/285). Hilfe in allen sieben Sprachen.

- **Bilder: neue Leiste und Layout „wie der Text zum Bild steht“** (Toms
  Wunsch, Schritt 1 von 2; Schritt 2 wird „Text umfließt“).
  - Die Leiste schwebt über dem Bild, mit Symbolen statt Textknöpfen wie in
    Word 365 und Google Docs: Layout ▾, Ausrichtung, Bildunterschrift,
    ⋯ (Alternativtext, neu: **Bild ersetzen**), Papierkorb. Der
    Breitenregler entfällt; Größe über **vier Eckanfasser**, beim Ziehen
    steht die Breite in Prozent am Bild, die Leiste tritt zurück.
  - **Layout** für jedes Bild: Eigene Zeile (wie bisher), **Hinter dem
    Text** (neu) und Vor dem Text (bisher nur die Unterschrift). Wechsel
    aus dem Text behält Stelle und Größe auf der Seite, zurück in den Text
    landet das Bild vor dem Absatz auf seiner Höhe. Die Unterschrift hat
    dieselbe Leiste und kann in eine eigene Zeile (data-sig fällt dann weg,
    sonst höbe placeFreeFigs sie wieder heraus).
  - Hinter dem Text: `z-index:-1` in einem isolierten Editor (sonst
    verschwand das Bild hinter dem Papier). Es bleibt auch ausgewählt
    hinten, wie in Word; Rahmen und acht Anfasser liegen auf einer eigenen
    Ebene über dem Text (`#hinterbox`), innerhalb des Rahmens verschiebt
    ein Zug das Bild auch über den Buchstaben. Gewählt wird es mit einem
    Klick neben die Schrift (`hinterBildAn`), auf einem Buchstaben bleibt
    der Klick beim Text. Word-Export setzt `behindDoc="1"`.
  - **Die Unterschrift kommt in eine eigene Zeile** an der Schreibstelle,
    linksbündig, 55 mm (Toms Wahl), statt frei vor dem Text. Frei legt man
    sie über Layout. Ohne `data-sig`, sonst höbe `placeFreeFigs` sie als
    Altbestand wieder heraus.
  - Das kleine Kreuz an der Unterschrift entfällt, Löschen über die Leiste
    oder Entf. Hilfe in allen sieben Sprachen angepasst.
  - Nicht nachgestellt: „Bild ersetzen“ mit echtem Dateidialog; die
    Bildunterschrift fällt beim Wechsel aus dem Text weg (frei liegende
    Bilder haben keine, wie in Word).

- **Schriftauswahl: nur Vorhandenes, alphabetisch, mehr Schriften.**
  - Angezeigt wird nur, was auf dem Rechner installiert ist (`schriftDa`,
    gemessen an der Breite eines Mustertextes; `document.fonts.check()`
    meldet lokale Schriften immer als vorhanden). Bisher standen Garamond und
    Book Antiqua auch auf PCs ohne Office in der Liste, geschrieben wurde in
    einer Ersatzschrift. Die Schrift des Dokuments erscheint immer, fehlt sie,
    mit „(nicht installiert)“.
  - Alphabetisch wie in Word statt nach Art gemischt (Toms Wunsch).
  - Neu, in jedem Windows enthalten: Candara, Comic Sans MS, Constantia,
    Corbel, Ink Free, Sitka Text; mit Office: Aptos, Century Gothic.
  - Linux: eine Schrift gilt als vorhanden, wenn ein freier Zwilling da ist
    (`SCHRIFT_DOPPEL`: Liberation, Carlito, Caladea, Comic Neue, URW Gothic,
    DejaVu, Open Sans …), und heißt weiter wie das Original, damit Word-
    Dateien dieselbe Schrift nennen. Ohne Zwilling bleibt sie ausgeblendet.
    Das .deb empfiehlt dafür zusätzlich `fonts-comic-neue` und
    `fonts-open-sans`.

- **PDF-Dialog:** Titel (vorausgefüllt mit dem Dokumentnamen, änderbar),
  Autor, unter „Weitere Angaben“ Betreff und Stichwörter. Lesezeichen aus
  Überschriften sind voreingestellt **aus**; bei schon exportierten
  Dokumenten einmalig zurückgesetzt, weil dort fast immer nur die alte
  Voreinstellung stand. Die Browserfassung zeigt nur den Titel: dort
  speichert der Druckdialog des Browsers, und der übernimmt nur `<title>`.
- **Autor kommt aus „Dein Name“** (Einstellungen → Allgemein, anfangs
  leer), wie Words Benutzername. Bisher füllten PDF und EPUB mit dem Namen
  vor, der zuletzt in irgendeinem Exportdialog stand, auch dem eines
  fremden Dokuments. Der alte Wert (`S.settings.author`) wird verworfen,
  nicht übernommen. Was im Dialog eingetragen wird, gilt nur für dieses
  Dokument.
  Die Liste steht unter Einstellungen → Autokorrektur → Ausnahmen, jedes
  Wort lässt sich einzeln entfernen. Sie liegt außerhalb von `S.settings`,
  „Werkszustand“ lässt sie also stehen wie das eigene Wörterbuch. Ein
  anderer Buchstabe nach der Rücktaste wird weiter groß, denn das ist ein
  Tippfehler, keine Rücknahme. Bewusst nicht in der Liste sind Kürzel, die
  oft als Wort am Satzende stehen („Jan.“, „Max.“, „No.“, „Inc.“).

## 1.2.0 — 2026-10-12

Zweite Folgeversion im Store, am 2026-10-12 eingereicht und freigegeben.
Tag `v1.2.0` auf `bc406b5`, Pakete x64 und arm64 in einer Einreichung,
ohne schrittweisen Rollout, nur Windows 10/11 Desktop. „Neuigkeiten“ in
sieben Sprachen (`suvantra-site/store-einreichung/Neuigkeiten-1.2.0.txt`).
Am selben Tag live: Browser-Fassung unter /app/, Linux-Pakete 1.2.0 unter
/download/linux/, Produktseiten und „What’s new“ (suvantra-site c95c31c).
1.2.0, weil neue Funktionen dabei sind (Word-Kompatibilität, neue Dialoge,
Versionsverlauf bis einen Monat).

### Neu

- **Linux-Fassung**: AppImage und .deb, je x64 und arm64, gebaut in WSL mit
  `desktop/scripts/linux-bauen.sh` (siehe `desktop/README.md`). Derselbe
  Electron-Code wie unter Windows, kein eigener Zweig. Das .deb empfiehlt
  Carlito, Caladea und Liberation: Chromium setzt diese unter Linux selbst für
  Calibri, Cambria, Times New Roman, Arial und Courier New ein (gemessen
  2026-10-08), sie sind maßgleich, Umbrüche und Seitenzahl bleiben wie in Word.
  Verbreitet wird sie über suvantra.eu, nicht über einen Store.
- **Deutsches Wörterbuch in den Linux-Paketen** (`prepare.mjs --linux`).
  Unter Windows bleibt es draußen, weil sich die GPL nicht mit dem
  Kopierschutz des Stores verträgt; die Linux-Pakete gehen ohne Store
  hinaus, also prüft Deutsch dort ab dem ersten Start ohne Netz. Lizenztext
  liegt daneben.
- **Freie Ersatzschriften** in `schriftStapel()` (`SCHRIFT_ERSATZ`): Palatino
  Linotype und Book Antiqua → Palatino/P052/TeX Gyre Pagella, Garamond → EB
  Garamond, Georgia → Gelasio, Verdana → DejaVu Sans. Unter Linux fielen diese
  Schriften vorher auf die Grundschrift bzw. Carlito. Greift nur, wo das
  Original fehlt; Windows und der Word-Export behalten den Originalnamen. Das
  .deb empfiehlt die Pakete dazu.
- **Tastenkürzel wie Word in der jeweiligen Sprache.** Bisher galten überall
  Strg+B/I/U (vom Browser geerbt), obwohl die Knöpfe seit 1.1.0 Words
  Buchstaben zeigen. Jetzt nach der Oberflächensprache (`KZ_SPRACHE`):
  - **Deutsch:** zusätzlich Strg+⇧+F / K / U.
  - **Französisch:** Fett zusätzlich auf Strg+G und Strg+⇧+G.
  - **Italienisch:** Fett zusätzlich auf Strg+G. Unterstrichen läge in Word
    auf Strg+S; das bleibt Speichern, weil die Quellen sich widersprechen und
    ein Speichern, das unterstreicht, der schlimmere Irrtum wäre.
  - **Spanisch (nur Desktop-Fassung):** wie Word — Fett Strg+N, Kursiv
    Strg+K, Unterstrichen Strg+S, Speichern Strg+G, Neu Strg+U, Öffnen
    Strg+A, Alles markieren Strg+E, Suchen Strg+B, Ersetzen Strg+L, Link
    Strg+Alt+K, links/zentriert/rechts/Blocksatz Strg+Q/T/D/J.
  - **Portugiesisch (nur Desktop-Fassung):** wie Word — Fett Strg+N, Kursiv
    Strg+I, Unterstrichen Strg+S, Speichern Strg+B, Neu Strg+O, Öffnen
    Strg+A, Alles markieren Strg+T, Suchen Strg+L, Ersetzen Strg+U, Link
    Strg+K, links/zentriert/rechts/Blocksatz Strg+Q/E/G/J.
  - Englisch, Polnisch: unverändert, Word nimmt dort Strg+B/I/U.
  - In der Browser-Fassung behalten es/pt die bisherige Belegung: der Browser
    gibt Strg+N und Strg+T nie an die Seite, Fett und Zentrieren bzw. Alles
    markieren gingen dort ins Leere. Die Hilfe sagt das.
  - Alte Wege bleiben Zweitweg, solange die Sprache die Taste nicht anders
    braucht (Strg+F sucht auch im Spanischen weiter).
  - Menüs, Befehlspalette, Tooltips und Hilfe zeigen die Tasten der Sprache.
    Die Hilfe nennt sprachabhängige Tasten über Platzhalter (`{kz:id}`), die
    aus derselben Tabelle kommen — sie kann keine Taste mehr nennen, die in
    der Sprache etwas anderes tut. `check-kuerzel.mjs` prüft jede Sprache
    gegen ihre eigene Belegung.
  - Recherche 2026-10-10: Microsofts Kürzelseiten je Sprache (selbst aus
    einer englischen Vorlage übersetzt und darum teils widersprüchlich), dazu
    Kursunterlagen und Foren je Sprache. Am unsichersten: Italienisch
    (Speichern) und Französisch (Strg+G gegen Strg+⇧+G, darum beide).
  - Geprüft: 106 Tastendrücke über sechs Sprachen und beide Fassungen, je mit
    der erwarteten Wirkung; echtes Formatieren in de/fr/es/pt/en; Strg+B in
    einem Eingabefeld formatiert den Editor nicht; check-kuerzel und
    check-hilfe-marken grün.
- **Einfügen fragt bei Bildern nach.** Fremder Inhalt (Webseite, E-Mail,
  Word) mit Text und Bildern öffnet vor dem Einsetzen die Frage „Bilder
  mitkopieren?“ mit der Zahl der Bilder: *Ohne Bilder einfügen*
  (vorausgewählt, Enter), *Mit Bildern einfügen*, *Abbrechen*. Ohne Bilder
  kommt der Text samt Überschriften, Listen und Hervorhebungen; leer
  gewordene Absätze fallen weg. Nicht gefragt wird bei Inhalt aus einem
  eigenen PureQuill-Dokument (dessen Bilder sind schon eingepasst, beim
  Umstellen von Absätzen wäre die Frage im Weg) und bei reinen Bildern
  (Bildschirmfotos). Die Leiste „Nur Text übernehmen“ danach bleibt.
- **Bilder in Kopf- und Fußzeile** (Logo, Siegel): Bildsymbol in der Leiste
  über der Zeile oder „Bild einfügen …“ im Dialog *Kopf- und Fußzeile*. Dort
  je Bild Seite (links/Mitte/rechts), Höhe (Seitenverhältnis bleibt, die
  Kante, an der es steht, auch) und Entfernen. Ein eigenes Bild steht zuerst
  rechts, 15 mm hoch, und schiebt den Text weg wie ein Bild im Word-Text.
  Gedruckt, als PDF und nach Word gespeichert an derselben Stelle.
- **Erste Seite anders** wie in Word (`w:titlePg`): Häkchen im Dialog
  *Kopf- und Fußzeile*, darunter eigene Zeilen für Seite 1 (`d.hdr1`/`d.ftr1`,
  `d.ersteAnders`; intern „hdr1“/„ftr1“, `hfFuerSeite()` wählt je Seite).
  Anfangs leer wie in Word; Abstände zum Rand gelten für beide. Gedacht für
  den Briefbogen mit Logo und Bankzeile nur auf Blatt 1 und das Deckblatt
  ohne Kopfzeile — beides kam aus Word-Dateien bisher falsch an: die Zeile
  der ersten Seite fehlte, oder (ohne Standardzeile) stand sie auf jeder Seite.
  - Seite 1 bekommt das **größere** der beiden Bänder: der Druck kann
    Seite 1 nur mehr Platz geben als den übrigen (thead/tfoot wiederholen
    sich gleich hoch). Bei einem Deckblatt ohne Kopf beginnt der Text auf
    Seite 1 darum am Band der Folgeseiten statt am Rand (gemessen 1,1 mm
    tiefer als in Word).
  - **Druck:** jede Seite bekommt ihre eigenen Zeilen (siehe „Seitenzahl im
    Druck“ unter Behoben), Seite 1 eben die der ersten Seite. Ein erster
    Weg — die fixierten Zeilen auf Seite 1 weiß zuzudecken — ist dadurch
    überholt. Was davon blieb: `@page` links und rechts auf 0, die
    Seitenränder tragen Rahmen und Druckzeilen selbst (ragte etwas im Fluss
    über die Druckfläche, verkleinerte Chromium die ganze Seite auf 86 %), und
    die 0,8-px-Linie an `.body` ist im Druck weg (sie schob den Rahmen
    0,3 mm unter die Kante der Druckfläche).
  - Export: `header2.xml`/`footer2.xml` mit `type="first"` plus
    `w:titlePg`; ist die Zeile der ersten Seite aus, keine Datei (Word lässt
    sie dann leer). Import liest `first` nur bei gesetztem `titlePg` und
    weicht für die Standardzeile dann nicht mehr auf `first` aus.
  - Der Fingerabdruck für „ungespeichert“ (`dokStand()`) nimmt die neuen
    Felder nur auf, wenn sie gesetzt sind — sonst gälte nach dem Update jede
    gespeicherte Datei als geändert.
  - Geprüft mit zwei weiteren Word-Dateien (Brief mit eigener erster Seite,
    Deckblatt ohne Kopf): Bilder auf Seite 1 im PDF ≤ 0,1 mm neben Words
    PDF, Seite 2 ohne sie; Folgezeile auf Seite 1 verdeckt (als Bild aus dem
    PDF geprüft, `pdf-foto.cjs`); Umlauf über Word identisch.
- **Dialog „Neues Dokument“ neu und kompakt** (Entwurf A, Tom 2026-10-12):
  oben nur Titel, Format und Schrift. Der **Titel** lässt sich gleich beim
  Anlegen eintippen (Schreibmarke steht im Feld, Enter legt an; leer bleibt
  es bei „Ohne Titel“ und der Benennung nach der ersten Zeile). Ein
  eingetippter Titel setzt `customTitle`, sonst ersetzte `flush()` ihn
  beim ersten Tippen durch die erste Textzeile — im Test aufgefallen. Das
  **Format** ist eine Klappliste (Name und Maße, die Beschreibungen wie
  „Standard für alles“ fielen auf Toms Wunsch weg), darunter „Eigene
  Formate“, ganz unten „Eigene Maße …“; Hoch- und Querformat als zwei
  Seitensymbole daneben. Ein eigenes Format löscht ein Papierkorb-Knopf
  neben der Liste. Zeilen- und Absatzabstand, Maßsystem, Ränder, Kopf-/
  Fußzeilenabstand und „Eigenes Format speichern“ (jetzt aus jedem Format,
  nicht nur aus eigenen Maßen) liegen unter **„Weitere Einstellungen“**,
  zugeklappt mit Kurzfassung „Ränder 25/25/20/25 mm · 1,15“. Bis 1.2
  standen sieben Formatkarten und alle Felder offen untereinander. „Seiten-
  format“ für ein bestehendes Dokument hat denselben Aufbau ohne Titel und
  Schrift. Die **Seitenvorschau** zeigt die Formate maßstäblich zueinander
  (bis 1.2 wurde jede Seite auf dieselbe Höhe gezogen, A4 und A5 sahen
  gleich aus), Textzeilen im Satzspiegel und beim Geschäftsbrief das
  Anschriftfeld nach DIN 5008. Geprüft: `werkzeuge/pruefen/neues-dokument.cjs`,
  `format-vorschau.cjs`.
- **Auf Werkszustand zurücksetzen** (Einstellungen › Allgemein, mit
  Rückfrage): Einstellungen und Ansicht zurück auf den Auslieferungsstand —
  Farbschema, Sprache, Schrift und Format neuer Dokumente, Autokorrektur,
  Zoom, Seitenleisten, Schreibziel. Dokumente, Notizen, Glossare, eigene
  Formate, das eigene Wörterbuch, verknüpfte Dateien und die automatische
  Sicherung bleiben; wer alles loswerden will, hat weiter „Alle Daten
  löschen“. Zurückgesetzt wird eine feste Liste (`WERK_ANSICHT`,
  `WERK_WEG`), nicht „alles außer den Daten“: in `S` stehen auch Merker
  gelaufener Umstellungen, die sonst ein zweites Mal über die Dokumente
  liefen. Der Auslieferungsstand steht dafür an einer Stelle
  (`standardEinstellungen()`), danach lädt das Programm neu und die
  Migrationen ergänzen den Rest wie beim ersten Start. Geprüft:
  `werkzeuge/pruefen/werkszustand.cjs` (eigene, flüchtige Sitzung).
- **Einstellungen mit Seitenleiste** wie im Optionsdialog von OpenOffice und
  Word, statt drei Reitern oben (Toms Wunsch: „Allgemein“ war zu lang). Fünf
  Bereiche mit Symbol: Allgemein (Sprache, Farbschema, Schreiben, Maßsystem,
  Abbildungsverzeichnis), **Neue Dokumente** (Schrift, Abstände, Seitenformat,
  Word-Standard — vorher in „Allgemein“), Autokorrektur, Speichern (die drei
  Speicherorte) und **Zwischenstände** (vorher oben in „Speichern“, das
  sonst nicht ohne Rollen passte). „Auf Werkszustand zurücksetzen …“ steht
  unten links in der Knopfleiste wie OpenOffices „Zurücksetzen“. Die
  Inhaltsfläche ist für alle Bereiche gleich hoch (580 px, im kleinen
  Fenster weniger, dann rollt nur sie), der Dialog springt beim Wechsel
  nicht; gemessen mit `dialog-reiter.cjs`. Unter 640 px Breite liegt die
  Leiste waagerecht über dem Inhalt. Die Hilfe nennt weiter „Einstellungen ›
  Allgemein/Speichern/Autokorrektur“ — das stimmt, weil Maßsystem und
  Abbildungsverzeichnis in „Allgemein“ und die Speicherkarten in „Speichern“
  geblieben sind.
  - **Texte klarer** (Toms Durchsicht): „Programm“ statt „Benutzeroberfläche“;
    „Zeile beim Schreiben · in der Fenstermitte halten“ statt „Schreib-
    maschinen-Scrollen“; „Leisten beim Schreiben · abblenden, solange du
    tippst“ statt „tritt zurück“; Abschnitt „Bearbeiten“ mit „Maßeinheit“
    (Millimeter/Zoll) und „im Menü Einfügen anbieten“. „Neue Dokumente“ sagt
    oben, dass es nur für künftig angelegte Dokumente gilt; „1,15 · Standard“
    in der Liste; **„Standardwerte wiederherstellen“** statt „Auf Word-Standard
    zurücksetzen“, darunter, was das setzt (Calibri 11 · Zeilenabstand 1,15 ·
    DIN A4). Autokorrektur mit Beispielen (`--` → –, „1. “ → Liste); der
    Hinweis zu den Anführungszeichen nannte die „oben gewählte“ Sprache, die
    jetzt auf einer anderen Seite steht. Zwischenstände erklären, was sie
    sind, und haben einen Knopf „Versionsverlauf öffnen…“. Alle neuen Texte
    in sieben Sprachen.
  - **Neue Dokumente**: Erklärungssatz in Toms Wortlaut („Voreinstellungen für
    neue Dokumente, die du ab jetzt anlegst. Das Format bestehender Dokumente
    bleibt bestehen.“).
  - **Speichern mit Ampel**: jede der drei Karten zeigt rechts ihren Zustand —
    grün „aktiv“, gelb „Zugriff nötig“ (eingerichtet, Zugriff nach dem
    Neustart verloren), grau „aus“ oder „nicht verfügbar“. Bewusst kein Rot
    für „aus“: Nummer 2 und 3 sind freiwillig. In der App heißt Karte 1
    „Arbeitsstand im Programmspeicher“.
  - **Speichern einfacher** (Toms Durchsicht, Zielgruppe: Schreibende, keine
    Technikprofis): nur noch zwei Karten — „Programmspeicher“ (Browser:
    „Browserspeicher“) und „Automatische Sicherung von allem“, je mit einer
    Umfang-Zeile („Alles: 3 Dok. · …“, „Alles: Dokumente, Notizen, Glossare,
    Einstellungen · .pqw“). Die Karte für die Verknüpfung einzelner Dokumente
    mit einer .pqw ist raus: ein Sonderfall für Fortgeschrittene, der neben
    der Sicherung von allem und „Speichern als → Word“ mehr erklärt als
    hilft (ein Zwischenentwurf listete alle Reiter mit Zustand — zu
    kompliziert). Die Verknüpfung bleibt im Menü Datei › Sicherung, dort jetzt
    auch „Verbinden“ (bei abgelaufenem Zugriff) und „Verbindung lösen“.
    **Am Reiter** trägt ein verknüpftes Dokument ein kleines Dateisymbol mit
    Tooltip („Wird auch in Roman.pqw gespeichert“); ist der Zugriff
    abgelaufen, ist es gelb und verbindet per Klick neu. Der stille
    Zugriffscheck beim Öffnen der Einstellungen läuft für alle verknüpften
    Dokumente. Text, Umfang und Knöpfe beginnen bündig unter dem Titel
    (vorher drei verschiedene Linien), Text der Sicherung in Toms Wortlaut,
    der Cloud-Hinweis kein eigener Kasten mehr. Fläche der Einstellungen
    580 px. Hilfe: „an drei Orten, in den Einstellungen durchnummeriert“ und
    die Überschrift „Datei auf der Festplatte ist ausgegraut“ (jetzt „‚Mit
    Datei verknüpfen‘ fehlt im Menü“) in allen Sprachen angepasst.
  - **Zwischenstände übersichtlicher**: erst die Erklärung, dann die Felder.
    „Automatisch anlegen“ ist ein Feld mit „Aus“ als erstem Eintrag statt
    eines unbeschrifteten Hakens neben der Liste; „Aufbewahren: eine Woche“
    statt „Wie weit zurück: einen Monat“, der Hinweis zur Ausdünnung in
    einfacheren Worten. Ein Kasten zum aktiven Dokument zeigt Zahl und Alter
    seiner Zwischenstände („4 Zwischenstände · ältester: 09.10.2026, 14:04“)
    mit den Knöpfen „Zwischenstand anlegen“ und „Versionsverlauf öffnen…“.
  - **Was beim Schließen passiert** (Toms Frage): ein geschlossener Reiter
    ist nicht mehr im Programmspeicher — und mit ihm seine Zwischenstände.
    Das stand nirgends. Jetzt bei den Zwischenständen: sie gibt es nur in
    PureQuill, eine Word-Datei enthält sie nicht, eine .pqw schon, beim
    Schließen sind sie im Programm weg. Beim Programmspeicher: „Wenn du ein
    Dokument schließt, ist es hier weg. Speichere es vorher …“; bei der
    Sicherung: nur offene Dokumente, samt Zwischenständen.
  - **Manuelle Sicherung als eigene Karte** (Toms Vorschlag): „Alles
    sichern“ und „Sicherung laden“ standen unter dem Programmspeicher, als
    gehörten sie zu ihm — sie schreiben und lesen aber eine .pqw wie die
    automatische Sicherung. Jetzt Karte 3 „Manuelle Sicherung · einmalig als
    Datei“, ohne Ampel (eine Handlung, kein Zustand); beim Programmspeicher
    bleibt nur „Alle Daten löschen“. Einleitung: „Sichern kannst du sie
    zusätzlich automatisch oder von Hand.“ Für eine ruhigere Fläche trägt nur
    noch Karte 1 eine Umfang-Zeile (mit echten Zahlen), die Sätze der
    automatischen Sicherung sind ein Absatz, Knöpfe einheitlich 13 px.
    Fläche der Einstellungen 620 px: auch mit eingerichteter Sicherung passt
    alles ohne Rollen.
  - Portugiesisch: die heute neuen Texte im brasilianischen Portugiesisch der
    übrigen Oberfläche („salvar“, „você“, „arquivo“); sie waren zuerst
    europäisch geschrieben.

- **Versionsverlauf reicht bis zu einem Monat zurück** (Einstellungen ›
  Zwischenstände › „Wie weit zurück“: eine Stunde, einen Tag, eine Woche —
  Standard —, einen Monat). Bis 1.2 behielt jedes Dokument fest die
  **letzten 12** Zwischenstände, bei 30 s Abstand also gut sechs Minuten
  Arbeit — was gestern war, ließ sich nicht zurückholen. Jetzt wird
  ausgedünnt wie bei Time Machine (`histAusduennen()`): die fünf neuesten
  bleiben, ältere nur einer je Altersstufe (10/30 min, 1/2/4/8 h, 1/2/3/5 d,
  1/2/3 Wochen, 1 Monat), höchstens 19 statt 12 — der Speicher wächst also
  kaum. Im Zeitraffer gemessen (35 Tage, alle 10 Minuten ein Stand):
  Spanne Woche 13–14 Stände bis 6 Tage zurück, Monat 15–17 bis 19 Tage
  (der älteste fällt beim Überschreiten der Spanne weg, dann rückt der
  nächste nach). Läuft der Speicher voll, opfert `commit()` die ältesten
  Zwischenstände über alle Dokumente, nie den neuesten und nie den Text.
  Dazu Abstände „alle 10 Minuten“ und „alle 15 Minuten“. Die Hilfe sagte
  „die letzten zwölf“ — in allen sieben Sprachen berichtigt. Geprüft:
  `werkzeuge/pruefen/zwischenstaende.cjs`.

### Behoben

- **Verknüpfte Datei blieb beim schnellen Reiterwechsel zurück.** Das
  Mitschreiben in die .pqw lief über einen einzigen Zeitgeber für alle
  Dokumente: wer in Reiter A tippte und binnen einer Sekunde in Reiter B
  weiterschrieb, löschte den ausstehenden Schreibvorgang von A — die Datei
  von A hatte bis zum nächsten Tippen in A einen Stand zu wenig (im
  Programmspeicher war alles da). Jetzt ein Zeitgeber je Dokument
  (`fileTimers`); geprüft mit gestubbtem Dateizugriff, beide Dateien werden
  geschrieben (`werkzeuge/pruefen/mehrere-dateien.cjs`).

- **Eingefügte Bilder mitten im Text sprengten den Absatz.** Ein Bild aus
  einer Webseite, das im Fließtext stand, kam als Inline-Bild in voller
  Breite: die Zeile wurde so hoch wie das Bild, Umbrüche und Seiten
  verschoben sich — bei Fernbildern ein zweites Mal, sobald die Datei
  eintraf. Es wird jetzt ein eigener Bildblock hinter seinem Absatz, wie
  jedes Dokumentbild verschieb- und skalierbar. Ausnahmen: Symbole und
  Emoji bis 48 px bleiben in der Zeile, Bilder in Listen und Tabellen
  bleiben in ihrem Eintrag.
- **Ein Bild am Anfang des Eingefügten landete im Absatz der Schreibmarke.**
  Chrome verschmilzt den ersten eingefügten Block mit dem Absatz, in dem
  der Cursor steht; war das ein Bildblock, verlor er seine Hülle. Eingefügte
  Bildblöcke tragen jetzt eine Marke, `pasteBildReparatur()` stellt sie nach
  dem Einsetzen wieder her. Gilt auch für Inhalt aus dem eigenen Dokument.
- **Eingefügter Text behielt Größe, Farbe und Abstände der Quelle.** Chrome
  schreibt beim Einsetzen die gerade gültige Größe fest dazu
  (`font-size:14.6667px` bei Calibri 11) und gibt dem ersten Block, den es
  mit dem Absatz der Schreibmarke verschmilzt, Größe, Farbe und Abstände
  des Originals als Inline-Stil mit. Nach einer Änderung der Dokumentgröße
  blieb solcher Text in der alten Größe. Bei fremdem Inhalt gilt jetzt auch
  für das, was Chrome dazuschreibt, dieselbe Liste wie für die Quelle
  (Fett, Kursiv, Unterstrichen, Ausrichtung); bei eigenem Inhalt fällt nur
  eine Größe weg, die der Dokumentgröße entspricht.
- **Bilder in Kachel-Layouts blieben in voller Breite in der Zeile.**
  Nachrichten-, Rezept- und Blogseiten setzen Bild und Überschrift in einen
  Link ohne umgebenden Absatz; gemessen an Chefkoch standen 137 Bilder mit
  605 px im Text. Sie werden jetzt ein Bildblock vor ihrem Link.
- **Leere Absätze aus der Quelle und vom Einsetzen** (Wikipedia: 14 je
  Artikel, GitHub: 4 um Bildblöcke) hielten unsichtbar ihren Abstand. Neu
  eingefügte leere Absätze ohne `<br>` fallen weg; bewusste Leerzeilen und
  alles, was schon im Dokument stand, bleiben.
- **Bildblock ohne Bild** (Wikipedia-Video: das Video wird gefiltert, die
  Unterschrift blieb in einem leeren Bildblock): die Unterschrift wird ein
  Absatz.
- **Newsletter-Mails sprangen auf Seite 2 und ergaben eine beschädigte
  Word-Datei.** Gemeldet an einer Mailchimp-Mail: HTML-Mails bauen ihr
  Layout aus Tabellen, drei Ebenen tief, jede einspaltig. Fast die ganze
  Mail stand dadurch in einer Tabellenzeile, die sich nicht teilen lässt —
  sie sprang als Ganzes auf Seite 2, Seite 1 blieb leer. Und wo ein Bild
  aus einer Zelle gefiltert war, blieb eine Zeile ohne Zelle; Word verlangt
  mindestens eine und meldet die Datei als beschädigt.
  `pasteLayoutTabellen()` löst beim Einfügen Layout-Tabellen auf
  (`role="presentation"`, einspaltig oder selbst Tabellen enthaltend), ihr
  Inhalt wird zu Absätzen. Echte Datentabellen mit mehreren Spalten
  bleiben. Zusätzlich lässt der Word-Export Zeilen ohne Zelle und leere
  Tabellen weg, auch für Dokumente, die schon so gespeichert sind.
  Nachgeprüft vom Nutzer mit der echten Mail in der Desktop-Fassung aus dem
  Projektordner (2026-10-11): „jetzt ist es viel besser“.
- **Geprüft mit echtem Kopieren und Einfügen** über die Windows-
  Zwischenablage (Electron, `webContents.copy()`/`paste()`) an zehn Seiten:
  Wikipedia de und en, MDN, GitHub, Tagesschau, BBC, NASA, Chefkoch,
  Mozilla-Blog, Spiegel — je mit und ohne Bilder. Neun ohne Befund: nichts
  über den Rand, kein großes Bild in der Zeile, keine festen
  Schriftgrößen, keine leeren Absätze, Text davor und danach unversehrt,
  keine Programmfehler. Spiegel greift selbst ins Kopieren ein und lieferte
  wechselnde Inhalte; den tatsächlich kopierten Inhalt direkt eingefügt:
  voller Text, Rückfrage erscheint. Layout-Tabellen an einem
  Mailchimp-Nachbau (7 Tabellen → 0, zwei Seiten statt leerer erster) und
  an den neun Seiten (Wikipedia behält seine 6 Tabellen, echte Datentabelle
  bleibt), jedes Ergebnis nach Word exportiert: wohlgeformt, keine Zeile
  ohne Zelle. Dazu im headless Chrome: Enter = ohne Bilder, Abbrechen,
  keine Frage bei eigenem Inhalt und reinem Bild, Smiley bleibt in der
  Zeile, Leerzeile anderswo bleibt, nach Wechsel auf 16 pt folgt der Text,
  Knöpfe in allen sieben Sprachen in einer Zeile. `check-export.mjs`
  252/252.
  **Nicht geprüft:** Einfügen aus Word. In der Browser-Fassung lassen viele
  Seiten das Einbetten ihrer Bilder nicht zu (Tagesschau 76 von 76); die
  bleiben Verweise ins Netz — wie schon vorher.
- **Ausgefüllte Word-Formulare verloren beim Öffnen alle Antworten** — ohne
  Meldung, seit 1.0.0. Gemeldet an einem Formular des Goethe-Instituts (PEP-
  Dokumentation). Der Word-Leser kannte nur Absätze, Tabellen, Textläufe und
  Links; alles in einem Formularfeld (`w:sdt`, Inhaltssteuerelement) fiel
  samt Inhalt weg, ebenso nachverfolgt eingefügter Text (`w:ins`), Smart
  Tags und einfache Felder. Gelesen wird jetzt durch diese Hüllen hindurch,
  auf Absatz-, Block-, Zeilen- und Zellebene (`docxBloecke()`,
  `DOCX_HUELLE_LAUF`). Draußen bleiben gelöschter Text (`w:del`) und der
  graue Hinweis leerer Felder („Klicken oder tippen Sie hier …“,
  `showingPlcHdr`). Geprüft am echten Formular, mit Antworten ausgefüllt:
  alle vier Antworten und der nachverfolgte Text kommen an und gehen beim
  Speichern als Word wieder hinaus; gelöschter Text nicht.
- **Formatierung aus Word-Dateien** (am selben Formular):
  - **Schriftfarbe und GROSSBUCHSTABEN** (`w:color`, `w:caps`) wurden nicht
    gelesen — die dunkelblauen Versal-Überschriften kamen schwarz und klein
    an. Jetzt als Inline-Stil, und der Export schreibt beides zurück.
  - **Schriftgröße je Textstelle**: nur die Grundgröße wurde übernommen,
    Überschriften (11 pt) und Feldnamen (10 pt) standen in 9 pt wie der
    Text. Jetzt relativ in em zur Dokumentgröße (geht mit Zoom und mit einer
    späteren Änderung der Dokumentgröße mit); der Export schreibt `w:sz`.
  - **Tabellen ohne Rahmen** bekamen welche — Formulare ordnen ihre Felder
    in rahmenlosen Tabellen. Erkannt über `tblBorders`, Zellrahmen und die
    Tabellenvorlage samt `basedOn`; ohne Angabe gilt Words „Normale Tabelle“
    (ohne Rahmen). Im Editor zeigen feine gestrichelte Hilfslinien die
    Zellen (wie Words „Rasterlinien anzeigen“), in Vorschau, Druck,
    Leseansicht, HTML/EPUB ohne; der Export schreibt `nil`.
  - **Absätze in Tabellenzellen** wurden mit Zeilenumbrüchen zu einem
    zusammengezogen und verloren ihren Abstand; jetzt bleiben sie Absätze.
    Verschachtelte Tabellen in Zellen kamen gar nicht an; jetzt schon.
  - **Einzüge** (links, Erstzeile, hängend) wurden nicht gelesen — und der
    Word-Export schrieb Einzüge, die man im Editor gesetzt hatte, ebenfalls
    nicht. Beides behoben (margin-left/text-indent in em ↔ `w:ind`).
  - **Nummerierung zählte nach einer Unterbrechung neu** — die fünf
    Abschnitte des Formulars hießen alle „1.“, weil Aufzählungspunkte
    dazwischenstehen. Word zählt je Liste (`numId`) weiter; der Leser jetzt
    auch, als `<ol start="…">`, und liest `w:start`/`startOverride`.
    Umgekehrt im Export: alle nummerierten Listen eines Stils teilten sich
    eine Word-Liste, Word zählte über das ganze Dokument weiter (zwei
    getrennte Listen 1–3 wurden 1–3 und 4–6). Jetzt bekommt jede ihre
    eigene `w:num` mit ihrer Startnummer.
  - Nebenbei: `w:rPr` in Schemareihenfolge (rStyle stand am Ende).
  - Geprüft über den echten Weg (Datei öffnen → Editor → Speichern als Word
    → wieder öffnen → wieder speichern): zweiter und dritter Export
    zeichengleich; 11 Stellen farbig und versal, Größen 1,222/1,111 em,
    erste Tabelle ohne Rahmen mit 4 Absätzen, Einzüge als Erstzeileneinzug,
    Abschnitte 1–5. Getrennte Listen und `start="7"` überleben den Umlauf.
    `check-export.mjs` 252/252.
  **Nicht behoben:** die beiden Logos der Kopfzeile. Kopf- und Fußzeilen
  sind in PureQuill reiner Text; die Kopfzeile fällt beim Einlesen ganz weg.
  Eigener, größerer Schritt.

- **Schriftwechsel über die Werkzeugleiste** setzte `Schrift,serif` statt
  `schriftStapel()`: Eine fehlende serifenlose Schrift (unter Linux Verdana,
  Tahoma, Segoe UI, Trebuchet; auf dem Mac Calibri) erschien bis zum
  nächsten Öffnen mit Serifen. Und der Zeilenabstand blieb auf der Höhe der
  alten Schrift stehen, auch unter Windows: Calibri → Georgia stand im Editor
  bei 1,15 × 1,22 statt 1,15 × 1,15, rund 6 % weiter als im Export, bis das
  Dokument neu geöffnet wurde.
- **Doppelklick auf eine `.pqw` öffnete nur das Programm, nicht die Datei** —
  unter Windows wie Linux, seit 1.0.0. `main.js` liest jetzt die Befehlszeile
  (`dateienAus()`, unter Linux auch `file://`-Adressen): beim ersten Start
  holt `index.html` die Dateien ab, sobald es aufgebaut ist
  (`pqw:startDateien`); läuft das Programm schon, schickt `second-instance`
  sie hinüber (`pqw:dateien`). Beides geht durch `ladeDokumente()`, also
  schließt sich auch das Willkommensfenster, und eine Vollsicherung fragt
  vorher nach. Geprüft unter Linux (arm64-Paket) und Windows, mit
  Leerzeichen im Dateinamen.
- **Zeichenzahl zählte Absatzwechsel mit** — in Statusleiste, Auswahlanzeige,
  „Wörter zählen“ und beim Schreibziel in Zeichen. Ein leeres Dokument stand
  bei „1 Zeichen“, drei Absätze bei vier zu viel. Dazu rechneten Statusleiste
  (innerText) und Dialog (stripHtml) getrennt und zeigten für denselben Text
  verschiedene Zahlen (32 gegen 31, Word: 28). Jetzt zählt nur noch
  countStats(), ohne Zeilen- und Absatzwechsel wie Word; gemessen an sechs
  Fällen (leer, ein und drei Absätze, Leerzeile, Überschrift, Liste) und an
  einer Auswahl über zwei Absätze, alle gleich Word. Bestand schon in 1.0.0.
- **Vorschläge übersahen einen fehlenden Apostroph:** für „doesnt“ kamen
  „doesant“, „doesent“ …, nie „doesn’t“ — beim fehlenden Zeichen probierte
  `suggest()` nur Buchstaben. Jetzt wird der Apostroph an jeder Stelle
  versucht, gewogen wie ein Dreher, also vorn in der Liste. Angenommen wird
  nur, was als ganzes Wort im Wörterbuch steht (`checkOne()`), sonst machte
  die Teile-Regel von `check()` aus „cant“ ein „c'ant“. Der Vorschlag kommt
  im Apostroph, den die Autokorrektur setzen würde: typografisch, wenn
  *Anführungszeichen* an ist, sonst gerade. Gemessen: doesnt, dont, isnt,
  wouldnt, Im, thats → jeweils die Kurzform an erster Stelle, its → „Its,
  it's“, cant → „Cant, can't“; teh, recieve unverändert.
  **Elisionen in Französisch und Italienisch:** Diese Wörterbücher führen
  „j'“, „qu'“, „dell'“ … als eigene Einträge, „j'ai“ steht nirgends am
  Stück. Ein Vorschlag gilt darum auch, wenn der Kopf samt Apostroph ein
  solcher Eintrag ist und der Rest ein Wort, das mit Vokal oder h beginnt
  (sonst machte italienisch „po'“ aus „pomo“ ein „po'mo“). Englisch,
  Deutsch, Spanisch, Portugiesisch und Polnisch haben keine solchen
  Einträge, dort greift es nie. Gemessen: jai, quil, daccord, mappelle,
  lorsquil, quelquun, aujourdhui → Elision auf Platz 1; cest, nest, sest,
  lheure, lhomme, lami, jaime auf Platz 2 (hinter einem echten Wort);
  italienisch lanno, cè, lamico, unaltra, cosè, lultimo auf Platz 1,
  dovè auf 2. Gewöhnliche Tippfehler (maisn, beacoup, grazei, casaa,
  Hauser, obrigdo, ksiazka) unverändert. Im Prüfdialog in en/fr/it und
  mit beiden Einstellungen der Anführungszeichen geprüft.
- **Druckvorschau zeigte das Blatt in den Farben des Schemas** — auf Enzian
  dunkelblau mit heller Schrift, auf Tinte, Zyan, Bernstein und Phosphor
  ebenso dunkel, auf Morgensonne, Salbei & Co. getönt. Gedruckt wird aber
  immer schwarz auf Weiß. Das Blatt der Vorschau trägt jetzt dieselben
  Druckfarben wie `@media print` (`.pvinner .paper`); Leiste und Umgebung
  behalten das Schema. Gemessen über alle 17 Schemata: Blatt weiß, Text
  schwarz, Zitatrahmen und Seitenzahl in Druckfarbe. Bestand seit 1.0.0.
- **Druckvorschau zeigte leere Blätter** — der Text fehlte ganz, nur Kopf-
  und Fußzeile und Seitenzahl waren zu sehen. Die Vorschau klont #paper und
  nimmt dem Klon die IDs; damit verlor der Text jede `#editor`-Regel,
  darunter `position:relative;z-index:1`, und die Seitenflächen lagen über
  ihm. Auch Schriftgröße, Zeilen- und Absatzabstand, Überschriften und
  Tabellen fehlten. Der Klon trägt jetzt `.pvedit`, die Regeln für Satz und
  Aussehen gelten für `:is(#editor,.pvedit)`; die fürs Bearbeiten
  (Suchtreffer, Rechtschreibung, Auswahl) bleiben am Editor. Der
  Seitenumbruch zeigt in der Vorschau keine Strichlinie mehr. Gemessen an
  einem Dokument über vier Seiten (Überschriften, Liste, Zitat, Tabelle,
  40 Absätze, Seitenumbruch): alle 49 Blöcke stehen in der Vorschau auf
  0 px genau wie im Editor; `check-export.mjs` 252/252. Bestand seit 1.0.0.
- **Schließen-Kreuz im Reiter rückte bei kurzen Titeln zur Mitte.** Ein
  Reiter ist mindestens 88 px breit; bei „test“ blieb rechts Platz, und das
  Kreuz stand direkt hinter dem Titel. Jetzt `margin-left:auto`: gemessen
  an fünf Reitern (1 bis 37 Zeichen) steht es überall 13 px vom rechten Rand.
- **Logos und Bilder in Kopf- und Fußzeile fielen beim Öffnen einer
  Word-Datei weg** — seit 1.0.0. `docxHf()` las nur den Text der Absätze
  direkt unter `w:hdr`; Bilder, aber auch Text in Tabellen (der übliche
  Briefkopf: Logo links, Anschrift rechts) gingen verloren. Jetzt:
  - Bilder im Text (`wp:inline`), frei verankerte (`wp:anchor`, Bezug Blatt,
    Rand, Satzspiegel oder Absatz, Versatz oder Ausrichtung) und VML aus
    älteren Dateien, je über die eigene Beziehungsdatei der Teildatei
    (`word/_rels/header2.xml.rels`).
  - Lage **wie in Word, in Millimetern** (Toms Entscheidung gegen das
    einfachere „Seite links/Mitte/rechts“): gespeichert ab linkem Seitenrand
    und ab der Linie der Zeile nach innen, damit sie mitwandern, wenn man den
    Abstand zum Blatt verstellt. Bilder im Text schieben den Textkörper weg,
    verankerte nicht — wie in Word.
  - Text aus Tabellenzellen; steht er in einer Zelle, bekommt er deren
    Spalte (`tx`/`tw`), steht er unter einem Bild, dessen Versatz (`ty`).
  - Ohne `w:jc` steht ein Absatz links, wie in Word. Der Leser nahm bisher
    „Mitte“ an — linksbündige Kopfzeilen kamen zentriert an.
  - **Druck:** ragt ein Bild über die Zeile zur Blattkante hinaus (Logo bei
    8 mm, Kopfzeile bei 12,5 mm), druckte Chromium es ein zweites Mal auf
    die Gegenseite — unten auf Seite 1, oben auf Seite 2. Die fixierte
    Druckzeile beginnt jetzt am äußersten Bild (`hfUeberstand()`, `@page`-Rand
    entsprechend kleiner), nichts steht mehr über ihre Kante.
  - **Export:** Bilder gehen als verankerte Grafik mit Blattbezug hinaus
    (eigene `header1.xml.rels`, `word/media/`), andere Formate als PNG/JPEG
    werden PNG. Weil Word ein verankertes Bild den Text nicht wegschieben
    lässt, bekommt die Zeile so viel Abstand nach dem letzten (Kopf) bzw.
    vor dem ersten Absatz (Fuß), dass sie so hoch wird wie ein Bild „im
    Text“ — nicht der Seitenrand, der gälte für alle Seiten, auch wenn das
    Bild nur auf Seite 1 steht. Solche Bilder heißen in der Datei
    `PureQuill im Text …` (`HF_FLUSS_NAME`), daran erkennt der Import sie
    wieder; der Umlauf ist damit verlustfrei.
    Ohne Bilder ist die Kopfzeilendatei Zeichen für Zeichen wie vorher.
    `bildGrafikXml()`/`bildAnkerXml()` sind aus `figurXml()` herausgelöst
    und werden von beiden benutzt.
  - Geprüft mit fünf Dateien, die das echte Word gebaut hat
    (`werkzeuge/pruefen/hf-bilder-testdateien.ps1`: schwebend rechts,
    Tabelle mit Logo links, im Text zentriert, Fußzeile mit Siegel, nur
    Logo): Lage im PDF von PureQuill gegen Words eigenes PDF höchstens 0,3 mm
    daneben (`pdf-bilder.cjs`). Die von PureQuill gespeicherten Dateien
    öffnet Word ohne Rückfrage, die Bilder stehen dort auf 0,1 mm wie im
    Original (`word-pdf.ps1`). Bedienung (Seite, Höhe, Einfügen, Entfernen)
    über `hf-bilder-bedienung.cjs`; `check-export.mjs` 252/252.
  - Bekannte Grenze: EMF/WMF-Logos (alte Vorlagen) kann Chromium nicht
    zeigen, sie fallen weiter weg — wie im Fließtext.

- **Seitenzahl im Druck stand auf jeder Seite auf „0“** — im PDF und auf
  Papier „Seite 0 von 6“, seit 1.0 (am Bildschirm richtig; mit dem alten
  Stand nachgemessen). `.pageno::after{content:counter(page)}` zählt in
  Chromium nur in den Randfeldern von `@page`, die erst Chromium 131 kann
  (die App: Electron 33 = 130), und die Druckzeilen waren fixierte Elemente,
  die auf jeder Seite gleich sind. Jetzt (`hfDruckSeiten()`):
  - Kopf- und Fußzeile **je Seite**, alle an einem Anker am Anfang des
    Druckrahmens, per `transform` auf ihre Seite geschoben. Gemessen:
    Chromium legt die Seiten des Flusses lückenlos übereinander, Seite p
    beginnt bei p × Höhe der Druckfläche, **aufgerundet auf ganze CSS-Pixel**
    (ohne Rundung wanderte die Zeile 0,14 mm je Seite). Ein transform ändert
    nur das Malen, nicht den Umbruch — gilt auch mitten in einer langen
    Tabelle. 25 Seiten nachgemessen: Logo überall auf derselben Höhe.
  - **Der Druck bricht dort um, wo die Ansicht umbricht** (`druckWieSchirm()`,
    break-before am ersten Block jeder Seite, `seitenAnfaenge` aus
    `paginate()`). Vorher teilte der Druck Absätze zeilenweise, wo die
    Ansicht sie ganz weiterschiebt: im Druck drei Absätze mehr auf Seite 2,
    danach jede Seite verschoben, Gesamtzahl falsch. Die Blockhöhen sind in
    beiden Medien gleich (nachgemessen), also passt der Druck immer.
  - **Gesamtzahl:** „von y“ kommt aus der Ansicht. Wo ein Block länger als
    eine Seite ist, bricht der Druck anders; die Desktop-Fassung zählt nach
    dem ersten `printToPDF` die Seiten, baut mit der echten Zahl neu
    (`hfDruckGesamt()`) und druckt noch einmal (`desktop/main.js`). Der
    Browserdruck kann das nicht — dort kann in diesem Fall die letzte Seite
    ohne Zeile bleiben und y um eins daneben liegen.
  - Keine Reserve-Zeilen hinter dem Text: eine Zeile für eine Seite, die es
    nicht gibt, legte Chromium als leere Seite an („Seite 7 von 6“).
  - Die fixierten `#printhdr`/`#printftr` bleiben nur als Rückfall für einen
    Druck am Rahmen vorbei (Browsermenü), mit dem alten Zähler.
  - `check-export.mjs` prüft jetzt Seitenzahl je Seite und **gleich viele**
    Seiten wie am Bildschirm (vorher nur „mindestens“) — 264/264. Dabei
    behoben: das Skript nahm ohne `--chrome` das erste Argument als Pfad zu
    Chrome, `--keep` und `--nur` liefen deshalb nie.

- **Word-Dateien verloren beim Öffnen und Speichern alles, was PureQuill
  nicht kennt** — seit 1.0. Gemessen an zwölf Dateien, die das echte Word
  gebaut hat (`werkzeuge/pruefen/word-merkmale.ps1 bauen`), gezählt von Word
  selbst vor und nach dem Umlauf (`… zaehlen`, `merkmale-vergleich.cjs`):
  formatierte Kopfzeile, Textfeld, Kommentare, Endnoten, Formel, Diagramm,
  zwei Spalten, Kopfzeile für gerade Seiten, Querformat-Abschnitt,
  Tabulatoren, EMF-Bild, nachverfolgte Änderungen — jede Datei verlor ihr
  Merkmal. Jetzt in allen zwölf **gleich**, Word öffnet jede ohne Reparatur:
  - **Bewahren** (`wRohHtml`, `wPaketBewahren`, `wPaketSchreiben`): was
    nicht darstellbar ist, bleibt als fester Platzhalter im Text (`span.wroh`,
    nicht bearbeitbar, als Ganzes löschbar) mit dem Original-XML in
    `d.word.roh`, samt allen Teilen des Pakets, an denen es hängt (rekursiv
    über die Beziehungsdateien: Diagrammdaten, eingebettete Tabellen, Bilder,
    `comments.xml`, `people.xml`, `endnotes.xml`; `d.word.teile`). Verweise
    heißen `W_…` (bleibt bei weiteren Umläufen stabil), Namensräume und
    `mc:Ignorable` des Originals kommen an die Wurzel, Inhaltstypen aus dem
    Original. Bewahrte Teile, die wie eigene heißen, bekommen `w-` davor.
  - Platzhalter: Diagramm/Formel/Textfeld/Form/Objekt/Bild als gestricheltes
    Kästchen mit Art und Text, im Text stehende in Originalgröße (sonst
    brächen die Seiten anders um); Kommentar als 💬 mit Text im Tooltip;
    Endnote als Kästchen; Lesezeichen und Kommentarbereiche unsichtbar.
  - **Nachverfolgte Änderungen** werden nicht mehr stillschweigend
    angenommen: Eingefügtes bleibt bearbeitbar und unterstrichen
    (`ins.wins`, geht als `w:ins` zurück), Gelöschtes rot durchgestrichen.
  - Abschnittswechsel und Tabstopps hängen am Absatz (`data-wsect`,
    `data-wtabs`), Spalten, gerade Kopfzeilen, Seitennummerierung, Raster aus
    dem letzten `sectPr` (`d.word.sect`), dazu Einstellungen aus
    `settings.xml` (gerade/ungerade, Silbentrennung, Standard-Tabstopp …).
  - **Kopf-/Fußzeile im Original**, solange man sie nicht ändert (`wHfRoh`,
    Vergleich über einen Fingerabdruck des Modells) — mit Fett, Farbe, Größe
    und Tabstopps, die das Modell nicht kennt.
  - **Tabulatoren** sind echte Tabs (`span.wtab`, Abstand wie Words
    Standard-Tabstopps alle 1,25 cm), keine Leerzeichen mehr.
  - Nebenbei: ein leerer Absatz ging als Absatz mit Zeilenumbruch nach Word
    (`<p><br></p>` → `w:br`) und war dort doppelt so hoch — das abschließende
    `<br>` eines Blocks fällt jetzt weg, wie es auch in HTML keine Zeile ist.
  - Fixpunkt: zweites und drittes Speichern Teil für Teil gleich, in allen
    zwölf Fällen (`word-bewahren-pruefen.cjs`).

- **Formatierung und Tabulatoren in Kopf- und Fußzeile** — bis 1.2 nur
  reiner Text in einer Schrift; aus Word kamen Fett, Farbe, Größe nicht mit,
  Tabs fielen ganz weg („FirmaMitteRechts“). Jetzt trägt die Zeile neben
  `text` ein optionales `html` (nur b/i/u/s, span mit Farbe und Größe in em
  zur Zeilenschrift, `<br>` als Zeilenwechsel; `hfSaeubern()`). Reine
  Textzeilen bleiben Zeichen für Zeichen wie bisher.
  - Anzeige über `hfInhalt()` an allen Stellen (Seite, Messung, Druck).
    Tabulatoren wie Words Vorlage „Kopfzeile“: erster zur Mitte, zweiter an
    den rechten Rand (`hfTabZeilen()`, Raster links | Mitte | rechts;
    geteilt mit Range.cloneContents, damit angeschnittene Auszeichnung
    stimmt).
  - Bearbeiten auf der Seite mit Formatierung; Strg+B/I/U usw. wirken im
    Eingabefeld (geprüft mit echtem Tastendruck). Im Dialog bleibt das
    Textfeld reiner Text — ein Hinweis sagt, dass eine Änderung dort die
    Formatierung aufhebt.
  - Import: direkte Auszeichnung der Läufe (`docxHfAbsatz(p,html)`), Größe
    relativ zur Grundgröße, die der Export schreibt (Dokumentgröße × 0,85).
    Export: Läufe aus dem HTML (`hfHtmlLaeufe()`), Tabs als `w:tab`, dazu
    Tabstopps Mitte/rechts im Absatz, damit Word die Zeile genauso setzt.
  - Geprüft: Kopfzeile „Firma (fett, rot, 14 pt) ⇥ Mitte ⇥ Rechts“ aus
    Word, in PureQuill geändert und gespeichert — Word findet Fett, Farbe
    und Tabs wieder; unverändert geht weiter das Original zurück.

- **Endnoten** wie in Word: *Werkzeuge › Endnote einfügen*, Marke im Text
  (`sup.en`, gezählt i, ii, iii), Klick bearbeitet den Text, Liste am
  Dokumentende (`.enliste`, setzt `paginate()` vor jedem Umbruch neu,
  `flush()` nimmt sie wieder heraus — sie bricht mit um und wird gedruckt).
  Aus Word gelesen wie die Fußnoten (`docxFussnoten(xml,"endnote")`), nach
  Word als `endnotes.xml` mit `EndnoteReference`/`EndnoteText`; in Markdown,
  Text und HTML als eigene Liste. Bis 1.2 gingen sie verloren, seit dem
  Bewahren standen sie nur als Platzhalter. Dabei: `endnotePr` aus
  settings.xml wird nicht mehr übernommen — ohne `endnotes.xml` hielt Word die
  Datei für beschädigt.
- **Abschnitte aus Word**: bleiben wie bisher vollständig erhalten (jeder
  mit seinem Format, seinen Kopfzeilen). Neu: ein Abschnittswechsel beginnt
  eine neue Seite wie in Word (außer „fortlaufend“; `data-wsect-neu`,
  `paginate()` verschiebt den nächsten Block, der Druck folgt über
  `seitenAnfaenge`) — vorher lief der Text weiter, Umbrüche und Seitenzahl
  wichen ab (gemessen: 1 statt 2 Seiten). Am Abschnittswechsel eine dezente
  gestrichelte Linie, in der Statusleiste „2 Abschnitte“ mit Hinweis, dass
  alle Seiten im Format des letzten Abschnitts erscheinen (Toms Entscheidung:
  echte Formate je Abschnitt hätten Umbruch und Druck im Kern umgebaut).
- **Spalten**: aus Word gelesen (gleich breite, `w:cols` mit `num`), in der
  Statusleiste angezeigt („2 Spalten“, Klick öffnet den Dialog), über
  *Format › Spalten …* für Word setzbar (1–3, Abstand), beim Speichern an der
  vom Schema verlangten Stelle im `sectPr` (`wMitteMitSpalten`). **Am
  Bildschirm und im Druck einspaltig** — Toms Entscheidung: mehrspaltig hätte
  bedeutet, jeden Absatz der zweiten Spalte zu verschieben, ein Risiko für
  Schreibmarke und Markieren. Ungleich breite Spalten bleiben roh bewahrt.
- **Gerade Seiten anders** wie in Word (`evenAndOddHeaders` in
  settings.xml, `type="even"`): Häkchen im Dialog *Kopf- und Fußzeile*,
  eigene Zeilen für Seite 2, 4, 6 … (`d.hdr2`/`d.ftr2`, `d.geradeAnders`;
  `hfFuerSeite()` wählt, die erste Seite geht vor). Am Bildschirm, im Druck
  (je Seite über `hfDruckSeiten`) und als Word-Datei (`header3.xml`/
  `footer3.xml`, `wSettings()` setzt die Einstellung an die vom Schema
  verlangte Stelle). Alle Seiten ab 2 bekommen das größere Band aus normal
  und gerade — der Druckrahmen reserviert überall gleich viel. Vorher nur
  bewahrt, jetzt sichtbar und bearbeitbar; geprüft mit einer Word-Datei
  (gerade/ungerade im Druck abwechselnd richtig, Word zählt gleich) und
  umgekehrt in PureQuill angelegt (Word findet Einstellung und beide Zeilen).
- **Word-Kommentare werden Notizen** (`wKommentarNotiz`): je Kommentar eine
  Notiz (Titel = Autor, Text = Kommentar, Farbe Zitrone, `n.wort` mit Autor,
  Datum, Initialen), die kommentierte Stelle eine verknüpfte Markierung
  (`span.anch`) wie bei einer selbst verknüpften Notiz. Bereiche über
  mehrere Absätze werden je Absatz geschlossen und wieder geöffnet,
  überlappende so verschachtelt, dass die Tags nie über Kreuz gehen.
  Zurück nach Word gehen **nur Notizen aus Word-Kommentaren**
  (`wKommentarePlanen`, `comments.xml`) — eigene Notizen sind privat und
  gehören nicht ungefragt in eine weitergegebene Datei. Geprüft mit zwei
  Dateien aus Word (zwei Kommentare; einer über zwei Absätze plus zwei
  überlappende): Autor, Text und kommentierte Stelle laut Word gleich.
  Dabei: aneinanderstoßende oder verschachtelte Markierungen haben keinen
  Innenabstand mehr — er riss Wörter sichtbar auseinander („Drit ter“).
- **Eingefügte Fußnoten gingen verloren** — `insertHTML` machte aus der
  Marke einen `<span>` mit nachgeahmten Stilen, ohne Klasse und Kennung
  (gemessen: schon die erste am Absatzende, erst recht eine zweite direkt
  hinter einer ersten). Die Marke wird jetzt direkt in den Text gesetzt; zwei
  Fußnoten hintereinander kommen beide in Word an.

- **Untermenüs blieben offen** (gemeldet am Rechtsklick-Menü, betraf auch
  Datei und Format): sie öffneten beim Überfahren ihres Pfeil-Eintrags, aber
  nichts schloss sie, wenn der Zeiger weiterzog. Jetzt schließen sie, sobald
  der Zeiger weder auf dem Eintrag noch im Untermenü ist — mit 300 ms
  Verzögerung wie in Windows, damit man schräg hinüberfahren kann
  (`subMenuSchliessenPlanen`); erneutes Überfahren desselben Eintrags öffnet
  nicht neu. Geprüft mit echten Mausereignissen
  (`werkzeuge/pruefen/untermenue-pruefen.cjs`), Gegenprobe am alten Stand
  zeigt den Fehler.

- **Fußnoten stehen im Druck/PDF am Fuß ihrer Seite** wie am Bildschirm
  und in Word — bis 1.2 gesammelt am Ende. `hfDruckSeiten()` setzt je Seite
  dasselbe Band wie die Ansicht (`fnSeiten` aus `paginate()`, Unterkante
  dort, wo der Textkörper der Seite endet); den Platz hält schon die Ansicht
  frei, und der Druck bricht wie sie um. Die Sammelliste bleibt Rückfall.
  Dabei zwei Druckfehler behoben:
  - Der Druck nahm die **alte Aufteilung**: `paginate()` läuft erst 220 ms
    nach dem letzten Tastendruck. Beide Druckwege teilen jetzt vorher frisch
    auf (sonst gemessen: Fußnoten eines anderen Dokuments, leeres Band).
  - Der **Umbruch-Wächter** (`wacheUeberUmbruch`) teilte mitten in der
    Druckvorbereitung neu auf und setzte die Bildschirm-Abstände wieder in
    den Text — gemessen: jede Seite im Druck zu zwei zerfallen (10 statt 6).
    Beim PDF-Export reichte dafür ein Speichern-Dialog, der länger als 1,2 s
    offen war. `paginate()` ruht jetzt, solange der Druckrahmen steht
    (`druckLaeuft`).
  - `check-export.mjs` prüft, dass jede Fußnote im Band steht und keine
    Sammelliste mehr angehängt ist (271/271).

- **Lange Tabellen werden in der Ansicht auf Seiten verteilt.** Eine
  Tabelle, die länger als eine Seite ist, lief am Bildschirm durch Fuß- und
  Kopfband der Folgeseiten; `paginate()` verschob nur ganze Blöcke. Der Druck
  teilte sie richtig und lag danach eine Seite gegen die Ansicht versetzt
  (gemessen: 120 Zeilen, Ansicht 24 Seiten, Druck 25). Jetzt kommt vor die
  erste Zeile, die über die Seite ragt, eine Abstandszeile (`tr.pgzeile`,
  reine Anzeige wie `margin-top`: `flush()` und der Druck nehmen sie heraus,
  Tabellenbefehle räumen sie vorher ab, die Tab-Taste überspringt sie); die
  Zeile zählt als Seitenanfang, an dem der Druck umbricht. Ragt schon die
  erste Zeile über die Seite, wandert die Tabelle wie bisher ganz weiter.
  6 px Spielraum: bricht Chromium eine Tabelle im Druck, zeichnet es an jedem
  Bruch die Rahmen dazu, und eine randvolle Seite fasste dort eine Zeile
  weniger. Ergebnis: Ansicht und Druck 25 Seiten, gleiche Seitenanfänge,
  kein zweiter Druckdurchgang mehr nötig. Fußnoten in umbrochenen Tabellen
  zählen zu der Seite, auf der ihre Marke steht.

- **Markiertes Bild oder ganze Tabelle mit der Tastatur löschen**: ein
  angeklicktes Bild (auch frei platziert) oder ein markiertes
  Inhaltsverzeichnis entfernen jetzt Rücktaste und Entf, wie in Word und
  anderen Programmen — bis 1.2 ging das nur über das Löschkreuz, die Tasten
  bewirkten nichts. Eine ganz markierte Tabelle löscht die Rücktaste ebenso
  (Entf tat das schon, der Browser selbst). Über `execCommand("delete")`,
  damit Strg+Z es zurücknimmt (`blockLoeschen`). Pfeiltasten oder Tippen
  heben die Bildmarkierung auf, damit die nächste Rücktaste kein Bild löscht,
  das man längst verlassen hat; wer einen Eintrag im Inhaltsverzeichnis
  bearbeitet, löscht nicht das ganze Verzeichnis. Geprüft mit echten Klicks
  und Tastendrücken (`werkzeuge/pruefen/loeschen-pruefen.cjs`).

- **Dialoge öffnen mittig über dem Programmfenster**, wie in OpenOffice und
  Word, maximiert wie im kleinen Fenster. Bis 1.2 standen sie in fester Höhe
  ab der Oberkante (maximiert 127 px) — kleine Dialoge wie „Wörter zählen“
  oder die Rechtschreibprüfung saßen damit bis zu 248 px über der Mitte.
  `dialogLage()` setzt die Lage einmal beim Öffnen; was gleich danach
  nachgefüllt wird (Rechtschreibprüfung: erst „lädt …“), zählt noch dazu.
  Danach bleibt die Oberkante stehen: wächst der Inhalt, wächst der Dialog
  nach unten, statt zu springen. Baut sich derselbe Dialog neu auf (die
  Reiter der Einstellungen gehen durch `overlay()`), behält er seine Lage.
  Eine neue Fenstergröße (Maximieren) richtet ihn neu aus. Dialoge, die
  höher als das Fenster sind (Einstellungen ragten selbst maximiert unten
  heraus), passen ihren Rahmen ans Fenster an, nur der Inhalt rollt, Titel
  und Schließkreuz bleiben stehen (`.modal.zuhoch` — nur dann, weil
  overflow sonst Aufklappendes im Dialog abschneiden könnte). Gemessen an
  elf Dialogen in drei Fenstergrößen: Abweichung zur Mitte höchstens 1 px
  (`werkzeuge/pruefen/dialog-lage.cjs`, `dialog-reiter.cjs`).

---

## 1.1.0 — 2026-10-04

Erste Folgeversion im Store. Tag `v1.1.0` auf `631d692`, Pakete x64 und
arm64 in einer Einreichung, „Neuigkeiten“ in sieben Sprachen
(`suvantra-site/store-einreichung/Neuigkeiten-1.1.0.txt`). 1.1.0 statt
1.0.1, weil mit „Speichern“ eine neue Funktion dabei ist.

### Neu

- **Datei › Speichern (Strg+S)** — gewünscht nach einem Nutzertest: neben
  „Speichern als“ fehlte das gewohnte Speichern, obwohl das Programm laufend
  sichert. Schreibt das offene Dokument in seine Word-Datei, nur dieses und
  nur auf Befehl. Beim ersten Mal wird nach dem Ort gefragt (`.docx`), danach
  ohne Rückfrage überschrieben. Eine geöffnete `.docx` ist sofort die Datei
  des Dokuments und wird zurückgeschrieben; andere geöffnete Formate fragen
  beim ersten Speichern nach einer `.docx`. *Speichern als › Word* macht die
  gewählte Datei ebenfalls zur Datei des Dokuments, wie in Word.
  - Jedes Speichern legt zusätzlich einen Zwischenstand an.
  - **Strg+S** speichert jetzt; bis 1.0 legte es nur einen Zwischenstand an
    und meldete „Gesichert“ — wer es aus Gewohnheit drückte, glaubte eine
    Datei gespeichert zu haben. Der Zwischenstand allein liegt auf Alt+⇧+S.
  - **Statuszeile:** Dateiname mit Punkt (grün = aktuell, Akzentfarbe =
    Änderungen noch nicht in der Datei), Erklärung im Tooltip, Klick
    speichert.
  - **Schließen** eines Dokuments mit ungespeicherten Änderungen fragt
    „Speichern / Nicht speichern / Abbrechen“. Ist die Datei aktuell, schließt
    es ohne Frage. „Vorher speichern“ im bisherigen Dialog speichert jetzt
    und schließt dann, statt den Dialog offen zu lassen.
  - Ist die Datei gesperrt (meist: noch in Word offen), sagt das Programm das
    und fragt nach einem anderen Ort.
  - Beim Beenden des Programms wird nicht gefragt: dort geht nichts verloren,
    der Text bleibt im Programm und ist beim nächsten Start wieder da.
  - Die `.pqw`-Verknüpfung (*Alles sichern › Mit Datei verknüpfen*) bleibt
    unverändert daneben bestehen — laufend mitgeschrieben, eigenes Format.
  - Technisch: `d.ziel` (Name, Pfad in der Desktop-Fassung, Fingerabdruck
    des zuletzt Gespeicherten); im Browser der Datei-Handle in der IndexedDB
    unter `ziel:<id>`, getrennt vom `.pqw`-Handle. `exportDoc()` ist in
    `docxBlob()` (bauen) und den Dialogteil zerlegt. `desktop/main.js`
    liefert beim Öffnen den Pfad mit.
  - Geprüft in der Browser-Vorschau mit einer Attrappe der Desktop-Brücke:
    erstes Speichern fragt einmal, Strg+S danach schreibt ohne Frage an
    denselben Pfad und unterdrückt das Browser-Speichern, Statuspunkt
    wechselt korrekt, Alt+⇧+S nur Zwischenstand, Schließen-Dialog in de/en/fr,
    gesperrte Datei → Meldung und neuer Ort, geöffnete `.docx` → Datei des
    Dokuments und zurückgeschrieben, Ergebnis wieder lesbar.
    `check-export.mjs` 252/252, Hilfe-Marken und Kürzel-Prüfung grün.
    **Nicht live geprüft:** der Browserweg über Datei-Handles (Chrome/Edge auf
    suvantra.eu/app) und die echte Desktop-Fassung — vor dem Einreichen von
    Hand durchspielen.
- Hilfe: Absatz zu *Speichern* im Thema „Speichern als“, Kürzeltabelle in
  allen sieben Sprachen angepasst.
- **Neue Dokumente wie in Word.** Bisher Georgia 12, Zeilenabstand 1,62,
  A4-Ränder 25/20/25/25 mm, Schrift und Größe nur in den Einstellungen.
  Jetzt **Calibri 11, Zeilenabstand 1,15, Ränder 25/25/20/25 mm** (oben,
  rechts, unten, links) — für alle, auch bestehende Installationen.
  - **Dialog „Neues Dokument“** zeigt Schrift, Größe, Zeilen- und
    Absatzabstand sichtbar und mit diesen Werten vorbelegt; Ränder darunter
    einklappbar. „Als Standard“ merkt sich auch Schrift, Größe und
    Absatzabstand. Die Werte werden am Dokument festgeschrieben
    (`leeresDokument()`), nicht aus den Einstellungen geerbt. Der Weg aus
    dem Willkommensfenster ist derselbe wie Datei › Neu — vorher übernahm er
    nur das Seitenformat.
  - **Zeilenabstand rechnet wie Word:** Vielfaches der natürlichen
    Zeilenhöhe der Schrift (`lhNatur()`, gemessen: Calibri 1,22, Georgia
    1,14, Arial 1,15, Segoe UI 1,33), nicht der Schriftgröße. „1,15“ sieht
    damit aus wie in Word und geht unverändert als `w:line` hinaus; vorher
    war Word-1,15 rund 20 % weiter. Liste wie Word: 1 · 1,08 · 1,15 · 1,5 ·
    2 · 2,5.
  - **Bestehende Dokumente sehen unverändert aus:** `dokAufWordWerte()`
    schreibt einmalig Schrift, Größe und Format fest (A4 mit den alten
    Rändern) und rechnet den Zeilenabstand um (`d.lhw` markiert erledigte).
    Läuft beim Start, beim Laden einer Vollsicherung von vor 1.1 und für
    jedes Dokument aus einer älteren Teilsicherung. Gemessen: 25,92 → 25,90
    px und 24,27 → 24,26 px Zeilenhöhe.
  - **„Als Standard“ ersetzt** — nach Rückmeldung: der Haken sagte weder,
    was zum Standard wird, noch wofür. Jetzt erscheint im Dialog nur dann
    eine Zeile, wenn die Wahl vom Standard abweicht: „Neue Dokumente
    beginnen sonst mit DIN A4 · Calibri 11 · Zeilenabstand 1,15.
    *Künftig immer so beginnen*“ — ein Klick übernimmt es, eine Meldung
    bestätigt, was neue Dokumente jetzt bekommen. Im Dialog „Seitenformat“
    eines bestehenden Dokuments erst, wenn man dort etwas verstellt.
  - **Einstellungen › Allgemein › Neue Dokumente**: Schrift, Größe,
    Zeilen- und Absatzabstand, Seitenformat — der Ort, an dem man den
    Standard sieht und ändert — und „Auf Word-Standard zurücksetzen“
    (`WORD_VORGABE`).
  - Schriften fallen passend zurück (`schriftStapel()`): serifenlose auf
    Carlito/Arial, nicht mehr auf Serif — Calibri auf einem Rechner ohne
    Calibri erschien sonst als Times.
  - Geprüft: Umstellung eines 1.0-Speicherstands (zwei Dokumente,
    geerbte und eigene Werte), Dialogvorbelegung, neues Dokument mit genau
    Word-Zeilenhöhe (20,58 px bei Calibri 11), „Als Standard“, Dialog
    „Seitenformat“ ohne Schriftfelder; `check-export.mjs` 252/252,
    check-i18n grün.

### Behoben

- **Zeilen- und Absatzabstand aus Word-Dateien** wurden nicht gelesen: eine
  Datei mit 1,08 und 8 pt ging beim Speichern mit der eigenen Voreinstellung
  zurück. `docxAbstand()` liest `w:spacing` (nur `lineRule="auto"`,
  „exakt“/„mindestens“ bleiben außen vor) aus Vorgaben, Vorlagenkette und
  Absatz; `docxGrundschrift()` nimmt den Wert, der am meisten Text trägt.
  Umlauf geprüft: `line="259" after="160"` hinein und genauso wieder heraus.
  Dabei: `psOf()` ließ einen Absatzabstand von 0 als „nicht gesetzt“
  durchfallen (`||`) — jetzt gilt 0.
- **Dateiname beim Speichern** endete auf das Satzzeichen der ersten Zeile
  („Sehr geehrte Damen und Herren,.docx“). `safeName()` streicht Satzzeichen
  am Ende, wie Word; gilt für alle Exporte und Sicherungen.
- **Typografischer Apostroph in der Rechtschreibprüfung:** „marca-d’água“,
  „don’t“ galten als Fehler, mit geradem Apostroph nicht. Nur das
  französische Wörterbuch bringt dafür eine ICONV-Umsetzung mit. `check()`
  versucht jetzt die andere Apostroph-Form; Vorschläge kommen im Apostroph des
  Textes.
- **Code-Blöcke (`<pre>`) im Word-Export:** Zeilenenden und Tabs landeten
  als Leerraum in `<w:t>`, Word zeigte alles in einer Zeile. Jetzt
  `<w:br/>` und `<w:tab/>`.
- **ODT- und RTF-Dateien** bekamen Schrift, Größe und Abstände nicht aus der
  Datei, nur .docx. `odtGrundschrift()` liest `styles.xml` (Vorgabe je
  Familie, Standardvorlage) und die automatischen Vorlagen aus
  `content.xml` samt Elternkette, `fo:line-height` in Prozent und
  `fo:margin-bottom`; `rtfGrundschrift()` liest `\fonttbl`, verfolgt
  `\f`/`\fs`/`\plain`/`\sl`+`\slmult`/`\sa` je Gruppe und überspringt
  Kopfdaten, Bilder, Kopf-/Fußzeilen und `\*`-Gruppen. Beide zählen nach
  Textmenge ohne Überschriften und gehen durch dieselbe Schriftzuordnung
  (Liberation Serif → Times New Roman usw.). Geprüft mit einer RTF wie aus
  Word (Arial 11, 1,15, 10 pt; Times im Titel der Kopfdaten zählt nicht) und
  einer ODT wie aus LibreOffice (Liberation Serif 12, 115 %, 0,247 cm).
- **Text aus Word-Dateien und Eingefügtes wirkte zu groß.** Zwei Ursachen:
  (1) Der Word-Import las Schriftart und -größe der Datei gar nicht; eine
  Datei in Arial/Calibri 11 erschien in der eigenen Voreinstellung (Georgia
  12) — und ging beim Speichern auch so zurück. Jetzt bestimmt
  `docxGrundschrift()` die Schrift, die im Fließtext am meisten Text trägt
  (Überschriften zählen nicht; Vorgaben, Vorlagenkette, Zeichenvorlage und
  direkte Angabe wie bei Fett/Kursiv), löst Designschriften über
  `theme1.xml` auf und setzt `d.font`/`d.size`. Schriften außerhalb der
  Programmliste werden der nächsten zugeordnet (`SCHRIFT_NAEHE`, z. B. Aptos
  → Calibri, Helvetica → Arial); unbekannte lassen die Voreinstellung stehen.
  Die gemessene Größe dient auch der em-Umrechnung von Tabellenzeilen.
  (2) Der Zoom stand für neue Nutzer auf 120 %, Word zeigt 100 %. Jetzt 100 %;
  wer schon eine Stufe gewählt hat, behält sie. Zusammen ergab das rund das
  1,3-Fache der Größe in Word. Eingefügter Text übernimmt weiterhin bewusst
  die Größe des Dokuments.
  Geprüft: fünf gebaute Testdateien (Arial-Läufe gegen Calibri-Vorgabe,
  nur Designschrift Aptos, Überschrift und unbekannte Schrift, ohne Angaben,
  Übernahme bis in Werkzeugleiste und Editor) und eine echte Word-Datei
  (Arial 11 erkannt); `check-export.mjs` 252/252.
- **Willkommensfenster blieb nach „Datei öffnen…“ stehen.** Das Dokument
  wurde geladen, das Fenster davor blieb offen (es ist gesperrt, `lockedOvl`).
  Steckte schon in 1.0.0 — nur der `.pqw`-Weg über `applyBundle` schloss es
  selbst. Gemeldet beim Testen von „Speichern“ in der Desktop-Fassung.
  Beim Prüfen des Fixes für das doppelte Dokument (eb8e8d3) war es nicht
  aufgefallen, weil das Testskript das Fenster selbst geschlossen hatte —
  der Test verdeckte genau diesen Fehler. `ladeDokumente()` schließt es
  jetzt, sobald etwas geladen wurde; ist die Datei unlesbar, bleibt es offen.
- **„Wörterbuch nicht verfügbar“ war in keiner Sprache übersetzt** und
  erschien überall deutsch. Beim Prüfen der neuen Texte aufgefallen.

- **Werkzeugleiste zeigt in allen Sprachen die deutschen Buchstaben.** Auf den
  Knöpfen stand fest verdrahtet `F`/`K`/`U`; übersetzt war nur der Tooltip.
  Jetzt tragen sie die Buchstaben, die Word in der jeweiligen Sprache zeigt:

  | | de | en | fr | es | it | pt | pl |
  |---|---|---|---|---|---|---|---|
  | Fett | F | B | G | N | G | N | B |
  | Kursiv | K | I | I | K | C | I | I |
  | Unterstrichen | U | U | S | S | S | S | U |

  Spanisch ist wirklich **K** für *cursiva*, nicht C — so steht es in Word.
  Gelöst über `PL()` statt über drei neue `tr()`-Schlüssel: ein einzelner
  Buchstabe als Wörterbuchschlüssel wäre mehrdeutig.
  Die Tastenkürzel bleiben in allen Sprachen Strg+B/I/U (die erbt das
  Programm vom Browser); die Tooltips sagten das schon vorher richtig.
  Die Bildschirmfotos sind am 2026-10-03 neu aufgenommen — jetzt für alle
  **sieben** Listings, vorher trugen fr/es/it/pl/pt die englischen. Liegen in
  `suvantra-site/store-einreichung/<locale>/` und `store-screenshots.zip`;
  **im Partner Center hochzuladen** mit der 1.0.1-Einreichung. Werkzeug:
  `cc test/werkzeuge/bilder/screenshots.js <sprache>`.

- **Der Farbschema-Dialog nannte „Papier“ den Standard** („Warmes Naturweiß,
  Standard“, in allen sieben Sprachen), obwohl neue Nutzer Azur bekommen.
  Der Hinweis steht jetzt nicht mehr in einer Beschreibung, sondern hängt
  sich an das Schema in `STANDARD_THEMA` — dieselbe Konstante speist die
  Voreinstellung und das Sicherheitsnetz für unbekannte Schemata, die drei
  Stellen können nicht mehr auseinanderlaufen. Kein neuer
  Übersetzungsschlüssel, `tr("Standard")` gab es schon.
  Das Farbschema-Ladenbild zeigt Papier gewählt und trug darum den alten
  Text; es ist für alle sieben Sprachen noch am selben Tag neu aufgenommen.

- **Wortwiederholungen zeigten Füllwörter, obwohl sie ausgeblendet waren**
  — gemessen im Portugiesischen: „pela/pelo“ (durch die/den) und „eram“
  (waren). Die Füllwortprüfung lief nur am Stamm, und das Wörterbuch führt
  mehrdeutige Wörter mitunter auf einen fremden Stamm zurück („pela“ →
  „pelar“, schälen; „eram“ → „erar“), der nicht in der Liste steht. Jetzt
  wird zusätzlich die geschriebene Form geprüft. Die Prüfung am Stamm bleibt,
  es kommt nur ein Filter hinzu, und er greift nur bei Wörtern, die wörtlich
  in der Liste stehen. Vergleich vorher/nachher mit der echten
  `repAnalyse()` über die Beispieltexte aller sieben Sprachen: in de, en,
  es, fr, it, pl keine einzige Änderung; in pt fallen genau „pela/pelo“ und
  „eram“ heraus. Mit eingeschalteten Füllwörtern erscheinen sie weiter.

- **Word-Export rückte Zeilen ein, die im Editor bündig standen.** Gemeldet
  an einem echten Bewerbungsschreiben: zwei Adresszeilen eines importierten
  Briefs begannen mit 9 bzw. 23 gewöhnlichen Leerzeichen. Der Editor zeigt
  sie nicht (CSS fasst Leerraum zusammen und lässt ihn am Zeilenanfang weg),
  der Export schrieb sie wörtlich, Word zeigte sie — das Programm zeigte also
  etwas anderes, als es speicherte. `inlineAblaufen()` behandelt Leerraum
  jetzt wie der Editor: Folgen aus Leerzeichen/Tab/Zeilenumbruch werden ein
  Leerzeichen, am Absatzanfang und nach `<br>` fällt es weg. Ausgenommen:
  das geschützte Leerzeichen (bleibt auch im Editor stehen), `<pre>`
  (pre-wrap) sowie Kopf- und Fußzeile (pre-wrap, laufen nicht hier durch).
  Geprüft: sieben Fälle, Word-Text gegen `innerText` des Editors, alle
  gleich; `check-export.mjs` 252/252.
  Wer das Dokument schon mit 1.0.0 gespeichert hat: Datei mit 1.0.1 erneut
  speichern, die Leerzeichen stecken noch im Dokument, werden aber nicht
  mehr exportiert.

- **Ein neues Dokument kam doppelt.** Alle Reiter schließen, das
  Willkommensfenster mit × schließen, dann *Datei › Neu* — es standen zwei
  leere Reiter da. Ursache: `S.docs` darf nie leer sein, darum liegt hinter
  der leeren Arbeitsfläche ein unsichtbarer, leerer Platzhalter, und das neue
  Dokument kam daneben statt an seine Stelle. Dasselbe beim **Öffnen einer
  Datei** aus diesem Zustand — und damit auch beim allerersten Start:
  Willkommen › *Datei öffnen* ließ neben der Datei einen leeren Reiter
  „Ohne Titel“ stehen. Ebenso beim Hinzuladen einer `.pqw`.
  `platzhalterAbloesen()` nimmt den Platzhalter jetzt heraus, bevor das
  neue Dokument dazukommt — aber nur, solange wirklich kein Reiter angezeigt
  wird (`ohneDokument`, gesetzt von `clearShell()`, gelöscht von
  `render()`) und er leer ist. Ein sichtbarer leerer Reiter bleibt stehen
  wie bisher. Geprüft: fünf Wege aus dem leeren Zustand (darunter der
  gemeldete und der Kaltstart mit leerem Speicher) ergeben je einen Reiter,
  drei Gegenproben mit sichtbaren Reitern verhalten sich unverändert, keine
  Fehler.

---

## 1.0.0 — 2026-10-02

Erste Veröffentlichung im Microsoft Store.
Produkt-ID **9N7N656ZRJSZ**, Tag `v1.0.0` auf `2705261`, Paket
`Anrede.PureQuillWriter 1.0.0.0`, x64 und arm64 in einer Einreichung.
Kostenlos, USK 0, Herausgeber Suvantra.

### Neu in dieser Veröffentlichung

- **Alle Daten löschen** unter *Einstellungen › Speichern*, als Gegenstück zur
  Vollsicherung. Der Dialog bietet die Sicherung als ersten Weg an; bricht der
  Speichern-Dialog ab, wird nichts gelöscht. Entfernt Dokumente, Notizen,
  Glossare, Einstellungen, die gemerkten Dateizeiger und das geholte deutsche
  Wörterbuch. Eigene Dateien auf der Platte bleiben liegen, nur der Zeiger
  darauf verschwindet.
- **Über-Fenster** mit Version und den Lizenzen der sieben Wörterbücher.

### Behoben

- `saveBundle` meldete „Gesichert" auch nach einem abgebrochenen
  Speichern-Dialog. `download()` und `saveBundle()` melden jetzt zurück, ob
  wirklich geschrieben wurde.
- Die Hilfe behauptete in der App-Fassung, der Arbeitsstand gehe bei einer
  Deinstallation verloren — in allen sieben Sprachen. **Am Store-Paket
  gemessen stimmt das nicht**: Die Daten liegen in
  `%APPDATA%\PureQuill Writer` und überleben Update, Zurücksetzen und
  Deinstallation. Derselbe Irrtum stand in der Datenschutzerklärung und ist
  dort ebenfalls berichtigt.
- Die Karte im Einstellungsdialog redete in der Desktop-Fassung vom „Browser".

### Gemessen, nicht angenommen

Sideload-Test am 2026-09-30: 1.0.0 installiert, Dokument getippt, 1.0.1
drübergespielt — das Dokument hat überlebt, im Programm bestätigt. Ebenso
geprüft: `Reset-AppxPackage` und `Remove-AppxPackage` lassen die Daten stehen.
Die AppData-Umleitung von MSIX greift bei diesem Paket **nicht**, der
Paketcontainer bleibt leer.
