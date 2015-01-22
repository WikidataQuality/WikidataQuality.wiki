### XAMPP installieren

[Installiere XAMPP](http://praxistipps.chip.de/xampp-installieren-und-einrichten-ein-tutorial_32258).

### Mediawiki installieren

#### Download/Clone Mediawiki

Downloade die aktuelle Mediawiki-Version von der [offiziellen Seite](http://www.mediawiki.org/wiki/Download) und entpacke es in das Verzeichnis `xampp/htdocs/` oder clone das aktuelle Repository:

    cd xampp/htdocs/
    git clone https://gerrit.wikimedia.org/r/p/mediawiki/core.git`

Das Verzeichnis kann umbenannt werden - so wie es eben in der URL heißen soll, zum Beispiel `/w`. `/wiki` darf nicht verwendet werden.

### Ausführen des Installationsskriptes

Existiert Zugriff auf eine MySQL-Datenbank (XAMPP) so kann das Installationsscript ausgeführt werden.

Rufe dazu `http://localhost/<wiki-verzeichnis>/mw-config/index.php` auf.

Gib die entsprechenden Daten ein. Anschließend muss die Datei `LocaleSettings.php` in das `wiki-verzeichnis/` kopiert werden.

### Wikidata

Klone die Wikidata-Extension in das Verzeichnis `/extensions/`:

    cd extensions
    git clone https://gerrit.wikimedia.org/r/#/admin/projects/mediawiki/extensions/Wikidata

Füge folgende Zeilen in die `LocaleSettings.php` ein:

    $wgEnableWikibaseRepo = true;
    $wgEnableWikibaseClient = false;
    $wmgUseWikibaseRepo = true;
    $wmgUseWikibaseClient = false;
    require_once __DIR__ . "/extensions/Wikidata/Wikidata.php";
    require_once __DIR__ . "/extensions/Wikidata/extensions/Wikibase/repo/ExampleSettings.php";

Führe abschließend das Update-Script aus:

`php maintenance/update.php --quick`

### Further Reading

<http://www.mediawiki.org/wiki/Manual:Installation_guide/de>

<http://www.mediawiki.org/wiki/Manual:Installing_MediaWiki>