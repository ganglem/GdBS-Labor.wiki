# Grundlagen der Betriebssysteme - Labor

## Eine minimale Einführung in das Arbeiten mit der Kommandozeile unter Linux

### Gedacht für absolute Neulinge zum Überleben der Kommandozeile

Zum Umgang mit der Kommandozeile von Linux existieren im Internet zahllose Tutorials, wie z.B. ein (englisches) unter http://linuxcommand.org/lc3_learning_the_shell.php. Da ich aber kein Tutorial finden konnte, das ich Empfehlen würde, existiert diese kurze Einleitung. Einerseits wird hier versucht die "denkweise" zu vermitteln, die Kommandozeilen eigen ist, andererseits ist das Ziel schnell bis zu den Kommandos zu kommen, die man zum Überleben anfangs benötigt.

### Das Grundprinzip
Das Grundprinzip von Kommandzeilen ist wie folgt: man tippt ein paar Zeichen ein und drückt dann die Eingabe-Taste. Die Eingabe wird daraufhin in Wörter zerlegt, und das erste Wort muss ein Programm sein, das aufgerufen werden soll. Alle weiteren Wörter werden diesem Programm als Parameter übergeben (einfach als Wörter). Der Trick der Kommandozeile ist also eher: Welche Kommandos gibt es und was bedeuten weitere Wörter für dieses Kommando?

Ein einfaches Beispiel: Tippt man "echo huhu" ein (ohne die Gänsefüßchen), dann wird das Programm echo aufgerufen. Dieses Programm gibt seine Parameter einfach wieder aus: Es erscheint "huhu" auf dem Bildschirm.

Noch ein Beispiel: "rm beispiel.txt" löscht die bezeichnete Datei. "rm" ist das Programm remove (auf rm abgekürzt, damit man nicht so viel tippen muß), das seinen Parameter, das Wort beispiel.txt, als Dateinamen versteht.

Bei der Eingabe des Kommandos gibt es viele Editierhilfen, von denen man anfangs aber nicht viele braucht: die Pfeiltasten rechts-links, und die Backspace-Taste (über der Eingabetaste) um das Zeichen vor dem Cursor zu löschen reichen am Anfang aus. Viel Tipparbeit sparen einem die Pfeiltasten rauf-runter, die alte, bereits ausgeführte Kommandos wieder abrufen, leider je nach verwendeter Umgebung im Detail unterschiedlich: ausprobieren!

### Dateinamen bzw. Pfade
Viele Programme erwarten Namen von Dateien oder Verzeichnissen als Parameter. Wichtig für die Kommandozeile ist es daher, dass man versteht, wie man Dateien auf der Kommandozeile spezifiziert, weil dies für alle Kommandos identisch passiert.

Alle Dateien sind in Verzeichnissen einsortiert, die wiederum einen Baum aufspannen. Der Windows-Explorer stellt genau einen solchen Verzeichnisbaum graphisch dar, um mit der Maus darin zu navigieren.

Unter Linux heißt das oberste Verzeichnis "/" (nur der schräge Strich). Darunter haben Verzeichnisse Namen und dürfen auch wieder Unterverzeichnisse haben. "/home/xy13" ist also im Wurzelverzeichnis "/" das Unterverzeichnis "home", und darin das Unterverzeichnis "xy13". Einzelne Dateien hängt man einfach hinten an einen solchen Pfad an, also z.B. "/home/xy13/meine_datei.txt" spezifiziert im genannten Verzeichnis die Datei meine_datei.txt. Ein Schrägstrich / ganz vorne ist der Name des Wurzelverzeichnisses, an späteren Stellen im Pfad dient er nur der Trennung der Verzeichnis- und Dateinamen.

Welches Unterverzeichnis wofür gut ist, ist im Prinzip frei wählbar, nur Konventionen und Erfahrung helfen hier weiter. Obiges Beispiel /home/xy13 hätte gute Chancen das Heimatverzeichnis des Users xy13 zu sein. Glücklicherweise braucht man anfangs die meisten Konventionen gar nicht zu kennen, sondern macht einfach im eigenen Home-Verzeichnis was man will.

Kommandozeilen unterstützen die Arbeit mit Verzeichnissen mit einem sogenannten "current directory", also einem aktuellen Verzeichnis. Man kann dieses wechseln, indem man das Kommando "cd", kurz für "change directory" benutzt. Mit "cd /home/xy13" sagt man also, dass man sein Home-Verzeichnis als aktuelles Verzeichnis haben will. Der Witz am "aktuellen Verzeichnis" ist, dass, wenn man einen Verzeichnis- oder Dateinamen NICHT mit / beginnt, dann wird automatisch das aktuelle Verzeichnis davor "gedacht". Ist also das aktuelle Verzeichnis "/home/xy13", dann kann man die Datei meine_datei.txt einfach genau so angeben. Der Mechanismus um das aktuelle Verzeichnis spart viel Tipparbeit.

Im Fachjargon spricht man von "absoluter Pfad", wenn man eine Datei oder ein Verzeichnis mit einem / vorne benennt, oder "relativer Pfad", wenn man dies nicht tut und somit vom current directory aus startet.

Noch ein paar weiterführende Tipps zu Dateien und Verzeichnissen, die man aber grundsätzlich erst mal nicht braucht:

Die Tab-Taste ist üblicherweise mit einer "Dateinamen-Vervollständigung" belegt. Tippt man an einem Dateinamen, ist noch nicht fertig, und drückt dann auf die Tab-Taste, dann sucht der Mechanismus den halb eingetippten Dateinamen im Verzeichnissystem und vervollständigt den Namen. Bleiben mehrere Möglichkeiten, dann passiert meist irgend etwas, was einem weiterhilft, evtl. auch erst beim zweiten Druck auf die Tab-Taste. Details: ausprobieren!
Das Zeichen * steht in einem Dateinamen für beliebige andere Zeichen. Tippt man also z.B. "rm meine_d*.txt", dann wird ziemlich sicher die Datei meine_datei.txt gelöscht, aber eine Datei mit dem Namen meine_daten.txt auch!
Jedes Verzeichnis hat immer einen Eintrag mit dem Namen ".." (zwei Punkte), der jeweils auf das Verzeichnis "eins weiter oben" zeigt. Einfach weil's praktisch ist. Z.B. mit "cd .." setzt man immer das aktuelle Verzeichnis auf das Verzeichnis eins weiter oben im Baum. Aber man kann das auch mitten in einer Pfadangabe nutzen: "rm ../anderes_subdir/hallo.txt" löscht hallo.txt in einem Verzeichnis anderes_subdir, das parallel zum aktuellen Verzeichnis liegt. Und sogar so etwas geht:
"rm ../anderes_subdir/../noch_ein_anderes_paralleles_subdir/xxx.txt". Der Anteil "anderes_subdir/.." nullt sich hier weg.
Das zu startende Kommando, also das erste Wort einer Kommandozeile, darf nicht nur bekannte Kommandos aufrufen. Vielmehr wird als erstes Wort ein beliebiger Dateiname akzeptiert, auch mit Verzeichnisangaben. Ein eigenes Programm kann man z.B. mit "mein_Unterverzeichnis/hello_world" starten (wenn es das so gibt). Wie die Kommandozeile die Standard-Kommandos findet wäre ein eigenes Kapitel, und wird hier nicht weiter vertieft.

### Optionen
Viele Kommandos kennen auch Optionen, mit denen man deren Verhalten modifiziert. Unter Unix gilt die Konvention, dass Optionen Wörter auf der Kommandozeile sind, die mit einem Minuszeichen anfangen. Beispiel: beim Löschen von Dateien mit dem Kommando rm kann man durch die Option -i erreichen, dass vor dem Löschen jeder einzelnen Datei zurückgefragt wird, ob diese wirklich gelöscht werden soll. Mittels "rm -i *.txt" fragt rm also für jede txt-Datei einzeln, ob diese gelöscht werden soll.

Zwei weitere nützliche Optionen, als Beispiele:
"cp -a Quellverzeichnis nach_da" kopiert "Quellverzeichnis" mit allen Unterverzeichnissen und Dateien darin "nach_da".
"rm -r unterverzeichnis" löscht das Unterverzeichnis mit Inhalt. Ohne -r akzeptiert rm nur Dateien zum Löschen, keine Verzeichnisse.

Viele Programme können sich (sehr kurz) selbst erklären, indem man sie mit der Option -h oder --help aufruft. Längere Erklärungen erhält man meist, indem man das Handbuch mittels des Kommandos "man" (für engl. manual) benutzt. Beispiel: "man cp" liefert eine vollständige Nutzeranleitung, was das Kommando cp alles kann. Irgendwann kommt man auch auf die Idee: was kann eigentlich das man-Kommando alles? "man man" geht auch.

### Erste Kommandos
ls
ls, für List, zeigt an, welche Dateien es gibt. Ohne Parameter die, die im aktuellen Verzeichnis liegen. Beispiel:
"ls"
"ls /" mal sehen, was es alles im Wurzelverzeichnis gibt.
Tipp: meist ist auch "ll" verfügbar, dass einfach für "ls -l" steht. Gibt deutlich mehr Informationen pro Datei aus als "ls" ohne "-l".

cp
cp, für copy, dient zum Kopieren von Dateien. Beispiele:
"cp a b" erstellt die Kopie b der Datei a
"cp hi.txt bild.jpg" auch hier entsteht eine Kopie. Wahrscheinlich eine Textdatei mit einem Namen, der eher auf ein Bild hindeutet.
"cp *.txt /sonstwo" - alle txt Dateien in das Verzeichnis /sonstwo kopieren. "cp -a Quelle nach_da" kopiert "Quelle" mit allen Unterverzeichnissen und Dateien darin "nach_da".

mv
mv, kurz für move ist wie cp, aber die Datei wird nicht kopiert, sondern verschoben. Auch gut zum Umbenennen von Dateien.

rm
rm, fuer remove, dient dem Löschen von Dateien:
"rm *" löscht alle Dateien im aktuellen Verzeichnis (Vorsicht beim ausprobieren!)
"rm *.jpg" - löscht alle Dateien, deren Namen mit ".jpg" enden "rm -r verzeichnis" löscht "verzeichnis", alle Dateien darin, und auch allen Unterverzeichnissen darin.

Textdateien erstellen/bearbeiten
Macht man mit seinem bevorzugten Editor, z.B. nano, vi, ... Mit der Kommandozeile startet man aber nur einen Editor, der danach typisch Tastur und Bildschirm komplett übernimmt. Welche Tasten welcher Editor wie belegt muss man leider für jeden Editor einzeln lernen. Wenn Sie noch keinen kennen: nano ist relativ einfach zu erlernen, aber kaum besser als z.B. notepad. Starten würde man ihn z.B. mit "nano meine_datei.txt"

cd
Wechselt das aktuelle Verzeichnis, wie oben schon beschrieben.

mkdir
Legt ein neues Unterverzeichnis an. Beispiele:
"mkdir temp" - legt im aktuellen Vezeichnis ein neues Unterverzeichnis temp an
"mkdir /tmp/mein_temporaeres_verzeichnis" - legt im Verzeichnis "/tmp" ein Unterverzeichnis an. /tmp gibt es für alle Nutzer. Gut, wenn man mal kurz eine Datei oder ein Verzeichnis braucht. Nicht erwarten, dass Dateien hier auch nur einen Tag lang überleben!

rmdir
Umkehrung zu mkdir. Löscht aber nur leere Verzeichnisse. Um einen ganzen Dateibaum auf einmal zu löschen nimmt man "rm -r mein_unterverzeichnis", sollte damit aber SEHR VORSICHTIG umgehen.

exit oder logout
Wenn man fertig mit Arbeiten ist.

###  Wie geht es weiter?
Das Kommando "man" wurde oben schon kurz erwähnt. Es hilft um weitere Optionen für bekannte Kommandos zu finden. Oft findet man da auch Details, die einem erst mal überhaupt nichts sagen. Hier gilt: alles ignorieren, was man gerade nicht versteht, nur das suchen, was man sich erhofft. Dann klappt das ganz gut. Die man-Pages sind kein Handbuch für Anfänger, sondern eine Referenz, was es alles gibt. Auch als Profi schaut man immer wieder dort hinein, und über die Zeit versteht man immer mehr Details. Es gibt als Alternative zu "man" auch noch "info". Geschmacksfrage, welches man bevorzugt.

Wie finde ich ein Programm bzw. Kommando für mein Problem?
Jetzt sind wir beim eigentlichen Problem der Kommandozeile: als Anfänger fehlt einem die Erfahrung, welche Programme es gibt. Es gibt für alles was. Selbst z.B. Bildverarbeitung kann man auf der Kommandozeile betreiben. Praktisch, wenn man 1000 Bilder identisch verarbeiten will.

Was tut man also als Anfänger, wenn man das passende Kommando noch nicht kennt? Die mit Abstand beste Methode: Jemanden Fragen, der Erfahrung hat! Ansonsten, als zweitbeste Wahl, nimmt man Google.