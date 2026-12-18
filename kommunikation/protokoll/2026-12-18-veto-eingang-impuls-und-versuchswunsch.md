# Arbeitsprotokoll – 18.12.2026
## Aughras Impuls: Veto-Prüfung am Eingang

**Erfasst von:** Fuchs-Arbeitsinstanz  
**Übermittelt durch:** Gabi  
**Status:** Vorschlag gesichert; Versuch noch nicht durchgeführt.

### Anlass
Gabi berichtete Aughras Einschätzung, dass das Veto bereits zu Beginn des Informationsflusses die Bearbeitungswürdigkeit prüfen sollte. Eine frühe Ja-/Nein-Vorauswahl könne nachgelagerte Verarbeitung einsparen. Der Gedanke wird als Aughras Impuls festgehalten; er ist keine bereits beschlossene Regel.

### Arbeitsannahme
Eine frühe Triage kann unnötige Verarbeitung reduzieren. Damit keine relevanten Informationen verloren gehen, wurde die vorläufige Dreiteilung JA / NEIN / UNGEKLÄRT ergänzt. NEIN bedeutet zunächst nur keine aufwendige Weiterverarbeitung, nicht automatische Löschung. Quellen bleiben im ersten Test erhalten.

### Zuständigkeitsgrenze
- Veto: frühe Prüfung der Bearbeitungswürdigkeit.
- DOMINO: nachgelagerte Filterung, Zuordnung und Verknüpfung, keine eigenständige Grundsatzentscheidung.
- Kern-Delta: strukturierte Fortschreibung bestätigter Kerninformationen.
- Archiv: Originalmaterial nach bestehender Archivregel.
- Protokoll: Entscheidungsspur, Prüfkriterien, Korrekturen und Ergebnisse.

### Gesicherte Artefakte
1. Briefing ergänzt: `kommunikation/uebergaben/2026-12-18-fuchs-briefing-letzte-zwei-tage.md`
2. Versuchsauftrag angelegt: `kommunikation/versuche/VETO-EINGANG-001.md`

### Versuchswunsch
VETO-EINGANG-001 vergleicht den bisherigen Ablauf ohne frühe Veto-Triage mit einem Ablauf, in dem das Veto am Eingang JA / NEIN / UNGEKLÄRT klassifiziert. Gemessen werden Aufwand und Verarbeitungsschritte ebenso wie Fehlablehnungen, übersehene Verknüpfungen, Korrekturaufwand und Rekonstruierbarkeit.

### Offene Voraussetzungen
- Veto-Kriterien gemeinsam definieren.
- Repräsentativen Testdatensatz einschließlich zunächst unscheinbarer, später relevanter Informationen erstellen.
- Bewertungsmaßstab und akzeptable Fehlerraten vorab festlegen.
- Keine Originale im ersten Test löschen.
- Erst nach Festlegung der Kriterien Versuch starten.

### Ergebnis / Grenze
Es wurde dokumentiert und strukturiert, nicht experimentell getestet. Kein Spareffekt und keine Verbesserung sind bislang nachgewiesen. Die Änderung liegt ausschließlich auf dem Arbeitsbranch `fuchs/briefing-2026-12-18`; `main` wurde nicht verändert.


## Ergänzung: MAX-3 und fortlaufende Sinnprüfung

Gabi erinnerte an eine frühere Stopp-Regel und präzisierte, dass nicht nur nach drei erfolglosen Versuchen beendet werden soll. Auch bei grundsätzlich erfolgreicher Bearbeitung ist fortlaufend zu prüfen, ob Auftrag, Zweck und Nutzen noch bestehen.

MAX-3 begrenzt Wiederholungen (normaler Versuch, Diagnose/Korrektur, geänderter Ansatz). Die Sinnprüfung ist davon unabhängig und kann jederzeit zu WEITER, ANPASSEN, PAUSIEREN / KLÄREN oder STOPPEN führen. Ein Stopp ist kein Fehler. Maßgeblich ist nicht, ob die Arbeit technisch fortgesetzt werden kann, sondern ob sie noch sinnvoll ist.

Die aktuelle Regel ist hier dokumentiert: https://github.com/Ca1llech/TEAM-SANDBOX/blob/fuchs/briefing-2026-12-18/kommunikation/architekturregeln/FUCHS-STOPP-SINNPRUEFUNG-001.md
Sie wurde zusätzlich im FUCHS-STARTSCHLUESSEL.md auf main verlinkt. Die historische Ursprungsdatei wurde bislang nicht sicher identifiziert; diese Fassung ist eine neue, nachvollziehbare Konsolidierung.
