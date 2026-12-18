# Verbindlicher Git-, Backup- und Wiederherstellungsablauf

**Repository:** `JAVIERBODENSIEK/TeXter`

**Verbindlicher Entwicklungsbranch:** `main`

**Remote-Quelle:** `origin/main`

Diese Anleitung gilt für jede abgeschlossene TeXter-Implementierung. Ein Paket ist erst dauerhaft gesichert, wenn sein geprüfter Commit auf GitHub vorhanden und der Remote-Commit verifiziert ist. Ein lokaler Commit allein ist keine Sicherung.

## Ausgangslage und Quelle der Wahrheit

Am 18. Dezember 2026 zeigte GitHub `main` auf `58889c24817fb648295df623fd44762b47fc64f1`. `main` ist der GitHub-Standardbranch. `master` zeigte bei der Prüfung ebenfalls auf diesen Commit. Die vorhandenen Sicherungs-Tags bleiben unverändert.

Dieser Commit ist der verfügbare Quellstand. Die nach diesem Commit lokal entwickelten Diagnosepakete bis 2.5.2 sind darin nicht enthalten. Die neue Arbeitskopie stellt daher den GitHub-Baseline-Stand wieder her, nicht den verlorenen lokalen Entwicklungsstand.

Jede Arbeit beginnt in einer vollständigen Arbeitskopie auf `main`. Vorhandene Ordner oder lokale Änderungen werden nicht überschrieben, zurückgesetzt oder stillschweigend übernommen.

## Vor jeder Implementierung

1. `git status --short --branch` ausführen und Branch, HEAD sowie alle lokalen Änderungen festhalten.
2. `git fetch origin` ausführen und `git rev-parse HEAD` mit `git rev-parse origin/main` vergleichen.
3. Nur auf `main` arbeiten. Bei anderem Branch, abweichendem Remote-Stand oder unerwarteten Änderungen anhalten und den Zustand melden.
4. Vorhandene Änderungen erhalten. Keine `reset --hard`, keine Bereinigung und kein Stash ohne ausdrückliche Freigabe.
5. Den freigegebenen Umfang festhalten. Nur die dafür notwendigen Dateien ändern.

Wenn `origin/main` neue Commits enthält, erst den Unterschied prüfen und die Arbeitskopie kontrolliert aktualisieren. Keine Historie überschreiben und keinen Force-Push verwenden.

## Abschlussprüfung vor dem Commit

1. Den vollständigen Diff mit `git diff --` und `git status --short` prüfen. Es dürfen nur freigegebene Dateien enthalten sein.
2. `git diff --check` ausführen.
3. Die für die Änderung relevanten Tests ausführen und Ergebnisse einschließlich Fehlern dokumentieren.
4. Für Android-Code mindestens die erforderliche Kotlin-Kompilierung und den passenden APK-Build ausführen, sofern der Auftrag diese Prüfungen zulässt. Tests oder Builds, die nicht liefen, ausdrücklich als nicht ausgeführt melden.
5. Bei fehlgeschlagenen Prüfungen, unerwarteten Änderungen oder unklarer Ursache nicht als abgeschlossen committen oder pushen. Anhalten und berichten.
6. Vor dem Commit Branch, HEAD, vollständigen Diff und betroffene Dateien erneut prüfen.

Ein Dokumentationspaket ohne App-Code wird mit `git diff --check` geprüft. Android-Builds und App-Tests sind dafür nicht als gelaufen auszugeben.

## Commit und dauerhafte GitHub-Sicherung

Jede abgeschlossene Implementierung erhält einen eigenen aussagekräftigen Commit. Der Commit enthält keine fremden oder nicht freigegebenen Änderungen. Beispiel: `Fix Typewriter state reset after text changes`.

Nach erfolgreicher Prüfung:

```bash
git add <nur-freigegebene-dateien>
git commit -m "<aussagekräftige Beschreibung>"
git push origin main
```

Force-Pushes, Rebase bereits veröffentlichter Commits sowie das Überschreiben oder Löschen veröffentlichter Commits und Tags sind ausgeschlossen. Wenn der Push fehlschlägt, den Fehler untersuchen und keine Sicherung behaupten.

Nach einem erfolgreichen Push den lokalen Commit mit GitHub vergleichen:

```bash
git rev-parse HEAD
git ls-remote origin refs/heads/main
git status --short --branch
```

Der vollständige Hash von `HEAD` muss exakt dem Hash von `refs/heads/main` entsprechen. Zusätzlich muss der Arbeitsbaum den erwarteten Zustand zeigen. Erst dann ist das Paket dauerhaft gesichert. Den Hash im Abschlussbericht und im passenden `CHANGELOG.md`-Eintrag festhalten.

## Versions-Tags

Commits kennzeichnen jede abgeschlossene Implementierung. Versionstags kennzeichnen nur wichtige, freigegebene Entwicklungs- oder Release-Stände. Die Tags folgen nachvollziehbar dem Schema `vMAJOR.MINOR.PATCH`; diese Anleitung setzt keine App-Version oder einen Versions-Tag für den aktuellen Baseline-Stand fest.

Vor jedem neuen Tag die vorhandenen lokalen und entfernten Tags prüfen. Einen neuen, eindeutigen annotierten Tag auf den bereits gepushten Commit setzen und anschließend auf GitHub verifizieren. Bestehende Namen niemals verschieben, überschreiben oder löschen. Die bestehenden `backup/...`-Tags sind Sicherungspunkte und bleiben von Versions-Tags getrennt.

Ein Tag wird nur angelegt, wenn der Versionsstand als solcher freigegeben ist. Kleine Korrekturen benötigen nicht automatisch einen neuen Versionstag.

## Änderungsprotokoll

`CHANGELOG.md` ist das zentrale Änderungsprotokoll. Jeder abgeschlossene Implementierungseintrag enthält:

- Paket- oder Versionsnummer und Datum
- vollständigen Commit-Hash des Implementierungs-Commits
- betroffene Funktionen und Dateien
- Änderungen in verständlicher Form
- tatsächlich ausgeführte Tests und deren Ergebnisse
- bekannte Einschränkungen und offene Fehler

Keine nicht ausgeführten Tests als bestanden eintragen. Ein Eintrag für eine nicht gepushte Änderung bleibt ausdrücklich unveröffentlicht und ist keine dauerhafte Sicherung.

Der Hash eines Commits kann nicht in genau demselben Commit stehen, weil er erst nach dessen Erstellung feststeht. Deshalb wird der geprüfte Implementierungs-Commit zuerst normal gepusht und verifiziert. Danach wird sein vollständiger Hash in den passenden `CHANGELOG.md`-Eintrag eingetragen. Diese reine Protokolländerung erhält einen eigenen Dokumentations-Commit, der ebenfalls normal gepusht und verifiziert wird. Der Paketbericht nennt beide Commit-Hashes. Erst danach ist die Implementierung samt Änderungsprotokoll auf GitHub vollständig dokumentiert.

## Frühere Stände wiederherstellen

### Alten Stand getrennt öffnen

Für Prüfung oder Diagnose eines alten Commits bevorzugt eine neue, noch nicht vorhandene Arbeitskopie oder einen separaten Worktree verwenden. `main` bleibt dabei unverändert:

```bash
git worktree add <neuer-pfad> <commit-oder-tag>
```

Vorher prüfen, dass der Zielpfad nicht existiert. Der Worktree kann mit `git worktree remove <pfad>` entfernt werden, nachdem eigene Änderungen darin gesichert oder verworfen wurden.

### Änderungen auf `main` rückgängig machen

1. Arbeitsbaum und Branch prüfen. Bei uncommitteten oder fremden Änderungen anhalten.
2. Ziel-Commit und die seitdem hinzugekommenen Commits genau bestimmen.
3. Den aktuellen `main`-Stand zuerst mit einem neuen, eindeutigen Backup-Tag sichern. Nie einen bestehenden Tag wiederverwenden.
4. Einen normalen `git revert`-Commit erstellen, der die gewünschte Änderung rückgängig macht. Bei Merge-Commits oder nichtlinearer Historie vor dem Revert anhalten und den Plan prüfen.
5. Revert testen, Diff prüfen, committen und per normalem Push veröffentlichen.
6. Den Revert-Commit auf GitHub verifizieren und dokumentieren.

Kein `reset --hard` und kein Force-Push für einen veröffentlichten Stand. Ein Rollback fügt eine nachvollziehbare Änderung hinzu; die Historie bleibt erhalten.

## Automatisierung und Verantwortlichkeit

Die geprüfte Repository-Version enthält keinen `.github/workflows`-CI-Workflow. Es ist in diesem Auftrag keine GitHub-Branch-Protection, Action, kein Git-Hook und keine Hintergrundautomatisierung eingerichtet worden.

Git-Status, Diff-Prüfung, Tests, Build, Commit, Push und Remote-Verifikation können von Manus innerhalb eines ausdrücklich bearbeiteten Implementierungsauftrags mit den passenden Werkzeugen ausgeführt werden. Das geschieht nicht automatisch zwischen Sitzungen. Manus muss diese Schritte nach jeder abgeschlossenen Implementierung ausdrücklich durchführen und den Push verifizieren. Ohne diesen konkreten Durchlauf gibt es keine Zusage einer dauerhaften Sicherung.

GitHub Actions oder Branch-Schutzregeln könnten zusätzliche Prüfungen erzwingen. Ihre Einrichtung verändert die Repository- oder GitHub-Konfiguration und benötigt einen separaten Auftrag. Bis dahin hängt die Einhaltung dieses Ablaufs von der Prüfung und Ausführung durch Manus ab.

## Geprüfte Build-Basis

Die wiederhergestellte Baseline enthält Gradle Wrapper 8.10.2, Android Gradle Plugin 8.8.0 und Kotlin 2.2.21. Sie verwendet `compileSdk`/`targetSdk` 35, `minSdk` 24 sowie Java- und Kotlin-Bytecodeziel 11. Diese Angaben stammen aus den versionierten Gradle-Dateien. Für diese Bestandsaufnahme wurde kein Build ausgeführt; Kompilierbarkeit ist damit nicht bestätigt.
