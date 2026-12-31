# Profil der NFD-Apps

Muster für jede NFD-App. **Vor jeder neuen App und jeder größeren Änderung zuerst lesen.** Was hier steht, gilt überall und
muss nicht neu besprochen werden. Der Code dazu liegt in diesem Repo.

Stand: Dezember 2026

## 1. Die Apps

| App | Repo | ID | Besonderes |
|---|---|---|---|
| NFD Files + Gallery | NFD-Files-Gallery | `com.xaytag.files` | zwei Icons in einer App, ohne Internet, Tresor, versteckter Ordner |
| NFD Notes | NFD-Notes | `com.xaytag.notes` | Notizen, Checklisten, Aufnahmen als eigene Einträge |
| NFD Mail | NFD-Mail | `com.xaytag.mail` | Internet, eigenes Paket `com.xaytag.mail`, Schlüssel-Alias `nfdmail` |
| NFD Calendar | NFD-Calendar | `com.xaytag.calendar` | Jahr, Monat, Tag, Liste, Aufgaben, Wochenzeiten |
| NFD Phone | NFD-Phone | `com.xaytag.phone` | Telefon und Kontakte, eigener Anrufbildschirm, Kontakte bleiben im Speicher von Android |
| NFD Messages | NFD-Messages | `com.xaytag.messages` | SMS und MMS, Codes und Firmen getrennt, Nachrichten bleiben im Speicher von Android |
| NFD Clock | NFD-Clock | `com.xaytag.clock` | Wecker, Timer, Stoppuhr, Weltuhr, klingelt auch vor dem ersten Entsperren |
| NFD Calculator | NFD-Calculator | `com.xaytag.calculator` | Rechner, umstellbare Formeln, Währungen. Internet nur für die Kurse |
| NFD Budget | NFD-Budget | `com.xaytag.budget` | Ausgaben, Kassenbons lesen, WG-Abrechnung, Fixkosten, Sparziele. Ohne Internet |
| NFD Voice | NFD-Voice | `com.xaytag.voice` | Sprache zu Text auf dem Handy (Whisper), Tastatur zum Einsprechen, Audiodateien lesen, Dienst für die anderen Apps. Ohne Internet |
| NFD Weather | NFD-Weather | `com.xaytag.weather` | Vorhersage von Open-Meteo ohne Konto, Meldung vor Gewitter und Regen, Regenradar, zwei Widgets |

Geplant: Abgleich (siehe 7).

## 2. Grundsätze

- Läuft auf GrapheneOS ohne Einschränkung, keine Google-Dienste, kein Firebase, keine Play Services.
- Jede App hat ein eigenes öffentliches Repo und kommt über Obtainium.
- Funktioniert vollständig ohne Server und ohne Konto. Abgleich ist immer nur ein Zusatz.
- Internet nur für Mail, für die Wechselkurse in Calculator, für die Vorhersage in Weather und für den Abgleich mit dem eigenen Server. Sonst fehlt die Berechtigung ganz, und in den Einstellungen steht „No internet, no Google services.“
- Berechtigungen erst fragen, wenn man die Funktion benutzt. Ein Nein darf nichts kaputt machen.
- Oberfläche auf Englisch, einfache Wörter, keine Fachbegriffe. Code-Kommentare auf Deutsch.
- Die App muss schnell bleiben. Vor jedem Release mit vielen Einträgen messen.

## 3. Aussehen

**Grau mit Markierungen.** Flächen sind grau und weiß, Farbe ist die Ausnahme.

- **Blau heißt immer „aktiv“**: gewählter Tag, gewählter Reiter, Hauptknopf, Schalter an. Sonst nirgends.
- **Farben vergibt nur der Nutzer.** Sie erscheinen als kurzer Strich, kleines Quadrat oder Textmarker. **Nie** wird eine ganze Karte, Notiz, Aufnahme oder ein Termin eingefärbt.
- Sechs Farben mit festen Namen: `yellow orange red green teal violet`. Nicht grell.
- Schalter **„Color accents“** in den Einstellungen jeder App, die solche Farben hat: aus heißt alles grau.
- Keine Farben vom Hintergrundbild, keine Schatten, keine Verläufe, keine Dauerbewegung.
- Hell und dunkel folgen dem Handy. Beide immer prüfen.

| | Hell | Dunkel |
|---|---|---|
| Grund | `#F0F0F1` | `#141415` |
| Karte, Leiste | `#FFFFFF` | `#1F2022` |
| Fläche in der Karte | `#E6E6E8` | `#303135` |
| Text | `#202124` | `#E8E8EA` |
| Text leise | `#5C5E63` | `#A8A9AD` |
| Blau als Fläche | `#3D679F` | `#3D679F` |
| Blau als Schrift | `#3D679F` | `#A3BFE3` |
| Rot (Löschen) | `#C4483D` | `#E58A80` |

- **Schrift:** Figtree. Titel 32 fett, Unterseiten 28 fett, Zeilen 17 halbfett, zweite Zeile 15, Leiste 13. In Widgets geht nur die Systemschrift.
- **Ecken:** Karten 22, einzelne Zeilen 18, Knöpfe und Felder 14, runder Hauptknopf 60 groß mit 21.
- **Abstände:** Rand 12, zwischen Karten 8 bis 10, in Zeilen 16.
- **Symbole:** Linien 2,1 stark, runde Enden, 24 groß.

## 4. Aufbau der Bildschirme

- **Kopf:** großer Titel links, darunter klein, was gerade zu sehen ist. Rechts höchstens Suche und Menü.
- **Unterseiten:** Zurück-Pfeil, Titel, kein zweites Menü.
- **Leiste unten mit Symbol und Wort.** Dort steht alles Häufige: Edit, Move, Copy, Lock, Delete, oder die Ansichten der App. Höchstens fünf, zur Not sechs. Löschen steht rechts und ist rot. **Nichts Häufiges hinter drei Punkten.**
- **Auswählen durch Ziehen** in jeder Liste: halten, dann ziehen. Zurückziehen nimmt weg, am Rand scrollt es weiter. Die Leiste zeigt links „3 selected“ und bleibt gleich hoch, damit nichts verrutscht.
- **Rückgängig** nach jeder Änderung über die Meldung unten. Nachgefragt wird nur, wenn etwas endgültig ist.
- **Papierkorb**, leert sich nach 30 Tagen, einstellbar.
- **Zurück-Taste** führt immer einen Schritt zurück: erst Auswahl, dann Unterseite, dann App. Halb Eingegebenes geht nie still verloren.
- **Gesten** sind Abkürzungen. Alles muss auch ohne sie erreichbar sein.
- **Bild oder Video groß:** nach unten wischen schließt, das Bild folgt dabei dem Finger. Zwei Finger und Doppeltippen vergrößern, auch bei Videos. Seitlich wischen blättert. Vergrößert verschiebt ein Finger nur. Dafür immer `ZoomBox` nehmen.
- **Datum wählen:** immer `PickDate`. Ein anderes Jahr behält Tag und Monat.
- Tippfläche mindestens 44 hoch. Jedes Symbol ohne Wort hat eine Beschreibung für Vorlese-Funktionen.

**Einstellungen, immer in dieser Reihenfolge:** Appearance (Startansicht, Color accents, App icon), Inhalte der App, Reminders, Backup, Trash, About mit Version.

## 5. App-Icon

- Ein Linienmotiv auf einer ruhigen, einfarbigen Fläche. Kein Weiß als Fläche, kein Verlauf. Linien 4,8 stark, Motiv in der Mitte, Maßstab 0,9.
- 16 Farben zur Auswahl, 8 kräftige mit weißen Linien und 8 zarte mit dunklen. Blau ist der Standard.
- Technisch hat jede Farbe einen `activity-alias`, nur einer ist an. **Die Namen nie ändern**, sonst verschwindet das Icon vom Startbildschirm. Der blaue heißt immer `.MainActivity`.

## 6. Widgets

- Gleiche Flächen und Karten wie die App, Farben nur als Strich.
- 4x2 auf dem Handy des Nutzers sind etwa **374 x 225 dp**. Dort müssen **drei Einträge** hinpassen.
- Karten füllen die Höhe aus. Sind es weniger Einträge, bleiben sie normal groß.
- Gesperrtes erscheint ohne Titel. Widgets wecken das Handy nicht auf.
- Nur in RemoteViews erlaubte Views benutzen: kein einfaches `View`, kein `Space`.

## 7. Daten

- Eigene SQLite-Datenbank, im Speicher gehalten, geschrieben der Reihe nach im Hintergrund.
- **Für den Abgleich vorbereitet**, von der ersten Version an: feste ID (UUID), `created`, `modified`, `trashed`, `rev` und eine Tabelle `gone` für endgültig Gelöschtes.
- Datenbank erweitern: Version erhöhen, Spalte mit Standardwert, und einen Test mit der alten Datenbank schreiben.
- **Sicherung:** Der Nutzer wählt einen Ordner. Gesichert wird beim Verlassen der App, wenn sich etwas geändert hat. Das Format ist offen und ohne die App lesbar (Markdown, `.ics`, `.vcf`). Bei Tagesdateien bleiben die letzten 14.
- Wiederherstellen fügt hinzu und überschreibt nie Neueres.
- **Abgleich (geplant):** ein Docker-Container für alle Apps, auf dem eigenen Server. Eingerichtet wird er **in jeder App einzeln** (Server, Anmeldung, an oder aus), es gibt keine eigene Sync-App. Ziel: private Sicherung, mehrere Geräte, Zugriff von überall. Betrifft Notes, Calendar, Phone und Messages. Ohne eingetragenen Server baut die App keine Verbindung auf.
- Zeiten im Kalender sind Ortszeit: 14 Uhr bleibt 14 Uhr.

## 8. Sperren

- Einzelne Einträge sperren, geöffnet per Fingerabdruck, sonst mit PIN, Muster oder Passwort des Handys. Kein eigenes App-Passwort.
- Titel, Ort und Inhalt sind überall verborgen: Listen, Suche, Benachrichtigungen, Widgets, letzte Apps.
- Beim Verlassen der App ist alles wieder zu.
- In der Sicherung nur verschlüsselt (AES-256-GCM, PBKDF2 mit 600 000 Durchläufen) und nur, wenn der Nutzer dafür ein Passwort gesetzt hat. Sonst bleibt es draußen, und die App sagt das.

## 9. Erinnerungen

- Es ist immer nur ein Wecker gestellt, für die nächste Erinnerung. `USE_EXACT_ALARM`, ohne Google.
- Nach Neustart, Update, Uhr- und Zeitzonenwechsel neu stellen. Verpasstes nachholen.
- Was nachts klingeln muss, funktioniert auch nach einem Neustart vor dem Entsperren: Daten im `createDeviceProtectedStorageContext()`, `directBootAware`, `LOCKED_BOOT_COMPLETED`. GrapheneOS startet von selbst neu. `scripts/device-test.sh` in NFD-Clock prüft das mit PIN und echtem Neustart.
- Wecker mit `setAlarmClock` und einem Vordergrunddienst vom Typ `systemExempted`. Ist der Weckbildschirm offen, wechselt die Meldung auf einen leisen Kanal, sonst verdeckt sie ihn.
- Benachrichtigung mit „Done“ und „In 10 minutes“, auf dem Sperrbildschirm ohne Inhalt.

## 10. Technik

- Kotlin, Jetpack Compose (BOM 2024.12.01), Gradle 8.11.1, JDK 17, SDK 35, ab Android 11. Möglichst keine weiteren Bibliotheken, nichts mit nativem Code.
- Paket immer `com.xaytag.app`, nach außen zählt nur `id` in `app.properties`: `com.xaytag.<name>`.
- `core/` ohne Android und mit Tests, `data/` für Speicher und System, `ui/` für Bildschirme.
- Nur eine Activity: `AppActivity`. Ausnahme ist der Anrufbildschirm in NFD Phone, weil er über dem Sperrbildschirm liegt und nicht von außen startbar sein darf.
- Was etwas auslöst (anrufen, löschen), geht nie über die von außen erreichbare `AppActivity`, sondern über einen nicht exportierten Empfänger.
- Kommt in einer Liste oben etwas dazu, muss sie mitscrollen, wenn man oben steht. `LazyColumn` tut das von selbst nicht.
- Gesperrte Nummern stehen in der Sperrliste von Android (`BlockedNumberContract`). Phone und Messages benutzen dieselbe.
- Eine Nachrichten-App muss `READ_CELL_BROADCASTS` anfordern, sonst hält Android 15 sie für unvollständig.
- Die Zusammenfassung einer Meldungsgruppe erst mit der letzten Meldung löschen, sonst verschwinden alle anderen mit.
- Brauchen NFD-Apps Daten voneinander: `ContentProvider` mit eigener Berechtigung vom Typ `dangerous`, damit Android den Nutzer fragt, und nur das Nötigste herausgeben. Vorbild: `DaysProvider` in NFD Calendar. Beide Seiten brauchen `<queries>`.
- Eigene Klänge erzeugt `scripts/tones.py` in NFD-Clock, damit keine fremden Rechte im Spiel sind.
- In Tests Textfelder über `EditText` suchen, sonst trifft man den Platzhalter. Bilder von Fehlern sofort machen, nach dem Test ist schon aufgeräumt.
- Klappt etwas im System nicht (SMS, MMS, Netz), immer den Grund in einfachen Worten anzeigen, nie nur „failed“.
- MMS lassen sich im Emulator prüfen: `scripts/mmsc.py` in NFD-Messages ist ein kleines MMS-Zentrum.
- Versionsname des Releases kommt aus der App, nie fest in `build.yml` eintragen.
- Tempo: Zahlen und viele kleine Texte zeichnen statt einzeln setzen. Teures im Hintergrund rechnen. Nachbarseiten erst nach dem Start vorbereiten.

**Bausteine in diesem Repo, unverändert übernehmen**

| Datei | Inhalt |
|---|---|
| `Theme.kt`, `res/font` | Farben, Schrift, Ecken |
| `ui/Kit.kt` | Kopf, Leiste, Karten, Zeilen, Datum und Uhrzeit wählen, Auswahl, Farbfelder |
| `ui/AppIcon.kt` | Icon-Farben und ihre Auswahl |
| `ui/Zoom.kt` | Bilder und Videos groß: vergrößern, nach unten wischen schließt |
| `ui/DragSelect.kt` | Auswählen durch Ziehen |
| `ui/Dialogs.kt`, `ui/PasswordDialog.kt` | Name, Bestätigung, Passwort |
| `data/Unlock.kt` | Fingerabdruck und PIN |
| `data/SafTree.kt` | gewählter Ordner |
| `core/Sealed.kt` | Verschlüsselung in der Sicherung |

Verbessert man einen Baustein in einer App, kommt die Änderung auch hierher.

### Zahlen eingeben

- Zahlen kommen über eigene Tasten (`ui/Keypad.kt` in NFD-Calculator), nicht über die Systemtastatur. Dann ist nie unklar, ob 7.000 sieben oder siebentausend heißt. Wo doch ein Textfeld nötig ist, liest `typed()` nach der Einstellung und zeigt darunter, was es verstanden hat.
- Gerechnet wird mit `BigDecimal`, nicht mit `Double`. Gespeichert wird immer mit Punkt, erst die Anzeige setzt Komma und Tausender.
- `Split` legt die Tasten hochkant nach unten und quer nach rechts.
- Kommt oben in einer Liste etwas dazu (Rückgängig, Favorit), nach oben scrollen, sonst bleibt es über dem Rand versteckt.
- Im Test erst nach der Beschreibung und dann nach dem Text suchen, sonst trifft „1“ den Wert statt der Taste. Vor dem Suchen `uiAutomation.clearCache()`.

### Text aus Fotos lesen

- `core/Scan.kt` in NFD-Budget sucht den Zettel, nimmt Schatten weg und dreht ihn gerade, `data/Reader.kt` liest ihn mit Tesseract, `core/Receipt.kt` macht Posten daraus. Alles auf dem Handy. Die Summe der Posten wird immer mit dem Total verglichen und eine Abweichung gezeigt.
- Tesseract kommt über JitPack, das Repository ist in `settings.gradle.kts` nur für diese Gruppe erlaubt. Die Sprachdatei liegt unkomprimiert in `assets`.
- Fotos macht die Kamera-App des Nutzers (`ACTION_IMAGE_CAPTURE`), dann braucht die App keine Kameraberechtigung.

### Sprache

- Nur NFD Voice braucht das Mikrofon. Andere Apps starten `com.xaytag.voice.LISTEN` (Paket `com.xaytag.voice`) für ein Ergebnis, mit `title` und `words`, und brauchen dafür nur `<queries>`. Fehlt NFD Voice, erklärt die App das und funktioniert sonst ganz normal.
- `words` sind Beispiele, was gesagt werden könnte, am besten im gewünschten Format ("10.000 peaje."). Sie verbessern Zahlen und Wörter deutlich.
- Zurück kommt JSON: je Sprechpause ein Stück mit Lesarten. Welche passt, entscheidet die App mit ihrem eigenen Wissen, Vorbild ist `core/Spoken.kt` in NFD-Budget.
- **Klaus** (`core/Klaus.kt`, `data/Hand.kt` in NFD-Voice) versteht ganze Aufträge und übergibt sie: Kalender `ACTION_INSERT` (dazu `com.xaytag.TASK`, `com.xaytag.REMIND`), Notizen `ACTION_SEND` mit `- [ ]`-Zeilen (dazu `com.xaytag.notes.APPEND`), Uhr `SET_ALARM` und `SET_TIMER`, Budget `com.xaytag.budget.HEARD`. Eine neue App bekommt so einen Eingang, wenn sie etwas zum Eintragen hat.
- GrapheneOS kann den Ein-Aus-Knopf nicht mit einem Assistenten belegen. Klaus startet deshalb über beide Lautstärketasten (`ACCESSIBILITY_SHORTCUT_TARGET`, ohne Rechte auf den Bildschirm), Kachel, Icon oder die Wischgeste aus der Ecke.
- Ein Eingang öffnet immer nur die ausgefüllte Ansicht. Er speichert nie selbst, denn jede fremde App könnte ihn aufrufen. Einzige Ausnahme ist die Tür für Klaus, siehe nächster Punkt.
- **Tür für Klaus** (`data/Door.kt`, `data/KlausDoor.kt`): ein ContentProvider `<App-ID>.klaus` mit `call("add")` und `call("undo")`. Er lässt nur NFD Voice herein, geprüft an Paketname und Signatur. Die App trägt ein und gibt `Done(id, title, text, undo)` zurück, Klaus meldet das oben am Bildschirm. Antippen öffnet den Eintrag über `com.xaytag.app.SHOW`, Undo nimmt ihn zurück. Fehlt etwas Wichtiges (Betrag, Uhrzeit, Titel), öffnet sich stattdessen die ausgefüllte Ansicht.
- **Kacheln** (`data/Tiles.kt`, `ui/TileList.kt`, `TilesTest.kt`): Jede App bietet ihre häufigsten Aktionen als Kachel für die Schnelleinstellungen an. Eine Kachel öffnet nur die App an der richtigen Stelle. Hinzufügen geht in den Einstellungen unter "Quick settings tiles". Im Test die Kachel in der offenen Leiste antippen, `cmd statusbar click-tile` reicht nicht.
- Angefangene Eingaben des Nutzers bleiben unangetastet.
- Vor dem Speichern immer zeigen, was verstanden wurde, und unsichere Stellen markieren.
- Das Modell (rund 360 MB) lädt `scripts/model.sh` beim Bauen mit Prüfsumme, es liegt nie in Git. In Tests nur künstliche Stimmen, nie Aufnahmen von echten Menschen.

### Daten aus dem Internet

- Vorbild ist NFD Weather. Regelmäßig geladen wird nur mit `JobScheduler`, und nur, wenn es jemand braucht (Warnung an, Widget liegt). Was zu einer Uhrzeit melden soll, stellt aus den gespeicherten Daten einen Wecker (`setAndAllowWhileIdle`) und braucht dann kein Netz.
- Der letzte Stand bleibt immer sichtbar, mit Uhrzeit. Fehler in einfachen Worten, mit "Try again".
- Standort nur mit `ACCESS_COARSE_LOCATION`, nur bei offener App, direkt über `LocationManager`, gerundet gesendet. Kein `Geocoder`, der fragt auf anderen Handys bei Google.
- Karte ohne Kartendienst: `core/Atlas.kt`, `ui/RadarTab.kt` und `scripts/map.py` in NFD Weather zeichnen Küsten, Grenzen, Flüsse und 7000 Orte aus einer 1,4 MB großen Datei (Natural Earth, gemeinfrei). Reicht für Regionen, nicht für Straßen.
- Fremde Dienste sparsam fragen: Bilder auf dem Handy behalten, unter der erlaubten Zahl pro Minute bleiben, Adressen aus Antworten prüfen. Fehlen Daten, das klar sagen und nie wie "alles gut" aussehen lassen.
- Tests bekommen erfundene Daten aus `src/shared` und eine feste Uhr (`store.clock`), dann sehen die Bilder immer gleich aus.

### Fremde Dokumente anzeigen

- Vorbild ist der Word-Viewer in NFD Files (`core/Word.kt`, `viewer/WordViewer.kt`): Der Kern liest die Datei und macht daraus eine einfache Seite, ein `WebView` zeigt sie. Ohne Skript, ohne Netz, ohne Dateizugriff, Bilder nur aus dem Dokument. Alles aus der Datei wird geprüft oder maskiert, Größen sind begrenzt, und der Test füttert absichtlich beschädigte Dateien.
- Was nicht gezeigt werden kann, steht als Hinweis über dem Dokument.

### Weitere Regeln

- **Nie echte Daten des Nutzers in ein Repo**, auch nicht in Tests: keine Rechnungen, Nummern, Namen, Orte oder Beträge. Die Repos sind öffentlich.
- Seiten ohne Leiste unten brauchen `navigationBarsPadding`, sonst liegt die letzte Tastenreihe unter den Android-Knöpfen.
- Meldungen dürfen Tasten nicht verdecken: beim Eintragen oben zeigen, beim Öffnen einer Eingabe alte wegnehmen.
- Ein Dialog, der sich vor dem Speichern schließt, setzt oft den Wert zurück, den das Speichern noch braucht. Erst merken, dann schließen.

## 11. Nie ändern

- `id` in `app.properties` und den Signaturschlüssel
- Name von `.github/workflows/build.yml` (sonst zählt GitHub wieder ab 1)
- Namen der `activity-alias`
- Kennung am Anfang verschlüsselter Dateien

## 12. Bauen, testen, veröffentlichen

1. Entwickelt wird auf dem Zweig `dev`. GitHub baut, prüft die Berechtigungen und bedient die App im Emulator. Bilder liegen danach auf dem Zweig `shots`.
2. Bilder ansehen, hell und dunkel. Tempo mit vielen Einträgen messen.
3. Erst wenn alles grün ist, als **ein** Commit auf `main`. Jeder Push auf `main` ist ein Release.
4. **Ein Release pro Version.** Viele kleine bringen Obtainium an das Abfragelimit von GitHub.
5. Signatur mit dem vorigen Release vergleichen.

Fehlgeschlagene Tests bleiben rot und werden nicht versteckt.

**Schlüssel:** Er liegt verschlüsselt in `signing/release.p12`, das Passwort als Secret `KEYSTORE_PASSWORD` (bei Mail `KEYSTORE_PASSWORD_NEW`) und im Passwort-Manager. Passwörter und Schlüssel gehören nie in einen Chat.

## 13. Neue App: Reihenfolge

1. Aufbau und Funktionen mit dem Nutzer durchgehen, Ansichten als Bild zeigen. **Erst danach bauen.**
2. Repo aus dieser Vorlage anlegen, `NFD-<Name>`, öffentlich.
3. Secret `KEYSTORE_PASSWORD` anlegen, zufällig, mindestens 32 Zeichen, auch im Passwort-Manager.
4. `app.properties` ausfüllen, `ic_fg.xml` und `ic_fg_soft.xml` zeichnen, Beispiel in `AppModel.kt` und `Root.kt` ersetzen, Kennung in `Sealed.kt` anpassen.
5. Lauf „Signaturschlüssel erzeugen“ starten. Danach entsteht das erste Release.
6. README der App schreiben und die App oben in die Tabelle eintragen.

**Fertig ist eine App, wenn** sie Leiste unten, Auswählen durch Ziehen, Rückgängig, Papierkorb, Color accents, Icon-Farben, Suche, Sicherung und hell wie dunkel hat, soweit es zu ihr passt.
