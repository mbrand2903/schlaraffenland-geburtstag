# Die Zuckerkrone – Schlaraffenland-Mission

Eine interaktive Geburtstagsmission im Candy-Schlaraffenland-Stil für 6 bis 9 Kinder. Die Gruppe reist mit fee Mirabelle durch den Lollywald, löst Aufgaben, trifft Entscheidungen und gewinnt am Ende eine von drei Kronen.

## Spielen

1. Die Datei `spiel/index.html` im Browser öffnen (Tablet, Laptop oder Desktop).
2. Die Namen eingeben: das Geburtstagskind zuerst, dann die Gäste, mit Komma getrennt.
3. Gemeinsam spielen. Die Gruppe entscheidet, die Kinder wechseln sich bei den Eingaben ab.

Das Spiel ist eine einzelne Datei. Es läuft offline, braucht keine Installation und speichert keine Namen oder Daten.

## Ablauf

| Etappe | Aufgabe | Entscheidung |
|---|---|---|
| Prolog | Die Fee bittet um Hilfe | |
| Lollywald | Schokofluss oder Keksbrücke | Ja, ein Weg |
| Regenbogen-Brücke | Bonbons in Regenbogenreihenfolge antippen | |
| Zuckerkarten | Vier verdeckte Karten, eine ziehen | Gut oder schlecht, Schicksal der Gruppe |
| Zuckergnom | Drei Geschenke | Ja, ein Geschenk |
| Zuckerwald | Drei Zuckerperlen suchen | |
| Rätsel | Antwort: Honig | |
| Schatztruhe | Feenstaub oder Mut | Ja, eine Methode |
| Zuckerschloss | Zahlencode (4 + 5) × 2 | |
| Finale | Krone und Gewinn | |

Die Krone hängt von den gesammelten Punkten und dem Feenstaub ab: Gold, Silber oder Bronze.

## Vor dem Fest anpassen

Die Gewinne stehen als Platzhalter in `spiel/index.html`, im Block `PREISE` ganz oben im Skript:

```js
const PREISE = {
  gold:   '[PREIS EINTRAGEN: Goodie-Bag Gold]',
  silber: '[PREIS EINTRAGEN: Goodie-Bag Silber]',
  bronze: '[PREIS EINTRAGEN: Goodie-Bag Bronze]'
};
```

Die Platzhalter ersetzen, bevor das Spiel auf das Tablet kommt. Echte Gewinnangaben sollten nicht in einem öffentlichen Repo stehen, wenn du das nicht möchtest.

## Dateien

- `spiel/index.html`: das komplette Spiel (HTML, CSS, JavaScript)
- `briefing.md`: Idee, Annahmen und offene Punkte

## Status

Getestet: Ein kompletter Durchlauf aller Pfade inklusive Rücksprung ist ohne JavaScript-Fehler gelaufen. Die Ansicht wurde am Desktop geprüft. Auf einem Tablet ist das Layout noch nicht geprüft.

Offen: eigene Figuren oder Illustrationen (aktuell nur einfache Vektorgrafiken und Animationen), ein Rätselblatt zum Ausdrucken für die Schatzsuche und ein Vorspann.
