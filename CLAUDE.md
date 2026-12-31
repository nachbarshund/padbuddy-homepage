# PadBuddy Homepage

Landingpage mit Online-Rechner. Reines HTML ohne Build, Texte auf Deutsch, Anrede „Du“. Design wie die App (Repo `padbuddy-ios`): Schwarz, Weiß, Akzent `#d2ff3c`, Rot `#ff6961` nur fürs Anhalten.

- Änderungen gehen direkt nach `main`, Vercel veröffentlicht jeden Push. Adresse der Seite ist https://www.padbuddy.de (DNS bei netcup), `padbuddy.de` leitet dorthin weiter. Ausgelieferte Versionen der App verlinken noch https://padbuddy-homepage.vercel.app, diese Adresse muss erreichbar bleiben.
- Adressen ohne Endung (`/hilfe`, `/datenschutz`, `/impressum`, Wunsch von Christopher), das macht `cleanUrls` in `vercel.json`. Neue Links ohne `.html` setzen. Die alten Adressen mit `.html` leitet Vercel weiter, ausgelieferte Versionen der App nutzen sie.
- Die Formel im Rechner gleicht `Shared/WalkMath.swift` in `padbuddy-ios`. Änderungen an beiden Stellen gleich halten.
- Den Namen „Laufband Schritte“, den Aufbau der übergebenen Daten und den Speicherschlüssel `lb` nicht ändern, sonst laufen eingerichtete Kurzbefehle und gespeicherte Eingaben ins Leere.
- Nichts von anderen Servern laden, die Schriften liegen in `fonts/`. Kommt etwas dazu (zum Beispiel Reichweitenmessung), erst `datenschutz.html` anpassen.
- Die Seite sagt, dass die App im Test und nicht im App Store ist. Erst ändern, wenn das nicht mehr stimmt. Keine erfundenen Bewertungen oder Nutzerzahlen.
- `hilfe.html` ist die Hilfe- und Support-Seite der App, die App verlinkt sie. Ändert sich etwas an Laufband, Health oder Watch, dort mit anpassen. Kontakt für App, Hilfe, Datenschutz und Impressum ist info@padbuddy.de (Wunsch von Christopher).
- Das Repository ist öffentlich: keine persönlichen Daten hinein, außer den Pflichtangaben in `impressum.html` und `datenschutz.html` und der Kontaktadresse in `hilfe.html`. Ändern sie sich, alle Seiten anpassen.
