# Blueprint
Das Buch „Bauplan für eine Seele“ von Dietrich Dörner hat mich vollkommen in seinen Bann gezogen. So sehr dass ich eine "Seele selber nachprogrammieren" will. Das geschieht im Buch auf Basis von Neuronen.

Neuronales Programmieren ist ein anderes Programmierparadigma. Es zwingt einen zum Beispiel als C-Entwickler imperative Strukturen aufzugeben und Probleme anders zu lösen, wie wir später sehen werden.

Aber was sind Neuronen eigentlich? Neuronen sind, als Informatik-Nerd gesprochen, die Prozessorbausteine der Natur. Sie sind das, was für einen Prozessor der Computerwelt NAND-Gatter sind. Ein Neuron kann ein NAND-Gatter nachahmen, womit mit Neuronen also auch Computer gebaut werden könnten. Ein Neuron kann aber noch mehr. Es ist in meinen Augen ausdrucksstärker. Zunächst jedoch zum Aufbau:

![](./neuron.png)

Zu sehen ist der Neuronenzellkörper (Soma). Aus dem Körper sprießen Dendriten und das Axon. Das Axon spaltet sich wiederum auf in Axonterminale. Die Terminale sind mit den Dendriten anderer Neuronen über sogenannte Synapsen verbunden. Soviel zum Aufbau eines neuronalen Netzes.
Ein Neuron kann erregt werden. Ist die Erregung stark genug, leitet das Neuron ein Signal über sein Axon an verbundene Neuronen weiter und erregt diese ebenfalls. Je näher die Synapse an einem Dendriten ist, desto stärker ist die Erregungsübertragung. Dabei kann die Synapse hemmend oder leitend wirken: die Erregung des Zielneurons wird entweder geschwächt oder gestärkt.

![](./model.png)

Eine mögliche Modellierung für Neuronen führt Gewichte w(i,j) für Synapsen ein – oder anders: für die Verbindung von Neuron i zu Neuron j. Ein positives Gewicht ist eine leitende Synapse, ein negatives Gewicht realisiert eine hemmende. Je höher der Betrag des Gewichtes, desto näher ist die Synapse am Dendrit – also desto stärker die Erregung oder Hemmung.
Die Eingabeneuronen liefern eine Ausgabe – einen numerischen Wert – welcher mit dem Gewicht multipliziert wird. Alle diese eingehenden Produkte werden aufsummiert (Übertragungsfunktion) und die Summe (Netzeingabe) durch eine Aktivierungsfunktion "gejagt". Ist das Ergebnis größer als ein gegebener Schwellenwert, wird das Ergebnis an die ausgehenden Neuronen weitergeleitet. Ansonsten nicht.

Aber halt, ich habe noch etwas unterschlagen! Werden Neuronen erregt und leiten diese Erregung häufig weiter, "merken" sich das die Synapsen und leiten oder hemmen stärker. Die Gewichte können also dynamisch sein. Die Neuronen "lernen". Wie ändert man aber diese Gewichte in der Modellierung? Eine Lösung ist überwachtes Lernen: An jede Ausgabe legt man einen erwarteten Wert. Die Differenz – der Fehler – wird auf die Gewichte zurückgerechnet: ein Wert in einer gewissen Proportion zum Fehler und zum Gewicht wird auf das Gewicht addiert oder von ihm abgezogen (siehe Hebb-Lernregel). 

Dörner's Anwendung der Lernregel erfolgt durch von ihm eingeführte Assozierungsneuronen. Die Synapsen sind nicht nur leitend und hemmend, nein, sie sind auch assoziierend und disassoziierend. Das heißt, sie erhöhen die Leitbarkeit der eingehenden Synapsen (Erhöhung des Gewichtsbetrags) oder verringern diese (Senkung des Gewichtbetrags).

