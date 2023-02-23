# Projektplan
|    Datum   | Audit |     Verantwortlich   | Aufgabe 
| :--------: | :---: | -------------------: | -
|`14.11.2022`|  `1`  | Roua Al Dakhel Allah | Recherche Rechtsgrundlagen 
|     \|     |   \|  | \|                   | Zielhierarchie 
|     \|     |   \|  | \|                   | Alleinstellungsmerkmale
|     \|     |   \|  |     Robert Klein     | Schilderkennung: Zulässige Höchstgeschwindigkeit
|     \|     |   \|  | \|                   | Geschwindigkeitserkennung
|     \|     |   \|  | \|                   | Proof-of-Concepts (PoC)
|     \|     |   \|  | \|                   | Funktionsweise OpenCV
|     \|     |   \|  |     Jonas Notzon     | Alternativen neben OpenCV
|     \|     |   \|  | \|                   | Aufwandsanalyse
|     \|     |   \|  | \|                   | Projektplan
|     \|     |   \|  | \|                   | Präsentationslayout Audit 1
|     \|     |   \|  | \|                   | Domänenmodell (Soll/Ist-Zustand)
|`12.12.2022`|  `2`  |     Jonas Notzon     | Technik
|     \|     |   \|  | \|                   | Kommunikationsmodell
|     \|     |   \|  | \|                   | Weiterentwicklung Domänenmodell
|     \|     |   \|  | \|                   | Weiterentwicklung Projektplan
|     \|     |   \|  | \|                   | Präsentationslayout Audit 2
|     \|     |   \|  |     Robert Klein     | PoC Verbesserungen
|     \|     |   \|  | \|                   | PoC Begründung
|     \|     |   \|  | \|                   | PoC Abdeckung Probleme/Soll-Zustand
|     \|     |   \|  | \|                   | Geschwindigkeitswarnung
|     \|     |   \|  | \|                   | Texterkennung (Km/h) auf Schildern
|     \|     |   \|  | \|                   | Projektrisiken
|`16.01.2023`|  `3`  |     Robert Klein     | Prototyp
|     \|     |   \|  | \|                   | Durchführung PoC
|     \|     |   \|  |         TEAM         | Modellierung Anwendungslogik
|     \|     |   \|  |     Jonas Notzon     | Weiterentwicklung Modelle
|     \|     |   \|  | \|                   | Begründung Modelle
|     \|     |   \|  | \|                   | Präsentationslayout Audit 3
|     \|     |   \|  | \|                   | Weiterentwicklung Projektplan
|`27.02.2023`|  `4`  |     Robert Klein     | Implementierung der Modelle
|     \|     |   \|  | \|                   | Funktionstest
|     \|     |   \|  |     Jonas Notzon     | Fazit Projekt und Ziele
|     \|     |   \|  | \|                   | Präsentationslayout Audit 4
|     \|     |   \|  |         TEAM         | Poster Erstellung


<br>
<br>

# Aufwandsanalyse

1. Die generelle Erkennung von Objekten (Kreisen) wurde bereits umgesetzt und das Erkennen von runden Schildern ist gut umsetzbar, mit einer Texterkennung für die Geschwindigkeitszahlen darauf.
2. Das erkennen, der Geschwindigkeit des Smartphones wird gerade programmiert und wird bis zum 2. Audit gut umsetzbar sein.
3. Von einer Datenbank wie, die von Google Höchstgeschwindigkeiten auslesen und mit Daten aus der eigenen Datenbank vergleichen, um Koordinaten mit Geschwindigkeiten an das Smartphone zu senden, soll bis Audit 3 realisiert werden.
4. Die Erkennung von Schildern, die die Geschwindigkeit begrenzen, aber nicht rund sind und mit eventuellen Einschränkungen (Mo-Fr von 7-16Uhr) ist wesentlich komplexer und wird auf Audit 4 gesetzt. Genau so mit Warnungen des Fahrers bei Überschreitung der Geschwindigkeit.
5. Weitere Funktionen sind vorstellbar, aber werden wahrscheinlich nicht im Rahmen von EP umgesetzt werden können. Dazu wird eine Weiterentwicklung in Erwägung gezogen.

<br>
<br>

# Zielhierarchie
![Zielhierarchie](https://github.com/robertKlein02/EPWS2223-Notzon-Al_Dakhel_Allah-Klein/blob/master/Artefakte/Zielhierarchie.jpg?raw=true)
<br>
<br>
