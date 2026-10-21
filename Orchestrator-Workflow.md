## 1. Intake (User: "Ich bin im 5. Monat schwanger und wohne in 80331 München.")
* LLM (optional): Konvertiert Freitext → {"lebenssituation": ["Schwangerschaft"], "plz": "80331"}.
* Gebiets-Experte: 80331 → Gemeinde München → Kreis München → Land Bayern → Bund Deutschland.
## 2. Leistungs-Experte: Sucht alle Leistungen für "Schwangerschaft" in Bayern + Deutschland (Vererbung). → Finds: Elterngeld, Mutterschaftsgeld, Kindergeld, Bayerisches Familiengeld.
## 3. Profil-Experte: Erfasst Haushaltsdaten (z. B. Einkommen, Anzahl Kinder).
* Anspruchs-Experte: Prüft für jede Leistung:
* Elterngeld: ✅ Ja (Einkommen < 300.000 €)
* Mutterschaftsgeld: ✅ Ja (Arbeitnehmerin)
* Bayerisches Familiengeld: ❓ Unklar (fehlende Daten für München → Fallback auf Bayern-Info).
## 4. Abhängigkeits-Experte: Prüft Reihenfolgen → Geburtsurkunde muss vor Elterngeld beantragt werden.
## 5. Verfahrens-Experte: Holt Formulare, Unterlagen, Links für jede Leistung.
## 6. Ausgabe-Experte: Generiert priorisierte Checkliste:
## 7. Quellenangabe: Jeder Punkt verlinkt auf die offizielle Quelle (z. B. LeiKa, FIM).
