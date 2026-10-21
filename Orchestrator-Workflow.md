1. Intake (User: "Ich bin im 5. Monat schwanger und wohne in 80331 München.")
1. LLM (optional): Konvertiert Freitext → {"lebenssituation": ["Schwangerschaft"], "plz": "80331"}.
1. Gebiets-Experte: 80331 → Gemeinde München → Kreis München → Land Bayern → Bund Deutschland.
1. Leistungs-Experte: Sucht alle Leistungen für "Schwangerschaft" in Bayern + Deutschland (Vererbung). → Finds: Elterngeld, Mutterschaftsgeld, Kindergeld, Bayerisches Familiengeld.
1. Profil-Experte: Erfasst Haushaltsdaten (z. B. Einkommen, Anzahl Kinder).
1. Anspruchs-Experte: Prüft für jede Leistung:
1. Elterngeld: ✅ Ja (Einkommen < 300.000 €)
1. Mutterschaftsgeld: ✅ Ja (Arbeitnehmerin)
1. Bayerisches Familiengeld: ❓ Unklar (fehlende Daten für München → Fallback auf Bayern-Info).
1. Abhängigkeits-Experte: Prüft Reihenfolgen → Geburtsurkunde muss vor Elterngeld beantragt werden.
1. Verfahrens-Experte: Holt Formulare, Unterlagen, Links für jede Leistung.
1. Ausgabe-Experte: Generiert priorisierte Checkliste:
