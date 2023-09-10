# Spiel Name
<img width="375" alt="Bildschirmfoto 2023-09-09 um 14 40 32" src="https://github.com/akin75/SWTP/assets/73490567/64820c3a-f1e0-44ff-954b-be8590639c9f">

Dieser Name ist inspiriert aus einem Audio Pack den wir benutzen in unserem Spiel.
Es klingt auch gruselig und erfüllt den Zweck einem düsteren Spiel näher zu kommen.

# Das Spiel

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
Die Zombies sind mit einem A* Algorithmus Paket aus dem Internet versehen. Dadurch haben nun eine künstliche Intelligenz, die die Position des Spielers sucht und den auch jagt.
Die Zombies machen auch Geräusche und bringen einen kleinen Horrofaktor mit ins Spiel.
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

# Items
![image](https://github.com/akin75/SWTP/assets/73490567/e152275a-105a-49e1-a237-b2d5b8c1dc07)

In unserem Spiel haben wir uns auch dafür entschieden, Items hinzuzufügen. Wir haben bemerkt, dass das Spiel mit dem bloßen abschießen der Zombies zu langweilig wurde. Es gibt nun zerstörbare Kisten, die entweder Münzen oder Medikits fallen lassen (Rechts auf dem Bild).
Mit den Münzen kann man die Waffen verbessern und die Minen. Mit dem Medikit kann man sich heilen.

Wir haben auch Minen hinzugefügt. Es gibt 2 verschieden Minen. Die obere auf dem Bild ist eine Bait-Mine. Wenn diese Mine platziert wird, laufen die Zombies, die im Radius dieser Mine sind, auf die Mine zu und werden abgelenkt. Die untere auf dem Bild ist eine normale Mine. Diese explodiert wenn ein Zombie auf die tretet. Es verursacht viel Schaden auf einen bestimmten Radius.

Im Spiel findet man auch Fässer (In der Mitte des Bildes). Das untere rote Fass ist ein explodierender Fass. Wenn man das rote Fass paar mal abschießt explodiert es und verursacht viel Schaden in einem bestimmten Radius. Das obere Fass ist unzerstörbar. Es dient eher als ein Hindernis und bringt etwas Abwechslung in die Map.

# Shop
![image](https://github.com/akin75/SWTP/assets/73490567/a050e541-5b4f-43e4-8d40-8b6995c89f91)
![image](https://github.com/akin75/SWTP/assets/73490567/8ab13e3f-f893-40e1-bea8-8dfc91f3dfa4)
![image](https://github.com/akin75/SWTP/assets/73490567/5c2f8706-085b-41ad-8b6c-045e2c53981e)
![image](https://github.com/akin75/SWTP/assets/73490567/fe64a30f-3768-4893-ae97-06ea03205128)


In unserem Spiel gibt es einen Shop, wo man seine Waffen verbessern kann, mit den aufgesammelten Münzen.
Der Spieler hat die Wahl, welche Waffen er verbessern möchte.
Dies haben wir implementiert, damit man mit der Zeit nicht zu schwach bleibt.
Die Zombies wären nach einer gewissen Anzahl an Wellen viel zu stärk und es wäre sogar schon fast unmöglich zu überleben.
Links oben im Shop ist das Level des Spielers zu erkennen und Rechts oben die Anzahl an Münzen.
Die GUI ist schon eine vorgefertigte aus einem Asset Pack (Name des Asset Packs: TDS Modern).

# Perk Upgrades
![image](https://github.com/akin75/SWTP/assets/73490567/0900d982-c8e3-4bf9-9635-e4ba2755b764)

Der Spieler soll nicht nur in der Lage sein, seine Waffen zu verbessern, sondern auch sich selbst.
Es gibt die Auswahl mehr Leben, Geschwindigkeit, Kritischer Schaden und Kritische Chance zu verbessern.
Diese Idee kommt aus dem Spiel "Archero", wo man immer nach jedem besiegten Raum seine Perks upgraden konnte.
Wir haben uns dafür entschieden, nach jedem aufgestiegenen Level die Perks upgraden zu können.
Die Icons sind Spritzen, weil sie die Idee des "Dopings" widerspiegelt, womit der Spieler stärker und schneller wird.

# Map
![image](https://github.com/akin75/SWTP/assets/73490567/d68fdece-d5cf-4c65-a179-89b1bf83db10)

Die Map haben wir selber per Hand erstellt. Auch wenn wir eine WFC (Wave Function Collapse) haben, welches uns die Maps generieren könnte, waren wir nicht wirklich zufrieden mit den erstellten Maps. Wir haben uns dafür entschieden, dass das WFC das Wald links auf der Map lieber generieren sollte. Es tut auch die Fässer platzieren und die zerstörbaren Kisten.
Das Problem sind die Tiles, die es nicht ermöglicht haben einheitliche und anschauliche Maps zu generieren.

In der Mitte der Map haben wir eine Brücke, die man überqueren kann und auf der sich zerstörbare Kisten und Fässer beider Arten verbirgen.
Rechts oben in der Map ist der Shop am Auto, welches in die Wand gefahren ist. Neben dem Auto stehen auch 2 "Dummy" Soldaten als Dekoration.
Am Start ist ebenfalls ein Shop, aber für die Minen.

Starten tun wir als Spieler links auf der Map neben dem zerstörten Helikopter. Das soll zeigen, dass wir einen Hubschrauber Absturz überlebt haben, aber nun uns gegen Zombie Wellen verteidigen müssen.
Rechts ist auch das einzige Gebäude, was man betreten kann, die anderen sind eher als Dekoration gedacht.
Es befinden sich auch einige zerstörte Panzer und Autos auf der Map, was einem klarmacht, dass wir in einer Militärbasis sind.

# Light
![image](https://github.com/akin75/SWTP/assets/73490567/511cacf4-1df3-4104-a9e7-9d4190a2edaf)

Um dem düsteren Stil näher zu kommen, haben wir die Map etwas dunkler gemacht und Taschenlampen hinzugefügt.
Nach einer Anzahl von Wellen fangen an die Lichter in den Gebäuden und die Taschenlampe am Spieler zu flackern.
Diese gibt dem Spiel eine düstere und horrende Atmosphäre.
Das Gebäude welches man betreten kann, flackert mit rotem Licht. Es soll einen noch angsteinflößenden Eindruck hinterlassen. Beinahe schon dem Spieler Angst machen, wenn er das Gebäude betritt.

# WaveSpawner
![image](https://github.com/akin75/SWTP/assets/73490567/3b14e910-6fc6-47fc-8300-8345dcee0724)

Der Wavespawner ist nur als Entwickler konfigurierbar. Das gibt uns die Möglichkeit mehr zu testen und balancing zu machen.
Hier haben wir die Möglichkeit anzupassen, welche Zombies wir in welcher Welle haben möchten und die Anzahl in der jeweiligen Welle.
Es ist sehr vielfältig und lässt den Entwickler viel variieren.
Der Wavespawner ist nicht statisch an irgendwelche Stellen platziert sondern passt sich selbst an die Position des Spielers an.
Dadurch haben wir keine festen Spawn Felder und bringen ebenfalls Vielfalt in das Spiel. Der Zombie muss dann auch keine Lange Wege bis zum Spieler laufen.

# Ingame UI
![image](https://github.com/akin75/SWTP/assets/73490567/a9209f2b-7383-442f-8be1-3555f94aa6d2)

Die UI stammt ebenfalls aus dem vorgefertigten Asset Pack.
In dieser wird die aktuell ausgewählte Waffe angezeigt mit der noch vorhandenen Munition.
Die grüne Leiste sind die Lebenspunkte und darunter ist Level Leiste. Die Level Leiste erhöht sich mit der Tötung der Zombies. Wird die Leiste voll, dann steigt der Spieler ein Level auf. Die Anzahl der gesammelten Münzen und erledigten Zombies befinden sich oben am Rand des Fensters.

# Achievements
![image](https://github.com/akin75/SWTP/assets/73490567/96e7b3bd-0bf3-4c4a-af0d-0d59933fdd2f)

Hier sieht man die ersten Konzepte und Ideen der Achievements. Diese haben wir hinzugefügt um etwas Abwechslung und Herausforderungen in das Spiel zu bringen. Der Spieler muss eine gewisse Anzahl an Zombies erledigen mit bestimmten Waffen um Belohnungen zu erhalten. 


# Probleme

## Minigun
Die Minigun konnte leider nicht implementiert werden, weil sie sehr verbuggt war und uns nicht mehr viel Zeit übrig blieb diese zu ändern.

## Pause Screen
Der Pause Bildschirm pausiert nicht alles. Es ist möglich, im Pause Bildschirm nachzuladen, und so den delay umzugehen.

## Ammo Anzeige
Durch manche Perks, die man durch die Achievements erhält, funktioniert die Anzeige der Ammo nicht mehr richtig. Der Wert in der GUI geht teilweise ins negative.

## Death Screen
In einigen Fällen kommt man nach dem sterben nicht in den Death Screen. Wenn der Fehler eintritt, muss manuell in den Main Menu gewechselt werden.

## CI Pipeline
Die CI Pipeline hat uns am Anfang sehr viel Kopfschmerzen bereitet. Sie lief selten erfolgreich. Es lag jedoch an einem Asset Pack was wir am Anfang hinzugefügt hatten und sehr viele Dateien beinhaltete. Durch die Löschung des Asset Packs lief die CI dann erfolgreich und das Caching funktionierte auch. Aus einer Laufzeit von 25 bis 30 Minuten ergab sich mit dem Caching eine Laufzeit von nur 6 Minuten. Was einem sehr viel Zeit spart.

## Spielmodis
![image](https://github.com/akin75/SWTP/assets/73490567/2203d325-21a0-4fd9-9fbd-1a46d78fb44b)

Hier haben wir unsere Ideen aufgelistet, wie wir eigentlich das Spiel haben wollten aber aus zeitlichen Gründen nicht mehr umsetzen konnten.
Jetzt ist das Spiel ein Wellen Survival Spiel gegen unendlich viele Wellen. Wir haben uns eher auf die Spiel Mechanik konzentriert, mit den ganzen Waffen, Zombies, Shop, UI und Items, deshalb blieb uns am Ende nicht mehr viel Zeit. 


