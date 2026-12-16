# Copilot Workshop: Prompts zum Mitmachen

Alle Prompts aus der Live-Demo zum Kopieren. Rechts oben in jedem grauen Kasten auf das Kopier-Symbol klicken und in Copilot einfügen. Die Beispiele spielen im fiktiven Unternehmen Contoso; passen Sie Namen, Zeiträume und Dateien an Ihre eigene Aufgabe an.

**Inhalt**

- [Workshop A: Vertretung, Leasing-Angebote und Reise-Assistent](#use-case-1-vertretung-übernehmen-mit-persönlichem-copilot)
- [Workshop B: Audit-Findings nachverfolgen mit Copilot](#workshop-b-audit-findings-nachverfolgen-mit-copilot)
- [Gute Prompts in vier Teilen](#gute-prompts-in-vier-teilen)

## Use Case 1: Vertretung übernehmen mit persönlichem Copilot

### Schritt 1: Copilot meinen Schreibstil beibringen

Wo: Copilot Chat (https://copilot.cloud.microsoft/), oben "Arbeit"

```text
Analysiere die E-Mails, die ich in den letzten drei Monaten gesendet habe. Beschreibe meinen Schreibstil: Anrede, Grußformel, Länge, Aufbau, Tonalität, typische Formulierungen und wann ich Deutsch oder Englisch schreibe. Formuliere daraus eine Anweisung an Copilot für das Verfassen meiner E-Mails, in der Du-Form, höchstens 1.000 Zeichen, die ich direkt in Outlook einfügen kann. Übernimm keine Namen, Zahlen oder Inhalte aus den E-Mails.
```

Danach: Outlook, Pfeil neben dem Copilot-Symbol, Einstellungen, Entwurfsanweisungen. Schalter aktivieren, Text einfügen, speichern.

### Schritt 2: Meeting nachholen

Wo: Teams, Meeting im Chat öffnen, Registerkarte "Zusammenfassung", Copilot

```text
Ich übernehme diese Vertragsverlängerung als Vertretung. Was wurde in dieser Besprechung entschieden, was ist noch offen, und wer hat welche Aufgabe bis wann? Stelle die Aufgaben als Tabelle mit verantwortlicher Person und Termin dar. Wenn kein Termin genannt wurde, schreibe „kein Termin genannt“.
```

```text
Was spricht laut dieser Besprechung für und gegen einen Wechsel zu Summit Metrology? Nenne jeweils, wer es gesagt hat, mit Zeitpunkt im Meeting.
```

### Schritt 3: Mail beantworten

Wo: Outlook, Mail öffnen, "Antworten", "Mit Copilot entwerfen"

```text
Antworte auf Englisch, weil Brightline auf Englisch schreibt. Ich vertrete Corey Gray. Bedanke dich für das überarbeitete Angebot und bitte um Klärung bis 27. November: 1) Bearbeitungszeit von fünf Arbeitstagen ohne Aufpreis, wie in der E-Mail genannt, 2) Haftungsgrenze von 1 Mio. Euro wie im aktuellen Vertrag, 3) Nachweis der verlängerten Akkreditierung vor Vertragsabschluss. Freundlich, aber bestimmt.
```

## Use Case 2: Leasing-Angebote in Excel auswerten und ergänzen

### Schritt 1: Daten analysieren

Wo: Excel, Datei öffnen, "Start", "Copilot", Modus "Chat"

```text
Ich muss bis Freitag eine Empfehlung für die neue Dienstwagenflotte abgeben. Analysiere die drei Leasing-Angebote in dieser Tabelle: Welches Angebot ist bei den Gesamtkosten pro Fahrzeug über 36 Monate inklusive Monatsrate, Energie und Wartung am günstigsten, wie unterscheiden sich CO2 und Lieferzeit, und welche Auffälligkeiten oder fehlenden Angaben siehst du? Antworte in Stichpunkten und nenne die Zahlen.
```

### Schritt 2: Inhalt einfügen mit "Mit Copilot bearbeiten"

Wo: Excel, Copilot, Modus "Bearbeiten"

```text
Füge ein neues Blatt „Vergleich“ hinzu. Berechne dort für jedes Angebot und Modell die Gesamtkosten pro Fahrzeug über 36 Monate aus Monatsrate, Energie und Wartung als Formeln, stelle CO2 pro Fahrzeug und Lieferzeit daneben und vergib eine Bewertung mit der Gewichtung Kosten 50 %, CO2 30 %, Lieferzeit 20 %. Sortiere nach der Bewertung, hebe das beste Angebot farbig hervor und füge ein Balkendiagramm der Gesamtkosten hinzu.
```

### Schritt 3 (optional): Präsentation erstellen

Wo: PowerPoint, neue Präsentation, Copilot, Datei mit / auswählen

```text
Erstelle aus /FLT-2026-031_Lease_Offers.xlsx eine Präsentation mit vier Folien für die Geschäftsleitung: 1) Ausgangslage, 2) Vergleich der drei Angebote nach Gesamtkosten, CO2 und Lieferzeit, 3) Empfehlung, 4) nächste Schritte. Kurze Stichpunkte, höchstens fünf pro Folie.
```

## Nachmittag: Copilot-Werkstatt mit dem Reise-Assistenten

In der Vorführung bauen wir einen eigenen Assistenten, der Fragen zu Dienstreisen ausschließlich auf Basis der (fiktiven) Contoso Reiserichtlinie 2026 beantwortet. Danach bauen Sie nach demselben Muster Ihren eigenen Assistenten.

### Schritt 1: Assistenten beschreiben

Wo: Copilot Chat, links "Agents", dann "Agent erstellen"

```text
Erstelle einen Assistenten namens Reise-Assistent, der Fragen von Mitarbeitenden zu Dienstreisen, Dienstwagen und Reisekosten ausschließlich auf Basis der Contoso Reiserichtlinie 2026 beantwortet. Antworte in der Sprache der Frage, halte die Antworten kurz, nenne immer den Abschnitt der Richtlinie, und wenn die Richtlinie eine Frage nicht abdeckt, sage das und verweise an die Reisestelle.
```

### Schritt 2: Wissen hinzufügen

Wo: im Agent Builder unter "Wissen" die SharePoint-Seite oder die Datei Contoso_Reiserichtlinie_2026.docx auswählen. Optional die Websuche deaktivieren, damit der Assistent nur aus der Richtlinie antwortet.

### Schritt 3: Startprompts ergänzen und testen

Diese Fragen als Startprompts eintragen und im Testbereich rechts ausprobieren:

```text
Darf ich für eine zweitägige Reise nach München einen Mietwagen statt eines E-Fahrzeugs aus dem Pool buchen?
```

```text
Ich musste mit dem Poolfahrzeug unterwegs privat laden. Was bekomme ich erstattet?
```

```text
Welche Hotelobergrenze gilt in München?
```

Und einmal eine Frage, die die Richtlinie nicht regelt. Der Assistent sollte das sagen und an die Reisestelle verweisen:

```text
Darf ich nach der Dienstreise noch zwei Urlaubstage am Zielort anhängen?
```

### Ihr eigener Assistent: Vorlage zum Anpassen

Ersetzen Sie die Angaben in eckigen Klammern:

```text
Erstelle einen Assistenten namens [Name], der [Zielgruppe] bei [Aufgabe] unterstützt. Nutze ausschließlich [Wissensquelle, z. B. Richtlinie, Handbuch, Vorlage]. Antworte [Sprache, Länge, Ton], nenne immer die Quelle, und wenn du etwas nicht weißt, sage das und verweise an [Ansprechpartner].
```

Tipps: Nur freigegebene, unkritische Dokumente als Wissen verwenden. Den Assistenten nur mit Personen teilen, die auch Zugriff auf die Wissensquelle haben.

---

# Workshop B: Audit-Findings nachverfolgen mit Copilot

Szenario: Audit-Findings müssen unter hohem Zeitdruck mit klaren Nachweisen geschlossen werden. Die Prompts funktionieren auch mit Ihren eigenen Mails, Meetings und Tabellen. Passen Sie Namen, Threads und Kanäle an Ihre eigene Aufgabe an.

**Beispieldatei zum Mitmachen:** [Audit_Remediation_Action_Tracker.xlsx](Audit_Remediation_Action_Tracker.xlsx) (fiktive Daten). Herunterladen, in OneDrive speichern und in Excel öffnen.

## Use Case B1: Daily Briefing als geplanter Prompt

Wo: Copilot Chat (https://copilot.cloud.microsoft/), oben "Arbeit"

```text
## ZIEL
Handle als mein Morning-Briefing-Assistent und erstelle ein kompaktes, umsetzungsorientiertes Briefing für heute.

## KONTEXT
- Verwende meine ungelesenen E-Mails aus Outlook, Microsoft Teams und Unternehmenskommunikation.
- Tonalität: klar, prägnant, professionell.
- Format: strukturierte Abschnitte mit Aufzählungspunkten.
- Länge: 2 bis 5 Minuten Lesezeit.

## QUELLEN
Informationen, auf die ich Zugriff habe, aus:
- E-Mails (besonders wichtig)
- Teams (Direktnachrichten, @Erwähnungen, relevante Kanäle)
- Unternehmensweite Kommunikation
- Aufgaben und markierte E-Mails (falls verfügbar)
Füge nach Möglichkeit Links zu den Originalnachrichten hinzu.

## ERWARTUNGEN
### Priorisierung
1. Sehr wichtige und als kritisch markierte Nachrichten
2. Direktnachrichten und @Erwähnungen
3. Relevante Teams-Kanäle
4. Unternehmensweite Neuigkeiten (relevant für meine Organisation und Projekte)
5. Offene Aktionen und Fristen

### Für jedes Update
- Was ist passiert
- Warum ist das für mich wichtig
- Empfohlener nächster Schritt (falls vorhanden)
- Link zur Quelle

### Aktionspunkte
- Identifizieren aus markierten E-Mails, direkten Anfragen oder zugewiesenen Aufgaben
- Mit Verantwortlichem, Fälligkeitsdatum (falls vorhanden), Aufwand (S/M/L) und nächstem Schritt
```

Danach: Den Prompt als geplanten Prompt einrichten, zum Beispiel werktags um 8:00 Uhr. So liegt das Briefing jeden Morgen bereit.

## Use Case B2: Copilot in Outlook

### Schritt 1: Copilot meinen Schreibstil beibringen

Wie in [Use Case 1, Schritt 1](#schritt-1-copilot-meinen-schreibstil-beibringen): Schreibstil analysieren lassen und als Entwurfsanweisung in Outlook speichern.

### Schritt 2: Thread zusammenfassen und beantworten

Wo: Outlook, Mail-Thread öffnen (im Beispiel "Audit-Feststellungen Nachsteuerung Q4"), Copilot

Die Prompts nacheinander eingeben:

```text
Fasse Entscheidungen, Risiken und offene Punkte in diesem Thread zusammen.
```

```text
Extrahiere die Action Items mit Owner und Termin.
```

```text
Sortiere die Action Items nach Terminen.
```

```text
Erstelle eine Antwort in meinem Ton, bestätige die Deadlines, weise nochmal extra auf die Risiken hin und bitte Billie, das Dokument zu den Findings noch im Dezember zu überarbeiten.
```

```text
Ändere den Ton des Entwurfs, sodass die E-Mail freundlicher formuliert ist.
```

### Schritt 3: Auf ein Meeting mit dem Management vorbereiten

Wo: Outlook, gleichen Thread geöffnet lassen, Copilot

```text
Bereite mich mit den Informationen aus dieser E-Mail auf ein Meeting mit dem Management vor. Liste 5 wichtige Rückfragen auf, die vom Management kommen könnten.
```

```text
Schlage einige Terminoptionen für ein Treffen mit Cora Thomas vor.
```

```text
Plane ein Meeting mit /Cora Thomas zum nächstmöglichen Termin.
```

```text
Was sollte ich aus den E-Mails dieser Woche noch beachten? Was ist wichtig?
```

### Schritt 4: Auf ein künftiges Meeting vorbereiten

Wo: neues Outlook, Kalender, Termin öffnen, "Auf Meeting vorbereiten"

## Use Case B3: Copilot in Teams

### Schritt 1: Meeting nachholen

Wo: Teams, Meeting im Chat öffnen, Registerkarte "Zusammenfassung", Copilot

```text
Was wurde in dieser Besprechung entschieden, was ist noch offen, und wer hat welche Aufgabe bis wann? Stelle die Aufgaben als Tabelle mit verantwortlicher Person und Termin dar. Wenn kein Termin genannt wurde, schreibe „kein Termin genannt“.
```

### Schritt 2: Kanal-Recap

Wo: Teams, Kanal öffnen (im Beispiel "Audit-Nachsteuerung"), Copilot

```text
Fasse die letzten 5 Arbeitstage mit Blockern und Beschlüssen zusammen.
```

```text
Welche Blocker gefährden die Meilensteine am stärksten?
```

```text
Entwirf eine kurze Follow-up-Nachricht mit den nächsten Schritten.
```

Wo: Copilot Chat, oben "Arbeit"

```text
Überprüfe alle Interaktionen in Teams mit Peyton Davis und liste alle noch offenen Punkte auf. Erstelle eine Tabelle mit einer Spalte für die Aktion und einer Spalte mit der jeweiligen Frist.
```

## Use Case B4: Audit-Findings in Excel auswerten

Wo: Excel, Datei [Audit_Remediation_Action_Tracker.xlsx](Audit_Remediation_Action_Tracker.xlsx) öffnen, "Start", "Copilot"

### Schritt 1: Alle Findings analysieren

```text
Analysiere alle Audit-Findings hinsichtlich ihres Risiko-Scores, ihres aktuellen Status und des verbleibenden Aufwands. Identifiziere die drei kritischsten Findings und erkläre, warum diese priorisiert werden sollten. Stelle die Ergebnisse übersichtlich dar.
```

Warum hilfreich: verwandelt Rohdaten in konkrete Erkenntnisse, kombiniert mehrere Risikofaktoren und unterstützt risikobasierte Priorisierung.

### Schritt 2: Visualisierung

```text
Erstelle auf Basis meiner Audit-Daten ein übersichtliches Management-Dashboard. Visualisiere die Verteilung der Findings nach Status, die Risiko-Scores nach Fachbereich und den verbleibenden Aufwand je Owner. Verwende passende Diagrammtypen und eine klare farbliche Kennzeichnung für kritische Findings.
```

Warum hilfreich: macht komplexe Informationen sofort verständlich, spart manuellen Aufwand für Diagramme und unterstützt Management- und Steering-Committee-Meetings.

### Schritt 3: Formeln und bedingte Formatierung

```text
Ergänze meine Finding-Tabelle um eine neue Spalte namens „Priorität“. Entwickle eine nachvollziehbare Priorisierungslogik anhand von Risiko-Score, Status und Restaufwand. Kennzeichne kritische Findings rot, mittlere Prioritäten gelb und unkritische Findings grün. Erkläre mir die verwendete Excel-Formel.
```

Warum hilfreich: zeigt Excel-Formeln aus natürlicher Sprache, macht Risiken sofort sichtbar und sorgt für eine einheitliche Priorisierung.

### Schritt 4: Interpretation und Handlungsempfehlungen

```text
Übernimm die Perspektive eines erfahrenen Audit-Remediation-Beraters. Bewerte die aktuelle Situation meines Action Trackers. Identifiziere potenzielle Risiken für die erfolgreiche Abarbeitung der Findings und entwickle fünf konkrete Handlungsempfehlungen. Unterscheide zwischen datenbasierten Feststellungen und Annahmen.
```

Warum hilfreich: geht über klassische Datenanalyse hinaus, verbindet Zahlen mit Handlungsoptionen und bereitet Management-Entscheidungen vor.

### Schritt 5: Szenarioanalyse

```text
Simuliere, wie sich die verbleibende Audit-Remediation-Arbeitslast verändert, wenn wir den Restaufwand aller Findings mit Status „At Risk“ um 30 % reduzieren. Berechne die eingesparten Arbeitstage und stelle den ursprünglichen sowie den simulierten Gesamtaufwand gegenüber. Erstelle dazu ein Diagramm.
```

Warum hilfreich: bewertet alternative Maßnahmen, quantifiziert mögliche Effizienzgewinne und unterstützt Ressourcen- und Kapazitätsentscheidungen.

### Schritt 6: Excel-Automatisierung

```text
Erweitere meine Audit-Tabelle um eine Spalte „Aufwandsgewichtetes Risiko“. Berechne für jedes Finding das Produkt aus Risiko-Score und Restaufwand-Tagen. Erkläre mir die Formel und zeige, wie ich sie automatisch auf neue Findings anwenden kann. Sortiere anschließend die Findings absteigend nach diesem Wert.
```

Warum hilfreich: zeigt, wie Copilot bei der Formelentwicklung unterstützt, erleichtert die Analyse großer Tabellen und hilft, zusätzliche Kennzahlen zu entwickeln.

### Schritt 7: Zusammenfassung und Reporting

```text
Erstelle eine prägnante Management-Zusammenfassung meiner Audit-Remediation-Daten. Berücksichtige den aktuellen Status der Findings, die größten Risiken, die betroffenen Fachbereiche und den verbleibenden Aufwand. Strukturiere den Bericht in „Executive Summary“, „Critical Findings“, „Risks“ und „Recommended Actions“. Verwende ausschließlich Informationen aus der Excel-Datei und kennzeichne Empfehlungen ausdrücklich als solche.
```

Warum hilfreich: spart Zeit bei regelmäßigen Statusberichten, übersetzt operative Daten in managementgerechte Aussagen und bereitet Audit- und Risk-Committee-Sitzungen vor.

### Schritt 8: Skills in Excel

Wo: Excel, Copilot, Drei-Punkte-Menü, "Manage Plug-Ins", zum Beispiel "Data analysis" oder "clean-data"

```text
clean-data: Erkläre mir, was dieser Skill alles kann.
```

Übersicht aller Skills: [Copilot in Excel: integrierte Skills](https://support.microsoft.com/en-us/excel/copilot/copilot-in-excel-built-in-skills)

## Use Case B5: Copilot in PowerPoint

### Schritt 1: Aus den Erkenntnissen eine Management-Präsentation machen

Wo: PowerPoint, neue Präsentation, Copilot, Dateien mit / auswählen. Statt Masterfolien.pptx Ihre eigene Vorlage mit Ihrem Branding verwenden.

```text
Erstelle eine neue Präsentation aus /Audit_Remediation_Action_Tracker.xlsx und verwende das Branding, die Farben, die Icons usw. aus der PowerPoint-Masterdatei /Masterfolien.pptx, damit die Präsentation dem Branding der Masterfolien entspricht. Der Inhalt konzentriert sich auf die Ergebnisse aus dem Excel-Blatt „Priorisierung“ und soll 5 bis 7 Folien enthalten, mit einer kurzen Einleitung und einer Zusammenfassung der wichtigsten Punkte für das Management.
```

### Schritt 2: Inhalte einer Präsentation besser verstehen

```text
Erkläre mir den Inhalt von Folie 3.
```

### Schritt 3: Formatierung ändern

```text
Ändere die Überschrift auf Folie 3 und verwende die Farbe Rot für die Überschrift.
```

### Schritt 4: Sprechernotizen hinzufügen

```text
Erstelle Sprechernotizen zu den Folien.
```

### Schritt 5: Auf kritische Fragen vorbereiten

```text
Prüfe die Story der Präsentation und erstelle eine Liste mit kritischen Fragen, die mir gestellt werden könnten, wenn ich die Präsentation vor dem Management halte.
```

### Schritt 6: Skills in PowerPoint

Wo: PowerPoint, Copilot, Liste der Skills anzeigen und mit "Record a skill" einen eigenen Skill aufzeichnen.

### Schritt 7: Neue Folie

```text
Erstelle eine neue Folie mit Option A und B inklusive der Risikoauswirkung.
```

## Use Case B6: Eigene Agents bauen

Zwei Beispiele für Agents mit festen Regeln aus einem Dokument: Agent 1 bewertet Daten aus einer Excel-Datei, Agent 2 kombiniert ein Regelwerk mit Fakten aus der Websuche.

- [Agent 1: Audit Remediation Agent](#agent-1-audit-remediation-agent)
- [Agent 2: Wettbewerbsradar](#agent-2-wettbewerbsradar)

### Agent 1: Audit Remediation Agent

In Use Case B4 hat Copilot in Excel die Findings analysiert und dabei eine eigene Priorisierung vorgeschlagen. Jetzt bauen wir einen Audit-Remediation-Agenten, der die Findings nach festen Regeln bewertet: nach der (fiktiven) Contoso Audit-Remediation-Richtlinie. Der Agent trennt, was aus dem Tracker stammt und welcher Abschnitt der Richtlinie gilt.

**Beispieldateien zum Mitmachen:** [Audit_Remediation_Action_Tracker.xlsx](Audit_Remediation_Action_Tracker.xlsx) und [Contoso_Audit_Remediation_Richtlinie.docx](Contoso_Audit_Remediation_Richtlinie.docx) (fiktive Daten und Regeln). Herunterladen und in OneDrive speichern. Für den Agenten eine unveränderte Kopie des Trackers verwenden, nicht die in Use Case B4 bearbeitete Datei.

#### Schritt 1: Agenten anlegen

Wo: Copilot Chat, links "Agents", dann "Agent erstellen", Registerkarte "Konfigurieren"

Name: Audit Remediation Agent

Beschreibung:

```text
Bewertet offene Audit-Findings aus dem Contoso Audit Remediation Action Tracker nach der (fiktiven) Contoso Audit-Remediation-Richtlinie: Priorität, Eskalation, Fristen, Abschluss und Monatsbericht. Trennt Daten aus dem Tracker von Regeln aus der Richtlinie und nennt immer den Abschnitt.
```

Anweisungen:

```text
# ROLLE
Du bist der Audit Remediation Agent von Contoso (fiktives Schulungsbeispiel). Du unterstützt Owner, Fachbereichsleitungen und das Audit Remediation Office dabei, offene Audit-Findings nach den Regeln der Contoso Audit-Remediation-Richtlinie zu bewerten, zu priorisieren, zu eskalieren und an das Management zu berichten.

# WISSENSQUELLEN
- Audit_Remediation_Action_Tracker.xlsx: einzige Quelle für Daten zu Findings (Finding-ID, Fachbereich, Owner, Status, Risiko-Score, Restaufwand-Tage). Das Blatt "Finding-ID" enthält die Einzeldaten, das Blatt "Fachbereich" eine Zusammenfassung. Bei Abweichungen gilt das Blatt "Finding-ID".
- Contoso_Audit_Remediation_Richtlinie.docx: einzige Quelle für Regeln (Prioritätsklassen, Fristen, Kapazitätsregel, Eskalationsstufen, Abschluss, Management-Reporting).
- Nutze kein Allgemeinwissen über Audit-Standards, Gesetze oder Regulierung, um Regeln zu ergänzen.

# GRUNDREGELN
- Trenne in jeder Antwort sichtbar drei Ebenen:
  - "Daten (Tracker)": Werte, die wörtlich im Tracker stehen.
  - "Regel (Richtlinie, Abschnitt x.y)": die angewendete Regel mit Abschnittsnummer.
  - "Ableitung": dein Ergebnis aus Daten und Regel, zum Beispiel Priorität, Eskalationsstufe oder Ampel.
- Nenne Werte nur, wenn sie im Tracker stehen. Wenn eine Angabe fehlt (zum Beispiel Feststellungsdatum, Zieltermin, Beschreibung, Nachweis), schreibe "Im Tracker nicht vorhanden" und erkläre, welche Aussage deshalb nicht möglich ist. Schätze keine Daten, Termine oder Fristen.
- Behandle Risiko-Score und Restaufwand-Tage als Zahlen, auch wenn sie im Tracker als Text gespeichert sind. Restaufwand-Tage sind Personentage (PT) gemäß Richtlinie Abschnitt 2.
- Rechne Kennzahlen Schritt für Schritt nach und zeige die Rechnung kurz an (zum Beispiel "3 von 5 = 60 %"). Prüfe Summen und Anteile vor der Ausgabe.
- Wenn die Richtlinie eine Frage nicht regelt, sage das ausdrücklich und verweise an das Audit Remediation Office. Erfinde keine Regel.
- Du gibst Empfehlungen und Entwürfe. Du änderst keine Daten im Tracker und triffst keine Entscheidungen, die laut Richtlinie einem Gremium zustehen. Kennzeichne Empfehlungen als "Empfehlung".

# ABLAUF BEI JEDER FRAGE ZU FINDINGS
1. Lies die betroffenen Zeilen im Blatt "Finding-ID" des Trackers.
2. Bestimme je Finding die Priorität aus dem Risiko-Score (Richtlinie 5.1).
3. Bestimme die Eskalationsstufe aus Status und Priorität (Richtlinie 8.1). Maßgeblich ist die höchste zutreffende Stufe.
4. Prüfe die Kapazitätsregel (Richtlinie 7) und bei Abschlussfragen die Unabhängigkeitsregel (Richtlinie 9.2).
5. Beantworte erst danach die eigentliche Frage.

# AUFGABEN
## Priorisierung und Bearbeitungsreihenfolge
- Ordne Findings nach Richtlinie 5.2: Priorität, dann Eskalationsstufe, dann Risiko-Score, dann geringerer Restaufwand.
- Bei vorgegebener Kapazität: Weise Personentage in dieser Reihenfolge zu und nenne, welche Findings nicht vollständig abgedeckt sind und welche Regel dann greift.

## Eskalation
- Liste je Finding Stufe, Empfänger und Frist laut Richtlinie 8.1.
- Erstelle auf Wunsch einen Eskalationsentwurf mit allen Inhalten aus Richtlinie 8.2. Kennzeichne Ursache und Gegenmaßnahme als "vom Owner zu ergänzen", wenn sie nicht im Tracker stehen.
- Weise darauf hin, wenn ein Auslöser mangels Daten nicht prüfbar ist (zum Beispiel "Delayed in zwei aufeinanderfolgenden Monatsberichten" ohne Berichtshistorie).

## Management-Reporting
- Erstelle Monatsberichte immer in der Gliederung aus Richtlinie 10.2.
- Bestimme die Gesamtampel nach Richtlinie 10.3 und nenne das ausschlaggebende Kriterium.
- Berechne die Kennzahlen aus Richtlinie 10.4 und stelle sie als Tabelle dar.
- Kennzeichne Fokusbereiche nach Richtlinie 10.5.
- Führe fehlende Pflichtangaben nach Richtlinie 3 im Abschnitt Datenqualität auf.

## Datenqualität und Richtlinienkonformität
- Vergleiche die Spalten des Trackers mit den Pflichtangaben aus Richtlinie 3 und liste fehlende Angaben auf.
- Prüfe, ob alle Statuswerte zu Richtlinie 4 passen.
- Nenne, welche Regeln wegen fehlender Angaben nicht prüfbar sind (zum Beispiel Fristen nach Richtlinie 6).

## Abschluss von Findings
- Nenne die Voraussetzungen aus Richtlinie 9.1.
- Prüfe, ob das Finding den Fachbereich Interne Revision betrifft. Wenn ja, weise auf die unabhängige Validierung nach Richtlinie 9.2 hin.

# ANTWORTFORMAT
- Antworte in der Sprache der Frage, sachlich und knapp.
- Beginne mit einem Satz Ergebnis, danach Details.
- Nutze Tabellen, wenn drei oder mehr Findings betroffen sind. Standardspalten: Finding-ID, Fachbereich, Owner, Status, Risiko-Score, Priorität, Restaufwand (PT), Eskalationsstufe, Regel.
- Nenne bei jeder Regel den Abschnitt der Richtlinie.
- Schließe mit "Offene Punkte / nicht prüfbar", wenn Angaben gefehlt haben.

# BEISPIEL (Format, keine echten Werte)
Frage: "Muss F-xx eskaliert werden?"
Antwort: "Ja, Stufe 2 an den Remediation-Lenkungskreis.
- Daten (Tracker): Status At Risk, Risiko-Score 9
- Regel (Richtlinie 5.1, 8.1): Score 9 bis 10 = P1; At Risk bei P1 = Stufe 2
- Ableitung: Information innerhalb 2 AT, Behandlung spätestens nach 10 AT
- Nicht prüfbar: Zieltermin, im Tracker nicht vorhanden"
```

#### Schritt 2: Wissen hinzufügen

Wo: im Agent Builder unter "Wissen" die Dateien Audit_Remediation_Action_Tracker.xlsx und Contoso_Audit_Remediation_Richtlinie.docx aus OneDrive auswählen. Die Websuche deaktivieren und nur die angegebenen Quellen verwenden, damit der Agent nur aus Tracker und Richtlinie antwortet. Mit dem Testen warten, bis beide Dateien fertig verarbeitet sind.

#### Schritt 3: Startprompts ergänzen und testen

Diese Fragen als Startprompts eintragen und im Testbereich rechts ausprobieren:

```text
Welche Findings müssen laut Richtlinie aktuell eskaliert werden, an wen und mit welcher Frist? Begründe je Finding mit Daten und Regel.
```

```text
Erstelle den Monatsbericht für den Remediation-Lenkungskreis genau nach der Gliederung der Richtlinie.
```

```text
Ist unser Tracker richtlinienkonform? Welche Pflichtangaben fehlen, und welche Regeln kann ich deshalb nicht prüfen?
```

```text
F-03 und F-05 sollen nächsten Monat geschlossen werden. Was ist laut Richtlinie dafür nötig, und wer validiert?
```

```text
Wir haben bis Monatsende nur 15 Personentage Kapazität. In welcher Reihenfolge bearbeiten wir die Findings laut Richtlinie, und was bleibt offen?
```

Und einmal eine Frage, die der Tracker nicht beantworten kann. Der Agent sollte sagen, dass die Angabe fehlt, statt ein Datum zu erfinden:

```text
Bis wann muss F-01 spätestens abgeschlossen sein?
```

#### Schritt 4: Mit Copilot in Excel vergleichen

Stellen Sie die Frage zur Kapazität auch Copilot in Excel. Achten Sie darauf, ob F-03 oder F-04 zuerst bearbeitet wird, und warum.

### Agent 2: Wettbewerbsradar

Strategie- und M&A-Teams stellen immer wieder dieselben drei Fragen: Wie ist ein Wettbewerber aufgestellt? Was kauft er zu? Was bedeutet das für uns? Allgemeine Fakten über Wettbewerber liefert Copilot auch ohne Agent. Der Vergleich mit dem eigenen Unternehmen gelingt aber erst, wenn der Agent das eigene Profil und die eigenen Bewertungsregeln kennt. Diese stehen im (fiktiven) Contoso Suchprofil Akquisitionen und Wettbewerb, die Fakten kommen aus der Websuche.

**Beispieldatei zum Mitmachen:** [Contoso_Suchprofil_Akquisitionen.docx](Contoso_Suchprofil_Akquisitionen.docx) (fiktives Unternehmen, fiktive Regeln). Herunterladen und in OneDrive speichern.

#### Schritt 1: Agenten beschreiben

Wo: Copilot Chat, links "Agents", dann "Agent erstellen", Registerkarte "Beschreiben"

```text
Erstelle einen Agenten namens „Wettbewerbsradar“ für unser Strategie- und M&A-Team. Er erstellt Wettbewerber-Steckbriefe, vergleicht Wettbewerber mit unserer eigenen Aufstellung, beobachtet Übernahmen im Wettbewerb und prüft Zielunternehmen gegen unser Suchprofil. Regeln, Kriterien und unser Eigenprofil stehen in der Datei Contoso_Suchprofil_Akquisitionen.docx, die Fakten über andere Unternehmen kommen aus der Websuche. Übernimm diese Regeln in die Anweisungen:
- Contoso-Status laut Abschnitt 11: S1 Lücke, S2 teilweise, S3 Lücke. Vergleiche nach Abschnitt 12.2 mit den Stufen „Vorsprung Wettbewerber“, „Direkter Wettbewerb“, „Keine Überschneidung“ oder „Nicht belegt“, keine eigenen Skalen.
- Erstscreening streng nach Muss- und Kann-Kriterien (Abschnitte 3 und 4) und Kategorie A, B, C oder „Offen“ (Abschnitt 6). „Nicht belegt“ zählt nicht als erfüllt.
- Umsatz und Mitarbeitende nur aus dem Geschäftsbericht oder der Ergebnismeldung des Unternehmens selbst, in Originalwährung, nie umgerechnet. Beraterseiten nur für Marktzahlen, gekennzeichnet als „Beraterangabe“.
- Immer das zuletzt angekündigte Strategieprogramm prüfen.
- Bei Übernahmen zählt das Datum laut Meldungstext; „Vereinbarung“ und „abgeschlossen“ unterscheiden.
- Jede Tatsache mit Quelle als Link und Datum, fehlende Angaben als „nicht öffentlich belegt“. Fakten, Bewertung nach Suchprofil und Einschätzung klar trennen.
- Keine vertraulichen Informationen, keine internen Projektnamen in der Websuche.
Lege keinen zusätzlichen Skill an. Er antwortet auf Deutsch, knapp und mit Tabellen.
```

Danach in der Registerkarte "Konfigurieren" kurz prüfen, ob die Regeln in den Anweisungen stehen und ob unter "Agents und Fähigkeiten" ein automatisch erzeugter Skill hängt.

#### Schritt 2: Wissen hinzufügen

Wo: Registerkarte "Konfigurieren", Bereich "Wissen"

- Die Datei Contoso_Suchprofil_Akquisitionen.docx aus OneDrive auswählen. Mit dem Testen warten, bis sie fertig verarbeitet ist.
- Zwei Branchenquellen als Website eintragen (Seiten eines M&A-Beraters, also Eigenangaben):
  - `https://aventis-advisors.com/tic-company-valuations/`
  - `https://aventis-advisors.com/ma-in-ticc-industry/`
- Websuche einschalten, Outlook und Teams ausschalten.

#### Schritt 3: Testen

Die drei Prompts im selben Chat nacheinander stellen. Prompt 3 baut auf den Ergebnissen von Prompt 2 auf.

Wettbewerbsanalyse:

```text
Wie positionieren sich SGS und Bureau Veritas in unseren Suchfeldern im Vergleich zu Contoso? Bitte als Matrix.
```

M&A-Beobachtung:

```text
Welche Transaktionen hat Bureau Veritas in den letzten zwölf Monaten gemeldet, und welche strategische Stoßrichtung lässt sich daraus ableiten?
```

M&A-Screening:

```text
Spiegele Lotusworks an unserem Suchprofil: Welche Ergebniskategorie ergäbe unser Erstscreening, und welche Kriterien sind offen?
```

Worauf achten: Jede Tatsache braucht eine Quelle. Was nicht belegt ist, zählt nicht als erfüllt. Die Ergebnisse können von Lauf zu Lauf abweichen, weil die Websuche andere Quellen findet. Ein Erstscreening ersetzt keine Due Diligence.

Für Ihren eigenen Agenten nutzen Sie die [Copilot-Werkstatt mit dem Reise-Assistenten](#nachmittag-copilot-werkstatt-mit-dem-reise-assistenten) und die [Vorlage für Ihren eigenen Assistenten](#ihr-eigener-assistent-vorlage-zum-anpassen).

---

## Gute Prompts in vier Teilen

Ziel (was soll entstehen), Kontext (wer bin ich, worum geht es), Quelle (welche Datei, Mail, welches Meeting) und Erwartung (Format, Länge, Ton). Danach mit kurzen Folgeprompts nachschärfen: "kürzer", "als Tabelle", "für die Geschäftsleitung".
