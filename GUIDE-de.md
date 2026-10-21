# Nutzung und Entwicklerinformationen

[English](GUIDE)

## Anpassung ohne Einstellungsseite

Die Bildbearbeitung benötigt keine eigenen Einstellungen. Öffentliche Beitragstypen mit `thumbnail`-Unterstützung werden automatisch berücksichtigt. WordPress prüft die Berechtigung zur Beitragsbearbeitung, den Quick-Edit-Nonce und die Bildzuordnung beim Speichern. Die Mediathek richtet sich nach den WordPress-Berechtigungen des Benutzers.

### Beitragstypen ausschließen

Definiere `QEFI_DISABLED_TYPES` vor der Nutzung, beispielsweise in wp-config.php:

```php
define( 'QEFI_DISABLED_TYPES', array( 'book', 'download' ) );
```

Der bestehende Filter `ddw/quick_edit/post_types_disable` erhält die Ausschlussliste und erwartet die gewünschte Liste zurück. `QEFI_GERMAN_STRINGS` bleibt für bestehende Installationen erhalten; der Wert `ja` verwendet bei deutschen Benutzer-Locales neutrale Bildbeschriftungen.

## Sprachen und Snippet

Englisch ist die Quelle. `de_DE` und `de_DE_formal` sind mitgeliefert. Eigene Sprachdateien unter `wp-content/languages/quick-edit-featured-image/` bleiben möglich. Das Admin-Snippet ist eine ausdrücklich weiter gepflegte alternative Auslieferung. Es enthält die Kernfunktion, lädt keine installierten Komponenten und verwendet bei Bedarf eigene Sprachdateien. Plugin und Snippet niemals zugleich aktivieren.

## Daten und externe Verbindungen

Die Kernfunktion verwendet ausschließlich die native WordPress-Beitragsbild-Zuordnung und speichert keine eigenen Einstellungen. Deaktivierung und Deinstallation lassen Beiträge, Bilder und Zuordnungen erhalten.

Der Updater kontaktiert die öffentliche GitHub-Release-API für dieses Repository und lädt gewählte Updates von GitHub. Erfolgreiche Antworten werden 30 Minuten, Fehler 10 Minuten zwischengespeichert. Es werden keine Benutzerprofile oder Plugininventare übertragen; der Server sieht die anfragende IP-Adresse. Es gibt keine Telemetrie und keine mitgelieferten Zugangsdaten. Automatische Updates werden nicht aktiviert.

Die Library zeigt lokal einen Katalog an; der optionale Online-Abruf ist zunächst ausgeschaltet. Nach Aktivierung wird der zentrale freigegebene Katalog 24 Stunden zwischengespeichert. Installation erfolgt nur auf Benutzeraktion. Library-Einstellungen und Installationszuordnungen liegen in `deckerweb_library_settings_v1` und `deckerweb_library_installed_v1`, in Multisite netzwerkweit. Der Einführungsstatus liegt in `deckerweb_library_intro_seen_v1`. Caches und temporäre Paketdateien gehören zur Library. Der letzte physisch installierte Host bereinigt temporäre Daten; gemeinsame Einstellungen bleiben standardmäßig erhalten. Die eigene Library-Löschoption ist zunächst aus. Andere installierte, auch deaktivierte Hosts sowie fremde Inhalte bleiben geschützt.

## Kompatibilität

PHP mindestens 8.1; WordPress mindestens 6.7. ClassicPress wird ab 1.4.0 nicht mehr unterstützt. Es gibt keine neue Plugin-Einstellungsseite; die gemeinsame Library hat ihre eigenen Einstellungen. Einzel- und Netzwerkaktivierung sollen dieselbe Kernfunktion pro Website bereitstellen.

## Herkunft und Lizenz

Updater 2.2.0: unveränderte Runtime aus der offiziellen DECKERWEB-Distribution `deckerweb-updater-2.2.0.zip`. Library 1.1.0: unveränderte Runtime aus der veröffentlichten 1.1.0-Distribution, mit lokalem 27er-Katalog; der optionale aktuelle Onlinekatalog wird separat gepflegt. Beide Komponenten sind GPL-2.0-or-later. Der Host ergänzt Übersetzungen und die eigene Paketprüfung. Öffentliche Updates verwenden bei aktivierter Library deren freigegebenen Katalog; andernfalls fragt der Updater GitHub direkt ab. Die Paketidentitätsprüfung bleibt in beiden Fällen aktiv.

Frühere Werbegrafiken mit Remix Icon bleiben mit ihrer bisherigen Herkunftsangabe archiviert. Die aktuellen freigegebenen Grafiken sind eigenständige DECKERWEB-Grafiken mit editierbaren SVG-Quellen. Der Original-SVG-Platzhalter von 1.3.0 bleibt in beiden Tabellen-Ausgabezweigen bytegleich erhalten. Die freigegebene Variante in Navy/Teal verwendet „Choose. Replace. Done.“ / „Auswählen. Ersetzen. Fertig.“.

## Releases

Funktionsänderungen erhalten eine passende Minor-Version, Fehlerkorrekturen eine Patch-Version. Inkompatible Änderungen und neue Mindestanforderungen werden ausdrücklich dokumentiert. Ein lokales Test-ZIP veröffentlicht keinen Release. Die komplette relevante Historie steht im [Änderungsverlauf](CHANGELOG-de).

Library 1.1.0 stammt aus der zentral vorbereiteten Runtime und korrigiert die Cache-Bereinigung beim Entfernen des letzten Hosts. Die stabile Runtime ist ohne lokale Änderungen eingebunden.
