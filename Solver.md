## Automatischer Löser
Der automatische Löser muss zwei verschiedene Funktionen beinhalten. Erstens muss er möglichst schnell eine Lösung zu einem beliebigen Sudoku finden. Zweitens muss er für den automatischen Sudoku Erzeuger eine Funktion beinhalten, um zu prüfen, ob das Sudoku nur eine Lösung besitzt. Ein gültiges Sudoku enthält nur eine Lösung und dies muss mehrmals vom automatischen Sudoku Erzeuger geprüft werden, daher sollte diese Funktion möglichst wenig Zeit in Anspruch nehmen.
Das Suchen einer Lösung wie auch die Prüfung auf eine Lösung wird mit dem gleichen Algorithmus durchgeführt. Dabei handelt es sich um den Algorithmus X mit den Dancing Links von Donald E. Knuth, der das Sudoku höchst effizient löst. Dafür wird das Sudoku Problem zuerst in ein Exact Cover Problem umformuliert. Das Ergebnis ist eine binäre Matrix, die in Dancing Links konvertiert wird. Mit dem Algorithmus X werden durch Backtracking die Lösungen gefunden. Am Schluss wird die Lösung aus den Dancing Links gelesen.

### Beispiel: Lösen eines 2x2 lateinischen Quadrates
Da das Lösen eines Sudokus zu aufwändig wäre, soll das Vorgehen des Algorithmus X mit den Dancing Links an einem kleinen Beispiel, dem lateinischen Quadrat, erklärt werden. Das 2x2 lateinische Quadrat ist ähnlich wie ein Sudoku, jedoch hat es keine Blöcke (Unterquadrate). Bei einem 2x2 lateinischen Quadrat muss man die Ziffern 1 und 2 so einfüllen, dass sie in jeder Zeile und Spalte jeweils nur einmal vorhanden sind.

Durch Einsetzten einer Ziffer wird schnell erkannt, dass dieses Problem zwei gültige Lösungen beinhaltet. Sobald eine erste Ziffer eingesetzt ist, gibt es genau eine Lösung, um das 2x2 lateinische Quadrat zu lösen.

Durch die Ähnlichkeit des 2x2 lateinischen Quadrats mit dem Sudoku und seiner Einfachheit kann der Algorithmus X mit den Dancing Links anschaulich daran erklärt werden. Im Folgenden werden daher die verschiedenen Algorithmen auf das lateinische Quadrat angewandt.

### Exact Cover Problem
Um das 2x2 lateinische Quadrat als Exact Cover Problem zu formulieren, müssen die Möglichkeiten und Bedingungen gefunden werden. Alle Möglichkeiten einer Ziffer in einem Feld, werden als Zeile in eine Exact Cover Matrix übertragen. Bei vier möglichen Feldern und zwei möglichen Ziffern sind das insgesamt acht Zeilen in der Exact Cover Matrix. Die Bedingungen werden als Spalten eingetragen und lauten im Fall des 2x2 lateinischen Quadrats:

* Bedingung 1-4: Eine Ziffer muss in jedem Feld stehen.
* Bedingung 5-8: Jede Ziffer darf nur einmal in der Zeile vorkommen.
* Bedingung 9-12: Jede Ziffer darf nur einmal in der Spalte vorkommen.

Somit hat jede Möglichkeit drei Bedingungen, um eingesetzt werden zu können. Die Exact Cover Matrix hat also pro Zeile drei Einträge. Für einen Computer wird diese Exact Cover Matrix als binäre Matrix dargestellt, um performant damit zu rechnen. Jeder Eintrag in der Matrix wäre eine Eins. Mit acht Möglichkeiten und jeweils drei Bedingungen wären dies 24 Einträge.

Um eine Lösung mit der Exact Cover Matrix zu finden, werden einzelne Zeilen zusammengenommen, sodass in jeder Spalte genau ein Eintrag in der Exact Cover Matrix vorhanden ist. Fehlt ein Eintrag in einer Spalte oder ist kein Eintrag vorhanden, ist die Lösung unvollständig oder erfüllt die Bedingungen des Problems nicht. Das Resultat kann durch die Zeilennummer abgelesen werden oder durch die Bedingungen bestimmt werden.

Für einen Computer ist die Deklarierung eines Exact Cover Problems sehr einfach, da man es als binäre Matrix formulieren kann. Eine Lösung kann mit dem Computer auch gefunden werden, jedoch ist dies stark abhängig von der Grösse der Exact Cover Matrix. Dabei ist die Exact Cover Matrix hauptsächlich mit Nullen gefüllt, die nicht zur Suche einer Lösung beitragen. Um diese Probleme zu lösen, wird die Exact Cover Matrix nicht als binäre Matrix formuliert sondern als Dancing Links.

### Dancing Links
Dancing Links ist eine Datenstruktur, die aus vierfachverketteten Listen besteht. Die Einträge können aus der Exact Cover Matrix übernommen werden. Jeder Eintrag bekommt einen Pointer zum linken-, rechten-, oberen- und unteren Eintrag. Eine weitere Zeile wird gebraucht, um einen Überblick der verschiedenen Möglichkeiten zu erhalten. Diese Zeile enthält einen zusätzlichen Eintrag, der die Wurzel zur gesamten Datenstruktur darstellt.

Die Dancing Links schaffen mit der Operation «Covering» eine Möglichkeit, um eine Spalte aus der Datenstruktur zu entfernen. Somit können bei der Suche nach einer Lösung des Problems die überschneidenden Spalten entfernt werden. Dies erfolgt bei einem Eintrag x so:

`x.left.right = x.right;`
`x.right.left = x.left;`

Die Pointer werden umgeleitet (Abb. 6 rot) und dadurch erhält die Datenstruktur auch den Namen «Dancing Links». Diese Operation kann vertikal wie auch horizontal angewendet werden. Solange ein Pointer auf den Spaltenkopf zeigt, kann die Operation rückgängig gemacht werden, da die Pointer der entfernten Einträge erhalten bleiben. Beim Eintrag x funktioniert dies so:

`x.left.right = x;`
`x.right.left = x;`

Diese Operation wird «Uncovering» genannt und wird beim Backtracking benötigt. Dabei kann das «Covering» in der umgekehrten Reihenfolge wieder rückgängig gemacht werden. 

Durch die Dancing Links fallen alle leeren Einträge aus der binären Matrix weg. Des Weiteren können die einzelnen Spalten einfach entfernt und wieder hinzugefügt werden. Die ganze Datenstruktur ist eine höchst effiziente Formulierung eines Exact Cover Problems [1].

### Algorithmus X
Mit dem Algorithmus X kann ein Exact Cover Problem gelöst werden. Dabei kann dies als binäre Matrix oder als Dancing Links geschehen. Mit Backtracking wird nach einer Lösung gemäss dem folgenden Schema gesucht:

1.	Es wird eine Spalte gewählt, die noch keinen Eintrag in dem «solution set» hat. Dies kann auf verschiedene Weisen geschehen, z.B. bei der «S Heuristik» wird die Spalte mit den wenigsten Einträgen gewählt. Falls keine Spalte mehr vorhanden ist, wurde eine Lösung gefunden. Bei der Suche nach mehreren Lösungen wird bei der zuletzt gewählten Zeile fortgefahren.
2.	Eine Zeile, die einen Eintrag in der Spalte vom ersten Schritt hat, wird ausgewählt. Wenn es keine unbenutzten Zeilen mehr gibt, muss alles rückgängig gemacht werden, bis eine unbenutzte Zeile vorhanden ist.
3.	Die Zeile aus Schritt 2 wird dem «solution set» hinzugefügt.
4.	Die Spalten, welche durch die ausgewählte Zeile aus Schritt 2 erfüllt sind, werden entfernt.
5.	Wieder bei Schritt 1 anfangen.

Das Vorgehen des Algorithmus X ermöglicht das Finden einer oder aller Lösungen eines Exact Cover Problems. In der Kombination mit den Dancing Links entsteht ein höchst effizienter automatischer Löser, der auch für grosse Exact Cover Probleme alle Lösungen ausfindig machen kann.

### Anwendung auf das Sudoku
Für die Anwendung auf ein Sudoku muss nur die Exact Cover Matrix umgeschrieben werden. Die Umwandlung zu den Dancing Links bleibt dieselbe und das Lösen mit dem Algorithmus X ändert sich nicht. Die Ziffern Eins bis Neun können in 81 Felder geschrieben werden, was insgesamt 729 Möglichkeiten sind. Im Gegensatz zum lateinischen Quadrat hat das Sudoku eine weitere Bedingung, dass jede Ziffer nur einmal in einem Block (Unterquadrat) vorkommen darf. Diese vier Bedingungen sehen wie folgt aus:

* Bedingung 1-81: Eine Ziffer muss in jedem Feld stehen
* Bedingung 82-162: Jede Ziffer darf nur einmal in der Zeile vorkommen
* Bedingung 163-243: Jede Ziffer darf nur einmal in der Spalte vorkommen
* Bedingung 244-324: Jede Ziffer darf nur einmal in einem Block vorkommen

Die Bedingungen werden in der Exact Cover Matrix als Spalten eingetragen, wobei die Möglichkeiten als Zeilen eingesetzt werden. Schlussendlich ergibt dies eine 729x324 Exact Cover Matrix. Dabei hat diese Matrix nur 2916 Einträge, da pro Zeile vier Bedingungen benötigt werden. Somit lohnt sich der Einsatz von Dancing Links enorm.