# Trainings-App auf GitHub Pages veröffentlichen

## Vorbereitung
- Du benötigst einmalig ein GitHub-Konto für die Veröffentlichung. Die App selbst verlangt **keine Anmeldung**.
- Im ZIP liegen `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg` und `.nojekyll`.
- **Nur diese Dateien** in das Repository hochladen, keine Trainings-Backups, Körperdaten oder privaten Fotos.

## Veröffentlichung ohne zusätzliche Software
1. Öffne https://github.com/new und melde dich an.
2. Repository-Name: `trainings-app` (oder ein anderer freier Name). Wähle **Public** und **Create repository**.
3. Öffne das Repository und wähle **Add file > Upload files**. Lade die fünf Dateien aus dem ZIP einzeln in das Stammverzeichnis hoch. Wähle **Commit changes**.
4. Öffne **Settings > Pages**. Unter **Build and deployment** wähle **Deploy from a branch**.
5. Wähle **Branch: main**, Ordner **/(root)**, danach **Save**.
6. Die Adresse wird typischerweise `https://DEIN-GITHUB-NAME.github.io/trainings-app/` lauten. Warte auf die Bereitstellung und öffne den tatsächlichen Link aus **Settings > Pages**.
7. Auf dem iPhone in **Safari** öffnen. **Teilen > Zum Home-Bildschirm > Als Web-App öffnen > Hinzufügen**.
8. Öffne die App über das neue Symbol. Nach dem ersten Laden sollte die Oberfläche dank Service Worker auch offline starten. Teste das einmal im Flugmodus.

## Daten und Sicherheit
- Trainingsdaten bleiben im lokalen iPhone-Web-App-Speicher (IndexedDB, alternativ LocalStorage). Die Daten werden **nicht** an GitHub gesendet.
- GitHub Pages selbst ist öffentlich; der Quellcode und die eingebauten Referenz-/Testgewichte sind öffentlich sichtbar. Veröffentliche keine persönlichen Trainingsprotokolle.
- **Browser-/App-Speicher ist kein garantiert dauerhaftes Backup.** Nach jedem Training **JSON sichern** und die Datei unter **Dateien > Auf meinem iPhone** ablegen. Teste gelegentlich den Import.
- Die Daten einer bereits lokal geöffneten HTML-Datei werden **nicht automatisch** in die GitHub-Pages-App übernommen. Falls vorhanden: aus der alten App JSON exportieren und in der installierten App importieren.
- Ändere nach dem Start möglichst nicht den Repository-Namen oder die Domain, sonst kann ein anderer Speicherbereich entstehen.

## Gewichtssteigerung
- Wenn alle Sätze mit oberer Ziel-Wiederholungszahl und 1–3 RIR abgeschlossen sind, zeigt die App einen vorsichtigen Steigerungsvorschlag.
- Bei zu wenig Wiederholungen oder 0 RIR empfiehlt sie, Gewicht zu halten oder zu reduzieren.
- Die Stufen (2,5 kg Grundübungen, 1 kg Isolation) sind Richtwerte; bei Kurzhanteln gelten Gewichte pro Hantel, sofern so erfasst.

## Hinweise
- Keine Installation zusätzlicher Programme nötig. Nur Browser und GitHub-Konto für das einmalige Hochladen.
- Die App wurde als statische Website vorbereitet, aber noch **nicht** auf GitHub veröffentlicht oder auf deinem iPhone getestet.
