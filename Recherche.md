# Recherche Rechtsgrundlagen
## Handy am Steuer benutzen
_"Smartphone, Tablet & Co. dürfen Sie nur während der Fahrt benutzen, wenn Sie sie nicht in der Hand halten, sondern diese sich in einer Halterung befinden." (ADAC)_
<br>
<br>
<br>
Um Bilder, die während der Fahrt gemacht werden, zuverlässig auswerten zu können, ist eine saubere Windschutzscheibe und eine gleichbleibende Handyhalterung wesentlich.
</br>
</br>
## Straßenverkehr beobachten (Dashcam)
_"Die Beobachtung mit Videokameras ist zudem nur erlaubt, soweit dies zur Wahrnehmung berechtigter Interessen für konkret festgelegte Zwecke erforderlich ist und keine Anhaltspunkte bestehen, dass schutzwürdige Interessen der Betroffenen überwiegen." (ADAC)_
<br>
<br>

Da wir mit diesem Projekt einen bestimmten Zweck verfolgen und keine Daten dauerhaft speichern, besteht auch kein Anhaltspunkt, der gegen das Interesse der Betroffen spricht.
<br>

<br>
<br>

# Alleinstellungsmerkmal
Die Besonderheit von unserem System ist neben der kostenlosen Verfügbarkeit ein Zusammenspiel von gespeicherten und live ausgewerteten Daten. Darüber hinaus wird durch Algorithmen ausgewertet, ob diese Daten der aktuellen Verkehrssituation entsprechen und ungefährlich sind.  Dieses System hebt sich somit durch unterschiedliche Datenquellen, Sicherheitsfunktionen und einer kostenlosen Verfügbarkeit von anderen Produkten ab.

<br>

<br>
<br>

# Zielgruppenfokus

Dieses System richtet sich an junge Personen, die noch wenig Erfahrung im Straßenverkehr haben. Üblicherweise besitzen diese Personengruppen nicht die finanziellen Mittel, um sich teurere Assistenzsysteme zu beschaffen, da diese mit dem Erwerb einen neuen KFZ verbunden sind. 

<br>

<br>
<br>


## Ziel unserer App
- mehr Sicherheit
- Unfälle vermeiden und reduzieren
- Hilft Behinderten, besser zu fahren
- Verkehr besser regeln
- neue Fahrer helfen

## Rentabilität
Das App ist kostenlos, so dass jeder es benutzen kann, und davon profitieren.
Kostenlose Apps werden häufiger genutzt und sind für jeder zur Verfügung.
Um viele Menschen von dem App profitieren können, wird unsere App kostenlos gemacht.
<br>
<br>

# Alternative Technologien
Die Hauptfunktion der App ist die Erkennung von Straßenschildern, die einen Einfluss auf die maximale Geschwindigkeit, die man fahren darf, haben. OpenCV ist durch die Möglichkeit Objekte mit der Smartphone-Kamera zu erkennen die erste Wahl gewesen, aber es gibt weitere Möglichkeiten, die für die App infrage gekommen wären oder möglicherweise im späteren Projektverlauf noch eingesetzt werden.

## Alternativen:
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

**ML Kit:**
- https://www.heise.de/developer/meldung/Machine-Learning-ML-Kit-kann-offline-uebersetzen-4422483.html
- https://developers.google.com/ml-kit/vision/text-recognition

**ADAC**
- https://www.adac.de/verkehr/recht/verkehrsvorschriften-deutschland/dashcam/
- https://www.adac.de/verkehr/recht/verkehrsvorschriften-deutschland/handyverstoss/