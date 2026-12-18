# Angebote

Werkzeug zum Erstellen von Angeboten als Word-Dokument (TÜV-AUSTRIA-Vorlage).

## Benutzung

`index.html` im Browser öffnen, Felder ausfüllen, Positionen eintragen und
„Word-Angebot herunterladen“ klicken. Die `.docx` wird vollständig im Browser
erzeugt – kein Server, keine Installation nötig.
„Alle Positionen löschen“ (zweimal klicken) leert die Leistungen; ein weiterer Klick macht es rückgängig.
Eingetragene Positionen lassen sich mit ▲/▼ verschieben; die Reihenfolge bestimmt auch die
Reihenfolge der Abschnitte im Angebot (ein Abschnitt erscheint dort, wo seine erste Position steht).

## Gespeicherte Angebote

„Angebot speichern“ (Seitenleiste) legt das aktuelle Angebot ab; beim Word-Download geschieht das automatisch.
„Gespeicherte Angebote …“ zeigt die Liste (Suche nach Firma, Nummer, Ort, Bauvorhaben):
**Als Basis für neues Angebot** übernimmt alles (Kunde, Positionen, Konditionen, Prüfgrundlagen) als neues Angebot
mit leerer Angebotsnummer und heutigem Datum – das Original bleibt unverändert. **Öffnen** bearbeitet das
gespeicherte Angebot selbst weiter. Ungespeicherte Änderungen werden vor dem Wechsel abgefragt.

- **Online:** Ablage in der Artifact-Datenbank (Collection `angebote`, Feld `s` = Angebot als JSON).
- **Offline:** Ablage nur in diesem Browser (`localStorage`, Schlüssel `angebot-archiv-v1`). Zum Sichern oder
  Weitergeben „Aktuelles Angebot als Datei speichern“ / „Angebot aus Datei öffnen“ (`Angebot_….json`).
  Die Dateien enthalten Kunden- und Preisangaben – nur intern weitergeben, nicht ins Repository.
- Normale und ONTRAS-Angebote werden getrennt angezeigt.
- **Sicherung:** „Alle Angebote als Datei sichern“ schreibt alle gespeicherten Angebote in eine Datei
  (`Angebote-Sicherung_JJJJ-MM-TT.json`); „Sicherung laden“ führt sie wieder zusammen (neuerer Stand gewinnt,
  nichts wird gelöscht) – z. B. auf einem anderen Rechner. Offline wird der Browser gebeten, die Daten dauerhaft
  aufzubewahren.

## Positionen

Über den Reiter **Positionen** wird die Liste gepflegt, aus der unter
„Leistungen“ ausgewählt wird (Kurzname, Leistungstext, Einheit, Preis, Gruppe).

- **Online (Claude-Artifact):** Die Positionen liegen in der Artifact-Datenbank
  (Collection `positionen`) und sind dort anleg-, änder- und löschbar.
- **Offline (`index.html` lokal geöffnet):** Positionen kommen ausschließlich aus
  der geladenen Exportdatei. Die `index.html` selbst enthält bewusst keine Positionen
  und keine Preise.

## Konditionen

Die Vorgabewerte der Konditionen (Mindestumsatz, Stundensätze, km-Sätze, Zuschläge,
Auslöse …) liegen in der Datenbank (Collection `einstellungen`, Dokument `konditionen`)
und werden mit exportiert. Online lassen sie sich im Angebot über
„Aktuelle Werte als Standard-Vorgabe speichern“ ändern.

## Unterzeichner

Name, Position, Telefonnummer und Unterschrift der Unterzeichner liegen in der Datenbank
(Collection `unterzeichner`) und werden mit exportiert. Die Auswahlknöpfe im Angebot werden
daraus erzeugt. Die `index.html` enthält keine Namen und keine Unterschriften.

## Word-Vorlage und Firmenangaben

Die Word-Vorlage (Briefkopf, Logo, Fußzeile mit Bankverbindung, feste Textbausteine) liegt in der
Datenbank (Collection `vorlage`, aufgeteilt in mehrere Teile) und in der Exportdatei. Büro-Telefon,
Büro-E-Mail und Absenderzeile stehen bei den Konditionen. Ohne geladene Daten zeigt die App weder
Vorschau noch Word-Export.

## Kunden

Über den Reiter **Kunden** werden Kundenadressen gepflegt (Collection `kunden`,
nur online). Im Angebot unter „Kunde“ lässt sich ein Kunde auswählen; Firma,
Adresse und Ansprechpartner werden übernommen. Das Land wird nur bei
ausländischen Kunden gespeichert und erscheint dann in Großbuchstaben unter
dem Ort.

Weichen die Kundendaten im Angebot (z. B. neue Telefonnummer oder neuer Ansprechpartner) von der Kundendatenbank ab,
erscheint unter „Kunde“ der Knopf „Änderungen in der Kundendatenbank speichern“ (zweimal klicken) mit der Liste der
geänderten Felder. Ist der Kunde noch nicht in der Datenbank oder wurde die Firma geändert, gibt es zusätzlich
„Als neuen Kunden in der Datenbank speichern“. Offline landen diese Änderungen wie gewohnt in der Änderungsdatei.

## Prüf- und Bewertungsgrundlagen

Über den Reiter **Prüfgrundlagen** werden die Zeilen der Normentabelle gepflegt
(Collection `normen`: Gruppe, Nr. für die Reihenfolge, Titel, Text). Im Angebot
werden sie unter „Prüf- und Bewertungsgrundlagen“ (direkt nach „Leistungen“) ausgewählt: Gibt es zu einem
Prüfverfahren mehrere Varianten (gleicher Titel), erscheint je Verfahren eine Auswahlliste; einzelne Zeilen
werden angehakt. Passt ein Verfahren zu den Positionen im Angebot, steht „passt zu deinen Positionen“ daneben. Offline gilt die
eingebaute Standardliste (`DEFNB`) bzw. die geladene Exportdatei.

Bausteine mit gleichem Titel (z. B. mehrere Varianten „Sichtprüfung (VT)“ oder
„Durchstrahlungsprüfung (RT)“, auch gruppenübergreifend) schließen sich aus: Beim
Anhaken einer Variante wird die bisher gewählte automatisch abgewählt. Wird dadurch
keine RT-Variante einer Gruppe mehr gewählt, entfallen auch deren RT-Vereinbarungen.

## Offline-Nutzung

Export, Import und Änderungen laufen über die eigene Seite **Datenabgleich** (mit ausführlicher Anleitung); sie umfassen immer alle drei Datenbanken.

1. Online „Alle Daten exportieren“ → JSON-Datei mit allen Daten (inkl. Datenbank-IDs).
2. Lokal (`index.html` aus dem Repo) diese Datei laden. Kunden und Positionen sind
   dann auswähl- und bearbeitbar; Änderungen werden im Browser gemerkt.
3. Lokal „Änderungen exportieren“ → Änderungsdatei (nur die Änderungen + Ausgangsstand).
4. Online unter „Offline-Änderungen übernehmen“ die Änderungsdatei laden, Vorschau
   prüfen, „Änderungen übernehmen“. Datensätze, die online seit dem Export geändert
   oder gelöscht wurden, werden nicht überschrieben, sondern als Konflikt gemeldet.
   Mehrfaches Übernehmen derselben Datei erzeugt keine Dubletten.

## Aufbau

- `index.html` – die gesamte Anwendung (HTML, CSS, JavaScript).
  Die Word-Vorlage ist als komprimierte Daten im `<script id="tpl">`-Block
  eingebettet (daher die Dateigröße von knapp 1 MB).
- Ursprünglich als Claude-Artifact „Angebot erstellen“ entstanden.

## Konditionen-Profile und Mindestumsatz-Staffel

Die Auswahl „Konditionen-Profil“ (mit Speichern/Löschen) und der Knopf „Konditionen für … übernehmen“ wurden entfernt.
Profile in der Datenbank (Collection `profile`) werden nur noch für ONTRAS automatisch genutzt.

Der Mindestumsatz kann einheitlich oder gestaffelt nach Entfernung (bis zu 4 frei wählbare Stufen,
Prüfteam / 1 Prüfer) angegeben werden. Die km-Sätze sind bewusst nicht Teil der Profile.
Beim einheitlichen Mindestumsatz kann optional zusätzlich ein Betrag „je Prüfer“ eingetragen werden; im
Angebot steht dann „… je Prüfteam bzw. … je Prüfer pro Prüfeinsatz und Arbeitstag“.
Der Schalter „Einsatzzeit“ bietet neben 6, 8 und 10 Stunden die Option „keine feste Zeit“: Der Satz
„Der Mindestumsatz deckt einen Arbeitstag mit einer Einsatzzeit von bis zu … Stunden ab“ entfällt dann.
Grundlage für Zuschläge (Regelarbeitszeit) und die Umrechnung Tagessatz ÷ Einsatzzeit ist in diesem Fall ein
8-Stunden-Tag.

## Hinweis Verbrauchsmaterial und Filme

Der Hinweis wird automatisch gesetzt; einen Schalter dafür gibt es nicht mehr:

- **Nahtpreise + Stundensätze:** immer im Angebot – „In den Nahtpreisen sind Verbrauchsmaterialien … enthalten …
  Bei Abrechnung nach Stundensätzen werden Verbrauchsmaterialien und Filme zusätzlich berechnet.“
- **Stundensätze ohne Nahtpreise:** immer im Angebot – „Verbrauchsmaterialien wie Filme und Prüfmittel sind in den
  Stundensätzen nicht enthalten und werden nach tatsächlichem Verbrauch zu den angebotenen Preisen zusätzlich berechnet.“
- **Ohne Stundensätze** (nur Nahtpreise und/oder Tagessätze): kein Hinweis, Verbrauchsmaterial-Positionen sind nicht passend.

Sind Stundensätze gewählt und noch keine Verbrauchsmaterial-/Filmkosten-Position eingetragen, erscheint unter
„Leistungen“ ein Hinweis, diese Positionen mit einzutragen.

## RT-Prüfklasse und Zuschlag Prüfklasse B / ASME

Die bei den Prüfgrundlagen gewählte RT-Variante steuert Überschrift und Zuschlag:

| RT-Prüfgrundlage | Überschrift im Angebot | Feld „Zuschlag Prüfklasse B“ |
|---|---|---|
| Prüfklasse A bzw. B | „Durchstrahlungsprüfung … nach Prüfklasse A“ | Pflicht (rot markiert, solange leer); Text: Nahtpreise gelten für Prüfklasse A, Zuschlag für Prüfklasse B |
| nur Prüfklasse A | „… nach Prüfklasse A“ | geleert und gesperrt |
| nur Prüfklasse B (auch Fernwärme) | „… nach Prüfklasse B“ | geleert und gesperrt |
| keine RT-Grundlage | unverändert | geleert und gesperrt |

„Zuschlag ASME“ ist nur ausfüllbar (und dann Pflicht), wenn bei den Prüfgrundlagen „Prüfungen nach ASME“
gewählt ist und unter den Positionen keine ASME-Gruppe (Gruppe oder Abschnitt mit „ASME“) steht. Im Angebot
steht dann: „Die angebotenen Nahtpreise gelten für Prüfungen nach DIN EN ISO. Für Arbeiten nach ASME …“. Sind beide Zuschläge gleich, steht ein gemeinsamer Satz („nach Prüfklasse B und nach
ASME“), sonst zwei getrennte Sätze.
ASME-Gruppen in der Datenbank: „Rohrleitungen ASME ohne Preis - RT / MT/PT / VT / Vakuum / UT“ (Kopie von
„Rohrleitungen ohne Preis“, IDs `asme-…`). Sobald eine Position daraus im Angebot steht, entfällt „Zuschlag ASME“.
ASME-Positionen stehen im Angebot in eigenen Abschnitten („<Abschnitt> nach ASME“, z. B. „Durchstrahlungsprüfung … nach ASME“),
getrennt von den gleichnamigen DIN-EN-ISO-Positionen. Gibt es zu einem Abschnitt auch ASME-Positionen, heißt der normale Abschnitt
„… nach DIN EN ISO“ (bei RT mit Prüfklasse: „… nach DIN EN ISO, Prüfklasse A“).

## ONTRAS-Angebot

Der Reiter „ONTRAS-Angebot“ ist eine vereinfachte Fassung des Angebots mit eigenem Entwurf
(getrennt vom normalen Angebot gespeichert). Fest eingestellt: Anlass „Anfrage“, Gruppe ONTRAS,
keine Umkreisregelung, keine Staffel, kein Verbrauchsmaterial-Hinweis. Die Konditionen kommen
automatisch aus dem Profil `ONTRAS` (Collection `profile`): Zuschläge auf die Positionen
(Nacht, Samstag, Sonn-/Feiertage, hohe Feiertage), Wartezeiten/Belehrungszeiten je Prüfer,
Fahrten zwischen Prüfstandorten, Auslöse, km-Sätze und Baustellenentwicklung.
Der Mindestumsatz steht unter „Konditionen“ als einheitlicher Betrag je Prüfeinsatz (ohne Staffel, ohne „je Prüfer“);
Vorgabe aus dem Profil, von Hand änderbar oder über den Reiter „Mindestumsatz“ berechnet und übernommen.
Nicht angezeigt werden: Zuschlag Prüfklasse B, Zuschlag ASME, Höhen-/Rohrgrabenzuschlag, Anfahrt-Pauschale und
Gebiet der Pauschale (sie wirken im ONTRAS-Angebot nicht).

## Angebotsart

Oben unter „Leistungen“ wird die Angebotsart gewählt: **Nahtpreise**, **Stundensätze**, **Tagessätze** – kombinierbar
für Mischangebote. Die Positionsliste zeigt nur die passenden Positionen (Prüfbericht, Filmkosten, Verbrauchsmaterial
und Zusatzleistungen; Verbrauchsmaterial und Filmkosten nur zusammen mit Stundensätzen – in Naht- und Tagessätzen sind sie enthalten; bei reinen Tagessatz-Angeboten nur
Tagessatz-Positionen). Die Gruppenauswahl zeigt nur Gruppen mit passenden Positionen; ohne Nahtpreise
nur „Allgemein“ und die Verbrauchsmaterial-Gruppe (keine Kundengruppen). „Allgemein“ ist aufgeteilt in
„Allgemein · Stundensätze“, „Allgemein · Tagessätze“ (je nach Angebotsart) und „Allgemein · Prüfbericht“.
Der Abschnitt (Überschrift im Angebot) wird bei Positionen aus der Liste automatisch übernommen und nur angezeigt;
bei frei geschriebenen Positionen gibt es eine Auswahl mit den Abschnitten, die zur Angebotsart passen.
Mehrstunden-Positionen („Jede weitere angefangene Stunde“) werden nicht mehr zur Auswahl angeboten: Weitere Stunden
werden mit dem Stundensatz aus Tagessatz ÷ Einsatzzeit berechnet. Die Positionen bleiben in der Datenbank; ältere
Angebote mit Mehrstunde funktionieren weiter. Bei Stunden-/Tagessätzen wird zusätzlich gewählt, ob sie für **1 Prüfer**, das
**Prüfteam** oder beide gelten (beide Knöpfe aktiv); danach richten sich Positionsliste und Stundensatz-Felder unter „Konditionen“.
Ohne Nahtpreise gelten die Regeln unten (kein Mindestumsatz, keine Wartezeiten usw.). Positionen, die nicht zur
gewählten Art passen, werden rot markiert. Bestehende Entwürfe übernehmen die Art aus ihren Positionen.

## Angebote nur nach Stunden- bzw. Tagessätzen

Enthält ein Angebot Positionen der Abschnitte „Stundensätze“ oder „Tagessätze“ und keine Naht-/Einheitspreise
(erlaubt daneben: Prüfbericht, Filmkosten, Verbrauchsmaterial, Zusatzleistungen), entfallen automatisch die
Zusatzpositionen Wartezeit, Belehrung, Fahrten zwischen Maßnahmen und Baustellenentwicklung sowie die
Nahtpreis-Texte (Erschwerniszuschlag, Zuschlag Prüfklasse B, Umkreisregelung, Verbrauchsmaterial-Hinweis).
Sind Tagessätze dabei, entfällt zusätzlich die Zeile „ab der 9. Stunde“ in der Zuschlagsliste (steht im
Tagessatz-Text), und die Absage-Regelung bezieht sich auf den Tagessatz.
Sobald eine Tagessatz-Position im Angebot steht, entfällt der Mindestumsatz ganz: Im Dokument steht statt
dessen der Tagessatz-Text, und in der App werden die Mindestumsatz-Felder, die Staffel und die Zeile in der
Summenbox ausgeblendet.

Auch bei reinen Stundensätzen (ohne Naht-/Einheitspreise) entfällt der Mindestumsatz. In der App werden bei reinen
Stunden- bzw. Tagessätzen auch die nicht mehr relevanten Felder ausgeblendet (Wartezeiten, Belehrung, Fahrten,
Baustellenentwicklung, Erschwernis- und Prüfklasse-B-Zuschlag, Umkreisregelung, Verbrauchsmaterial-Hinweis).

Stehen Stundensatz-Positionen (Abschnitt „Stundensätze“) mit Preis im Angebot, übernimmt die App deren Preise
automatisch in die Konditionen „Stundensatz Prüfteam“ bzw. „Stundensatz je Prüfer“ (Feld dann gesperrt). Gibt es keine
Stundensatz-, aber eine Tagessatz-Position mit Preis, wird der Stundensatz aus Tagessatz ÷ Einsatzzeit (6/8/10 h) berechnet
(z. B. 740 € ÷ 8 h = 92,50 €/h) und ändert sich mit der Einsatzzeit. Ohne
passende Position sind die Felder frei eintragbar (auch über ein Profil); Vorgabe ist leer. Wartezeit und Belehrung werden aus ihnen abgeleitet;
im Angebot (Zuschlagsbasis, Tagessatz-Text) werden nur die eingetragenen Stundensätze genannt.
Steht ein Tagessatz im Angebot und ist kein Stundensatz eingetragen, zeigt die App einen roten Hinweis und erstellt
kein Word-Dokument: Ohne Stundensatz fehlt der Betrag, auf den Nacht-, Wochenend- und Feiertagszuschläge berechnet werden.

Enthält ein reines Stunden-/Tagessatz-Angebot nur Sätze für einen Prüfer, entfällt das Feld „Stundensatz Prüfteam“
(und umgekehrt); im Angebot wird dann nur der passende Stundensatz genannt.

Unter „Konditionen“ setzt „Eingaben bei Konditionen löschen“ (zweimal klicken) alle Konditionen und Schalter auf die
Standard-Vorgaben zurück. Zahlungsziel und Gebiet der Anfahrtspauschale sind Auswahlfelder (Gebiet optional – leer = ohne Gebietsangabe).

## Vereinfachte Eingabemaske (Umbau Dezember 2026)

- Sprungleiste oben (Kunde · Angebot · Leistungen · Prüfgrundlagen · Konditionen), bleibt beim Scrollen sichtbar.
- Kunde: nach Auswahl eines Kunden wird die Adresse als Karte eingeklappt („bearbeiten“ öffnet sie).
- „Optionale Angaben“ (Zusatztext, Hinweis im Anschreiben) sind eingeklappt.
- Ausführung, Unterzeichner und Unterschrift stehen unter „Angebot & Projekt“ → „Absender“.
- Konditionen: Wartezeit/Belehrung als Infozeile mit „ändern“; Anfahrt mit Schalter km-Satz / Pauschale
  (beim Wechsel auf km-Satz wird die Pauschale gemerkt und beim Zurückwechseln wieder eingesetzt).
  Die km-Sätze (Prüf-/Laborfahrzeug) sind Kombifelder: Vorschlag (1,90 / 2,20 €/km), „nichts“ oder frei eintragen.
- Kurze Feldnamen, Erläuterungen als Tooltip (ⓘ).
- Die Mehrwertsteuer ist kein Eingabefeld mehr; sie kommt aus den Standard-Vorgaben (Collection `einstellungen`).
- Fährt man mit der Maus über ein Eingabefeld (oder klickt hinein), wird die zugehörige Stelle in der Live-Vorschau
  rot hervorgehoben und die Vorschau scrollt dorthin (Kopfdaten, Positionen, Prüfgrundlagen, Konditionen).

Stand vor dem Umbau: Commit `a067ffc`.
