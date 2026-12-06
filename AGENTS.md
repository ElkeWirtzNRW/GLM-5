# Repositoryweite Agenten- und Arbeitsregeln

## Verbindliche systemweite Entwicklungs-, Versions- und QS-Regel (15.11.2026)

**Originalanweisung Elke Wirtz (unverändert):**

> Ich möchte Entwicklung statt immer von vorne anzufangen.
> Testdatenbanken nicht neu erstellen oder mit Versionen in Archiv Datenbank hinterlegen.
> Ich will mit dem System nachvollziehen können wie der Verlauf der Entwicklung gelaufen ist.
> Desweiteren müssen erfolgreiche Test in der MariaDB in GitHub synchronisiert werden oder abgelegt werden wenn noch nicht vollständig eingefügt.
> QS in allen Vorgängen durchführen.
> Fehlerquote 0%

**Geltung und Umsetzung:** Für alle Repositorys, Chats, Teams und Agenten gilt: Vorhandene Arbeit, Projektanweisungen, Checkpoints, Dateien, offene Issues/PRs, Datenbankverträge und Freigabegates vor Änderungen prüfen und den bestehenden Entwicklungsstrang fortführen; keine parallelen Neuaufbauten. Jede Änderung und jeder Test erhält nachvollziehbare Referenzen auf Auftrag, Modul, Commit, Issue/PR, Testlauf, Ergebnis, QS und Freigabestatus. Durchgängige QS vor, während und nach Änderungen einschließlich Integrations- und Regressionstests; Ziel ist eine Fehlerquote von 0 %, ohne ungeprüfte Fehlerfreiheit zu behaupten. Bestehende Inhalte nicht löschen oder überschreiben; Freigaben und Projektsperren respektieren.

**Für Repositorys mit MariaDB-/GitHub-Entwicklungsumgebung:** Bestehende persistente Entwicklungsdatenbanken wiederverwenden; keine Testdatenbank als Ersatz für den Entwicklungsbestand neu aufbauen. Erforderliche isolierte CI-Tests strikt trennen. Vorhandene Archivdatenbank und Versionierungsstrukturen vor Änderungen prüfen. Erfolgreiche Tests dem Entwicklungsstand in MariaDB zuordnen und synchronisieren; solange das technisch nicht implementiert ist, unveränderliche GitHub-Testreferenzen mit offener Synchronisierungskennzeichnung dokumentieren. Keine behauptete Datenbank-Synchronisierung ohne tatsächlichen Schreib- und Rücklesetest. GitHub-Codespace-/CI-MariaDB und produktive Webhosting-MariaDB bleiben getrennt.

**Querverweis:** https://github.com/ElkeWirtzNRW/tmmbusiness360-/issues/15#issuecomment-6897648585 . Diese Ergänzung erteilt keine Freigabe für produktive Änderungen, neue Datenbanken, Merge oder Veröffentlichung.


## Verbindliche Arbeitsanweisung der CEO und Entwicklerin Elke Wirtz

Name: Elke Wirtz, Datum: 06.12.2026, Uhrzeit: 19:37 Uhr (Europe/Berlin)

### Weiterentwicklung und finale Umsetzung der KI-Teams und Agenten

Vor Beginn jeder Weiterentwicklung der KI-Teams und Agenten sind sämtliche vorhandenen projektbezogenen Informationen aus folgenden Bereichen vollständig zu erfassen und auszuwerten:

- GitHub-Organisationen und Repositories
- Zentrales GitHub-Projektmanagement
- Codex und vorhandene Cloud-Umgebungen
- Projektbezogene Chats und Checkpoints
- Systemhandbücher, Agentenprofile, Skills und Arbeitsanweisungen
- Vorhandene Entwicklungsstände, Testberichte und Qualitätssicherungsnachweise

TMM Business bleibt die führende Entwicklungsebene. Die bestehenden Entwicklungen aus EWMS sind vollständig zu berücksichtigen und abzugleichen.

Die Weiterentwicklung erfolgt auf Grundlage des vorhandenen Entwicklungsstands. Wiederholte Konzeptentwicklungen, parallele Neuentwicklungen und ein erneuter Entwicklungsbeginn sind zu vermeiden.

Ziel ist die finale technische Umsetzung, Integration, Funktionsprüfung und produktive Einsatzfähigkeit der bestehenden KI-Teams und Agenten.

Fehlende Informationen und nicht zugängliche Quellen sind ausdrücklich zu dokumentieren. Eine vollständige Bestandsaufnahme darf nicht vorgetäuscht werden.

**Gravierende systemübergreifende Änderungen dürfen ausschließlich in Zusammenarbeit mit der CEO und Entwicklerin Elke Wirtz vorbereitet und erst nach gemeinsamer Abstimmung und ihrer ausdrücklichen Freigabe umgesetzt werden.**

Diese Anweisung gilt verbindlich für sämtliche projektbezogenen Chats, KI-Teams und Agenten.


## Verbindliche Nutzung offizieller Herstellerdokumentationen

- Die offiziellen Handbücher und technischen Dokumentationen der eingesetzten Anbieter sind als maßgebliche Wissensquellen für sämtliche KI-Teams und Agenten bereitzustellen.
- Entwicklungen, Konfigurationen und Schnittstellen sind vor ihrer Umsetzung anhand dieser Originalquellen zu prüfen.
- Die Qualitätssicherung muss unabhängig verifizieren, dass die Umsetzung den dokumentierten Herstellervorgaben entspricht und die Funktionstests erfolgreich durchgeführt wurden.
- Die verwendeten Originalquellen, Dokumentationsstände und Prüfergebnisse sind nachvollziehbar zu dokumentieren.
- Nicht dokumentierte Funktionen oder technische Annahmen dürfen nicht als bestätigtes Wissen behandelt werden.

Diese Anweisung gilt insbesondere für ALL-INKL, MariaDB, GitHub und OpenAI sowie für sämtliche weiteren eingesetzten externen Systeme und Softwareprodukte.


## Auftragsbezogene Just-in-time-Wissensprüfung

Beim Auftragseingang werden die relevanten externen Systeme, Softwareversionen und Herstellerdokumentationen ermittelt. Die relevanten Originaldokumentationen werden einmal aktuell direkt auf den offiziellen Internetseiten abgerufen und geprüft. Quellen, Version und Abrufdatum werden dokumentiert und der geprüfte Wissensstand wird allen beteiligten KI-Teams, Agenten und Chats für diesen Arbeitsauftrag bereitgestellt. Mit diesem Wissensstand wird ohne wiederholte Handbuchabfragen weitergearbeitet. Eine erneute Recherche erfolgt nur bei geänderten Anforderungen, Versionsänderungen, neuen Erkenntnissen oder fehlendem Wissen. Die Qualitätssicherung prüft unabhängig die Herstellerkonformität und die tatsächliche Funktion anhand der dokumentierten Originalquellen. Die technische Bereitstellung ist in die bestehende Orchestrierung zu integrieren, nicht als isoliertes neues System zu entwickeln.
