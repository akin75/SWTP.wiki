# Das Spiel
<img width="375" alt="Bildschirmfoto 2023-09-09 um 14 40 32" src="https://github.com/akin75/SWTP/assets/73490567/64820c3a-f1e0-44ff-954b-be8590639c9f">

![image](https://github.com/akin75/SWTP/assets/73490567/32c0d417-0f97-4996-b74e-3e9f791dde7c)

Wir haben uns dafür entschieden einen 2D-TopDown-Shooter zu programmieren. Inspiriert lassen haben wir uns von "Dead Ops", was ebenfalls ein TopDown-Shooter ist aber in 3D. Es ist ein Zombie Survival Spiel von der Call of Duty Reihe, diese aber ist aus der Vogelperspektive.
Da wir noch unerfahren waren im Game Development haben wir uns für 2D entschieden, was uns auch vom Tutor empfohlen wurde.

In unserem Spiel handelt es sich ebenfalls um das Überleben von Zombie Wellen. Man hat verschiedene Waffen mit denen man sich verteidigen und die Zombies erledigen muss. Wir haben auch einen Shop, wo man seine Waffen verbessern kann. Und nach jedem Aufstieg eines Levels können wir von 4 Perk Upgrades eins auswählen, was wir upgraden möchten. Diese Idee kommt aus dem Spiel "Archero", wo man eher nach jedem Raum ein Perk auswählen und upgraden konnte.

Einen roten Faden hatten wir nicht wirklich. Uns war es wichtig nicht zu seriös zu werden. Also das entwickeln und implementieren auf was wir Lust hatten. Wir hatten jedes Sprint neue Ideen, die wir dann als Ticket angelegt und erfüllt hatten. Die Vorstellung schon von einem fertigen Spiel war nicht wirklich da, deshalb brauchten wir auch etwas länger in den Sprint Meetings.

Aus der Grafik kann man unsere ersten Ideen und Mockups entnehmen, was wir für die Zwischenpräsentation erstellt hatten.

# Der Spieler
![image](https://github.com/akin75/SWTP/assets/73490567/c8010a4f-fa60-474d-aa3e-d5ba1a330426)

Der Spieler besteht aus einem Zombie Prefab. Wir haben es umgefärbt und die Arme angepasst, sodass sie bei jedem Schuss eine Rückstoß Bewegung macht. Mit den Tasten W,A,S,D kann man den Spieler bewegen. Wenn der Spieler sich bewegt hört man die Schritte.

Wir haben als Spieler 4 verschiedene Waffen. Es gibt die Pistole, Dual Pistole, Maschinengewehr und Schrotflinte. Mit jedem Aufstieg eines Levels, schaltet man eine Waffe frei. Starten tut man mit der bloßen Pistole. Damit der Spieler nicht zu stark wird für den Anfang, haben wir ein Nachladesystem hinzugefügt. Der Spieler hat nämlich unendlich Munition. Nachladen tut man mit der Taste "R".

# Zombies
![image](https://github.com/akin75/SWTP/assets/73490567/df3c8794-756b-4237-b1a0-01a38f36e7d6)

Es gibt viele verschiedene Arten von Zombies. Uns war es wichtig es nicht bei einer Zombie Variation zu lassen.
Die Zombies geben dem Spiel eine Abwechslung und viele weitere Herausforderungen.
Von 3 Zombie Varianten gibt es auch eine Boss Variante.

## Hier die Auflistung der Zombies (von Links nach Rechts):
* **Normaler Zombie**
* **Exploder :** Ein explodierender Zombie, wenn er in die Nähe des Spielers gelangt, explodiert er und verursacht viel Schaden
* **Runner :** Ein schneller Zombie, schneller als alle anderen
* **Spitter :** Ein Fernkampf Zombie, "spuckt" auf den Spieler Projektile die Schaden verursachen
* **Mini Zombie :** Ein Zombie, welches durch das Sterben eines Zombies entsteht, es kommen mehrere statt nur einer
* **Crawler :** Ein krabbelnder Zombie
* **Tank :** Ein Zombie das viel Schaden aushält

## Die Boss Varianten (von Links nach Rechts):
* **Boss Exploder**
* **Boss Spitter**
* **Boss Tank**









