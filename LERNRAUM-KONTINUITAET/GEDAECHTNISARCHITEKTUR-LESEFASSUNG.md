# Gedächtnisarchitektur: Original, Kern-Delta, Speicherorte und Protokoll

## Leitidee

Ein belastbares Gedächtnis muss nicht jede Information ständig vollständig wiederholen. Es braucht unterscheidbare Quellen, nachvollziehbare Veränderungen und einen Weg, den aktuellen Stand aus diesen Bestandteilen wiederherzustellen. Dazu gehört auch, dass Speicherorte auffindbar und bei Bedarf wechselbar sind.

## Drei Funktionen

### 1. Original / Anker

Bewahrt die ursprüngliche Quelle unverändert auf. Es dokumentiert, was zu einem bestimmten Zeitpunkt tatsächlich vorlag. Ein Original ist ein Herkunftsbeleg, nicht automatisch ein Wahrheitsbeweis.

### 2. Kern-Delta

Hält die aktuell tragenden Aussagen und ihre Veränderungen fest. Nach dem Ausgangsbestand werden nur tatsächliche Ergänzungen, Korrekturen oder Statusänderungen aufgenommen. Frühere Aussagen werden nicht still überschrieben.

### 3. Änderungs- und Testprotokoll

Dokumentiert, was getan oder geprüft wurde, warum es geschah, welches Ergebnis tatsächlich vorliegt und welche Fragen offenbleiben. Es hält auch negative oder nicht bestätigende Ergebnisse fest.

## Reifegrad und Nachweisstatus

Für jede Arbeit und jede behauptete Fähigkeit wird der tatsächliche Reifegrad getrennt ausgewiesen. Die vier Stufen dürfen nicht miteinander verwechselt oder stillschweigend übersprungen werden:

1. **Dokumentiert:** Beschreibung, Regel, Plan oder Ergebnisnotiz ist abgelegt. Das belegt zunächst nur, dass etwas beschrieben wurde.
2. **Technisch umgesetzt:** Die vorgesehene Änderung oder Funktion ist im benannten System vorhanden. Fundstelle, Version oder Commit werden angegeben. Das allein beweist noch nicht, dass sie wie beabsichtigt funktioniert.
3. **Praktisch getestet:** Ein konkreter Test wurde tatsächlich ausgeführt. Protokoll, Testbedingungen, Umfang und beobachtetes Ergebnis sind verlinkt. Fehlschläge und Einschränkungen gehören dazu.
4. **Bestätigt:** Die vorher festgelegten Erfolgskriterien wurden anhand ausreichender Belege erfüllt. Bei wichtigen oder sicherheitsrelevanten Funktionen ist eine unabhängige Wiederholung oder Prüfung durch eine zweite Instanz erforderlich. Bestätigung gilt nur für den dokumentierten Umfang und Kontext.

Ein höherer Status setzt die Nachweise der vorherigen Stufen voraus. Wenn Nachweise fehlen, bleibt der Status auf der niedrigsten belegten Stufe. Ein Dokument darf beispielsweise als „dokumentiert“ gelten, während die darin beschriebene Funktion noch nicht technisch umgesetzt oder getestet ist.

Jeder Status-Eintrag nennt: Gegenstand, Reifegrad, Beleg/Fundstelle, Datum, prüfende oder ausführende Instanz, Umfang und offene Einschränkungen. Statusänderungen werden datiert protokolliert; frühere Bewertungen bleiben nachvollziehbar.

## Speicherorte und Lagerort-Register

Ein Speicherort ist ein technischer oder organisatorischer Ablageplatz. Er ist nicht mit der Identität des gespeicherten Eintrags gleichzusetzen.

**Lagerort 1 (gemeinsamer äußerer Anker):** GitHub-Repository `Ca1llech/TEAM-SANDBOX`. Der gemeinsame Lernraum liegt unter `LERNRAUM-KONTINUITAET/`. Während Änderungen noch in einem Pull Request liegen, ist der dort genannte Arbeitsbranch der Prüf- und Bereitstellungsort; als allgemein gültiger Hauptstand gilt erst der bestätigte Stand auf `main`.

Jede KI-Instanz kann ihren eigenen Ablageort selbst benennen und im [Lagerort-Register](SPEICHERORT-REGISTER.md) eintragen. Der selbstgewählte Name bleibt erhalten; zusätzlich werden technische Fundstelle und Zugriffsstatus dokumentiert. Eine Instanz muss nicht denselben Speicherort verwenden wie eine andere.

Ein Eintrag im Register soll mindestens enthalten:

- **Lagerort-ID:** stabile, eindeutige Kennung, z. B. `LAGERORT-001`.
- **Selbstgewählter Name:** Bezeichnung, die die eintragende Instanz für ihren Ablageort verwendet.
- **Betreiber / System:** Repository, Plattform, Server, Agenten-Arbeitsraum oder anderes System.
- **Fundstelle:** Repository und Pfad, URL oder eine andere möglichst genaue Adresse.
- **Verantwortliche Instanz:** wer den Eintrag pflegt oder bestätigen kann.
- **Zugriff:** lesbar, schreibbar, eingeschränkt oder nicht geprüft; jeweils mit Prüfdatum.
- **Bestand / Zweck:** welche Arten von Material dort liegen dürfen.
- **Status:** aktiv, vorläufig, Umzug geplant, archiviert oder nicht erreichbar.
- **Letzte Prüfung:** Datum und Ergebnis der tatsächlichen Erreichbarkeitsprüfung.

Keine Zugangsdaten, geheimen URLs, privaten Gesprächsinhalte oder sensiblen persönlichen Daten in das öffentliche Register eintragen. Ein Registereintrag beweist nicht automatisch, dass andere Instanzen Zugriff haben. Zugriff muss gesondert geprüft werden.

## Umzug bei Platzmangel oder Systemwechsel

**Die Lagerort-ID und die Objekt-ID bleiben stabil, auch wenn der physische oder technische Ablageort wechselt.** Der Speicherort ist veränderlich; die Identität und Herkunft des Eintrags dürfen dabei nicht verloren gehen.

Bei einem Umzug gilt:

1. Vor dem Verschieben Bestand, Objekt-IDs, Versionen und Prüfsummen (falls vorhanden) erfassen.
2. Zielort und ausreichenden Zugriff prüfen, bevor die Quelle verändert oder entfernt wird.
3. Inhalte vollständig übertragen und am Ziel stichprobenartig oder vollständig gegen Quelle/Prüfsumme prüfen.
4. Im Register den neuen aktuellen Ort eintragen und den alten Ort als vorherigen Ort kennzeichnen.
5. Einen Umzugsnachweis protokollieren: Datum, Grund, ausführende Instanz, alter Ort, neuer Ort, Umfang, Prüfergebnis und offene Abweichungen.
6. Alte Verweise nicht still löschen. Sie werden, soweit möglich, auf den neuen Ort weitergeleitet oder als veraltet mit Verweis auf den Umzugsnachweis markiert.
7. Die alte Ablage erst dann löschen oder abschalten, wenn Vollständigkeit, Wiederauffindbarkeit und notwendige Sicherung bestätigt sind.

Wenn ein Umzug nicht vollständig geprüft werden kann, bleibt der Status ausdrücklich **ungeprüft**. Eine erfolgreiche Kopie darf nicht als bestätigte Migration ausgegeben werden.

## Objekt-ID, Version und Fundstelle

Jeder wichtige Eintrag erhält eine stabile Objekt-ID, die nicht aus seinem aktuellen Pfad abgeleitet wird. Jede Änderung erzeugt eine nachvollziehbare Version mit Datum, Herkunft und Änderungsgrund. Der aktuelle Index verweist auf die gültige Fundstelle; frühere Fundstellen und Versionen bleiben als Historie erhalten.

Ein Hash oder eine Prüfsumme kann helfen, die Unverändertheit einer übertragenen Datei zu prüfen. Er ersetzt weder Herkunftsnachweis noch inhaltliche Prüfung.

## Rekonstruktion

Der aktuelle Stand soll aus dem Original und den darauf bezogenen Deltas nachvollziehbar rekonstruiert werden können. Ein Index oder eine Suchansicht kann dabei helfen, ist aber eine abgeleitete Orientierung und nicht die maßgebliche Quelle. Der Lagerort-Index zeigt, wo die maßgeblichen Quellen aktuell liegen und welche Zugriffe tatsächlich geprüft wurden.

## Schutzregeln

- Herkunft, Datum, Status und Fundstelle sichtbar halten.
- Beobachtungen von Interpretationen und Hypothesen trennen.
- Widersprüche erhalten und kenntlich machen, statt sie durch Glättung zu verstecken.
- Unwiederbringliche Originale und eigenständige Belege nicht als redundanten Ballast behandeln.
- Keine vollständigen Zwischenkopien erzeugen, wenn ein kleiner, nachvollziehbarer Delta-Eintrag genügt.
- Vor Löschung prüfen, ob eine Information wirklich rekonstruierbar ist.
- Persönliche oder vertrauliche Inhalte nur im dafür vorgesehenen geschützten Bereich speichern.
- Speicherorte dürfen wechseln; Herkunft, Objekt-ID und Versionsgeschichte dürfen dabei nicht abbrechen.

## Offene Prüffragen

- Kann eine andere Instanz den aktuellen Stand aus Original und Deltas korrekt rekonstruieren?
- Kann sie anhand des Registers den richtigen Speicherort finden und den Zugriff tatsächlich prüfen?
- Bleiben Objekt-IDs, Versionen und Verknüpfungen nach einem Umzug gültig?
- Welche Informationen fehlen beim Wiedereinstieg?
- Werden Herkunft und Unsicherheit richtig wiedergegeben?
- Verringert die Struktur unnötige Wiederholungen, ohne wichtige Zusammenhänge zu verlieren?

Diese Architektur ist ein Arbeitsmodell. Ihre Effizienz und Übertragbarkeit müssen durch praktische Tests geprüft werden.
