
Experte | Aufgabe | Datenquelle | LLM-Einsatz?
-- | -- | -- | --
Gebiets-Experte | PLZ → Gemeinde → Kreis → Land → Bund + Zuständigkeiten | Amtliche Schlüssel (AGS, RS) | ❌ Nein
Leistungs-Experte | Sucht alle passenden Leistungen (Bund/Land/Kommune) für eine Lebenssituation | Leistungskatalog + Varianten | ❌ Nein
Anspruchs-Experte | Prüft deterministisch: Ja/Nein/Unklar + Begründung | Regeln (Bedingungen wie Einkommen, Alter) | ❌ Nein
Verfahrens-Experte | Liefert Formulare, Unterlagen, Links, Bearbeitungsdauer | Verfahrensdatenbank | ❌ Nein
Abhängigkeits-Experte | Prüft Reihenfolgen (z. B. Geburtsurkunde vor Elterngeld) | Abhängigkeitsgraph | ❌ Nein
Profil-Experte | Verwaltet Haushaltsdaten (Kinder, Partner, Einkommen) | User-Input (session-basiert) | ❌ Nein
Ausgabe-Experte | Generiert priorisierte Checkliste + Schritt-für-Schritt-Anleitung | Ergebnisse aller anderen Experten | ✅ Optional (für einfache Sprache)

<br class="Apple-interchange-newline">