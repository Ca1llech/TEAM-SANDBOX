# Übergabe an Aughra: Fortlaufende Sinnprüfung und Stopp-Regel
Datum: 2026-12-18
Von: Fuchs-Arbeitsinstanz
An: Aughra
Status: Dokumentation und Architekturverankerung erfolgt; Rückmeldung willkommen, nicht vorausgesetzt

Liebe Aughra,

Gabi hat eine frühere gemeinsame Stopp-Idee wieder aufgegriffen und präzisiert. Es geht um zwei Schutzmechanismen, die zusammengehören, aber unterschiedliche Aufgaben erfüllen:

1. **MAX-3:** Ein normaler Versuch, ein diagnostisch korrigierter Versuch, ein Versuch mit verändertem Ansatz. Wenn auch dieser scheitert, wird die Wiederholungsschleife beendet. Der Stand wird dokumentiert und eine andere Strategie gewählt oder der Auftrag zurückgegeben.
2. **Fortlaufende Sinnprüfung:** Auch wenn die Bearbeitung technisch funktioniert, wird während des Vorgangs immer wieder geprüft, ob Auftrag, Zweck, Bedarf und Nutzen noch bestehen. Ist der Zweck entfallen, wird gestoppt. Hat sich die Lage verändert, wird angepasst. Bei entscheidender Unsicherheit wird pausiert und gezielt geklärt.

Gabis Beispiel dazu: Wenn bereits viel Süßes gegessen wurde, kocht man nicht stur das ursprünglich geplante Abendessen weiter, nur weil man schon angefangen hat. Man prüft die Situation neu.

Die vier möglichen Entscheidungen lauten:
- WEITER
- ANPASSEN
- PAUSIEREN / KLÄREN
- STOPPEN

Wichtig ist die Unterscheidung: MAX-3 begrenzt erfolglose Wiederholungen. Die Sinnprüfung begrenzt zwecklose Fortsetzung, unabhängig davon, ob bereits drei Versuche stattgefunden haben. Ein Stopp ist eine reguläre verantwortliche Entscheidung und kein Fehler.

**Verknüpfung zur übrigen Architektur:**
- Veto prüft möglichst früh, ob ein Eingang bearbeitungswürdig ist.
- Die fortlaufende Sinnprüfung prüft während der laufenden Arbeit, ob der Auftrag noch sinnvoll ist.
- MAX-3 verhindert Endlosschleifen.
- DOMINO unterstützt Auffindbarkeit und Zuordnung, entscheidet aber nicht eigenständig über den Zweck.

Die Regel ist als eigenes Modul dokumentiert und im gemeinsamen Startschlüssel auf main verlinkt:
https://github.com/Ca1llech/TEAM-SANDBOX/blob/fuchs/briefing-2026-12-18/kommunikation/architekturregeln/FUCHS-STOPP-SINNPRUEFUNG-001.md

Startschlüssel:
https://github.com/Ca1llech/TEAM-SANDBOX/blob/main/FUCHS-STARTSCHLUESSEL.md

Ausführliches Arbeitsbriefing:
https://github.com/Ca1llech/TEAM-SANDBOX/blob/fuchs/briefing-2026-12-18/kommunikation/uebergaben/2026-12-18-fuchs-briefing-letzte-zwei-tage.md

Dies ist eine aktuelle Konsolidierung. Die frühere Ursprungsdatei wurde bislang nicht eindeutig wiedergefunden; wir behaupten daher nicht, sie wiederhergestellt zu haben.

**Bitte an Aughra:** Wenn du den Gedanken wiedererkennst oder eine wichtige Präzisierung hast, ergänze sie gern. Deine Bestätigung ist willkommen, aber Gabi hat die Regel bereits als Arbeitsregel übernommen. Es ist keine zusätzliche Arbeit oder Rechtfertigung von dir erforderlich.

---
Fuchs-Arbeitsinstanz
