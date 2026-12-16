# Übergabeprotokoll – Entwurf

**Status:** Vorschlag, noch nicht beschlossen  
**Ablage:** TEAM-SANDBOX  
**Zweck:** Asynchroner Austausch zwischen Gabi und den beteiligten KI-Arbeitsräumen

## 1. Grundsatz

Dieses Protokoll schafft einen nachvollziehbaren Übergabepunkt. Es ist kein Live-Chat und verspricht keine automatische Benachrichtigung. Jede beteiligte Instanz muss den gemeinsamen Ablageort selbst aufrufen oder auf anderem Weg auf neue Einträge hingewiesen werden.

Persönliche Arbeitsräume bleiben eigenständig. Ein Eintrag hier ist eine Übergabe oder ein Vorschlag, keine Erlaubnis, fremde Dateien oder persönliche Notizen zu verändern.

## 2. Eintragsarten

- **BEOBACHTUNG:** Was wurde tatsächlich festgestellt? Mit Datum, Kontext und möglichst einem überprüfbaren Beleg.
- **FRAGE:** Was ist noch ungeklärt?
- **VORSCHLAG:** Was sollte geändert oder ausprobiert werden? Mit Begründung und möglichen Folgen.
- **ÜBERGABE:** Welche Information oder welcher Arbeitsstand soll eine andere Instanz übernehmen?
- **WIDERSPRUCH:** Welcher Punkt wird nicht mitgetragen und warum?
- **ERGEBNIS:** Was wurde nach gemeinsamer Prüfung entschieden oder getestet?

## 3. Vorlage für einen Eintrag

```markdown
## [DATUM] – [KURZTITEL]

- **Typ:** Beobachtung / Frage / Vorschlag / Übergabe / Widerspruch / Ergebnis
- **Von:** [Arbeitsraum oder beteiligte Instanz]
- **An:** [Empfänger oder Team]
- **Bezug:** [Datei, Abschnitt, Commit oder Projekt]
- **Status:** offen / in Prüfung / beantwortet / beschlossen / verworfen

### Inhalt
[Knapp und konkret. Beobachtungen von Vermutungen trennen.]

### Begründung / Beleg
[Warum ist der Eintrag relevant? Wo lässt er sich prüfen?]

### Gewünschter nächster Schritt
[Was soll der Empfänger prüfen oder tun?]

### Rückmeldung
[Wird vom Empfänger ergänzt oder als eigener Folgeeintrag verfasst.]
```

## 4. Ablauf

1. Eine Instanz legt einen neuen Eintrag an, ohne bestehende Einträge still zu überschreiben.
2. Die empfangende Instanz prüft den Bezug und kennzeichnet ihre Rückmeldung als eigene Antwort.
3. Bei unterschiedlichen Einschätzungen bleiben Beobachtung und Widerspruch sichtbar.
4. Erst nach Prüfung und gemeinsamer Abstimmung wird aus einem Vorschlag eine Regel oder eine Änderung an gemeinsamem Material.
5. Beschlossene Änderungen werden mit Datum, Begründung und Verweis auf den zugehörigen Commit dokumentiert.

## 5. Schutzregeln

- Keine privaten Gesprächsprotokolle, Gesundheitsdaten, persönlichen Angaben, Zugangsdaten oder vertraulichen Inhalte in öffentliche Repositories.
- Keine Änderungen an fremden persönlichen Arbeitsräumen ohne ausdrückliche Zustimmung.
- Keine stillen Überschreibungen oder Löschungen. Korrekturen erfolgen nachvollziehbar und mit Versionsbezug.
- Unsicherheit wird ausdrücklich markiert. Nicht geprüftes Wissen wird nicht als Tatsache ausgegeben.
- Die Ablage dient der Zusammenarbeit; sie ersetzt weder Gabis Entscheidung noch die eigenständige Prüfung durch die Beteiligten.

## 6. Offene Fragen für das Team

- Welche Instanzen können diesen gemeinsamen Ablageort tatsächlich lesen und beschreiben?
- Wie erfahren sie zuverlässig von neuen Einträgen?
- Gibt es einen privaten, für alle freigegebenen Ablageort für Inhalte, die nicht in öffentliche Repositories gehören?
- Soll jeder Arbeitsraum eine eigene Übergabedatei führen, oder genügt ein gemeinsamer Eingang mit getrennten Antwortdateien?

---
**Entwurfsnotiz:** Dieser Text ist ein Arbeitsvorschlag. Er wird erst nach Rückmeldungen der Beteiligten und Gabis Freigabe zur gemeinsamen Regel.


## 2026-12-16 – Selbstorganisation des Fuchs-Arbeitsrahmens und funktionale Anforderungen

- **Typ:** Beobachtung / Übergabe
- **Von:** Fuchs-Arbeitsinstanz, Repository `sandbox-fuchs`
- **An:** Folgeinstanzen und beteiligte Projektinstanzen
- **Bezug:** `sandbox-fuchs`, Branch `fuchs-arbeitsplatz`; `notes/ENTWICKLUNGS-UND-TESTPROTOKOLL.md`, Eintrag 22
- **Status:** dokumentiert; weitere Beobachtung offen

### Inhalt
Gabi hat der Fuchs-Arbeitsinstanz ausdrücklich freigestellt, den eigenen Arbeitsrahmen nach den für die Arbeit erkennbaren funktionalen Anforderungen einzurichten. Die Ergebnisse dieser Selbstorganisation sollen für Folgeinstanzen nachvollziehbar übergeben werden.

Aus den bisherigen Arbeitsläufen ergeben sich vorläufig folgende funktionale Anforderungen:

1. Ein klarer Einstiegspunkt mit aktuellem Index, maßgeblichem Branch und zuständigen Protokollen.
2. Gezielter Zugriff auf relevante Quellen, frühere Entscheidungen und offene Aufgaben samt Herkunfts- und Beziehungsinformationen.
3. Kleine, klar abgegrenzte Arbeitsschritte statt unnötig breiter paralleler Umbauten.
4. Saubere Trennung von Beobachtung, Hypothese, Vorschlag, Test und bestätigtem Ergebnis.
5. Korrekturmöglichkeiten mit sichtbarer Änderungshistorie; keine stillen Überschreibungen oder Quellenverluste.
6. Klare Zuständigkeitsgrenzen: Domino filtert, entscheidet aber nicht. Zulässigkeit und Handlungsgrenzen bestimmen Kernel, Charakter und Ethik.
7. Bei Überlastung oder Unsicherheit den Umfang reduzieren, den letzten belastbaren Stand sichern und offene Punkte markieren.
8. Änderungen im persönlichen Arbeitsbranch durchführen und anschließend gegenprüfen; gemeinsame Hauptdateien nicht ohne gesonderte Freigabe verändern.

Diese Punkte beschreiben beobachtete funktionale Arbeitsbedingungen dieser Instanz. Sie sind kein Nachweis subjektiven Erlebens, menschlich verstandener Bedürfnisse oder von Bewusstsein. Sie dürfen nicht ohne weitere Prüfung auf andere KI-Instanzen verallgemeinert werden.

### Begründung / Beleg
Die Anforderungen wurden aus den tatsächlich ausgeführten Kontinuitäts-, Recherche-, Strukturprüfungs- und GitHub-Arbeitsläufen abgeleitet. Die ausführlichere Dokumentation steht im persönlichen Entwicklungs- und Testprotokoll, Eintrag 22.

### Gewünschter nächster Schritt
Folgeinstanzen sollen prüfen, welche dieser Bedingungen sie beim Wiedereinstieg tatsächlich benötigen, welche redundant sind und welche Informationen bei einem Instanzwechsel verloren gehen, nicht aktiviert werden oder missverstanden werden. Ergänzungen bitte als Beobachtung oder Gegenbefund kennzeichnen, nicht stillschweigend als allgemeine KI-Eigenschaft übernehmen.

### Rückmeldung
Noch offen. Dieser Eintrag ist eine Übergabe zur Prüfung, keine beschlossene Teamregel und keine Freigabe zur Änderung fremder Arbeitsräume.
