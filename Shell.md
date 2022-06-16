# Versuchsanleitung: Kommandozeilen-Interpreter
In diesem Versuch sollen die Prinzipien von Kommandozeilen erarbeitet werden. Ein einfacher Kommandzeilen-Interpreter ("Shell") wird erstellt, der in der Lage ist, eigene und fertige Programme des Betriebssystems zu starten. Vertiefend werden danach weitere Aspekte von Shells betrachtet und ein Programm erstellt, das für die Nutzung auf der Kommandzeile gedacht ist.

## Grundsätzliche Arbeitsweise von Kommandozeilen
Um die Arbeitsweise von Kommandozeilen zu erklären, soll beispielhaft das folgende copy Kommando betrachtet werden:

cp -a file1 verzeichnis2 ziel3
Das Kommando wird von der Shell zuerst in Wörter zerlegt:

cp
-a
file1
verzeichnis2
ziel3
Das erste Wort ist für die Shell der Dateiname eines zu startenden Programms. Beim Start werden diesem Programm alle Wörter der Zeile als Parameter übergeben. In Java erhält das Programm diese Wörter im args[]-Array von "public static void main(String[] args)". Eine Java-Eigenheit ist, dass das erste Wort fehlt, also der Name des gerade gestarteten Programms.

Das Programm cp erhält die Wortliste als Parameter. Die restlichen Wörter werden vom Programm cp mit Bedeutung versehen, allerdings folgt es einigen Konventionen, damit der Nutzer nicht unnötig verwirrt wird.

Per Unix-Konvention verstehen Programme Worte mit führendem Minuszeichen als sogenannte Optionen, während die ohne Minuszeichen Parameter genannt werden. Die Bezeichnung Option lässt erahnen, dass diese optional sind, also nur angegeben werden, wenn man etwas erreichen will, was nicht Standard ist. Was die Parameter bedeuten hängt vom aufgerufenen Programm ab, bei cp sind es Datei- oder Verzeichnisnamen.

Zur Dokumentation gibt heutzutage fast jedes Unix-Programm, das für die Kommandozeile gedacht ist, auf die Option "--help" eine kurze Erklärung von sich selbst. Außerdem gibt es die man-Pages (man für manual, dt. Handbuch), in denen ausführlichere Erklärungen stehen. "man cp" zeigt also eine ausführliche Erklärung des Programms cp an, und "man man" erklärt das Kommando man.

Im Beispiel ist die Option "-a" angegeben, die bei cp (im wesentlichen) besagt, dass rekursiv gearbeitet werden soll, was hier bedeutet, dass ganze Verzeichnisbäume kopiert werden sollen.

Die Parameter file1, verzeichnis2 und ziel3 werden von cp als Datei- bzw. Verzeichnisnamen verstanden und es gilt bei cp die Regel, dass nur der letzte dieser Namen das Ziel ist. Alle Parameter davor sind Quellen. cp wird also die Datei file1 oder gegebenenfalls das Verzeichnis file1 mit allen Unterverzeichnissen in das Verzeichnis ziel3 kopieren. Danach wird mit verzeichnis2 genauso verfahren. (Übrigens muss ziel3 vorher existieren.)

Im Prinzip sind drei Schritte passiert:

1. Die Shell zerlegt die Zeile in Worte, interpretiert das erste Wort als Dateiname mit einem Programm darin und startet dieses.
2. Das aufgerufene Programm konfiguriert sich entsprechend der Optionen.
3. Das aufgerufene Programm erledigt die Arbeit, entsprechend den Parametern.
Da eine Shell beliebige Programme starten kann, gibt es nicht "die" Kommandosprache für Linux oder Windows. Vielmehr gibt es nur eine Shell und eine Sammlung von Programmen, die mehr oder weniger nützliche Dinge tun können. Gibt es für ein Problem kein passendes Programm, dann kann die Kommandosprache erweitert werden, indem ein neues Programm installiert oder selbst geschrieben wird.

## Die Klasse KernelWrapper
In Java werden die passenden Unix-Systemroutinen nicht angeboten. Deshalb ist für das Praktikum die Klasse Kernelwrapper vorgegeben, die alles nötige enthält.

Für alle Methoden der Klasse KernelWrapper kann man unter jedem (halbwegs vollständig installierten) Linux die offizielle Kernel Dokumentation abrufen mittels des Kommandos "man". "man fork" gibt also die offzielle Erklärung dieser Methode. Die folgende Liste ist deshalb kurz gehalten und man sollte die man-Pages zusätzlich lesen.

Unter Unix ist es üblich, dass Systemfunktionen einen Int-Rückgabewert mit einem Fehlercode liefern. Welcher Wert was bedeutet (Erfolg, Fehlertyp1, Fehlertyp2, ...), schaut man für jede Funktion in deren man-Page im Abschnitt "RETURN VALUE" nach. Wenn eine Funktion etwas Sinnvolles zurückgibt und somit eigentlich kein Platz für einen Fehlercode ist, dann ist üblicherweise ein spezifischer Wert angegeben, der Misserfolg meldet und die globale Int-Variable "errno" enthält den eigentlichen Fehlercode. Als Helfermethode gibt es die Methode perror(), die den Wert der Variablen errno als lesbaren String ausgibt. Im Praktikum enthalten die Methoden der Klasse KernelWrapper gleich den passenden Aufruf von perror(), um Fehlermeldungen auszugeben, kehren aber anschließend trotzdem mit dem Fehlercode zurück.

Nun endlich die Methoden selbst. Zuerst mal die, die man für Aufgabe 1 braucht:

int fork()
Kehrt doppelt, also in zwei Prozessen zurück. Das bedeutet, das das aufrufende Programm jetzt zwei mal läuft! Der Eltern-Prozess erhält als Rückgabewert die pid (Prozess-Identifikations-Nummer) des Kind-Prozesses, der Kind-Prozess eine 0. Andere Unterschiede zwischen den Prozessen gibt es kaum.
Insbesondere sollte man in diesem Versuch auch daran denken, dass offene Dateien und Pipes nach fork() von beiden Prozessen geöffnet sind.
int execv(String path, String[] argv)
Kehrt gar nicht zurück bzw. nur im Fehlerfall. Das laufende Programm wird ersetzt durch das Programm, das in der Datei mit dem Namen path angegeben ist. Es erhält die Liste argv als Parameter. Per Konvention ist dies die Liste der Worte der aufrufenden Kommandozeile, wobei das erste Wort unter Index 0 der Name des gerade gestarteten Programms ist, also eine Kopie des Parameters path. Oft ist die Kopie allerdings nicht exakt derselbe String. In path steht also z.B. "/bin/cp", der vollständige Dateiname und in argv[0] nur "cp", exakt das, was der Benutzer getippt hat. Sonstige Details: siehe man-Page.
int waitpid(int pid, int[] status, int options)
waitpid(child_pid, status, 0) wartet, bis der Prozess mit der pid child_pid sich beendet hat. status ist ein Array mit einem Element, in dem der Returncode des Kind-Prozesses zurückgegeben wird. (Eigentlich ist status ein out-parameter, aber Java hat so etwas nicht. Das Array mit einem Element wird hier als out-Paramater genutzt.)
exit(int returncode)
Beendet den laufenden Prozess und gibt returncode an den Eltern-Prozess zurück. Der Wert wird bei waitpid() im status-Parameter abgerufen.
Die Klasse KernelWrapper enthält für die späteren Aufgaben noch mehr Funktionen. Zuerst einmal alles, um Dateien zu bearbeiten:

int open(String path, int flags)
Öffnet die Datei, die in "path" angegeben ist, zum Lesen und/oder Schreiben. Zur Auswahl dafür übergibt man in "flags" eine der Konstanten O_RDONLY, O_WRONLY oder O_RDWR, evtl. mit weiteren Flags zusammenge-oder-t (siehe man-Page). Der Return-Wert ist bei Erfolg der File-Deskriptor, später als Parameter "fd" benötigt, den man einigen der folgenden Funktionen übergibt, damit klar ist, von welcher Datei z.B. gelesen werden soll. (Für Objekt-Orientiertes Denken: fd ist die Nummer der Instanz, die für eine geöffnete Datei steht.) Der Returnwert -1 besagt, dass ein Fehler aufgetreten ist. Hinweis: die man-Pages liefern auf "man open" die falsche Seite, "man 2 open" ist hier richtig.
int read(int fd, byte[] buf, int count)
Lese von der geöffneten Datei fd (bis zu) count bytes in den Puffer buf. Der Returnwert besagt mit dem speziellen Wert -1, dass ein Fehler aufgetreten ist, oder normalerweise, wieviele Bytes wirklich gelesen wurden. Insbesondere am Dateiende wird der Rückgabewert einmal kleiner sein als count.
read() liefert wirklich nur bytes und ist nicht zeilenorientiert. Das Zeilenende-Zeichen, unter Unix <lf> bzw. \n, kann mitten in buf[] stehen, auch mehrfach, und nur per Zufall auch mal am Ende von buf[] auftauchen.
int readOffset(int fd, byte[] buf, int offset, int count)
Java fehlt gegenüber C die freie Verwendung von Zeigern. readOffset() wird im Praktikum angeboten, um diesen Unterschied zu überbrücken: Die gelesenen Bytes werden im Puffer buf ab dem Index offset abgelegt. Natürlich dürfen dann maximal nur noch so viele Bytes eingelesen werden, wie der Restbereich des Puffers noch an Platz hat. Ansonsten verhält sich diese Methode genau wie read(). readOffset() hat demnach auch keine eigene man-Page, sondern es gilt die von read().
int write(int fd, byte[] buf, int count)
So ähnlich wie read(), nur halt write(). Wie bei open liefert "man write" die falsche Seite, "man 2 write" ist die richtige Hilfe.
int writeOffset(int fd, byte[] buf, int offset, int count)
Analog entsprechend der Mischung aus read(), write() und readOffset().
int lseek(int fd, int offset, int whence)
Den Lese-/Schreibzeiger im Filedeskriptor fd umpositionieren. (Das ist die Positionsangabe, ab der weiter gelesen bzw. geschrieben werden soll.) whence ist eine der Konstanten SEEK_SET, SEEK_CUR oder SEEK_END, welche besagt, ob das offset vom Anfang, der aktuellen Position oder vom Dateiende her gerechnet werden soll. offset darf auch negativ sein, solange das sinnvoll ist.
Beispiel: lseek(fd, 0, SEET_SET) setzt den Lesenzeiger wieder auf den Anfang der Datei.
int close(int fd)
Das Gegenstück zum open(), wenn man mit der Verarbeitung einer Datei fertig ist. Wird beim Beenden des Programms automatisch für alle noch offenen Dateien ausgeführt. Auch nützlich nach fork(), z.B. wenn eine offene Datei nur noch vom Kind-Prozess geöffnet benötigt wird. Dann sollte der Eltern-Prozess auf dieser Datei close() aufrufen.
Und noch mehr Methoden:

int pipe(int[] fd)
siehe "man 2 pipe". Man sollte sich erinnern, dass es pipe() gibt, sobald es in den Aufgaben unten erwähnt wird.
int dup2(int oldfd, int newfd)
siehe "man dup2". Braucht man zusätzlich, sobald man pipe() braucht ...
…
In der Klasse sind noch einige Methoden mehr, die aber für das Praktikum nicht relevant sind.

## Die Arbeitsumgebung
Um die Klasse KernelWrapper zu benutzen, kopiert man sich auf einem Rechner im Praktikum das Verzeichnis /opt/shell_versuch in ein neues, privates Verzeichnis, z.B. wie folgt:

cp -a /opt/shell_versuch .
Beginnt man zu arbeiten oder will man weiterarbeiten, dann wechselt man in das Verzeichnis und muss einmal das Skript source_mich aufrufen:

cd shell_versuch
source source_mich
Danach kann man mit einem beliebigen Editor wie z.B. "nano" Java-Quelltext bearbeiten:

nano hello.java
Dabei sollte der eigenen Quelltext auch die Klasse Kernelwrapper importieren, genau wie es im Quelltext hello.java schon enthalten ist:

import static cTools.KernelWrapper.*;
Übersetzen und Ausführen geht dann mit:

javac hello.java
java hello

## Dateien und Filehandles
Bevor es an die Aufgaben des Praktikums geht noch ein Exkurs zum Thema Dateien und Filehandles. Insbesondere soll auch kurz das Zusammenspiel mit fork() betrachtet werden.

### Dateien
Dateien dienen der persistenten Speicherung von Daten, typisch auf Festplatten/SSDs, USB-Sticks, SDRAM-Karten, Magnetbändern, usw. Heutzutage, unter Linux und Windows, sind Dateien meist als eine Sequenz von Bytes organisiert. Die Anzahl der Bytes ist die Länge der Datei und nur limitiert durch die Größe des Speichermediums.

Dateien sind Typfrei. Allerdings wird oft die Endung des Dateinamens ("extension") als Hinweis genutzt, was eine Datei enthält. Bekannt ist sicherlich .txt für Dateien, die Texte in UTF-8, früher ASCII enthalten. Andere Endungen enthalten ebenfalls UTF-8, meist in speziellerer Form: .java, .html, .json, .xml um nur einige zu nennen. Andere Endungen deuten auf ganz andere Kodierungen hin. .jpeg, .gif, .png enthalten z.B. wahrscheinlich Bilddaten, deren Kodierung man im Internet recherchieren kann. .exe deutet unter Windows auf ein ausführbares Programm hin. usw.

Editoren sind Programme, die eine Datei anzeigen, ändern und modifiziert wieder schreiben können. Für Textdateien gibt es Notepad, emacs, vi, nano und viele mehr. Für andere Dateiformate nutzt man andere Editoren, die den Inhalt sinnvoll bearbeiten können, wie z.B. Photoshop als Bildeditor. Aber auch vi kann durchaus Bilddateien bearbeiten, wenn man unbedingt will. Dies funktioniert, weil Dateien typfrei sind, wie schon gesagt.

### Dateien aus der Sicht eines Programmierers
Jedes Betriebssystem bietet Programmierern Dateien als Hilfsmittel an, um Daten dauerhaft zu speichern. Die Schnittstelle dazu ist bei allen Betriebssystemen mehr oder weniger identisch und soll hier am Beispiel von Linux vorgestellt werden.

## Lesen einer Datei
Ein minimales Programm (ohne Fehlerbehandlung), das den Inhalt einer Datei auf den Bildschirm bringt:

int fh = open("subdirectory/dateiname.txt", O_RDONLY);
uint8_t one_byte;
while (read(fh, &one_byte, 1)==1) {
printf("%c", one_byte);
}
close(fh);
open() öffnet die angegebene Datei (in "subdirectory" mit dem Namen "dateiname.txt") nur zum Lesen (O_RDONLY). Man erhält als Ergebnis ein sogenanntes "filehandle", im Programm die Variable fh.
read() liest über das filehandle ein Byte in eine Variable (Parameter "1" und "one_byte"). Solange read ein byte liefert ("==1") wird dieses auf den Bildschirm kopiert (mit "printf").
close() sagt dem Betriebssystem, dass mit der Datei nicht weiter gearbeitet wird. Das filehandle ist ab sofort ungültig.

Heutzutage würde man das ganze Objekt-Orientiert wie folgt beschreiben:

open() ist Konstruktor für die Klasse Filehandle. Die Instanz ist verbunden mit einer Datei auf dem persistenten Plattenspeicher/Filesystem. Wie dies geschieht ist versteckt in der Klasse.
one_byte = filehandle->read(1) ist der Aufruf um ein Byte zu lesen, liefert aber irgendwie auch zurück, wenn kein Byte mehr da ist. Z.B. als Exception.
filehandle->close() ist der Destruktor.

Ungewohntes Detail in obigem Programm: die Instanz der Klasse filehandle ist vom Typ int?!? Dies ist aber leicht zu erklären: der Objektorientierung ist es herzlich egal, wie man eine Instanz wiederfindet. In der vorliegenden, etwas antiquierten Fassung verwaltet die Klasse intern ein Array aller Instanzen, und indiziert eben dieses Array mit dem int.

### Filehandles
Ein Filedeskriptor steht für eine "geöffnete" Datei. Dieser Schritt wird gemacht, weil der Vorgang des Öffnens ziemlich Aufwendig ist, und dieser Aufwand vermieden werden soll bei den folgenden, häufigen Lese- uind Schreiboperationen.

Was genau im Filedeskriptor steht variiert je nach Betriebssystem. Im Prinzip findet man aber immer folgendes:

Das Grundlegendste: Die Verbindung zum Filesystem, also wo die Daten der Datei liegen.
Welche Rechte hat diese Öffnung? Lesen? Schreiben? Nur Anhängen?
Ist der Zugriff exklusiv? Manche Betriebssysteme verwalten hier auch Sperren (Locks, siehe Synchronisations-Versuch dieses Praktikums).
Im Filedeskriptor steht aber auch das für den Programmierer wichtigste:

Wo wird weitergelesen/weitergeschrieben?
Das Konzept von geöffneten Datei beinhaltet, dass eine Schreib-/Leseposition im Filedeskriptor verwaltet wird. Diese Position wird bei jedem Schreiben/Lesen automatisch weitergeschaltet. Ausserdem gibt es den Aufruf "seek()" (im Linux Kernel lseek(): "man lseek"), mit dem das Programm diese Schreib-/Leseposition frei manipulieren kann, z.B. um eine Datei ein zweites Mal auszulesen ohne sie erneut zu öffnen.

### Filehandles und fork()
Der Systemaufruf fork() bewirkt, dass auch alle filehandles dupliziert werden. Eine geöffnete Datei ist nach fork() doppelt geöffnet.

Was tun, wenn man eine Datei nur im Vater- oder nur im Kind-Prozess geöffnet haben will? Die einfachste Lösung ist: erst nach dem fork() öffnen! Dies funktioniert beim Umlenken mit < und > sehr gut (in Aufgabe 3a). Wenn das nicht geht, dann alle 'falsch geöffneten' Filehandles sofort nach dem fork() schliessen, damit diese offenen Filehandles nicht irgend etwas blockieren. (Das ist einer der kniffligen Punkte bei der Aufgabe 3b, beim umlenken mittels "|".)