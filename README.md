# Meine ToDo-Liste – eigenständige Version

Die App ist eine HTML-Datei, die im Browser läuft – online und offline. Die Daten liegen auf jedem Gerät im Browser. Abgeglichen werden sie über **eine verschlüsselte Datei in einem privaten GitHub-Repository**.

* **Verschlüsselung:** AES-256-GCM. Der Schlüssel wird mit PBKDF2-SHA-256 (600.000 Runden) aus deinem Sync-Passwort abgeleitet.
* **Was verschlüsselt wird:** alles – Mandanten, Aufgaben und der persönliche Bereich, also 10 Regeln, Lektionen, Ziele, Gewohnheiten, Tagebuch und PIN.
* **Ohne Sync-Passwort** ist die Datei nicht lesbar, auch nicht für dich. **Das Passwort nicht verlieren.**

## Schritt für Schritt

### 1. Daten-Repository anlegen (privat)

1. Gehe auf github.com und wähle oben rechts **+ → New repository**.
2. Fülle das Formular so aus:
   * Name: `todo-daten`
   * **Private** anklicken
   * **Add a README file** anhaken, damit der Branch `main` entsteht
3. Klicke auf **Create repository**.

### 2. App-Repository anlegen und hochladen

1. Lege mit **+ → New repository** ein zweites Repository an:
   * Name: `todo-app`
   * **Public** – das kostenlose GitHub Pages braucht das. Es enthält nur Programmcode, keine Daten.
   * Ebenfalls *Add a README file* anhaken.
2. Im Repository auf **Add file → Upload files** klicken.
3. Alle Dateien aus diesem Ordner hineinziehen: `index.html`, `sw.js`, `manifest.json`, die drei `icon-*.png` und diese README.
4. Auf **Commit changes** klicken.
5. Unter **Settings → Pages** einstellen:
   * Source: **Deploy from a branch**
   * Branch: **main**, Ordner **/(root)**
   * **Save**
6. Nach 1–2 Minuten zeigt die Seite oben die Adresse an: `https://<dein-name>.github.io/todo-app/`

### 3. Zugriffstoken erstellen

1. Profilbild → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. Die Felder so ausfüllen:
   * Token name: `todo-app`
   * Expiration: z. B. 1 Jahr
   * Repository access: **Only select repositories** → `todo-daten`
   * Permissions → Repository permissions → **Contents: Read and write**
   * Sonst nichts ändern.
3. Auf **Generate token** klicken und den Token (`github_pat_…`) kopieren. GitHub zeigt ihn nur einmal.

### 4. App öffnen und verbinden (erstes Gerät)

1. Rufe die Pages-Adresse auf. Der Dialog **Sync & Daten** öffnet sich von selbst.
2. Trag ein:
   * Besitzer: dein GitHub-Name
   * Repository: `todo-daten`
   * Branch: `main`
   * Datei: `todo-daten.enc.json` (vorbelegt)
   * Token
   * **Sync-Passwort**: mindestens 10 Zeichen, auf allen Geräten gleich
3. Klicke auf **Verbinden & synchronisieren**. Im Repository `todo-daten` erscheint dann die Datei `todo-daten.enc.json` mit unlesbarem Inhalt.

### 5. Bestehende Daten übernehmen

1. Im selben Dialog **Import aus Datei …** wählen und die Importdatei `ToDo-Import-….json` auswählen.
2. **Ja, alles ersetzen** bestätigen. Wenige Sekunden später ist alles verschlüsselt im Repository.
3. **Die Importdatei danach löschen.** Sie ist unverschlüsselt. Den Papierkorb auch leeren.
4. Wichtig: Ab jetzt nur noch in der neuen App arbeiten. Spätere Änderungen im claude.ai-Artefakt kommen hier nicht an.

### 6. Weitere Geräte

* Auf jedem weiteren Gerät die Pages-Adresse öffnen und Schritt 4 wiederholen. Danach erscheinen die Daten von selbst.
* **Handy:** Im Browser-Menü **Zum Home-Bildschirm** wählen. Dann startet die App wie eine normale App, auch offline.

## Die PIN der Seite „Persönlich“

* Die PIN steht **nicht im Quellcode**. Gespeichert ist nur ein Prüfwert (Hash) im Datensatz `einstellungen/pin`.
* Dieser Datensatz liegt mit allem anderen in der **verschlüsselten** Datei auf GitHub.
* Die PIN ist eine Sichtsperre gegen neugierige Blicke auf dein Gerät, keine Verschlüsselung. Der eigentliche Schutz ist das Sync-Passwort.
* Auf einem eingerichteten Gerät liegen die Daten im Browser unverschlüsselt, damit die App offline läuft. Dort liegen auch Token und Sync-Passwort. Nutze die App deshalb nur auf eigenen, gesperrten Geräten.
* Mit **Gerät abmelden** wird auf einem Gerät alles gelöscht.

## Wann synchronisiert wird

* ein paar Sekunden nach jeder Änderung
* jede Minute, solange die App offen ist
* beim Zurückkehren in die App
* sobald wieder Netz da ist

Der Knopf oben rechts zeigt den Stand:

* **Grün:** synchronisiert
* **Gelb:** offline oder nur lokal
* **Rot:** ein Problem; ein Tipp darauf zeigt die Ursache

## Gut zu wissen

* **Passwort ändern:** geht im Dialog. Auf den anderen Geräten wird der Knopf danach rot. Dort einfach das neue Passwort eintragen.
* **Commits:** Jede Synchronisierung ist ein Commit im privaten Repository. Alte Stände bleiben dort verschlüsselt erhalten.
* **Updates der App:** neue `index.html` im App-Repository hochladen (Add file → Upload files). Die Daten bleiben unberührt.
* **Was hier fehlt:** Aufgaben per Chat oder Sprache an Claude und der „Impuls“-Coach gibt es nur in der claude.ai-Version.
