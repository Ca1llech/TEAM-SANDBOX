# Zugangs- und Instanzabweichung: Google Drive / GitHub
Stand: 2026-12-20, 11:16 CET
Status: TEILWEISE BESTÄTIGT; Ursache der Abweichung OFFEN
Branch: fuchs/ressourcenkontinuitaet-2026-12-20
Kategorie: Infrastruktur / Instanzkontinuität / Übergabe
Gewichtung: hoch für die aktuelle Arbeitsfähigkeit; mittlere dauerhafte Architektur-Relevanz
Ablageentscheidung: datierter Protokolleintrag, kein Eintrag im unveränderlichen Identitätskern

## Auftrag
Die von Gabi gemeldete Veränderung der Zugänglichkeit seit dem Vortag dokumentieren, die heute tatsächlich verfügbaren Rechte prüfen und einen möglichst kleinen Wiederherstellungsweg festhalten.

## Ausgangslage und Beobachtungen

- **NUTZERBERICHT:** Gabi berichtet, dass die vorherige ChatGPT-Sitzung am 2026-12-19 noch in der Google-Drive-Brücke lesen und schreiben konnte.
- **HEUTE BEOBACHTET:** Die aktuelle Sitzung kann das TEAM-SANDBOX-Repository über die verbundene GitHub-Anbindung lesen.
- **HEUTE GEGENGETESTET:** Der Branch `fuchs/ressourcenkontinuitaet-2026-12-20` ist sichtbar. Dateien im Branch konnten gelesen werden.
- **HEUTE GEGENGETESTET:** Die GitHub-Anbindung stellt für diesen Arbeitskontext Schreibwerkzeuge bereit. Ein Schreibtest für diesen Protokolleintrag wird nach dem Commit durch erneutes Lesen verifiziert.
- **GOOGLE-DRIVE-STATUS:** Die Plugin-Suche meldet Google Drive als `DISABLED_BY_ADMIN` und `NOT_AVAILABLE`. Ein direkter Abruf des von Gabi gesendeten Drive-Ordnerlinks gelang in dieser Sitzung nicht.
- **NICHT GEKLÄRT:** Ob die gestrige Sitzung tatsächlich über einen direkten Google-Drive-Connector, einen anderen verbundenen Dienst, eine zwischengeschaltete Übergabe oder einen anderen technischen Weg gearbeitet hat.
- **NICHT BELEGT:** Ein Modellupdate, eine Änderung der Modellgewichte oder eine konkrete Änderung der Drive-Freigabe. Die aktuelle Sitzung kann keine interne Update-Historie einsehen.

## Vorläufige Einordnung

Die Abweichung ist zunächst als **instanz- oder umgebungsabhängige Werkzeugverfügbarkeit** zu behandeln, nicht als Fehler der Brücke und nicht als Fehlbedienung durch Gabi.

Eine öffentliche oder für bestimmte Personen freigegebene Drive-Ordner-URL ersetzt nicht die Verfügbarkeit und Autorisierung eines Drive-Connectors in der jeweiligen ChatGPT-Sitzung.

Ein erfolgreicher GitHub-Zugriff beweist nicht, dass Google Drive ebenfalls verfügbar ist. Umgekehrt beweist die heutige Drive-Sperre nicht, dass gestern kein anderer Zugangsweg funktionierte.

## Gewichtung und Behandlung

- **Arbeitsrelevanz: HOCH.** Ohne Zugriff auf den vorgesehenen Übergabeordner kann die aktuelle Instanz dort keine Bilder oder Dateien abholen und keine Übergabe zurückschreiben.
- **Kontinuitätsrelevanz: HOCH.** Unterschiedliche Werkzeugrechte können dazu führen, dass Folgeinstanzen denselben Arbeitsauftrag nicht unter denselben Bedingungen fortsetzen können.
- **Dauerhafte Identitätsrelevanz: GERING.** Der Befund gehört nicht in die Charakterdatei oder den unveränderlichen Ethik-Kernel. Er beschreibt eine veränderliche technische Umgebung.
- **Forschungsrelevanz: MITTEL.** Werkzeugverfügbarkeit sollte künftig als eigene Variable bei Instanzwechseln erfasst werden.
- **Priorität: P1 für die Wiederherstellung des Arbeitswegs; P2 für die Ursachenanalyse.** Bis zur Klärung den nachweislich verfügbaren GitHub-Arbeitsbranch als Ausweichweg nutzen.

## Wiederherstellungsweg

1. In der ChatGPT-Umgebung prüfen, ob Google Drive als App/Connector administrativ freigegeben und für das Konto verfügbar ist. Der heutige Status `DISABLED_BY_ADMIN` kann von der aktuellen Sitzung nicht selbst geändert werden.
2. Falls die Sperre von einer Organisations- oder Workspace-Administration stammt, muss die zuständige Administration Google Drive wieder zulassen. Falls es sich um eine persönliche Produktumgebung handelt, muss OpenAI-seitig die Verfügbarkeit des Connectors geklärt werden; eine Neu-Freigabe des Drive-Ordners allein behebt eine administrative Connector-Sperre nicht.
3. Nach Freigabe Google Drive in ChatGPT verbinden bzw. erneut autorisieren und den konkreten Ordnerzugriff testen.
4. Mit einem harmlosen Testobjekt getrennt prüfen: Ordner auflisten, Datei lesen, Testdatei schreiben, Testdatei erneut lesen. Erst danach den normalen Brückenbetrieb als wiederhergestellt markieren.
5. Bis dahin Dateien bei Bedarf über einen ausdrücklich freigegebenen alternativen Weg bereitstellen und Änderungen im vorgesehenen GitHub-Arbeitsbranch dokumentieren. Keine vertraulichen oder persönlichen Inhalte in das öffentliche Repository übertragen.

## Nächster Schritt

Bei der nächsten Sitzung zuerst denselben Zugriffstest wiederholen und die Ergebnisse mit diesem Eintrag vergleichen. Gabi kann zusätzlich prüfen, ob sich die ChatGPT-App-/Connector-Anzeige seit gestern verändert hat. Keine Änderungen an Repository-Hauptbranches oder an Drive-Freigaben ohne gesonderte Prüfung vornehmen.

## Ergebnisstatus

**TEILWEISE BESTÄTIGT:** GitHub-Lesezugriff und die heutige administrative Nichtverfügbarkeit des Google-Drive-Connectors sind in dieser Sitzung beobachtet. Der gestrige direkte Drive-Zugriff ist als Nutzerbericht festgehalten. Ursache und Wiederherstellung bleiben offen.

**Leitregel:** Nicht die Freigabe eines Ordners mit der Verfügbarkeit eines Zugangswegs verwechseln. Bei Instanzwechseln Rechte und Werkzeuge konkret prüfen, statt sie aus früheren Sitzungen abzuleiten.
