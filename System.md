# Funktionsweise mit OpenCV
Da Verkehrszeichen immer bestimmt geformt sind, werden wir mit OpenCV nur nach diesen Formen suchen und deren Inhalt weiterverarbeiten. Sollte der Inhalt einem im Programm hinterlegten Datensatz zugeordnet werden können, dann wird eingeschätzt, ob dieser für die Fahrsituation plausibel ist. Das Verkehrszeichen wird erst im Display angezeigt, wenn alle Sicherheitsfunktionen ein positives Ergebnis liefern und eine Falschmeldung unwahrscheinlich ist. Das Erkennen von Objekten mit OpenCV ist nicht cloudbasiert und benötigt somit keine andauernde Internetverbindung. Eine zusätzliche Netzwerkbelastung könnte sich negativ auf die Geschwindigkeitsermittlung auswirken. 
<br>

[Screenshot_Circle_Detector](https://github.com/robertKlein02/EPWS2223-Notzon-Al_Dakhel_Allah-Klein/blob/master/Artefakte/Screenshot/Screenshot_Circle_Detector.jpg)

<br>
<br>

# Geschwindigkeitserkennung Smartphone
Um die gefahrene Geschwindigkeit ermitteln zu können, wird eine durchgehende Internetverbindung benötigt. Das Smartphone bearbeitet in einem zeitlichen Intervall die Standorte des Nutzers, um die zurückgelegte Strecke in einer bestimmten Zeit zu ermitteln. Anschließend werden diese Daten auf die gewünschte Geschwindigkeitseinheit umgerechnet.
<br>

[Screenshot_Location](https://github.com/robertKlein02/EPWS2223-Notzon-Al_Dakhel_Allah-Klein/blob/master/Artefakte/Screenshot/Screenshot_Location.jpg?raw=true) (Später als Service im Hintergrund)

<br>
<br>
