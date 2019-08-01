## Allgemeine Einstellungen
<p align="center">
<img src="https://github.com/rols1/PluginPictures/blob/master/Kodi/ARDundZDF/Settings/Allgemein.png"><br>
</p>

**1. Debug: Plugin-Logging einschalten**<br>
die Option ist unabhängig von den Kodi-Einstellungen in System/Logging. Es gibt keine Debug-Level - das Addon dokumentiert sehr ausführlich die verwendeten Funktionen, Funktionsparameter und Fehlermeldungen.<br>
Das Logging erfolgt in der [Logdatei von Kodi](https://www.kodinerds.net/index.php/Thread/56379-Wie-aktiviere-ich-Debug-Logging-Wo-finde-ich-das-Kodi-log-Wie-lade-ich-die-Datei/) in dieser Form _"NOTICE: ARDundZDF --> PLUGIN_URL: plugin://plugin.video.ardundzdf/"_<br>

**2. neues Update beim Start des Plugins anzeigen**<br>
Vorabinfo: das Updatemodul des Addons ist unabhängig vom Updatemechanismus in Kodi.<br>
Ist die Option eingeschaltet, fragt das Addon beim Start beim Addon-Repository auf Github die Version des letzten **Release** ab. Ist die Version neuer als die eigene, schlägt das Addon vor: **Update vorhanden - jetzt installieren**. Entscheidet man sich nicht für den möglichen Abbtuch sondern für das Update, wird das neue Addon von Github als ZIP-Datei geladen und damit das vorhandene Addon überschrieben. Die im Setting vorgenommenen Einstellungen bleiben dabei erhalten.<br>
Ist die Option ausgeschaltet, kann trotzdem jederzeit über den Button Addon-Update im Hauptmenü nach neuen Updates gesucht werden.<br> 

**3. Classic-Version der ARD Mediathek verwenden**<br>
Diese Option schaltet zwischen den beiden Versionen der ARD-Mediathek (neue Mediathek: Modul ARDnew) um. Falls künftig die Classic-Version von der ARD eingestellt wird, entfällt die Option und der relevante Programmcode entfernt. <br>

**4. Mobile Version der ZDF Mediathek verwenden (Modul zdfmobile)**<br>
Diese Option lädt statt der kompletten ZDF-Mediathek eine kompakte Version. Sie war ursprünglich als Backup gedacht, da das Addon bei ihr andere Quellen verwendet. Sie eignet sich aber auch gut für leistungsschwächere Hardware, denn die kleineren xml-Dateien kann das Addon wesentlich schneller auswerten als die umfangreichen Webseiten der großen Schwester.<br>
Hinweise: Downloads stehen im Modul zdfmobile nicht zur Verfügung. Einträge der Merkliste funktionieren nur bei geladenem Modul.   

**5. 3Sat Mediathek verwenden (Modul my3Sat)**<br>
Die Option stellt die Webseiten der 3Sat Mediathek (www.3sat.de) mit den Funktionen Suche, Livestream (mit Programmhinweis), Verpasst (Sendungen eines Monats),  Sendungen A-Z|0-9 und Rubriken. zur Verfügung.<br> 
Hinweise: Downloads sind im Modul my3Sat möglich. Einträge der Merkliste funktionieren nur bei geladenem Modul.   

**6. EPG-Daten für TV-Live-Sender zeigen - dauert etwas länger**<br>
Die Option betrifft die TV-Live-Sender im Menü TV-Livestreams (Überregional, Regional und Privat). Ist sie eingeschaltet, holt das Addon von tvtoday.de die Sendungen und ergänzt damit die Titel in der Senderliste. Da dies für jeden Sender einzeln geschehen muss, dauert das Erstellen der Liste entsprechend länger.<br>
Die zusätzlichen Menüs "EPG Alle JETZT" und "EPG Sender einzeln" funktionieren unabhängig von dieser Option.<br>
"EPG Alle JETZT" listet die TV-Live-Sender alphabetisch mit dem aktuellen Programmhinweis und Startzeit in der Titelzeile. <br>
"EPG Sender einzeln" stellt zunächst die Senderliste zur Verfügung und listet dann für einen ausgewählten Sender die Programme für eine Woche, beginnend ab 05.00 Uhr des aktuellen Tages. Die laufende Sendung wird durch rote Schrift und den Hinweis "JETZT" hervorgehoben.<br> 

**7. Inhaltstext zu Video im Voraus laden - kann sehr lange dauern!**<br>
Diese Option holt die inhaltliche Beschreibung von allen Video einer Liste. Dazu ermittelt das Addon die Homepage jedes einzelnen Videos, extrahiert den Inhaltstext und speichert ihn im Addon-Cache (s. dort). Je nach Umfang der Liste kann dies sehr lange dauern. Wird die gleiche Liste wiederholt dargestellt, können die Texte ohne wesentliche Verzögerung aus dem Cache geladen werden. Ein Webzugriff ist dann nur für neu hinzugekommene Videos erforderlich.<br> 
Die Option steht nur in den Mediatheken ARD und ZDF und nicht in den Modulen zur Verfügung.<br> 

**8. TV-Live / Videos: Sofortstart statt Auflösungen und Download**<br>
Diese Option ist dann auszuschalten, wenn zu einem Video die einzelnen Bandbreiten und Auflösungen gebraucht werden oder wenn Downloads gewünscht sind. Die Option wirkt auch bei TV-Livestreams und in den Modulen.<br> 

**9. Untertitel: auf vorhandene Untertitel hinweisen**<br>
Ist diese Option eingeschaltet, gibt das Addon einen Hinweis aus, falls zum gewählten Video Untertitel herunter geladen wurden.

**10. Untertitel: falls vorhanden, im Player einschalten**<br>
Diese Option sorgt dafür, dass die herunter geladenen Untertitel auch dargestellt werden (unabhängig von den Einstellungen in Kodi's Player Settings). 

