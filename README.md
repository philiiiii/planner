# Lebensplaner · 8 Schritte

Ein Routinen-System nach dem Video [„8 steps to unf\*\*\* your life"](https://www.youtube.com/watch?v=FkQ4iWloT_s) (Better Ideas), umgesetzt als Planer zum Abhaken.

**Öffnen:** `index.html` per Doppelklick in **Chrome oder Edge** öffnen.

**Deine Daten** liegen in einer eigenen Datei außerhalb dieses Repos. Beim ersten Start auf *Neue Datei anlegen* klicken und z. B. `Dokumente\Lebensplaner\lebensplaner-daten.json` wählen. Danach schreibt der Planer jede Änderung sofort dorthin. Nach einem Browser-Neustart fragt er beim ersten Klick einmal nach der Erlaubnis (am besten *Bei jedem Besuch zulassen* wählen). Liegt die Datei in OneDrive, ist sie auf allen Geräten verfügbar. Die `.gitignore` verhindert, dass versehentlich Daten (`*.json`) ins Repo gelangen. In Firefox und Safari gibt es diese Funktion nicht; dort bleiben die Daten im Browser, und du sicherst sie mit *Einrichten → Backup exportieren*.

## Bedienung (Kalender im Outlook-Stil)

- **Ansichten:** Tag, Arbeitswoche, Woche, Monat. Links ein Mini-Kalender und Kategorien zum Ein- und Ausblenden, rechts „Mein Tag" mit Top 3 und Tages-Checkliste.
- **Termin anlegen:** im Raster mit der Maus aufziehen, auf „Neuer Termin" klicken oder `N` drücken. Ein Klick auf die Ganztägig-Zeile legt einen ganztägigen Termin an.
- **Verschieben und Verlängern:** Termine ziehen, an der Unterkante verlängern.
- **Serien:** täglich, wöchentlich an bestimmten Tagen, monatlich (Datum oder z. B. „1. Samstag"), vierteljährlich, jährlich, optional mit Enddatum. Beim Öffnen, Verschieben oder Verlängern eines Serientermins fragt der Planer: *Nur diesen Termin* oder *Die ganze Serie*. So verschiebst du z. B. die Abendroutine nur heute auf 22:00 oder dauerhaft.
- **Haushalt (wieder fällig X Tage nach Erledigung):** unter *Routinen → Haushalt* Aufgaben anlegen oder Vorschläge übernehmen (Staubsaugen, Bad, Bettwäsche …). Jede Aufgabe steht an ihrem Fälligkeitstag im Kalender. Wenn du sie abhakst (Kreis am Termin, „Mein Tag" oder die Haushalt-Liste), erscheint sie X Tage später wieder. Was nicht erledigt wird, wandert jeden Tag automatisch auf den nächsten Tag weiter und ist rot markiert („seit 3 Tagen verschoben"), bis du es abhakst. Im Termin-Dialog gibt es dafür die Wiederholung „X Tage nach Erledigung". Dort kannst du auch ein früheres Erledigt-Datum angeben oder das letzte Abhaken zurücknehmen.
- **Checklisten am Termin:** Routine-Termine sind mit einer Checkliste verknüpft. Du hakst sie direkt im Termin ab, der Fortschritt steht am Termin (z. B. 3/5).
- **Tastatur:** `N` neuer Termin, `T` heute, ←/→ blättern.

## Finanzen (Schritt 5)

Der Bereich *Finanzen* bleibt wie alles andere lokal in deiner Datendatei.

- **Erfassen:** *＋ Ausgabe* / *＋ Einnahme* (auch in „Mein Tag"): Betrag, wofür, Kategorie, Datum. Eine bekannte Beschreibung schlägt die zuletzt benutzte Kategorie vor.
- **Hinterfragen:** Nach jeder Ausgabe fragt der Planer: *War sie nötig?* (ja / teilweise / nein, eher Impuls), *Gab es eine Alternative?* (günstiger, gebraucht/leihen, ganz verzichten, mit geschätzter Ersparnis) und optional den *Auslöser* (Langeweile, Stress, Angebot …). Dazu gibt es einen passenden Denkanstoß je Kategorie. *Später hinterfragen* geht auch; Offenes sammelt sich unter „Hinterfragt".
- **Monatsübersicht:** Einnahmen, Ausgaben, Gespart (Sparquote), Übrig; nicht nötige Ausgaben, Sparpotenzial (aufs Jahr gerechnet) und häufigster Auslöser; Ausgaben je Kategorie mit optionalem Budget (Warnung ab 85 %, Hinweis bei Überschreitung); Verlauf der letzten 6 Monate; alle Buchungen mit Filtern.
- **Fixkosten & Daueraufträge** (Miete, Gehalt, Abos …) werden jeden Monat automatisch gebucht. Statt jede Buchung einzeln zu hinterfragen, fragt der Planer alle 6 Monate: *Brauchst du das noch?* Gekündigtes lässt sich pausieren.

## Die 8 Schritte

| # | Schritt | Kernidee |
|---|---------|----------|
| 1 | Pflege dich | Hygiene als Ritual: Du signalisierst dir selbst, dass du es wert bist. |
| 2 | Ordne dein Reich | Dein Raum spiegelt deinen Kopf. Keine halben Sachen. |
| 3 | Geh raus | Licht, Bewegung, Menschen. Werde selbst zum Initiator. |
| 4 | Schwitz | Tägliche Bewegung bringt Energie, Laune und Klarheit. |
| 5 | Finanzen im Blick | Kontostand täglich prüfen, Abos und unbewusste Ausgaben aufdecken. |
| 6 | Haken entfernen | Benachrichtigungen, Feeds, Abhängigkeiten kappen. |
| 7 | Strategie | Was will ich? Woran scheitere ich? Wie gehe ich vor? |
| 8 | Ausführen | Das Denken ist erledigt: tun, ohne neu zu verhandeln. |

## Rhythmus

| Ebene | Wann | Dauer | Kern |
|-------|------|-------|------|
| **Täglich** | Morgen / Tag / Abend | ~45 + 20 Min. | Pflege, Licht, Kontostand, Training, Kontakt, 10-Min.-Reset, Top 3 für morgen |
| **Wöchentlich** | Sonntag 18:00 | 45 Min. | Ein Bereich gründlich putzen, etwas initiieren, Ausgaben und Bildschirmzeit prüfen, Woche planen |
| **Monatlich** | 1. Samstag | 90 Min. | Abos kündigen, Budget, digital aufräumen, eine Kategorie ausmisten, Fortschritt messen |
| **Quartal** (mittelfristig) | 1. Sa. im Jan/Apr/Jul/Okt | 2,5 Std. | 90-Tage-Ziele, Strategie überarbeiten, Vermögen, Abhängigkeits-Check |
| **Jährlich** | 28. Dezember | 3 Std. | Jahresrückblick, 5-Jahres-Vision, Jahresziele und Motto, Verträge, großes Ausmisten |
| **Langfristig** | Seite *Strategie* | – | Identität (10+ Jahre), 5-Jahres-Vision je Lebensbereich, Scheitermuster, Wenn-dann-Regeln |

Die Langfrist-Ebene ist nach sechs Lebensbereichen gegliedert: Körper, Zuhause, Beziehungen, Finanzen, Fokus und Arbeit/Sinn. Für jeden gibt es eine Spalte „5 Jahre → dieses Jahr → nächste 90 Tage". So hängt jedes Quartalsziel an einer Vision.

## Einrichten in 4 Schritten

1. **Strategie ausfüllen** (ca. 60 Min.): Identität, Was will ich?, Lebensbereiche, Scheitermuster, Wenn-dann-Regeln.
2. **Jahr und Quartal**: Jahresziele für 2027 und die ersten 90-Tage-Ziele eintragen.
3. **Kalender**: Die vorbereiteten Routine-Termine (Morgenroutine, Fokusblock, Training, Abend-Reset, Reviews) per Klick auf deine Zeiten und Tage anpassen. Optional unter *Einrichten* als `.ics` nach Outlook exportieren.
4. **Checklisten anpassen**: Unter *Routinen* mit *Bearbeiten* Punkte ändern, löschen oder hinzufügen.

Danach gilt Schritt 8: abends die Top 3 festlegen, morgens nur noch ausführen.
