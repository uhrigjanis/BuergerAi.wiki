┌───────────────────────────────────────────────────────────────┐
│                        USER INTERFACE                           │
│  (Intake-Dialog, Profil, Checkliste, Erklärungen)               │
└───────────────────────────────────────────────────────────────┘
                            ↑
                            │ (strukturierte Anfrage)
                            ↓
┌───────────────────────────────────────────────────────────────┐
│                         ORCHESTRATOR                             │
│  - Koordiniert Expertenaufrufe (parallel/sequentiell)           │
│  - Löst Abhängigkeiten (z. B. Geburtsurkunde vor Elterngeld)   │
│  - Aggregiert Ergebnisse, priorisiert Checkliste                │
│  - Fallback-Logik bei unklaren Daten                           │
└───────────────────────────────────────────────────────────────┘
                            ↑
        ┌───────────────────┼───────────────────┐
        ↓                   ↓                   ↓
┌───────────────┐   ┌───────────────┐   ┌─────────────────┐
│  GEBIETS-     │   │  LEISTUNGS-    │   │  PROFIL-         │
│  EXPERTE      │   │  EXPERTE       │   │  EXPERTE         │
│  - PLZ →      │   │  - Sucht alle  │   │  - Haushalts-    │
│    Gemeinde   │   │    passenden   │   │    daten         │
│    → Kreis    │   │    Leistungen  │   │  - Korrektur-    │
│    → Land     │   │    (Bund/Land/ │   │    möglichkeit   │
│    → Bund     │   │    Kommune)    │   │  - Versionierung │
└───────────────┘   └───────────────┘   └─────────────────┘
        ↑                   ↑                   ↑
        │                   │                   │
        ↓                   ↓                   ↓
┌───────────────────────────────────────────────────────────────┐
│                      KNOWLEDGE BASE                             │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────────────────┐ │
│  │  GEBIETE    │ │ LEISTUNGEN   │ │ REGELN & VARIANTEN       │ │
│  │  - AGS      │ │  - Abstrakt   │ │  - Anspruchsbedingungen  │ │
│  │  - Hierarchie│ │  - Kategorien │ │  - Zuständigkeit         │ │
│  │  - Version   │ │  - Metadaten  │ │  - Verfahren (Formulare,  │ │
│  └─────────────┘ └─────────────┘ │    Unterlagen, Links)     │ │
│                                      - Gültigkeitszeitraum    │ │
│                                      - Abdeckungsstatus       │ │
│                                      - Quellen (LeiKa, FIM)   │ │
└───────────────────────────────────────────────────────────────┘
                            ↑
                            │ (nur für Intake/Fallback)
                            ↓
┌───────────────────────────────────────────────────────────────┐
│                         LLM-LAYER (optional)                     │
│  - Freitext → strukturierte Daten (z. B. "ich bin schwanger" →  │
│    Lebenssituation="Schwangerschaft")                          │
│  - Fallback: Erklärungen in einfacher Sprache generieren       │
│  - EU-Modelle: Aleph Alpha, Mistral, Hugging Face (EU)          │
└───────────────────────────────────────────────────────────────┘