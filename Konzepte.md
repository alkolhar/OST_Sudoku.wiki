Für dieses Projekt wurden hauptsächlich die Programmmuster MVC, Observer, Facade und Memento eingesetzt. Je nach gewünschter Funktionalität wurden die Muster abgewandelt implementiert. Dies beinhaltet zum Beispiel einen verringerten Funktionsumfang.
Die Struktur beziehungsweise den Aufbau des Klassendiagramms wurde vor allem durch das MVC Muster bestimmt. 
## Verwendete Programmmuster
Die vier angewendeten Programmuster wurden in einem Umfang eingebunden, wie es in der jeweiligen Implementation sinnvoll erschien. Dies bedeutet, dass nicht jedes Entwurfsmuster exakt der Definition der Gang of Four entspricht.
Das MVC dient der Trennung von Manipulation, Verwaltung und Visualisierung der Daten. Vereinfachte Versionen der Entwurfsmuster Observer und Facade vereinfachen die Kommunikation zwischen den Paketen. Schliesslich ist noch Verhaltensmuster Memento eingebunden, welches für die Verwaltung der Spielstände verwendet wird.
## MVC
Für das Projekt wurde das MVC-Pattern (Abb. 1) verwendet. Bei diesem Pattern sind die Darstellung, Speicherung und die Änderungsanfragen voneinander getrennt. Der Nutzer interagiert mit dem Controller. Dieser verarbeitet die entsprechenden GUI-Eingaben und ruft die dazugehörigen Methoden im Model auf. Im Model sind die Daten abgelegt und es stellt entsprechende Methoden zur Manipulierung dieser Daten zur Verfügung. Nach jeder Änderung teilt das Model der View mit, dass sich Daten verändert haben. Die View holt sich anschliessend die entsprechenden Daten und stellt diese dar damit der User diese interpretieren kann.

## Observer
Für den Informationsaustausch zwischen dem Model und der View wird ein leicht abgewandeltes Observer-Pattern verwendet. Das Model nimmt dabei die Rolle des Observable ein und die View die Rolle des Observer. Da die Struktur statisch ist müssen keine Observer hinzugefügt oder entfernt werden. Daher wurden diese Funktionen nicht implementiert. Das Modell ruft die eine Updatefunktion in der View auf. Diese organisiert sich die benötigten Daten und verändert sich entsprechend. Ein dynamisches Verhalten ist dabei nicht vorgesehen oder erwünscht.
## Facade
Controller, Model und View werden über ein Facade-Pattern angesprochen. Dieses stellt sicher, dass die einkommende Kommunikation über eindeutig definierte Pfade abläuft. Über Getter-Funktionen können auch auf Klassen hinter der Facade zugegriffen werden. Dieses Vorgehen wird zum Auslesen von Daten verwendet, zum Beispiel bei der Anknüpfung des Timers und der View mit dem Observer-Pattern.
## Memento
Für die Funktion des Redo und Undo wurde das Memento-Pattern verwendet. Dieses kann Spielzustände abspeichern, verwalten und wiedergeben. Dadurch ist es möglich Eingaben und Manipulation wieder rückgängig zu machen. Nach jeder gültigen Eingabe des Nutzers wird ein Memento erstellt und abgelegt. Dadurch kann wieder bis zum Anfang des Spieles zurückgespult werden. Ebenso ist es durch dieses Pattern möglich wieder vorzuspulen, wenn in der Zwischenzeit keine Änderung vorgenommen wurde.
 

