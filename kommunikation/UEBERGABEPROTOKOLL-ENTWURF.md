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
