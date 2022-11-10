# Exposee

Projekt von: Roua Al Dakhel Allah, Jonas Notzon, Robert Klein


**Zielsetzung:**
Unsere Anwendung soll allen Menschen die Möglichkeit bieten, sich bestmöglich an die Geschwindigkeitsbegrenzungen zu halten und in der Zukunft keine Schilder mehr zu übersehen. Darüber hinaus wird es allen Einkommensschichten ermöglicht, auf Technik zuzugreifen, die unsere Straßen sicherer macht. Da viele Menschen ein Auto nur wegen der Assistenzsysteme erwerben, könnte dieser freie Zugang zur Technik sich positiv auf unsere Umwelt auswirken.



**Problemraum:**
Der Problemraum besteht aus der Verfügbarkeit von Technik, die eine signifikante Rolle in der Sicherheit im Straßenverkehr spielt und Personen, die sich diese nicht leisten können. Durch das Vorenthalten dieser Assistenzsysteme für die Einkommensschwächeren geht eine Gefährdung für alle Teilnehmer im Straßenverkehr aus. Im Übrigen benötigen Auszubildende oder Studenten eher solche Systeme, da sie über weniger Erfahrung im Straßenverkehr verfügen.



**Relevanz:**
Durch Assistenzsysteme ist der Auffahrunfall um bis zu 36 % zurückgegangen (MB-Analysen). Auch wenn eine Applikation nicht genau auf ein Fahrzeug abgestimmt ist und somit auch nicht genau funktioniert, könnten dennoch einige Unfälle damit vermieden werden. Dies ist besonders für Fahranfänger relevant, die ein schmales Budget haben und sich kein Neuwagen leisten können.



**Anzeige:** Da ein Straßenschild schonmal übersehen werden kann, und es dem Fahrer ermöglicht, sich besser auf den Straßenverkehr zu konzentrieren, wenn ihm beim Behalten der derzeitigen Geschwindigkeit und beim Überlegen, ob diese noch gilt oder aufgehoben ist, geholfen wird, soll unsere App auf dem Display des Smartphones in groß das derzeitige Straßenschild anzeigen. Die derzeitige maximal zu fahrende Geschwindigkeit soll in einem roten Kreis wie ein Straßenschild dargestellt werden.


**System:** Das Smartphone, welches in der Windschutzscheibe befestigt ist, soll durch seine Kamera die Straßenschilder erkennen und diese mit einer Datenbank abgleichen. Durch die Datenbank kann die Geschwindigkeit angezeigt werden, obwohl die Kamera ein Schild übersehen hat, wenn es z.B. durch etwas verdeckt wird. Durch mehrfaches Hochladen der gleichen Daten, soll sichergestellt werden, dass ein Schild richtig erkannt wurde. Somit ist ein Schild, nur weil es z.B. nicht erkannt wurde, nicht direkt weg und wird aus der Datenbank gestrichen, sondern erst nach wiederholtem nicht erkennen. Dazu wird an einer Warnung bei Geschwindigkeitsüberschreitung überlegt.
Als Bibliothek soll OpenCV benutzt werden, um eine Schilderkennung möglich zu machen. Sie App wird mit Android Studio und Kotlin geschrieben und die Datenbank mit Firebase.


**Probleme, die dabei auftreten, sind:**

* Straßenverkehrsregeln: z.B. aufheben der Geschwindigkeit nach einer Kreuzung Innerorts
* Rechtslage: Die Aufnahme des Straßenverkehrs durch eine Kamera
* Handy am Steuer: Wann darf die App benutzt werden

<br>
<br>

# Alleinstellungsmerkmal

<br>
<br>

# Zielhierarchie

<br>
<br>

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

# Recherche Rechtsgrundlagen
### Handy am Steuer benutzen
_"Smartphone, Tablet & Co. dürfen Sie nur während der Fahrt benutzen, wenn Sie sie nicht in der Hand halten, sondern diese sich in einer Halterung befinden." (ADAC)_
<br>
[Quelle: ADAC](https://www.adac.de/verkehr/recht/verkehrsvorschriften-deutschland/handyverstoss/)
<br>
<br>
Um Bilder, die während der Fahrt gemacht werden, zuverlässig auswerten zu können, ist eine saubere Windschutzscheibe und eine gleichbleibende Handyhalterung wesentlich.
</br>
</br>
### Straßenverkehr beobachten (Dashcam)
_"Die Beobachtung mit Videokameras ist zudem nur erlaubt, soweit dies zur Wahrnehmung berechtigter Interessen für konkret festgelegte Zwecke erforderlich ist und keine Anhaltspunkte bestehen, dass schutzwürdige Interessen der Betroffenen überwiegen." (ADAC)_
<br>
[Quelle: ADAC](https://www.adac.de/verkehr/recht/verkehrsvorschriften-deutschland/dashcam/)
<br>

Da wir mit diesem Projekt einen bestimmten Zweck verfolgen und keine Daten dauerhaft speichern, besteht auch kein Anhaltspunkt, der gegen das Interesse der Betroffen spricht.
<br>
</br>
</br>
</br>
