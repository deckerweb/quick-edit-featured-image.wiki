# Fragen nach Themen

[English](FAQ)

## Einstieg und Alltag

### Wo ändere ich ein Bild?

Öffne Beiträge → Alle Beiträge oder Seiten → Alle Seiten, wähle Quick Edit, lege ein Bild fest und klicke auf Aktualisieren. Die Bildaktionen erscheinen auch bei unterstützten öffentlichen Beitragstypen.

### Warum fehlt die Bildspalte?

Der Beitragstyp muss öffentlich beziehungsweise sichtbar sein und Beitragsbilder unterstützen. WooCommerce-Produkte und interne Meta-Box-Typen sind standardmäßig ausgeschlossen. Prüfe QEFI_DISABLED_TYPES und den vorhandenen Ausschlussfilter.

### Ersetzt das ein Admin-Spalten-Plugin?

Es konzentriert sich auf das Auswählen, Ersetzen und Entfernen von Beitragsbildern in Quick Edit. Es bietet keinen allgemeinen Spalteneditor, keine Bildoptimierung und keine Bildzuweisung für mehrere Beiträge zugleich.

## Installation und Kompatibilität

### Kann ich stattdessen das Snippet verwenden?

Ja. Importiere den zunächst deaktivierten JSON-Export für den Admin-Kontext und aktiviere ihn im Snippet-Manager. Verwende entweder Plugin oder Snippet. Das Snippet enthält keinen eingebundenen Updater oder Katalog und wird manuell aktualisiert.

### Unterstützt es Multisite?

Einzel- und Netzwerkaktivierung bieten dieselbe Beitragsbearbeitung pro Website. Gemeinsame Library-Einstellungen gelten netzwerkweit.

## Datenschutz und Datenhaltung

### Stellt es externe Verbindungen her?

Das Plugin prüft öffentliche GitHub-Releases auf Updates. Der Online-Katalog der Library ist optional und zunächst aus; die Installation eines gewählten Katalogplugins lädt dessen freigegebenes GitHub-Paket. Es gibt keine Telemetrie.

### Was bleibt nach der Deinstallation erhalten?

Beitragsbild-Zuordnungen, Beiträge und hochgeladene Medien bleiben erhalten. Der Updater-Cache dieses Plugins wird entfernt. Library-Daten bleiben erhalten, solange ein anderer Host installiert ist; der letzte Host entfernt temporäre Daten und behält Einstellungen standardmäßig bei.

