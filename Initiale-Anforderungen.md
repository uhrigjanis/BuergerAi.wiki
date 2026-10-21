BürgerAi – Anforderungskatalog (Entwurf)

Stand: 21.10.2026 · Grober erster Entwurf, Ausgangspunkt für Architektur und Datenmodell

## 1. Der Kern: Drei Ebenen, die sich unabhängig unterscheiden

Eine Leistung kann auf drei Arten regional variieren. Das sollte getrennt modelliert werden:

- Anspruch: Wer bekommt was? Bundesrecht gilt einheitlich (Kindergeld), manche Länder haben eigene Leistungen (z. B. Landesfamiliengeld), Kommunen regeln etwa Kita-Gebühren und Ermäßigungen per Satzung.
- Zuständigkeit: Welche Behörde? Elterngeld ist Bundesrecht, aber die Stelle und das Antragsportal hängen vom Land und teils vom Landkreis ab.
- Verfahren: Welches Formular, welcher Weg, welche Unterlagen, welche Bearbeitungsdauer?

Daraus folgt die Anforderung: Zu einer abstrakten Leistung gibt es Ausprägungen je Gebiet (Bund → Land → Kreis/Kommune), mit Vererbung. Fehlt eine kommunale Ausprägung, gilt die nächsthöhere.

## 2. Funktionale Anforderungen

- Intake: Lebenssituation im Freitext oder Dialog erfassen, adaptiv nachfragen, nie raten.
- Profil: Strukturierte Fakten über alle Beteiligten (Haushalt, Partner, Kinder) mit Korrektur- und Neuberechnungsmöglichkeit.
- Gebietsauflösung: Aus Wohnort (PLZ bzw. Gemeinde) Land, Kreis und Kommune sowie Zuständigkeiten bestimmen.
- Anspruchsprüfung: Deterministisch, mit Ergebnis ja/nein/unklar und Begründung.
- Ausgabe: Priorisierte Checkliste mit zuständiger Stelle, Frist, Unterlagen, Antragslink und Schritt-für-Schritt-Anleitung.
- Fristen: Rückwirkungsgrenzen sichtbar machen, später ggf. Erinnerungen.
- Abhängigkeiten: Reihenfolgen abbilden (Geburtsurkunde vor Elterngeld).
- Verständlichkeit: Einfache Sprache, ohne Behördendeutsch.

## 3. Wissens- und Datenanforderungen

- Gebietshierarchie: Gemeinden, Kreise und Länder mit amtlichem Schlüssel.
- Versionierung: Gültigkeitszeiträume für Regeln und Parameter, Herkunftsnachweis für jede Aussage.
- Abdeckungsstatus pro Region und Leistung: Verifiziert, nur auf Landesebene bekannt oder unbekannt.
- Ehrlicher Fallback: Fehlen kommunale Daten, zeigt das System die Bundes- bzw. Landesinformation und weist klar darauf hin, dass lokal Abweichungen möglich sind. Es nennt dazu die Stelle, bei der man nachfragt.
- Quellen: Strukturierte Verwaltungsquellen priorisieren (z. B. LeiKa, FIM, Zuständigkeitsfinder, Landesportale), Webseiten nur ergänzend.

## 4. Pflege und Betrieb

- Änderungserkennung bei Quellen, Review-Prozess vor Freigabe, Feedback-Button.
- Aufwand skaliert mit Regionen: Bei rund 11.000 Gemeinden ist vollständige Abdeckung unrealistisch. Man braucht eine Strategie, etwa Bundesleistungen überall, Länderebene schrittweise, Kommunen nur für wenige Pilotregionen oder nur bei besonders relevanten Leistungen.

## 5. Nicht-funktionale Anforderungen

- Genauigkeit vor Vollständigkeit: Lieber "unklar, hier nachfragen" als falsch.
- Datenschutz: DSGVO, Datensparsamkeit, EU-Hosting, möglichst keine Speicherung sensibler Daten.
- Nachvollziehbarkeit: Jede Aussage mit Quelle und Stand.
- Haftung: Klare Abgrenzung zur Rechtsberatung, die Behörde entscheidet verbindlich.
- Qualität: Testfälle je Region und Leistung, Regressionstests bei jeder Regeländerung.
- Testpflicht: Für jede Anforderung in diesem Katalog wird mindestens ein Test erstellt, der sie nachweist. Jede Anforderung und ihre Tests sind eindeutig einander zugeordnet, sodass sich prüfen lässt, ob alle Anforderungen abgedeckt sind.
- Barrierefreiheit und möglichst Mehrsprachigkeit.
- Einsatzgrenzen (Guardrails): Die Anwendung beantwortet ausschließlich Fragen zu Behördenleistungen, Anträgen und Zuständigkeiten. Anfragen außerhalb dieses Zwecks (z. B. Programmieren, allgemeine Wissensfragen) werden höflich abgelehnt, mit Hinweis auf den eigentlichen Zweck. Das System erkennt und blockiert Missbrauchsversuche wie Umgehung der Vorgaben per Prompt-Injektion und schützt sich vor übermäßiger Nutzung. Für die Guardrails gibt es Tests mit Off-Topic- und Missbrauchsanfragen.

## 6. Offene Entscheidungen

### 1. Pilotregion: Welches Bundesland und welche Kommunen zuerst?
### 2. Zielgruppe: Privatpersonen direkt, oder später auch Kommunen als Betreiber?
### 3. Datenhoheit: Selbst pflegen oder auf offene Verwaltungsdaten aufbauen?
### 4. Speicherung: Profil nur für die Sitzung oder mit Nutzerkonto?
### 5. Umfang: Nur Information und Anleitung, oder später auch Formulare vorausfüllen?

## 7. Folgen für das bisherige Datenmodell

Das erste Modell behandelt Region nur grob (geltungsbereich als Text). Es braucht eine Überarbeitung:

- eigene Gebiet-Tabelle mit Hierarchie,
- Leistung (abstrakt) getrennt von Leistungsvariante je Gebiet,
- Regel, Zuständigkeit und Verfahren hängen an der Variante,
- ein Abdeckungsstatus je Variante.
