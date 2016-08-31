# Modul kann nicht geladen werden oder deaktiviert sich von selbst.
### 1. Als erstes muss die Ordnerstruktur geprüft werden:
[[https://github.com/vanilla-thunder/bla-tinymce/blob/wiki/troubleshooting_ordnerstruktur.jpg|alt=Ordnerstruktur]]  
Wichtig ist folgendes:
im Ordner modules/ liegt ein Ordner "bla" mit vendormetadata.php und einem weiteren Unterordner "bla-tinymce" (alle Buchstaben klein). Dort befinden sich dann metadata.php und alle anderen Dateien.

### 2. Dateizugriffsrechte:
Wenn das Modul per FTP/SFTP hochgeladen wurde, sollten die Datenzugriffsrechte geprüft werden.
664 für Dateien und 775 für Ordner sollte passen.

### 3. Modul-Cache leeren:
folgende SQL Queries ausführen:   
``DELETE FROM oxconfig WHERE oxvarname = 'aDisabledModules';``  
``DELETE FROM oxconfig WHERE oxvarname = 'aModulePaths';``  
und tmp/ leeren

In 99% der Fälle funktioniert ab jetzt alles. Falls nicht, am besten im Forum melden oder mich per E-Mail kontaktieren.

# Smarty Tags werden beim Speichern zerstört
Dann bitte ein mal den Browser Cache leeren und erneut / in einem anderen Browser probieren.

Wenn das Problem weiterhin auftritt, dann konnte TinyMCE nicht korrekt eingebunden werden.
Verantwortlich hierfür können Anpassungen an OXID Backend oder andere Module sein.
Generell ist es ein übliches Browser-Verhalten, dass eckige Klammern und &-Zeichen durch ``&gt;``, ``&lt;`` und ``&amp;`` ersetzt werden. Der Editor sollte diese beim Speichern mit Hilfe einer JavaScript Funktion "copyLongDescFromTinyMCE" wieder zurück verwandeln:  
[[https://github.com/vanilla-thunder/bla-tinymce/blob/wiki/troubleshhoting_copylongdescfromtinymce.jpg|alt=Funktion]]  
Wenn diese Funktion da ist, erscheinen in der Browser Console Mitteilungen "copy content from tinymce" oder "tinymce disabled, copy content from regular textarea". Fehlen diese Mitteilungen, versucht bitte das Modul neu zu installieren.

Wenn eine Neuinstallation des Moduls das Problem nicht lösen könnte, am besten mich mit der Shop Version und der Liste der installierten Shop-Module (Erweiterungen -> Module: die Liste in der unteren Hälfte der Seite) anschreiben.