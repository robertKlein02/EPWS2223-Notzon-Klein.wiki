Die Hauptfunktion der App ist die Erkennung von Straßenschildern, die einen Einfluss auf die maximale Geschwindigkeit, die man fahren darf, haben. OpenCV ist durch die Möglichkeit Objekte mit der Smartphone-Kamera zu erkennen die erste Wahl gewesen, aber es gibt weitere Möglichkeiten, die für die App infrage gekommen wären oder möglicherweise im späteren Projektverlauf noch eingesetzt werden.

* **Google Cloud Vision API**
  * Nutzt eine cloudbasierte KI zum Erkennen von Objekten und Text
  * Kostet ab 1.000 Bilder pro Monat Geld
  * Gute Erkennung von Objekten
* **AWS - Amazon Rekognition**
  * Nutzt auch cloudbasierte Services
  * Kostet nach 12 Monaten Geld
  * Gute Erkennung von Objekten
* **SimpleCV**
  * Ist Kostenlos
  * Nur in Python verwendbar
* **Google ML Kit - Texterkennung**
  * Ist Kostenlos
  * Kann Texte von Schildern erkennen (z.B. Km/h Begrenzungen)

**Cloud Vision und AWS** fallen aus den möglichen Technologien für dieses Projekt raus. Obwohl sie eine gute Erkennung von Objekten haben, die im sich bewegenden Auto der App zugutekommen würde, sind die Kosten, die durch die Nutzung entstehen für uns nicht zielführend. Die App soll eine kostengünstige Alternative zu anderen Systemen wie Navigationssysteme oder OnBoard Technologien im Auto sein und monatliche oder jährliche Ausgaben würden uns zwingen ein Abo einzuführen, was nicht stattfinden soll.
Außerdem muss eine Internetverbindung bestehen, um Bilder auswerten zu können, was die das Anzeigen der derzeitigen Maximalgeschwindigkeit verlangsamt oder sogar ganz aussetzten, kann.

**SimpleCV** ist von den Funktionen, der Offline Nutzung und da es kostenlos ist, für das Projekt sehr gut geeignet, allerdings soll es in Kotlin für eine mobile Anwendung geschrieben werden und da es sich dabei um eine reine Python Bibliothek handelt, fällt es raus.

**Google ML Kit** ist kostenlos und offline verfügbar. Es ist ein Software Development Kit, welches unter anderem zur Erkennung von Texten genutzt werden kann. Möglicherweise wird es im Verlauf des Projektes dafür benutzt, die Zahlen von Geschwindigkeitsschildern auslesen zu können und ist somit auf der Liste der Technologien, die verwendet werden können.

## Quellen:
**Google Cloud Vision:**
- https://cloud.google.com/vision/
- https://www.youtube.com/watch?v=eve8DkkVdhI

**AWS - Amazon Rekognition:**
- https://aws.amazon.com/de/rekognition/?nc=sn&loc=0
- https://aws.amazon.com/de/rekognition/pricing/?nc=sn&loc=4

**SimpleCV:**
- http://simplecv.org/
- https://www.youtube.com/watch?v=vMaZ1ML1W9U

**ML Kit: **
- https://www.heise.de/developer/meldung/Machine-Learning-ML-Kit-kann-offline-uebersetzen-4422483.html
- https://developers.google.com/ml-kit/vision/text-recognition