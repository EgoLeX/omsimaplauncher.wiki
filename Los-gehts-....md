Jetzt bist du soweit deinen eigenen Launcher für deine Omsi2 Map zu erstellen.

1. starte nun Eclipse (oder auch jede andere Eclipse Version)
2. Importiere das zuvor gedownloadete "OmsiMapLauncher" Projekt in Eclipse<br/>
_File -> Import -> General -> Existing Workshop into Project -> Select Root Directory_ (wähle den "OmsiMapLauncher" Ordner aus)
3. Füge die heruntergeladene **common-io** API zum Projekt hinzu. Füge es hinzu indem du das folgende tust:<br/>
_"rechtsklick auf den Projektordner in Eclipse" -> properties -> Java Build Path -> Add external JARs_<br/>
und wähle die _**common-io.jar**_ Datei aus.
<br/><br/>
Nun ist das Projekt im Package Explorer in Eclipse vollständig verfügbar.<br/><br/>

Wir brauchen zuerst die folgenden Dateien:<br/>
*config.java
*und stringlist.properties
<br/><br/>
Die stringlist ist der einfachste Teil. Ändere die verfügbaren Strings in deine Sprache um oder editiere sie einfach nur. Die **config.java** ist etwas komplizierter und wird daher genauer im nächsten Tutorial erklärt ...
<br/><br/>
[<- Vorheriger Schritt](https://github.com/EgoLeX/omsimaplauncher/wiki/Vorbereitung) || [Nächster Schritt ->](https://github.com/EgoLeX/omsimaplauncher/wiki/Launcher-konfigurieren)