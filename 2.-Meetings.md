# Inhalt
Hier sind alle wöchentlichen Besprechungen während der Labor Games Vorlesung aufgelistet.

## Woche 1 - 30.09.2021
### Themenbesprechung
Es wurden mögliche Themen besprochen. Meine Ideen waren unter anderem:

* Ein ARPG im Stile von Diablo, dass zufallsgenerierte Level und ein Lootsystem enthält
* Ein JRPG im Stile der klassischen Final Fantasys mit einem Fokus auf dem Kampfsystem
* Eine Göttersimulation auf Basis der ML-Agents

### Hinweise
* Klaren Fokus auf einzelne Systeme setzen
* Konkrete Beispiele herausarbeiten


## Woche 2 - 07.10.2021
### Themenwahl
Beim 2. Meeting wurden noch einmal meine Themenausarbeitungen besprochen. Dabei war auch die Idee einen City Builder mit dem Fokus auf dem Straßennetz umzusetzen.
Das Thema wurde positiv aufgenommen und schlussendlich auch gewählt.


## Woche 3 - 14.10.2021
### Ergebnisse vorgestellt
* Bezier Kurven
* Erste Implementierung der Mesh Generierung aus der Kurve heraus

### Meine Themen
Ich habe in der vergangenen Woche ein 1. Konzept ausgearbeitet, hatte aber noch einige Unsicherheiten.

### Freie Platzierung vs. Grid
Ich war mir noch unsicher, ob die Umsetzung eines komplett freien Bausystems nicht zu kompliziert werden würde. Als Konsequenz daraus müssen die Meshes prozedural generiert werden (Straßen und vor allem Kreuzungen), alle Berechnungen sind Vektorbasiert und es muss viele Checks geben.

### Ergebnisse
Ich soll die Ziele, Risiken und Herangehensweisen dokumentieren. Es ist nicht so wichtig, wenn am Ende nicht alle Funktionen perfekt funktionieren.


## Woche 4 - 21.10.2021
### Ausgefallen


## Woche 5 - 28.10.2021
### Ausgefallen


## Woche 6 - 04.11.2021
### 1. Präsentation
Deshalb keine Besprechung.


## Woche 7 - 11.11.2021
### Ergebnisse
* Implementierung des Bausystems wurde angefangen
* Die Straßen-Collider werden korrekt erzeugt
* Die Wegpunkte der Straßen für den Verkehr werden erstellt

### Ziele für die nächste Woche
* Es soll möglich sein ein richtiges Straßennetz zu bauen, welches korrekt verbunden wird

### Fragen
* Umsetzung der UI Einblendungen in City Skylines waren mir nicht ganz klar


## Woche 8 - 18.11.2021
### Krank


## Woche 9 - 25.11.2021
### Ergebnisse
* Straßennetze können gebaut werden
* Kreuzungen werden so miteinander verbunden, dass sie für das Pathfinding benutzt werden können

### Probleme
Der Aufbau der Datenstruktur welche die Kreuzungen, Straßensegmente, und Wegpunkte sinnvoll miteinander verbindet, dass sowohl die Meshes generiert, der Spielerinput registriert und das Pathfinding funktioniert ist nicht ganz einfach. Hier wird mit Sicherheit später ein Umbau nötig wenn klar ist, welche Funktionen noch gebraucht werden.

### Ziele
* Es können zwar Straßennetze innerhalb bestehender Straßen angefügt werden, aber wenn man die Enden verbinden möchte, funktioniert das noch nicht


## Woche 10 - 02.12.2021
### Blockwoche


## Woche 11 - 09.12.2021


## Woche 12 - 16.12.2021
### 2. Präsentation
Deshalb keine Besprechung.


## Woche 13 - 13.01.2022
###Ergebnisse
* Mehrere Straßen an einer Kreuzung sind möglich
* Pathfinding funktioniert auf einer Straße ohne Verbindung
* Die Wegpunkte vom Haus zur Kreuzung und umgekehrt werden generiert
* Baugebiete wurden eingefügt
* 3 unterschiedliche Gebäudearten wurden integriert
* Menschen mit einfachem Verhalten wurden integriert

### Ziele
* Kreuzungslogik einbauen
* Wegpunkte auf der Kreuzung generieren


## Woche 14 - 20.01.2022
### 3. Präsentation
Deshalb keine Besprechung.