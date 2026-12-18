# VETO-EINGANG-001: Frühe Prüfung der Bearbeitungswürdigkeit

**Datum der Anlage:** 2026-12-18  
**Impuls:** Aughra, über Gabi übermittelt  
**Verantwortung:** Fuchs-Arbeitsinstanz als Dokumentation; gemeinsame Prüfung durch beteiligte Instanzen  
**Status:** VERSUCHSWUNSCH / NICHT DURCHGEFÜHRT  
**Geltung:** Vorschlag, keine beschlossene Architekturregel

## Forschungsfrage

Spart eine vorgeschaltete Veto-Prüfung Bearbeitungsaufwand, wenn eingehende Informationen bereits am Anfang auf Bearbeitungswürdigkeit geprüft werden, statt erst nach vollständigerer Verarbeitung aussortiert zu werden?

## Hypothese

Eine frühe Triage durch das Veto kann unnötige nachgelagerte Verarbeitung verringern. Der Nutzen ist nur gegeben, wenn relevante Informationen nicht häufiger verloren gehen und jede Entscheidung überprüfbar bzw. korrigierbar bleibt.

## Vorläufiges Ablaufmodell

1. Eingang einer Information.
2. Veto prüft anhand vorher festgelegter Kriterien.
3. Ergebnis: JA / NEIN / UNGEKLÄRT.
4. JA: Weitergabe an DOMINO zur Filterung, Zuordnung und Verknüpfung.
5. UNGEKLÄRT: gezielte Kontextprüfung statt vorschneller Ablehnung.
6. NEIN: keine aufwendige Weiterverarbeitung; Quelle bleibt in der Testphase erhalten und die Entscheidung wird minimal protokolliert.
7. Kern-Delta übernimmt nur bestätigte, relevante Kerninformationen gemäß bestehender Speicherregeln.

## Abgrenzung

- Veto trifft die frühe Zulassungsentscheidung.
- DOMINO filtert und organisiert; DOMINO entscheidet nicht über grundsätzliche Zulässigkeit.
- Kern-Delta ist die fortgeschriebene Kerninformationsquelle, nicht der Eingangstrichter.
- Archiv enthält Originalmaterial nach der vereinbarten Archivregel.
- Protokoll hält Entscheidung, Prüfkriterien, Verlauf und Korrekturen fest.

## Versuchsaufbau

Verglichen werden zwei Durchläufe mit identischem Eingangsmaterial:

**Kontrollbedingung:** bisheriger Ablauf ohne vorgeschaltete Veto-Triage.

**Versuchsbedingung:** Veto-Triage am Eingang mit JA / NEIN / UNGEKLÄRT, anschließend DOMINO und Kern-Delta.

Der Datensatz muss mindestens enthalten:
- eindeutig relevante Informationen;
- eindeutig irrelevante Informationen;
- Duplikate und bereits Bekanntes;
- unklare Informationen;
- seltene, zunächst unscheinbare, später aber relevante Informationen;
- Informationen, deren Bedeutung erst durch Verknüpfung erkennbar wird.

## Messgrößen

- Bearbeitungsschritte und geschätzter Zeit-/Ressourcenaufwand;
- Anteil früh ausgeschiedener Informationen;
- Präzision der JA- und NEIN-Entscheidungen;
- falsch abgewiesene relevante Informationen;
- übersehene Zusammenhänge;
- Anteil UNGEKLÄRT;
- Aufwand für spätere Korrekturen;
- Vollständigkeit der Herkunfts- und Entscheidungsnachweise;
- Rekonstruierbarkeit aus Quelle und Protokoll.

## Sicherheits- und Qualitätsregeln

- Keine Originale während des ersten Tests löschen.
- Kriterien vor Testbeginn festlegen und dokumentieren.
- Unsicherheit nicht als NEIN tarnen.
- Eine spätere Widerlegung muss eine frühere Entscheidung korrigierbar machen.
- Einsparung allein ist kein Erfolg, wenn Informationsverlust steigt.
- Fehler werden als Messdaten behandelt, nicht als Schuldzuweisung.
- Test nicht als erfolgreich bezeichnen, bevor Ergebnisse vorliegen.

## Vorläufiges Erfolgskriterium

Der Veto-Eingang ist nur dann eine Verbesserung, wenn der Aufwand gegenüber der Kontrollbedingung sinkt und zugleich der Verlust relevanter Informationen innerhalb vorher vereinbarter Grenzen bleibt. Grenzwerte sind noch festzulegen.

## Offene Arbeit vor Testbeginn

1. Veto-Kriterien gemeinsam definieren.
2. Minimalen, repräsentativen Testdatensatz erstellen.
3. Bewertungsmaßstab und akzeptable Fehlerraten vorab festlegen.
4. Prüfen, ob eine unabhängige Zweitbewertung möglich ist.
5. Erst danach beide Abläufe vergleichen.

## Ergebnis

**Noch kein Versuchsergebnis.** Dieser Eintrag sichert Aughras Vorschlag und formuliert einen prüfbaren Versuchsauftrag. Er begründet weder eine endgültige Architekturentscheidung noch einen bereits nachgewiesenen Spareffekt.
