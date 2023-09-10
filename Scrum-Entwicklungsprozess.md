# 1. Sprint

## Tickets
* Als Entwickler brauchen wir eine Testmap, um die Steuerung zu testen
* Als Spieler will man zielen und schießen, um Gegner zu beseitigen zu können
* Als Spieler will man sich bewegen , um sich in der Welt fortbewegen zu können
* Als Entwickler brauchen wir einen Testgegner (mit Pathfinder), um die ganze Steuerung und Schießmechanik zu testen (Zustände für Gegner)
* Als Spieler braucht man Assets um eine visuelle Darstellung zu haben

In diesem Sprint war es wichtig erst mal ein Fundament zu errichten. Wir fingen deshalb schon mit der Entwicklung vom Hauptcharakter und dessen Grundsteuerung (Laufen + Schießen). Natürlich benötigten wir ein paar Gegner um die Projektile zu testen und ebenso auch eine vorläufige Testmap. Die Gegner sind Zombies die mit einem A* Pathfinding Algorithmus den Spielern jagen. Dieser Algorithmus berechnet den effizientesten Weg zum Ziel und folgt diesem Weg. Die Sprites, auf die wir uns geeinigt haben, sind im Pixelart Zombiestil. 

Es lief alles gut in diesem Sprint. Jeder konnte seinen Aufgaben nachgehen und diese beenden.

# 2. Sprint 

## Tickets
* Als Spieler soll die Waffe sich richtig drehen können, um ein realistischeres Erlebnis zu haben
* Als Spieler brauchen wir eine Healthbar(system), um ein Game-Loop zu haben
* Als Spieler brauchen wir Gegner-Sprites mit Animationen, für visuelle Darstellung
* Als Spieler brauchen wir einen Szenenübergang, um nach dem abschließen eines Levels in das nächste zu kommen
* Als Spieler brauchen wir ein funktionierendes Spawn-System, sowie ein Enemy-Controller, damit man ein funktionierendes Wellen-System hat
* Als Spieler brauchen wir Character Animationen, für visuelle Darstellung

In diesem Sprint haben wir nochmal als Gruppe besprochen, ob wir einen Top-Down-Shooter oder Tilted-Top-Down (im Zelda Stil) programmieren. Deswegen entstand auch das Ticket mit dem drehen der Waffe, weil wir uns kurzfristig für das Top-Down im Zelda-Stil geeinigt hatten, jedoch später festgestellt haben, dass es mit den Sprites und Animationen später etwas schwierig werden kann, und haben uns dann letztendlich für den Top-Down-Shooter (Dead Ops Stil) entschieden. Wir fingen auch an ein Health System mit einer Lebenspunkteleiste, die das Leben des Spielers oder des Zombies anzeigt. Dieser dann auch bei Schaden verringert wird. Für den Character haben wir einen Sprite aus dem Internet genommen und diesen aufgeteilt, dass die Arme und Körper zu Einzelteilen wurden, um später Animationen wie Rückstoß etc. implementieren zu können. Um der Idee eines Spiels, die wie Dead Ops aus COD sein soll bzw. davon inspiriert, haben wir ein Spawner implementiert, aus dem vorerst unendlich viele Zombies spawnen in einem bestimmten Intervall. Damit konnten wir das A* Pathfinding Project gut testen und auch das Schaden hinzufügen an den Zombies, womit dann die Lebenspunkte abgezogen wurden und das GameObject Zombie entfernt wird.

Jeder konnte in diesem Sprint seine Tickets bearbeiten und diese erfolgreich abschließen.

# 3. Sprint

## Tickets
* Als Spieler möchte ich eine Random generierte Map (Wave Collapse) für mehr Variation
* Als Spieler möchte ich eine GameOver Szene haben, um ein Game Loop abschließen zu können
* Als Spieler möchte ich pausieren können, um den Spielfluss zu unterbrechen
* Als Spieler möchte ich Gegnervariationen für mehr Abwechslung haben
* Als Spieler möchte ich eine GUI haben, um Informationen angezeigt zu bekommen
* Als Spieler möchte ich ein Upgrade System haben, um ein Progress zu haben
* Als Entwickler möchte ich CI/CD haben, um die Arbeit zu erleichtern
* Als Spieler möchte ich mehr Gegner Variationen haben, für einen erhöhten Schwierigkeitsgrad
* Assets suchen

Dieser Sprint lief eher mager aus. Wir haben zwar einen Gruppenmitglied dazugewonnen aber haben die Menge und Komplexität an Tickets unterschätzt.
Tatsächlich haben wir nur 2-3 Tickets in diesem Sprint umsetzen können. 

Das Wave Collapse Algorithmus sorgt dafür, dass wir durch "Zufall" Maps generiert bekommen, um im Überlebensmodus gegen unendlich viele und starke Wellen kämpfen können, und somit nicht die Mühe machen müssen, selbst Maps zu gestalten. Wir haben ebenfalls eine  Gameover Szene implementiert, dass wenn unser Character auf 0 Lebenspunkte fällt, das Spiel dann beendet wird. Wenn man kurz stoppen möchte, kann man auch das Spielfluss pausieren, welches durch die "esc" Taste geschieht. Die CI/CD konnte leider nicht fertiggestellt werden, da sie doch etwas komplexer war als gedacht. Durch die Game CI gelingt es uns aber, unseren Spiel zu bauen, testen und cachen. Wir haben auch mehrere Gegnervariationen anstatt nur einen Standard Zombie. Diese sind ein "Runner" (rennt schneller), "Tank" (mehr Lebenspunkte), "Spitter" (Fernkampf Zombie), "Crawler" (halbierte Zombies) und "Mini Zombies" (kleine Zombies).

# 4. Sprint

## Tickets 
* Als Spieler möchte ich ein Punktesystem haben, um ein Gamescore zu haben. 
* Als Spieler möchte ich eine Random generierte Map (Wave Collapse) für mehr Variation. 
* Als Spieler möchte ich eine GameOver Szene haben, um ein Game Loop abschließen zu können. 
* Als Spieler möchte ich pausieren können, um den Spielfluss zu unterbrechen. 
* Als Spieler möchte ich Gegnervariationen für mehr Abwechslung haben. 
* Als Spieler möchte ich eine GUI haben, um Informationen angezeigt zu bekommen. 
* Als Spieler möchte ich ein Upgrade System haben, um ein Progress zu haben. 
* Als Entwickler möchte ich CI/CD haben, um die Arbeit zu erleichtern.
* Als Spieler möchte ich ein Mündungsfeuer, für optische Reize haben.
* Als Spieler möchte ich ein Rückstoß und ein Kamerashake beim Feuern haben, für mehr juicyness.
* Als Spieler möchte ich ein Wellensystem haben, um ein Game Loop zu haben

In diesem Sprint konnten wir unseren Aufgaben nachgehen und das meiste erledigen. Viele Tickets wurden aus dem vorherigen Sprint übernommen.

Wir haben nun einen Killcounter als Gamescore und eine CI/CD die unser Spiel als eine ausführbare Datei baut. Allerdings muss die CI/CD noch angepasst werden, dass sie noch Unit-Tests machen kann. Wir sind aber am überlegen diesen Schritt wegzulassen, weil wir die Unit-Tests auch im Unity Editor durchführen können. Unsere Gegnervariationen sind in dem Sprint auch fertig geworden und man konnte sie in ein Wavespawner packen, wo man selbst die Welle bestimmen konnte(Anzahl Gegner und Wellen). Wir haben nun auch eine auch eine GUI oder UI, die uns anzeigt, wie viele Kills, Coins und Wellen wir haben. Es wurde auch ein Upgrade System hinzugefügt, dass uns erlaubt Verbesserungen für unseren spielbaren Charakter Fähigkeiten zu verbessern. Es gibt zurzeit nur eine Auswahl zwischen Leben und Schnelligkeit. In Zukunft kommen auf jeden Fall noch mehr Upgrades hinzu wie z.B. Rüstung oder schnellere Feurrate.    

# 5. Sprint

## Tickets
* Als Spieler möchte ich verschiedene Gegner in einer Welle haben für mehr Spielspaß.
* Als Spieler haben wir ein Nachladesystem, damit wir nicht OP sind.
* Als Spieler möchte ich zerstörbare Kisten mit Items drinnen haben, für mehr Spielabwechslung.
* Als Entwickler wissen wir, welche Upgrades wir haben können.
* Als Spieler möchte ich eine Mine setzen können, für mehr Variation zum Schaden machen.
* Als Entwickler wollen wir die CI erweitern mit Unit Tests, damit wir es selber nicht übernehmen müssen.
* Als Entwickler möchte ich die Bugs fixen, weil wir ein flüssiges Spiel haben wollen.

Nun wo das Spiel mit den ganzen Funktionalitäten und Gegner Variationen haben, machten wir uns an die Abwechslung im Spielspaß.

Wir haben unseren Wavespawner so angepasst, dass wir selber die Wellen bestimmen können. Es ist möglich selbst die Anzahl und Variationen an Gegnern zu bestimmen und diese nach Bedarf im Unity Editor angepasst werden. Es wurden auch ein Nachladesystem eingefügt, um nicht unendlich viele schießen zu können, denn wir haben bemerkt, dass unser Spieler ansonsten zu Overpowered wird. Damit es auch nicht zu langweilig wird und nicht nur auf das überleben gegen Zombies ankommt, haben wir auch zerstörbare Kisten implementiert, welche Medikits oder Coins fallen lassen. In diesem Sprint haben wir uns auch damit auseinandergesetzt, welche Upgrades wir haben möchten, denn wir hatten nicht uns davor nicht wirklich darauf geeinigt welche wir haben möchten. Es gibt nun Leben und Schnelligkeit Upgrades aber es werden in Zukunft ein paar mehr dazukommen. Als Spieler haben wir auch die Möglichkeit Minen zu legen, um eine Menge an Zombies gleichzeitig außer Kraft zu setzen. Diese kann mit der Taste Q platziert werden. Die CI konnte leider nicht erweitert werden, es gab nach jedem Durchlauf immer einen Fehler und wir blieben nur bei dem Bauen des Spiels. Wir haben auch festgestellt, dass es einige Bugs gab, z.B. an bei den Waffen mit dem Nachladen und diese haben wir behoben.

# 6. Sprint

## Tickets
* Als Entwickler wollen wir Sounds sammeln, für ein Feedbacksystem.
* Als Spieler möchte ich die Information zum Wellensystem im UI angezeigt haben für mehr Überblick im Spiel.
* Als Spieler möchte ich einen Main Menü haben, um die Einstellungen zu verändern.
* Als Spieler möchte ich einen Nachladesystem haben um zu wissen, dass ich nachlade.

In diesem Sprint haben wir paar Tickets aus dem letzten Sprint noch mitgenommen und einige mussten auch leider weitergeschickt werden in das nächste Sprint (7. Sprint).

Wir haben Sounds gesucht und gesammelt für die Waffen, Zombies, zerstörbare Kisten und das Aufsammeln von den Gegenständen (Coins und Medikit) sowohl auch für das Upgraden der Waffen. Wir haben auch eine Anzeige implementiert, indem wir sehen können, in welcher Welle wir uns befinden und wann die nächste startet. Um nicht direkt ins Spiel zu springen, haben wir ein Main Menü implementiert mit Einstellungen, wo man entscheiden kann ob man das Spiel starten möchte, das Spiel verlassen möchte oder an den Einstellungen etwas zu ändern.
Es wurde lediglich erstmal nur die Seite der Einstellungen erstellt, die jeweiligen Funktionen kommen erst später hinzu.
Das Nachladesystem musste nochmal überarbeitet werden, weil es Probleme mit der Dual Pistol gab.

# 7. Sprint

## Tickets
* Als Spieler möchte ich einen besseren Looping haben für das Spielspaß.
* Als Spieler möchte ich einen Wellensystem haben für den Spielspaß.
* Als Spieler will ich verschiedene Icons im Perk Upgrade haben.
* Als Entwickler will ich meine CI bearbeiten.
* Als Spieler möchte ich eine anschauliche und einheitliche GUI.
* Bugfixes
* Als Spieler möchte ich eine realistische Umgebung haben.

Auch in diesem Sprint stammen einige Tickets aus dem vorherigen Sprint.

Für das bessere Looping und Wellensystem haben wir die Wellen so angepasst, dass sie nicht direkt nach 3 Wellen enden (war vorher so eingestellt). In den Wellen sollten auch viele Variationen an Zombies vorkommen und nicht nur eine. Die Zombiewellen steigen exponentiell an. Je höher die Welle wird, desto mehr Zombies muss man erledigen. Für die Perk Upgrades haben wir noch Icons rausgesucht, damit es nicht leer und langweilig aussieht. Bei dem Leben Upgrade ist ein Medikit Bild zu sehen. An der CI konnte nicht wirklich viel verändert werden, diese hatte leider oft lange Laufzeiten und Fehlschläge. Wir haben die GUI überarbeitet und Assets aus dem Internet verwendet, welche schon vorgefertigte GUIs haben. Es gab auch wieder Bugs die gefixt werden mussten. Für eine realistische Umgebung wollten wir die Bäume anpassen, damit diese nicht zu sehr pixelartig ausschauen sondern etwas mehr lebendig aussehen, damit es nicht im Wald langweilig wird.

# 8. Sprint

## Tickets
* Als Spieler möchte ich Missionen haben.
* Als Spieler möchte ich beim Schießen der Shotgun eine bessere Streuung haben.
* Als Entwickler will die Idee von WFC weiter verfolgen.

In diesem Sprint haben wir nicht viel gemacht, weil es in der Klausurenphase war und wir uns auf das Lernen fokussiert haben.

Wir haben nun Missionen/Achievements hinzugefügt, die der Spieler erledigen sollte um Belohnungen zu erhalten.
Die Shotgun Streuung war noch etwas verbuggt, aber diese wurde jetzt in diesem Sprint angepasst.
Das WFC konnten wir leider nicht so einsetzen, wie wir es uns gewünschten hatten. Die generierten Maps fanden wir nicht wirklich schön und anschaulich. Wir haben uns überlegt das WFC eher für die Generierung des Waldes links von der Map einzusetzen.

# 9. Sprint

## Tickets
* Als Spieler möchte ich die Upgrades mit neuen Icons gestalten.
* Als Spieler möchte ich die Möglichkeit haben, GUI und Damage Popups an- oder abzuschalten, für mehr Atmosphäre.
* Als Spieler möchte ich ein Icon vom Spiel anklicken können, um das Spiel zu starten.
* Als Spieler möchte ich überall einheitliche Fonts haben, um einen roten Faden zu haben.
* Als Spieler will eine random Map haben, damit ich als Spieler neue Erfahrung habe.
* Als Spieler möchte ich eine Minigun haben für mehr Waffenvariationen.
* Als Spieler möchte ich eine visuelle Darstellung für die Achievements haben.
* Als Spieler möchte ich in den Settings die Lautstärke anpassen können, für mehr Kontrolle.
* Als Spieler möchte ich einen animierten Szenenwechsel haben, für einen besseren Gameflow.
* Als Spieler möchte ich Items kaufen/upgraden können.
* Als Spieler möchte ich mehr Achievementvariationen und Belohnung haben.
* Als Spieler möchte ich meine Lebenszeit, Tötungen und Anzahl der Wellen aufgelistet haben als Highscore.
* Als Spieler möchte ich ein Damage Popup für mehr Juicyness haben.

Das ist unser letzter Sprint, welcher 3 Wochen verlief statt 2. Wir haben auch hier einige Tickets aus dem vorherigen Sprint mitgenommen.

Wir haben nun für die Perk Upgrades neue Icons gestaltet. Es sind Spritzen mit verschiedenen Farben für die verschiedenen Perks.
Es gibt Damage Popups, die anzeigen wie viel Schaden an den Zombies angerichtet wurde. Dies wollen wir auch über die Einstellung abschalten können. Die Achievements haben auch mehr Variationen bekommen und Belohnungen, diese werden auch visuell im Menü angezeigt, wo man auch durchblättern kann. Wir haben auch einen Highscore implementiert welche die Lebenszeit, Tötungen und Anzahl der Wellen auflistet und das beste Ergebnis oben anzeigt. Wir haben uns auch dafür entschieden die Fonts überall anzupassen, damit es einheitlicher und anschaulicher aussieht. Wir verwenden im Menü und im Spiel verschiedene Fonts und Farben, was uns aufgefallen ist und gestört hat.
Auf der Seite mit den Einstellungen können wir jetzt die Lautstärke des Spiels anpassen, denn davor ist uns aufgefallen, dass das Spiel zu laut war und wir es nur über Unity einstellen konnten. Man soll aber lediglich als Spieler auch anpassen können.





























