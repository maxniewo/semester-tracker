# Semester Tracker

Behalte den Überblick, welche Vorlesungen und Übungen du verpasst hast, was du schon nachgeholt hast und wie weit du mit den Serien bist. Für die Prüfungsphase gibt es einen Lernplan zum Abhaken.

**Zur Seite: https://maxniewo.github.io/semester-tracker/**

## So funktioniert es

- **Vorlesungen:** Jede Semesterwoche zeigt deine Termine. Tippen wechselt zwischen besucht, verpasst und nachgeholt. Oben steht, was noch offen ist.
- **Serien:** Pro Kurs gibt es nummerierte Serien mit den Zuständen noch nicht gemacht, in Bearbeitung und erledigt. Pro Kurs stellst du ein, in welcher Woche Serie 1 kam. Serien können jede Woche oder alle 2 Wochen kommen.
- **Lernphase:** Dein Plan für die Prüfungsphase. Oben steht, was heute dran ist, darunter der Rückstand, der Stand über alle Tage und pro Fach der Countdown bis zur Prüfung.
- **Einrichten:** Semesterstart und Anzahl Wochen festlegen, Kurse mit ihren Terminen anlegen, Kurse abwählen, die du nicht belegst.

## Presets

Ein Preset ist ein fertiges Setup aus Semesterdaten und Kursen, zum Beispiel "Maschinenbau · 3. Semester".

- **Übernehmen:** Unter Einrichten → Presets ein Preset aus der Galerie wählen.
- **Teilen:** Unter "Mein Setup teilen" einen Link kopieren und verschicken. Der Link enthält das ganze Preset, es wird nirgends hochgeladen.
- **Veröffentlichen:** "In Galerie veröffentlichen" öffnet hier ein ausgefülltes Issue. Nach dem Absenden erscheint das Preset in der Galerie.

Die Galerie liest alle offenen Issues dieses Repos, die einen Preset-Link enthalten. Ein Issue schliessen entfernt das Preset aus der Galerie. Issues mit dem Label `geprüft` bekommen in der Galerie einen Stempel.

Als Betreiber musst du dafür nicht auf GitHub: Unter Einrichten → Presets → "Galerie verwalten" meldest du dich mit einem Token mit dem Recht `public_repo` an. Danach haben die Community-Karten Knöpfe zum Entfernen und zum Prüfen. Wer ein Preset veröffentlicht hat, kann sein eigenes auf demselben Weg entfernen.

Die festen Presets oben in der Galerie stehen in der Datei `presets.json`. Als Betreiber bearbeitest du sie direkt auf der Seite: Auf der Karte "Bearbeiten" wählen, das Preset mit den normalen Werkzeugen unter Einrichten und Serien ändern und speichern. Die Seite schreibt die Datei dann ins Repo.

Sortiert wird nach Likes, also nach der Anzahl 👍-Reaktionen auf dem Issue. Die Galerie zeigt zuerst sechs Presets, der Rest kommt über "Mehr anzeigen" oder die Suche.

## Lernphase

Im Reiter Lernphase trägst du Prüfungen und Lernblöcke ein oder importierst einen fertigen Plan als CSV-Datei.

- **Lernblöcke** haben ein Datum, ein Fach, geplante Stunden und eine Aufgabe. Das Kästchen hakt einen Block ab. Blöcke aus vergangenen Tagen, die noch offen sind, landen im Rückstand. Dort holst du sie nach oder streichst sie bewusst, dann zählen sie nicht mehr.
- **Prüfungen** geben pro Fach den Countdown. **Termine und freie Tage** stehen im Plan, zählen aber nicht zum Fortschritt.
- **Optionale Blöcke** zählen erst, wenn du sie abhakst.
- **Material:** Links öffnen sich direkt. Dateien auf deinem Gerät kann eine Webseite nicht öffnen, ein Tipp kopiert deshalb den Pfad. Liegen deine Unterlagen in einem privaten Repo, gehen sie mit einem Tipp auf (siehe unten). Pro Fach kannst du Links hinterlegen, zum Beispiel zur Kursseite.
- **Stand:** Der Balken zeigt die erledigten Stunden, der Strich das Soll bis heute. Jedes Kästchen im Massband ist ein Tag.

### CSV-Datei

Eine Zeile pro Eintrag, in der ersten Zeile stehen die Spaltennamen. Als Trennzeichen geht Komma oder Strichpunkt. Pflicht ist nur `datum`. Eine Vorlage gibt es im Reiter unter Plan verwalten.

| Spalte | Inhalt |
|---|---|
| `datum` | Tag des Eintrags, als `2027-01-12` oder `12.01.2027` |
| `von`, `bis` | Uhrzeit wie `08:00` |
| `fach` | Name des Fachs |
| `art` | zum Beispiel Thema, Serie, Altklausur. `Prüfung` macht die Zeile zum Prüfungstermin |
| `aufgabe` | was genau zu tun ist |
| `quellen` | Dateien oder Links, getrennt mit ` \| `. Links beginnen mit `https://`, ein Titel davor wird zur Beschriftung |
| `stunden` | geplante Stunden. Ohne Angabe zählt die Zeit zwischen `von` und `bis`. 0 Stunden bedeutet Termin oder frei |
| `optional` | `ja` für Blöcke, die wegfallen dürfen |
| `id` | eigene Kennung pro Zeile. Damit bleiben die Haken erhalten, wenn du den Plan später geändert neu importierst |
| `erledigt` | `ja` setzt beim Import den Haken |

Exportieren schreibt dasselbe Format. So lässt sich ein Plan in einer Tabelle ändern und wieder importieren oder weitergeben.

### Unterlagen aus einem privaten Repo

Skripte, Serien und alte Prüfungen gehören nicht in ein öffentliches Repo. Wer sie trotzdem auf jedem Gerät mit einem Tipp öffnen will, legt sie in ein eigenes **privates** GitHub-Repo und verbindet es im Reiter Lernphase unter Plan verwalten.

1. Ein privates Repo anlegen.
2. Zugang geben. Am einfachsten über den Sync: Hat dein Sync-Token (classic) zusätzlich das Recht `repo`, braucht es nichts weiter, die Seite nutzt ihn auf jedem verbundenen Gerät. Das Recht ergänzt man auf GitHub unter Settings → Developer settings → Tokens (classic) beim bestehenden Token mit „Update token“. „Regenerate token“ würde den alten Token ungültig machen, dann müsste der neue überall unter Sync & Daten eingetragen werden. Wer den Sync-Token nicht erweitern will, erstellt stattdessen einen eigenen Token nur für dieses Repo (fine-grained, „Only select repositories“, Recht „Contents“: „Read and write“ zum Hochladen über die Seite, sonst „Read-only“) und trägt ihn unter „Eigenen Token verwenden“ ein. Der Link dazu steht auf der Seite.
3. Das Repo unter Plan verwalten eintragen. Der Name wird mit den Einträgen synchronisiert, ein eigener Token bleibt im Browser des jeweiligen Geräts.
4. Die Dateien ins Repo bringen. Am Rechner „Unterlagen hochladen“ wählen und den Ordner angeben, auf den sich die Pfade in der Spalte `quellen` beziehen. Die Seite lädt nur hoch, was der Plan nennt, dazu den Ordner `Tagesblaetter` und die Dateien, auf die ein Blatt verweist oder die in `Tagesblaetter/_dateien.txt` stehen. Was schon unverändert im Repo liegt, wird übersprungen. Versteckte Dateien bleiben draussen. Man kann die Dateien auch selbst ins Repo legen oder mit einem eigenen Skript abgleichen, solange die Pfade stimmen.

Klappt der Zugang nicht, sagt die Seite, woran es liegt: ein abgelehnter Token, ein fehlendes Recht `repo` beim Sync-Token oder ein falscher Name. Lehnt GitHub einen eingefügten Token ab und der Sync-Token funktioniert, nimmt die Seite von selbst den Sync-Token.

Danach öffnen sich PDFs aus dem Plan in einem neuen Tab, auch mit Seitenangabe wie `Skript.pdf#page=12`. Texte, Bilder und Ordner zeigt die Seite selbst an. Einmal geöffnete Dateien merkt sich der Browser, „Eigenen Token entfernen“ löscht sie wieder.

**Plan aus dem Repo:** Liegt im Hauptordner des Repos eine `Lernplan.csv`, lädt die Seite den Plan von dort, auf jedem Gerät und ohne Import. Eine neue Version der Datei ersetzt die Einträge von selbst, Haken bleiben bei gleicher `id`. Der Name des Repos wird mit den Einträgen synchronisiert (`ur`), er gilt also auch auf Geräten, die noch keinen Plan haben.

**Tagesblätter:** Liegt im Repo ein Ordner `Tagesblaetter` und beginnt ein Dateiname darin mit der `id` eines Eintrags (zum Beispiel `2027-01-12-VM_Analysis.html`), bekommt der Eintrag den Knopf „Tagesblatt“. HTML-Blätter laufen in einem abgeschotteten Rahmen (`sandbox`), sie kommen also weder an deine Einträge noch an deine Token. Verweise im Blatt auf andere Dateien im Repo (`../Analysis 3/Serien/Serie_5.pdf`) funktionieren.

Was du im Blatt abhakst, ankreuzt oder einträgst, bleibt erhalten:

- **Speichern:** Das Blatt bekommt von der Seite einen eigenen Speicher anstelle von `localStorage`. Jede Änderung (Häkchen, Antworten in der Abfrage) landet sofort in deinen Einträgen, unter `tb:<Dateiname>`. Das Blatt sieht dabei nur seinen eigenen Stand. Blätter brauchen dafür nichts Besonderes, es reicht, wenn sie wie bisher `localStorage` benutzen.
- **Sync:** Der Stand geht mit dem normalen Sync auf alle Geräte. Beim Schliessen des Blatts und wenn die Seite in den Hintergrund geht, gleicht die Seite sofort ab. Wird der Tab geschlossen, bevor der Abgleich durch ist, schickt sie die letzten Änderungen als kleinen Nachtrag (`semester-tracker-nachtrag.json` im selben Gist). Der nächste Sync übernimmt ihn und löscht ihn wieder. Vor dem Öffnen eines Blatts gleicht die Seite kurz ab, damit Häkchen von einem anderen Gerät schon drin sind.
- **Ablauf und Aufgaben hängen zusammen:** Hakst du im Ablauf „Aufgabe 3“ ab, ist auch Aufgabe 3 weiter unten abgehakt, und umgekehrt. Gehören zu einer Zeile mehrere Kästchen („Aufgabe 3 bis 5“, „Aufgabe 6 und 7“, „Wiederholung …“, „Schnelltest …“, „Abfrage …“), ist die Zeile abgehakt, sobald alle abgehakt sind. Die Seite erkennt das am Anfang der Zeile: `Aufgabe N` sucht die Aufgabe mit diesem Titel, `Aufgabe 4.4` die Aufgabe, in deren Titel „Aufgabe 4.4“ steht, `Wiederholung`, `Schnelltest` und `Abfrage` die Kästchen in den Abschnitten `wdh`, `clicker` und `abfrage`. Ein Blatt kann es auch selbst festlegen, mit `data-link="a3 a4"` am Kästchen oder an der Zeile (Werte aus `data-k` oder die id eines Abschnitts). Ältere Stände gleicht die Seite beim Öffnen an: Was an einer der beiden Stellen abgehakt war, gilt als erledigt.
- **Fortschritt:** Die Seite zählt die Kästchen im Abschnitt `id="ablauf"` (ohne diesen Abschnitt alle Kästchen). Im Plan steht dann „Blatt 3/5“, im Kopf des Blatts „3/5 abgehakt“. Sind alle abgehakt, wird der Eintrag im Plan erledigt. Rückgängig geht direkt im Hinweis.
- **Fehlerliste:** Hat ein Blatt einen Abschnitt `id="fehler"`, hängt die Seite dort ein Textfeld an. Was du hineinschreibst, wird wie die Häkchen gespeichert und steht im Plan beim Eintrag, auch ohne das Blatt zu öffnen.
- **Weiterlesen:** Ein Blatt geht wieder dort auf, wo du zuletzt warst (nur auf demselben Gerät).

Öffnest du ein Blatt direkt als Datei ausserhalb des Trackers, merkt es sich die Häkchen nur in diesem Browser.

Ohne Repo ändert sich nichts, und in diesem öffentlichen Repo liegt keine dieser Dateien.

## Daten und Privatsphäre

- Es gibt keinen Server und kein Konto. Deine Einträge liegen im Browser (localStorage).
- Optional kannst du sie über einen GitHub-Token mit dem Recht `gist` in einem privaten Gist auf deinem eigenen Konto speichern. So bleiben mehrere Geräte synchron.
- Geteilte Presets enthalten nur Semesterdaten und Kurse, keine Einträge und keinen Lernplan.
- Der Lernplan gehört zu deinen Einträgen. Er wird nur über deinen eigenen Sync oder als Datei weitergegeben, die du selbst exportierst.
- Unterlagen aus einem privaten Repo holt dein Browser direkt bei GitHub, mit deinem Sync-Token oder einem eigenen Token. Beide liegen nur im Browser, sie stehen weder im Sync noch im Backup.

## Selbst hosten

Die ganze Seite ist die Datei `index.html`. Repo forken, GitHub Pages einschalten, fertig. Galerie und Veröffentlichen zeigen dann automatisch auf den Fork.
