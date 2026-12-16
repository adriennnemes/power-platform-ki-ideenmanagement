# KI-gestütztes Ideenmanagement mit Microsoft Power Platform

Lernprojekt zur Automatisierung eines internen Ideen- und Use-Case-Prozesses mit **Microsoft Forms, Power Automate, AI Builder, SharePoint (Microsoft Lists), Approvals und Power Apps**.

Mitarbeitende reichen Digitalisierungs- und Automatisierungsideen über ein Formular ein. Ein KI-Schritt schlägt Titel, Kategorie, Zusammenfassung und Begründung vor, der Flow leitet die Idee nach festen Regeln weiter, und **jede Entscheidung trifft ein Mensch**. Eine schreibgeschützte Power App bietet die Übersicht.

> **Kontext:** Lernprojekt im Microsoft-365-Umfeld meiner Hochschule (FH Wiener Neustadt), aufgebaut und getestet mit Testdaten. Kein produktiver Einsatz.

![Power App – Ideenübersicht](screenshots/06-power-app-ideenuebersicht.png)

---

## Ausgangsproblem

In vielen Unternehmen landen Verbesserungsideen verstreut in E-Mails, Meetings oder Excel-Listen. Es fehlt eine einheitliche Erfassung, eine erste Einordnung und eine nachvollziehbare Entscheidung. Das Projekt zeigt, wie ein solcher Prozess mit Standardwerkzeugen aus Microsoft 365 strukturiert werden kann – mit KI als **Vorschlag**, nicht als Entscheider.

## Architektur

```
Microsoft Forms ──► Power Automate Flow „Ideenmanagement"
                     │
                     ├─ 1. Idee sofort in SharePoint-Liste speichern (Status „Neu")
                     ├─ 2. Try: AI-Builder-Prompt (JSON-Ausgabe) → Validierung
                     ├─ 3. Catch: Fehler im KI-Schritt → „Manuelle Prüfung"
                     ├─ 4. Weiterleitung nach Regeln
                     │      ├─ ≤ 2 Std./Woche → Backlog (ohne Genehmigung)
                     │      └─ sonst → Genehmigung (Approvals)
                     └─ 5. Entscheidung, Entscheider:in und Zeitpunkt zurück in die Liste
                                    │
                     Power App „Ideenübersicht" (nur lesend)
```

| KI-Bewertung (Try-Bereich mit Validierung) | Fehlerbehandlung (Catch) und Weiterleitung |
|---|---|
| <img src="screenshots/05a-flow-ki-bewertung.png" width="420" alt="Flow – KI-Bewertung"> | <img src="screenshots/05b-flow-fehlerbehandlung-weiterleitung.png" width="420" alt="Flow – Fehlerbehandlung und Weiterleitung"> |

## Komponenten

### 1. Microsoft Forms – Einreichung
Formular „KI- & Automatisierungs-Ideen einreichen" mit den Feldern Name, Abteilung (Vertrieb, Einkauf, HR, Finanzen, IT, Sonstiges), Beschreibung des Anliegens und geschätzter Zeitaufwand pro Woche (Stunden).

### 2. SharePoint-Liste (Microsoft Lists) „Digitalisierungsideen"
Zentrale Datenablage mit u. a. folgenden Spalten:

| Spalte | Typ | Inhalt |
|---|---|---|
| Titel | Text | KI-Vorschlag, sonst Platzhalter „Neue Idee – wird bewertet" |
| Beschreibung, Einreicher | Text | aus dem Formular |
| Abteilung | Auswahl | aus dem Formular |
| Stunden | Zahl | geschätzte Zeitersparnis pro Woche |
| KIKategorie | Auswahl | Prozessautomatisierung, Datenanalyse / Reporting, GenAI-Assistent, Kein geeigneter Use Case |
| KIZusammenfassung, KIBegruendung | Text | KI-Vorschlag |
| Status | Auswahl | Neu, In Genehmigung, Backlog, Manuelle Prüfung, Zur Detailprüfung freigegeben, Abgelehnt |
| Entscheidung, EntschiedenVon, EntschiedenAm | Text / Datum | aus der Genehmigung |
| Hinweis | Text | Systemhinweis (z. B. Grund für manuelle Prüfung) |

### 3. AI Builder – Prompt mit JSON-Ausgabe
Der Prompt „Use-Case-Klassifizierung JSON" erhält die Beschreibung und liefert strukturiert:

```json
{
  "titel": "…",
  "kategorie": "Prozessautomatisierung | Datenanalyse / Reporting | GenAI-Assistent | Kein geeigneter Use Case",
  "zusammenfassung": "…",
  "begruendung": "…"
}
```

Die Anweisung legt die erlaubten Kategorien exakt fest und stellt klar, dass die KI **keine Entscheidung über die Umsetzung** trifft.

### 4. Power Automate – Flow „Ideenmanagement"

**Gestaltungsprinzipien**
- **Erst speichern, dann KI:** Die Idee wird vor dem KI-Schritt in der Liste angelegt. Fällt die KI aus, geht keine Einreichung verloren.
- **Sicherer Standardwert:** Die Route ist zu Beginn auf „Manuelle Prüfung" gesetzt und wird nur bei gültigem KI-Ergebnis geändert.
- **Validierung der KI-Ausgabe:** Die Kategorie muss exakt einem erlaubten Wert entsprechen, der Titel darf nicht leer sein:
  ```
  contains(createArray('Prozessautomatisierung', 'Datenanalyse / Reporting',
           'GenAI-Assistent', 'Kein geeigneter Use Case'), <kategorie>)  = true
  empty(<titel>)                                                         = false
  ```
- **Try/Catch über Bereiche (Scopes):** Der Catch-Bereich läuft nur, wenn der Try-Bereich fehlschlägt oder ein Timeout auftritt („Ausführen nach").
- **Human in the Loop:** Genehmigen bedeutet „zur Detailprüfung freigeben", **nicht** „Umsetzung genehmigen". Dieser Hinweis steht auch in jeder Genehmigungsanfrage.

**Weiterleitungsregeln**

| Fall | Status | Genehmigung |
|---|---|---|
| Gültige KI-Ausgabe, geeigneter Use Case, > 2 Std./Woche | In Genehmigung | ja |
| Gültige KI-Ausgabe, geeigneter Use Case, ≤ 2 Std./Woche | Backlog | nein |
| KI: „Kein geeigneter Use Case" | Manuelle Prüfung | ja |
| Ungültige KI-Ausgabe | Manuelle Prüfung | ja |
| Fehler im KI-Schritt | Manuelle Prüfung | ja |

Nach der Entscheidung schreibt der Flow Ergebnis („Zur Detailprüfung freigegeben" oder „Abgelehnt"), Kommentar, Name der entscheidenden Person und Zeitpunkt in die Liste.

![Genehmigungsanfrage](screenshots/01-genehmigungsanfrage-email.png)

### 5. Power App „Ideenübersicht"
Aus der Liste generierte Canvas-App, bewusst **nur lesend**:
- Bearbeiten-, Löschen- und Neu-Schaltflächen ausgeblendet, Formular im Modus `FormMode.View` – Daten kommen ausschließlich über Forms und den Flow, Entscheidungen ausschließlich über die Genehmigung.
- Status in der Liste farblich hervorgehoben (`Switch` auf den Statuswert).
- Suche und Filter nach KI-Kategorie:
  ```
  Filter(Search([@Digitalisierungsideen]; SearchInput1.Text; Title);
         Dropdown1.Selected.Value = "Alle" || KIKategorie.Value = Dropdown1.Selected.Value)
  ```
- Leere Felder (z. B. Entscheidungsdatum bei Backlog-Ideen) werden ausgeblendet.

## Tests

| # | Szenario | Erwartet | Ergebnis |
|---|---|---|---|
| 1 | Finanzen, 5 Std., Controlling-Berichte | In Genehmigung → genehmigt | ✅ Zur Detailprüfung freigegeben, Entscheidung/Von/Am gespeichert |
| 2 | HR, 1 Std., Fristen-Erinnerungen | Backlog, keine Genehmigung | ✅ |
| 3 | Vertrieb, genau 2 Std. (Grenzwert) | Backlog | ✅ |
| 4 | Sonstiges, 4 Std., Wissensassistent | GenAI-Assistent → abgelehnt | ✅ Abgelehnt mit Kommentar |
| 5 | Einkauf, Büromöbel bestellen | Kein geeigneter Use Case → Manuelle Prüfung | ✅ |
| 6 | Simulierter Fehler im KI-Schritt | Catch → Manuelle Prüfung, Hinweis „KI-Schritt fehlgeschlagen" | ✅ |
| 7 | Simulierte ungültige KI-Ausgabe | Manuelle Prüfung, Hinweis „Ungültige KI-Ausgabe" | ✅ |
| 8 | Kontrolltest nach Rückbau der Testanpassungen | Normale KI-Bewertung → In Genehmigung | ✅ |

Test 6 wurde mit einem temporären Schritt simuliert, der absichtlich einen Fehler auslöst (`int('abc')`), Test 7 durch eine vorübergehend falsch gesetzte Validierungsbedingung. Beide Anpassungen wurden danach entfernt.

![Testergebnisse in der Liste](screenshots/04-liste-testergebnisse.png)

| Try-Bereich fehlgeschlagen, Catch erfolgreich | Fehlerdetail im Try-Bereich |
|---|---|
| ![Try-Catch](screenshots/02-fehlerbehandlung-try-catch.png) | ![Fehlerdetail](screenshots/03-fehlerdetail-try-block.png) |

## Erkenntnisse aus der Umsetzung

- **Zeitzonen:** SharePoint speichert Datum/Uhrzeit in UTC; die Anzeige hängt von den Regionaleinstellungen der Website ab. Diese mussten auf UTC+01:00 (Wien) umgestellt werden.
- **Datentypen:** Antworten aus Forms kommen als Text; für die Zahlenspalte war eine Umwandlung mit `int()` nötig.
- **Auswahlfelder:** Eine „Andere"-Option mit Freitext in Forms erzeugt Werte außerhalb der Auswahlspalte – sie wurde durch eine feste Option ersetzt.
- **Genehmigungen:** Das Ergebnis kommt sprachunabhängig als „Approve"/„Reject" zurück; Markdown in den Details braucht Leerzeilen für saubere Zeilenumbrüche.
- **Power Apps:** Generierte Formularkarten sind gesperrt und müssen für Änderungen entsperrt werden; `Search` ist bei SharePoint nicht delegierbar (Warnung bewusst akzeptiert, da < 500 Einträge – bei größeren Listen wäre z. B. `StartsWith` mit `Filter` die Alternative).

## Grenzen und mögliche Erweiterungen

- Lernprojekt mit Testdaten in einer Hochschulumgebung, eine genehmigende Person.
- Genehmigungsanfragen laufen nach 30 Tagen ab; ein Erinnerungs- bzw. Eskalationsschritt fehlt.
- Mögliche Erweiterungen: Rollen und Berechtigungen auf Listenebene, Benachrichtigung der Einreicher:innen über die Entscheidung, Auswertung (z. B. Ideen pro Abteilung und Kategorie), Speicherung in Dataverse statt SharePoint.

## Technologien

Microsoft Forms · Power Automate (Cloud Flow, Bereiche/Try-Catch, Ausdrücke) · AI Builder (Prompt mit JSON-Ausgabe) · SharePoint / Microsoft Lists · Approvals · Power Apps (Canvas App, Power Fx)

---

**Autorin:** Adrienn Nemes
