# LessonObserver – „Mitarbeit“

Mitarbeit im Unterricht erfassen und auswerten. Web-App (`index.html`), läuft auch offline – und zusätzlich als Android-APK (Capacitor, siehe unten) aus derselben Codebasis.

## Android-APK (LessonObserver)

Die APK ist ein Capacitor-Rahmen um dieselbe `index.html`; alles liegt lokal im App-Paket, es werden keine Daten übertragen. Mindestens Android 10.

**Installieren:** Die Datei `LessonObserver.apk` vom neuesten [Release](../../releases) aufs Gerät laden und öffnen (einmalig „Installation aus dieser Quelle“ erlauben). Neue Versionen einfach über die alte installieren – die Daten bleiben erhalten (Voraussetzung: gleiche Signatur, siehe unten).

**Daten aus der Web-App übernehmen:** Die APK hat einen eigenen Speicher und sieht die Daten der installierten Web-App nicht. In der Web-App **Einstellungen → Daten & Sicherung → Sicherung speichern**, die Datei aufs Gerät legen und in der APK **Einstellungen → Daten & Sicherung → Sicherung laden** wählen.

**Unterschiede zur Web-App:** „Speichern / Teilen“ (PDF, CSV, Sicherung) öffnet das Android-Teilen-Fenster (Drive, Dateien, E-Mail …). „Vorschau öffnen“ nutzt ebenfalls dieses Fenster („Öffnen mit“). Service Worker, Versionsprüfung und „Ziehen zum Aktualisieren“ entfallen; Updates kommen über eine neue APK. Beim Deinstallieren gehen Daten **und** automatische Sicherungen verloren – vorher eine Sicherung speichern.

### Bauen und veröffentlichen (für Entwickler:innen)

Das Bauen übernimmt GitHub Actions (`.github/workflows/android.yml`): Tag `v1.0.0` pushen → signierte APK hängt am Release. Manuell: Actions → „Android APK“ → Run workflow (Artifact).

**Einmalig einrichten:** Keystore erzeugen (gut aufbewahren – geht er verloren, lassen sich installierte Apps nicht mehr aktualisieren; niemals ins Repo einchecken):

```
keytool -genkeypair -v -keystore lessonobserver.jks -alias lessonobserver -keyalg RSA -keysize 2048 -validity 10000
base64 -w0 lessonobserver.jks    # Ausgabe als Secret ANDROID_KEYSTORE_BASE64 hinterlegen
```

Repository → Settings → Secrets and variables → Actions: `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS` (z. B. `lessonobserver`), `ANDROID_KEY_PASSWORD`. Ohne diese Secrets baut der Workflow nur eine Debug-APK als Artifact.

**Lokal:** Node 22, JDK 21, Android SDK. `npm ci && npm run sync`, danach `android/` in Android Studio öffnen oder `cd android && ./gradlew assembleDebug`. `www/` und die synchronisierten Web-Dateien unter `android/` werden aus dem Repo-Root erzeugt (`scripts/build-web.mjs`) und nicht eingecheckt – nach Änderungen an `index.html` also `npm run sync`.

**Code-Weichen:** In `index.html` erkennt `NATIVE` die App (`Capacitor.isNativePlatform()`) und schaltet Teilen (`nativeShare`), Zurück-Taste, Bildschirm-anlassen sowie Service Worker/Update-Check um. Die Web-Version bleibt unverändert.

## Daten und Speicherung

- Alle Daten bleiben **lokal im Browser des Geräts** (`localStorage`). Es wird nichts übertragen.
- **Automatische Sicherungen:** Nach jeder Änderung legt die App einen Stand in IndexedDB ab (die letzten 20 plus je einer pro Tag der letzten 14 Tage). Unter Einstellungen → Daten & Sicherung lässt sich ein Stand wiederherstellen. Ist der normale Speicher einmal leer, holt die App den letzten Stand automatisch zurück. „Alle Daten löschen“ entfernt auch diese Sicherungen.
- Diese Sicherungen liegen im selben Browser-Speicher: Löschst du die Website-Daten oder deinstallierst die App, sind sie weg. Deshalb **Einstellungen → Daten & Sicherung → Sicherung speichern** (Teilen → Drive, Dateien, E-Mail); eine Erinnerung erscheint nach 7 Tagen.

## Android

- **Als App installieren:** Chrome zeigt unter Einstellungen → App & Hilfe (und einmalig im Tab „Unterricht“) einen Knopf „Installieren“. Die installierte App hat ein eigenes Symbol, läuft im Vollbild und auch ohne Netz. Beim langen Drücken auf das Symbol gibt es die Kurzbefehle „Nachtragen“ und „Bewertungsrunde“.
- **Zurück-Taste:** schließt zuerst Fenster und Auswahl, dann geht es zurück zu „Unterricht“, erst dann verlässt sie die App.
- **Mehrere Namen:** Kachel gedrückt halten, weitere antippen, Wertung wählen – sie gilt für alle.
- **Vibration** beim Stempeln und **Bildschirm anlassen** lassen sich unter Einstellungen → Bedienung ein- und ausschalten.
- **Neue Version:** Ist eine neue Version da, erscheint „Neue Version geladen – Neu laden“.

## Daten nachtragen

Alles zum Nachtragen läuft über den **Datumschip** oben rechts („Heute“).

- **Kurstage:** In der Kursbearbeitung die Wochentage antippen, an denen du den Kurs hast (z. B. Mo · Mi · Fr). Das Datum-Menü zeigt dann die letzten sechs Kurstage; ein gelber Punkt markiert Tage, an denen noch nichts eingetragen ist.
- **Verpasste Stunde:** Datumschip antippen → einen der **letzten Kurstage** (ohne festgelegte Kurstage: **Gestern** oder die letzten Tage mit Einträgen) oder **Anderes Datum** wählen. Danach bewertest du wie gewohnt (Sitzplan, Kacheln, Bewertungsrunde). Oben steht eine Bernstein-Leiste „Nachtrag · Mi 09.12.“; **Fertig** schaltet zurück auf heute.
- **Ohne Datum:** im selben Menü „Ohne Datum“ – alles danach bekommt kein Datum, bis du auf „Fertig“ tippst.
- **Strichliste übertragen:** im Datum-Menü (auch unter Einstellungen → Daten & Sicherung). Eine Tabelle mit allen Namen, je Wertung eine Spalte; **Tippen zählt +1, Gedrückthalten zieht 1 ab** (am PC: Rechtsklick). Auf dem Handy passt die Tabelle ohne seitliches Scrollen: Mit **Wertung | Marker** wechselst du die Spalten, die Zahl daneben zeigt, wie viel dort schon vorgemerkt ist. Das Datum ist mit dem gewählten Tag vorbelegt. Mit „Eintragen“ werden alle Zählungen gespeichert, mit „Rückgängig“ wieder entfernt.
- Neue Einträge im Unterricht bekommen automatisch das aktuelle Datum und lassen sich im Verlauf der Person (Kalender-Symbol am Eintrag) nachträglich ändern.

## Text einfügen (alte Daten)

**Einstellungen → Daten & Sicherung → Text einfügen.** Zwei Formen, jeweils mit Vorschau und „Rückgängig“ nach dem Import:

**Einzelne Einträge** – eine Zeile pro Person, dahinter die Wertungen:

```
12.09.2026
Anna Beispiel ++
Müller, Ben + + ○
Clara Schmidt 2x+ ★ F
15.09. Ben −
```

Wertungen: `++` `+` `○`/`o`/`0` `−` `−−`, Noten `1`–`5`, Wörter wie „gut“, `★`/`J` = Joker-Punkt, Kürzel oder Name der eigenen Marker, `2x+` = zweimal.

**Summen je Person** – Zahlen aus einer Strichliste oder Excel (Tabulator oder Semikolon):

```
Name;++;+;○;−;−−;Joker
Anna Beispiel;3;5;2;1;0;4;1;0
```

Ohne Kopfzeile gilt die Reihenfolge `++ · + · ○ · − · −− · Joker-Punkte`, danach die eigenen Marker.

**Datum:** Steht in einer Zeile ein Datum (`12.09.2026`, `12.09.`, `2026-09-12`), gilt dieses. Eine Zeile nur mit Datum gilt für alle Zeilen darunter. Alles ohne Datum **bleibt ohne Datum** (optional lässt sich oben ein gemeinsames Datum eintragen). Einträge ohne Datum zählen in der Auswertung bei „Alles“ und in der Joker-Zählung; das Datum kann im Verlauf der Person (Kalender-Symbol am Eintrag) jederzeit nachgetragen oder geändert werden.

Unbekannte Namen werden auf Wunsch als neue Schüler:innen angelegt. Importierte Einträge haben keine Uhrzeit.

## Als Web-App auf dem Handy (ohne Installation)

Die Dateien aus dem Hauptverzeichnis auf einen Webserver legen (z. B. GitHub Pages, Quelle: Branch `main`, Ordner `/ (root)`), im Browser öffnen und „Zum Startbildschirm hinzufügen“ wählen.

## Bedienung am PC

Auf großen Bildschirmen passt sich das Layout an (mehr Kacheln pro Zeile, Stempelleiste mit Markern in einer Zeile, Suchfeld mit Mehrfachauswahl). Tastenkürzel im Tab „Unterricht“: `1`–`5` Wertung (`++` bis `−−`), `J` Joker, `Z` Bewertungsrunde, `/` Namen suchen, `Esc` beendet den Stempelmodus bzw. leert die Auswahl. Überall: `Strg`+`Z` Rückgängig, `Strg`+`Y` (oder `Strg`+`Shift`+`Z`) Wiederholen.

## Bewertungsrunde

Der Reiter **Runde** unten (Taste `Z`, Kurzbefehl `?a=runde`) führt in zufälliger Reihenfolge durch alle, die am gewählten Datum noch keine Mitarbeitswertung haben und nicht abwesend sind.

- **Ablauf:** Person wird angezeigt → Wertung antippen → **Weiter** (erst nach einer Wertung aktiv). Wer fehlt, bekommt **Abwesend** und ist für diesen Tag abwesend (Kachel und Sitzplatz grau mit „abw.“). Der Balken zeigt „bewertet · abwesend · offen“. Ein anderer Reiter oder die Zurück-Taste beendet die Runde. Am nächsten Tag beginnt automatisch eine neue Runde. Mit „Ohne Datum“ ist die Funktion nicht verfügbar.
- **Abwesenheit** gilt für den ganzen Tag, lässt sich im Schüler:in-Fenster („Heute abwesend“) umschalten und wird automatisch aufgehoben, sobald die Person an dem Tag etwas eingetragen bekommt. Sie wird nicht ausgewertet; ältere Angaben als 60 Tage fallen weg.
- **Vertippt?** Ein anderer Wertungsknopf **ersetzt** die Wertung (es entsteht kein zweiter Eintrag). Der gedrückte Knopf und die Farbe der Karte zeigen die aktuelle Wertung, ein Joker-Punkt färbt den Joker-Knopf golden. Mit **Rückgängig** oben springt die Ansicht zur betroffenen Person zurück, auch nach „Weiter“.

## Rückgängig und Wiederholen

Oben steht **Rückgängig** (↶). **Wiederholen** gibt es in der Meldung nach dem Rückgängigmachen, im ⋯-Menü und per `Strg`+`Y`. Sie nehmen Aktion für Aktion zurück (Wertungen, Joker, Marker, Notizen, Löschen, Datum ändern, Nachtragen, Import, Kurs bearbeiten), bis zu 50 Schritte, auch mehrere hintereinander. Eine Mehrfachauswahl oder ein Import zählt als ein Schritt. Der Verlauf gilt bis zum Neuladen der App und wird beim Laden einer Sicherung geleert; Einstellungen (Anzeige, Marker-Liste) sind nicht Teil davon. Der Knopf „Rückgängig“ in der kurzen Meldung unten macht denselben Schritt rückgängig.

## Sitzplan

- **Einschalten:** im Unterricht ⋯ → Ansicht **Sitzplan** (oder Kurs bearbeiten → **Sitzplan-Ansicht**). Dann stellst du **Reihen** und **Doppelbänke pro Reihe** ein (jede Doppelbank hat 2 Plätze). Die Einstellung gilt pro Kurs und wird gespeichert; ausgeschaltet zeigt der Kurs wieder die Kacheln (der Plan bleibt erhalten).
- **Ansicht:** Wie von der Lehrkraft aus gesehen – die Tafel ist unten, die vorderste Reihe direkt darüber. Beim ersten Einschalten werden die Schüler:innen alphabetisch von vorn links verteilt. Wer keinen Platz hat (zu wenige Plätze, neue Schüler:innen), liegt in der **Ablage** unter dem Plan.
- **Umsetzen:** Im Unterricht ⋯ → **Sitzplan bearbeiten** tippen, Schüler:innen auf einen freien Platz, auf eine andere Person (Plätze tauschen) oder in die Ablage ziehen. Alternativ erst die Person antippen, dann den Zielplatz. Mit **Fertig** bewertest du wieder wie gewohnt per Tippen.
- Ändert man Reihen oder Bänke, bleiben die Plätze (Reihe und Spalte) erhalten; was wegfällt, kommt in die Ablage.

## Nur Vornamen

Im Unterricht unter ⋯ → **Namen** (am PC auch in der Leiste über den Kacheln) wählst du **Nur Vorname** (Standard) oder **Vor- und Nachname**. Gleiche Vornamen werden mit dem Anfangsbuchstaben des Nachnamens ergänzt (Tom M., Tom P.); bei gleichem Anfangsbuchstaben steht der volle Nachname. Das gilt für Kacheln und Sitzplan; Auswertung, Schüler-Fenster, PDF und CSV zeigen weiter die vollen Namen.

## Kursfarben

Jeder Kurs hat eine Farbe (Kurs bearbeiten → Farbe). Sie erscheint als Balken im Kopf, am aktiven Tab und in den Kurslisten.

## Namen suchen und mehrere auf einmal wählen (PC)

- **Unterricht:** Über der Kachelliste steht ein Suchfeld (Taste `/`). Tippe einen Namensanfang, wähle per `Enter` oder Klick aus dem Drop-Down (Pfeiltasten gehen auch; `▾` zeigt alle Namen). Mehrere Namen auf einmal: nacheinander wählen oder `Anna, Ben, Clara` tippen/einfügen und `Enter`. Auch `Strg`/`Shift` + Klick auf eine Kachel wählt aus. Bei gewählten Personen gilt die nächste Wertung (Stempelleiste oder Tasten `1`–`5`, `J`) sofort für alle, danach wird die Auswahl geleert. „Rückgängig“ macht es für alle zusammen rückgängig.
- **Nachtragen:** Gleiches Suchfeld. Die Wertungsknöpfe darunter („Für Auswahl“) zählen für alle gewählten Personen: **Linksklick +1, Rechtsklick −1**. Das gilt auch für die einzelnen Felder der Tabelle (am Handy: lang drücken für −1).

„Fehlt“ und „Spät“ gibt es nicht mehr; alte Einträge dieser Art werden beim Laden entfernt.

## Layout (Handy, Tablet, PC)

- **Helligkeit:** Einstellungen → Bedienung → Hell, Dunkel oder System (folgt dem Handy).
- **Jede Funktion hat einen Ort:** Kurs wechseln = Kursname oben links · alles zum Datum und Nachtragen = Datumschip · alles zur laufenden Stunde (Namen suchen, Liste/Sitzplan, Sortierung, Kacheln, Namen, Marker, Sitzplan bearbeiten, Fokusmodus, Wiederholen) = **⋯** oben rechts · Bewerten = Knopfreihe unten · Dauerhaftes = Reiter Einstellungen.
- **Navigation:** Unten die Reiter Unterricht | Runde | Auswertung | Einstellungen. Oben eine schmale Zeile: Kurs, ↶, Datum, ⋯. Einstellungen: Kurse · Joker & Marker · Bedienung · Halbjahre · Daten & Sicherung · App & Hilfe.
- **Gestaltung:** ruhig, einheitlich abgerundet; nur der aktive Stempel und Hauptknöpfe haben eine abgeflachte Ecke. Die Kursfarbe ist der einzige Akzent, die Wertungsfarben bleiben.
- **Unterricht:** Unten eine Reihe `++ + ○ − −− ★`. Wertung wählen → Schüler:in antippen (Kacheln und Plätze bekommen dann einen gestrichelten Rahmen). Kacheln: Kompakt, Standard oder Detail. Die Suche öffnest du am Handy über ⋯ → Namen suchen.
- **Fokusmodus** (⋯ → Fokusmodus): blendet Navigation und Hinweise aus; oben bleiben Kurs, ↶, Datum, Würfel (Runde) und Beenden.
- **Schüler:in-Fenster:** Name, Kurs, Wertungen, Status, dazu einklappbar „Joker & Marker“ und „Bemerkung hinzufügen“, „Verlauf ansehen“, „PDF-Bericht“. Mit ‹ Zurück / Weiter › wechselst du durch die Liste.
- **Auswertung:** oben die Zeitraum-Chips (Heute, 7 Tage, 30 Tage, 1. Hj, 2. Hj, Alles, Eigener …) und **Export** (ein Menü: Kursübersicht, Schülerberichte, Protokoll – jeweils PDF oder CSV). Darunter Kennzahlen, **Beobachten** (ohne oder mit deutlich weniger Bewertungen als der Kurs) und die Liste mit Sortier-Chips. Ein blasser Ø beruht auf weniger als 3 Bewertungen. Antippen öffnet Verteilung, Verlauf (ab 3 Bewertungen), Joker/Marker, Notizen und alle Einträge.
- **Halbjahre** sind unter Einstellungen einstellbar. Vorgeschlagen wird ein Schuljahr ab 1. August; bitte an dein Bundesland anpassen.

## PDF-Export

In **Auswertung → Export** (oder im Schüler:in-Fenster → PDF-Bericht):

- **Schülerbericht** (A4 hoch): pro Person eigene Seiten mit Zusammenfassung, Verteilung, Verlauf, Joker/Marker, Bemerkungen und optional allen Ereignissen.
- **Kursübersicht** (A4 quer): Tabelle aller Schüler:innen mit Anzahl, Ø Tendenz, Verteilung, Joker/Marker; Tabellenkopf auf jeder Seite.
- **Beobachtungsprotokoll** (A4 hoch): chronologische Einträge mit Datum, Wertung und Bemerkung, optional nach Person gruppiert.

**Verlauf und Durchschnitt:** „Ø Tendenz“ ist der Notendurchschnitt der Wertungen (++ = 1, + = 2, ○ = 3, − = 4, −− = 5). Der zeitliche Verlauf (Schülerbericht und Verlauf in der Auswertung) zeigt bis 19 Bewertungen Balken, **ab 20 Bewertungen ein Liniendiagramm** (Note 1 oben) mit gestrichelter Linie für den Ø der Person. Mit **„Kursdurchschnitt anzeigen“** (Einstellungen → Bedienung, am Ende der Personenansicht und als Option im PDF) kommt der Ø des ganzen Kurses im gewählten Zeitraum hinzu: als Kennzahl, als gepunktete Linie im Verlauf, im Beobachtungsprotokoll und als Zeile „Kurs gesamt“ im CSV der Kursübersicht.

Auswahl von Kurs, Personen, Zeitraum und Inhalten; danach Speichern/Teilen oder Vorschau öffnen. Das PDF entsteht **ausschließlich im Browser** (jsPDF und AutoTable liegen unter `lib/`, MIT-Lizenz); es werden keine Daten gesendet. Es funktioniert auch offline. „Ø Tendenz“ ist in jedem Bericht als Orientierung, nicht als Zeugnisnote gekennzeichnet. Zeichen, die die PDF-Schrift nicht kann (z. B. Emoji), werden durch „?“ ersetzt und dir angezeigt.

## Updates

- Die App lädt beim Öffnen zuerst die neueste Version aus dem Netz und nutzt nur ohne Netz (oder bei sehr langsamem Netz) die gespeicherte Kopie. Nach einer Veröffentlichung auf GitHub Pages dauert es etwa 1–10 Minuten, bis die neue Version ausgeliefert wird.
- **Ziehen zum Aktualisieren:** Am Seitenanfang nach unten ziehen prüft sofort auf eine neue Version; gibt es eine, erscheint „Neu laden“.
- Kommt die App aus dem Hintergrund zurück, prüft sie im Hintergrund (höchstens alle 5 Minuten) und zeigt „Neue Version verfügbar“.
- Deine Daten bleiben bei Updates erhalten.
- Für Entwickler:innen: Bei jeder Änderung `app-version` in `index.html` erhöhen, damit die Versionsprüfung die neue Version erkennt.
