# Update-Daten

App 0.7.9 liest manifest.json vor Beginn einer neuen Partie. Die referenzierten JSON-Dateien sind unveränderliche Revisionen mit SHA-256. Bei einer Regeländerung neue Revisionsnummer und neue Datei veröffentlichen; Manifest zuletzt ändern. Alte Revisionen beibehalten. Keine Spielverläufe, keine Schlüssel, kein ausführbarer Code. Die App verwendet bei Fehlern den letzten validierten Stand oder ihre integrierten Regeln.
