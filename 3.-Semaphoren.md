# Versuchsanleitung: Prozeßsynchronisation mit Semaphoren
Im Folgenden werden zuerst Zähler-Semaphore rekapituliert, die aus der Vorlesung bekannt sein sollten, bei Bedarf aber auch z.B. bei Wikipedia https://de.wikipedia.org/wiki/Semaphor_(Informatik) nachlesbar sind. Danach werden Grundmuster zur Verwendung derartiger Semaphoren gezeigt, die in der Praxis häufig vorkommen. Vor den eigentlichen Aufgaben wird dann noch das Framework beschrieben, das die Versuchsabläufe vereinfacht.

## Grundlagen
In diesem Versuch steht der Begriff Prozess allgemein für einen Vorgang, bei dem Befehle eines Programms nacheinander abgearbeitet werden, und beinhaltet auch sogenannte "Threads". Ein Prozess entspricht der normalen Abarbeitung von Programmen, die man als Programmierer kennt. Ein Programm kann sich selbst weitere Prozesse erzeugen, z.B. mittels fork(), siehe Shell-Versuch, so dass das Programm an zwei oder noch mehr Stellen gleichzeitig abgearbeitet wird. Mehrere Befehle eines Programms können dann gleichzeitig abgearbeitet werden!

Arbeiten mehrere Prozesse am gleichen Programm, dann existieren typisch Bereiche, in denen nur ein Prozess pro Zeiteinheit gleichzeitig arbeiten darf, wenn das Programm korrekt funktionieren soll. Derartige Abschnitte heissen kritische Abschnitte. Das wohl einfachste Beispiel für einen kritischen Abschnitt ist das sogenannte lost update Problem, das in Aufgabe 1 behandelt wird. Kompliziertere Synchronisationsprobleme existieren, haben aber keine einheitlichen, weit verbreiteten Namen.

Semaphore sind der Synchronisationsmechanismus, der in diesem Versuch benutzt wird. Genauer: es werden sogenannte Zähler-Semaphore benutzt, die flexibler sind als sogenannte binäre Semaphore.

In der Modellvorstellung besitzen Zähler-Semaphore intern eine Zählvariable (ein Integer) und eine Menge, in der wartende Prozesse eingetragen werden:

`struct semaphore {`
  `int count;`
  `collection waiting_processes;`
`}`
Semaphore wurden vom Niederländer Dijkstra eingeführt, der die zwei wichtigsten Operationen "passeren" und "vrijgeven" mit P und V abgekürzt hat. Auf gut Deutsch: p steht für passieren (im Sinne von: eine Bahnschranke passieren) und v steht für freigeben. Die Operationen sind wie folgt definiert:

`void p(semaphor) {`
  `semaphor.count -= 1;`
  `if (semaphor.count < 0) {`
    `1) add calling process to semaphor.waiting_processes;`
    `2) have the calling process sleep, until some v operation reactivates it;`
  `}`
`}`
`void v(semaphor) {`
  `semaphor.count += 1;`
  `if (at least one process in semaphor.waiting_processes) {`
    `remove one process from semaphor.waiting_processes and reactivate it;`
  `}`
`}`

Die Operationen P und V sind etwas Besonderes, weil sie garantieren, dass sie unteilbar ablaufen. Es ist Sache der Implementierung dies sicherzustellen. Semaphore werden deshalb üblicherweise vom Betriebssystem zur Verfügung gestellt, weil nur dieses eine derartige Garantie geben kann. Linux bietet Semaphore in etwas anderer Form an, und die weiter unten beschriebene Bibliothek konstruiert die gewünschten Zähler-Semaphore auf der Basis der vom Linuxkernel angebotenen Semaphore.

Detail am Rande: die Menge der wartenden Prozesse im Semaphor ist nach Definition wirklich nur eine Menge ohne Ordnung, d.h., man weiss nicht welcher Prozess bei der V-Operation geweckt wird. In der Praxis wird aber eigentlich immer eine Queue benutzt, d.h., der Prozess, der am längsten gewartet hat wird geweckt. Dies erleichtert auch das Verhindern des Verhungerns von Prozessen. Offiziell darf man sich darauf aber nicht verlassen.

### Aufgabe 0: Begriffe selbst recherchieren
Suchen Sie selbst Erklärungen für die Begriffe "busy wait" (dt. "Aktives Warten"), "deadlock" (dt. "Verklemmung") und "verhungern", z.B. in Wikipedia. (Vor dem Versuchstermin zu erledigen!)

## Muster
### Gegenseitiger Ausschluss
Der in der Praxis wohl bei weitem häufigste auftretende Synchronisationsfall ist ein sogenannter kritischer Abschnitt, der nur korrekt funktioniert, wenn maximal ein Prozess gleichzeitig darin Aktiv ist. Ein solcher kritischer Abschnitt erfordert gegenseitigen Ausschluß aller Prozesse.

Einen kritischen Abschnitt erkennt man daran, dass mehrere Prozesse potentiell gleichzeitig den Wert von einer einzigen Variablen schreiben wollen. Ebenfalls kritisch ist, wenn mehrere Variablen gelesen werden sollen, die voneinander abhängig sind. Schreibt nämlich ein Prozess diese Variablen, dann kann ein lesender Prozess evtl. eine Variable im neuen, eine andere noch im alten Zustand sehen, was insgesamt eine fehlerhafte Zustandserkennung ergibt.

Die Kunst beim Synchronisieren besteht darin, derartige Variablen bzw. kritische Abschnitte zu minimieren. Viele Programme bzw. Algorithmen sind nicht oder nur schlecht parallelisierbar, weil die Synchronisierung für viele oder sogar alle Variablen nötig wäre, mithin das ganze Programm ein einziger riesiger kritischer Abschnitt ist.

Kritische Abschnitte erfordern gegenseitigen Ausschluß, was alle Synchronisationsmechanismen beherrschen. Mit Semaphoren sieht das wie folgt aus:

`{  // einmal beim Programmstart nötig:`
  `mutex_semaphor = sem_init(1);`
`}`
`{  // der kritische Abschnitt wird mit P und V eingeklammert:`
  `sem_p(mutex_semaphor);`
  `... // kritischer Abschnitt`
  `sem_v(mutex_semaphor);`
`}`

Der kritische Abschnitt wird in P und V eingeklammert, und zwar mit einem Semaphor, das mit eins initialisiert wird. Ein derartig benutztes Semaphor heißt meist mutex für "mutual exclusive", und, falls mehrere davon auftauchen, meist verkettet mit dem Namen der Datenstruktur, die von diesem mutex geschützt wird, also z.B. ringbuffer_mutex. (Ein solches Semaphor nicht mutex zu nennen geht in die Richtung, als ob man die Laufvariable einer Schleife nicht i nennt.)

Der Gedankenschritt dabei ist: es gibt ein Betriebsmittel, das nur einmal verfügbar ist, weshalb das Semaphor mit eins initialisiert wird. Das zu schützende Betriebsmittel ist hier die Datenstruktur, also die einzelne Variable, die von diesem Semaphor geschützt wird.

### Handshake
Wenn ein Prozess auf etwas wartet, was ein anderer Prozess bereitstellt, dann kommt ein Muster zum Einsatz, das keinen etablierten Namen hat und deshalb hier einen Namen bekommt: Handshake. (Entsprechend einer Technik aus der Hardware, wo zwei Geräte Daten mittels Handshake austauschen.)

`{`
  `semaphor = sem_init(0);`
`}`

`{`
  `... // Bereitstellen von Daten`
  `sem_v(semaphor); // Daten freigeben`
`}`

`{`
  `sem_p(semaphor); // warten auf Daten`
  `... // Benutzen der Daten`
`}`

Das Semaphor wird mit 0 initialisiert, mittels V auf eins hochgezählt, sobald Daten bereit sind. Der andere Prozess wartet mittels P bis ihm ein anderer Prozess mittels V mitteilt, dass Daten bereit sind.

Die Denkweise ist hier: Anfangs gibt es noch gar keine Daten, lies: gar kein Betriebsmittel (deshalb die Initialisierung mit 0), bis ein Prozess ein solches bereitstellt, und dies mit V bekannt macht.

Oft braucht man dieses Muster symmetrisch mit einem zweiten Semaphor, mit dem der zweite Prozess mitteilt, dass der Bereich, in dem Daten bereitgestellt wurden wieder frei ist.

### Eine Menge gleichartiger Betriebsmittel
Zum Beispiel eine Druckerwarteschlange kann mehrere gleichartige Betriebsmittel enthalten, in diesem Fall Druckaufträge, die nacheinander ausgedruckt werden sollen. Mit Semaphoren verwaltet man derartiges wie folgt:

`{`
  `anzahl_druckauftraege = sem_init(0);`
`}`

`{`
  `... // Druckauftrag fertigmachen und in der Queue ablegen`
  `sem_v(anzahl_druckauftraege);`
`}`

`while (1) {`
  `sem_p(anzahl_druckauftraege);`
  `... // Einen Druckauftrag aus der Queue holen und bearbeiten`
`}`

Das Semaphor anzahl_druckauftraege dient dem Mitzählen der vorhandenen Druckaufträge. Die P-Operation wird dadurch zum Warten, bis wenigstens ein Druckauftrag vorliegt. Welcher Druckauftrag das ist, das entscheiden die Daten innerhalb der Queue, für deren Schutz ein weiteres Semaphor nötig ist, typisch ein Mutex-Semaphor. Letzteres schützt im Beispiel oben dann die Teile "in der Queue ablegen" und "aus der Queue holen". Das ausser dem zählenden Semaphor zusätzlich ein oder mehrere Mutex-Semaphore nötig sind ist typisch bei diesem Muster.

Die Denkweise bei diesem Muster ist, dass der Zähler des Semaphors direkt die Anzahl der Druckaufträge in der Warteschlange enthält, also mal wieder "die Anzahl der vorhandenen Betriebsmittel". Übrigens kann dieses Muster nicht ohne weiteres von binären Semaphoren oder Locks nachgebildet werden, weil das Zählen im Semaphor hier essentiell ist.

## Das Framework
Für die Aufgaben ist ein Framework in der Sprache C vorgegeben, das unter Linux lauffähig ist, und unter p:\ti_prak\sync bzw. unter /import/grpdrvs/ti_prak/sync auch in den Rechnerpools der SGI bereitsteht. Im Praktikum liegt es unter /opt/sync. Dieses Framework kopiert man sich komplett in ein eigenes Verzeichnis, z.B. mittels "cp -a /opt/sync ~/sync". In diesem Verzeichnis ("cd sync") kann man dann z.B. für die Aufgabe 1 die Datei "lost_update.c" laufen lassen, einfach indem man "make lost_update" (ohne die Endung ".c" !!!) eingibt. Zum Ansehen/Ändern kann man mit "nano lost_update.c" einen Editor starten.

Die Datei lost_update.c für Aufgabe 1 enthält auch weitgehende Beschreibungen dessen, was man zur Bearbeitung dieses Versuchs benötigt. Parallel zum folgenden Text anschauen!

Nach einigen einleitenden #include Statements (hier nicht erklärt) und der Definition von Konstanten mit #define folgt der Bereich, in dem man globale Variablen deklarieren sollte. Derartige Variablen müssen mit "volatile" (dt. flüchtig) deklariert werden, damit der Compiler weiß, dass er diese Variablen im Speicher lassen muss. Ohne volatile könnte es passieren, dass der Compiler Variablen zur Optimierung nur im Prozessor hält, und damit eine Kommunikation zwischen Prozessen unmöglich wird.

Danach folgt die Methode test_setup(), die es ermöglicht, Vorgaben zu machen, z.B. welchen Startwert eine Variable haben soll. Diese Routine muss ausserdem unbedingt die beiden Variablen "readers" und "writers" setzen, entsprechend dem Wunsch, wieviele Prozesse für die Routinen "reader()" und "writer()" jeweils gestartet werden sollen. Setzt man z.B. readers=3 und writers=5, dann werden acht Prozesse parallel gestartet.

Diese beiden genannten Routinen reader() und writer() befinden sich am Ende der Datei lost_update.c, und beinhalten hier den Code für das Lost-Update Problem. Genauer: writer() alleine enthält den Code, da eine Routine für das Problem ausreicht. reader() ist hier leer und wird auch nie aufgerufen. Das Framework bietet zwei Routinen an, weil man bei vielen der folgenden Probleme zwei verschiedene Codestücke benötigt, die auf gemeinsamen Variablen arbeiten.

Beide Routinen erhalten als Parameter eine fortlaufende Nummer, damit sich gleichartige Prozesse damit unterscheiden können. Der erste Prozess, der reader() bearbeitet, erhält als Parameter eine 0 übergeben, der zweite eine 1, usw. Ebenso erhalten alle Prozesse für writer() einen Wert ab 0. Beim Lost-Update Problem werden die Parameter allerdings nicht benötigt und einfach ignoriert.

Erst wenn sich alle Prozesse wieder beendet haben, die reader() und writer() bearbeitet haben, dann wird noch test_end() aufgerufen, beispielsweise um Ergebnisse testen oder ausgeben zu können.

Zur Synchronisation gibt es Semaphore, genauer Zähler-Semaphore, bereitgestellt in der Datei semaphores.c. Einmal kurz anschauen sollte man sich eher die Datei semaphores.h, in der die Operationen auf Semaphoren aufgelistet sind. sem_init(int startwert) gibt einen Zeiger auf ein neues Semaphor zurück, das mit dem gegebenen Startwert initialisiert wurde. sem_p(semaphor) und sem_v(semaphor) sind die oben bereits beschriebenen Operationen. Die Routinen sem_t(semaphor) und sem_count(semaphor) werden im Praktikum nicht benötigt.

// Eine Variable vom Typ sempahor deklariert man damit wie folgt:
  semaphore mein_semaphor;
// Der unbedingt als erstes nötige Initialisierungsaufruf:
  mein_semaphor=sem_init(123); // 123 ist hier ein zufaelliger Wert
// Semaphor-Operationen ruft man danach z.B. wie folgt auf:
  sem_v(mein_semaphor);
Makefile, main.c und sempahores.c muss man nicht anschauen, sind aber auch kein Geheimnis.

## Für alle Aufgaben gilt:
Für diejenigen, die noch nie C programmiert haben: nehmen Sie die vorgegebenen Quelltexte als Muster für Zuweisungen, Array-Zugriffe, Schleifen, etc. Wir erwarten hier nicht, dass sie die Sprache C ausreizen. Im Zweifelsfall den Betreuer fragen.

Grundsätzlich werden keine Lösungen akzeptiert, die in irgendeiner Form noch busy-wait machen, sofern die Aufgabe dies nicht explizit zuläßt.

Auch fehlerhaft synchronisierte Programme laufen oft fehlerfrei. Dies liegt daran, dass man "Glück" haben muss, dass der zeitliche Wechsel zwischen den Prozessen einen Fehler bewirkt. Ist ein nicht synchronisierter kritischer Abschnitt kurz, dann kann es durchaus passieren, dass auch tausende von Testläufen nie den Fehler bewirken. Der tritt erst ein, wenn das damit gesteuerte Atomkraftwerk seit 10 Jahren in Betrieb ist. In diesem Praktikum lassen Sie ein Programm nach einem erfolgreichen Lauf bitte immer gleich noch ein paar mal laufen, um wenigstens die Chancen zur Fehlererkennung ein bisschen zu erhöhen. Tritt nur ein einziger Fehler auf, dann deutet das definitiv auf fehlerhafte Synchronisation hin!

Man kann ein Programm immer mit Strg-C abbrechen. Dies ist z.B. nötig bei fehlerhafter Synchronisation, wenn ein Prozess für immer auf einem sem_p() hängen bleibt. Leider ist dieser Zustand nicht zu unterscheiden von einem Programm, dass still vor sich hin arbeitet. Hier deshalb der Hinweis, dass bei den Musterlösungen kein Programm dabei ist, das länger als eine Minute läuft.