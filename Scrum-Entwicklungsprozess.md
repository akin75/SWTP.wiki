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
* Als Spieler möchte ich ein Punktesystem haben, um ein Gamescore zu haben. (von 3. Sprint -> 4. Sprint)
* Als Spieler möchte ich eine Random generierte Map (Wave Collapse) für mehr Variation. (von 3. Sprint -> 4. Sprint)
* Als Spieler möchte ich eine GameOver Szene haben, um ein Game Loop abschließen zu können. (von 3. Sprint -> 4. Sprint)
* Als Spieler möchte ich pausieren können, um den Spielfluss zu unterbrechen. (von 3. Sprint -> 4. Sprint)
* Als Spieler möchte ich Gegnervariationen für mehr Abwechslung haben. (von 3. Sprint -> 4. Sprint)
* Als Spieler möchte ich eine GUI haben, um Informationen angezeigt zu bekommen. (von 3. Sprint -> 4. Sprint)
* Als Spieler möchte ich ein Upgrade System haben, um ein Progress zu haben. (von 3. Sprint -> 4. Sprint)
* Als Entwickler möchte ich CI/CD haben, um die Arbeit zu erleichtern. (von 3. Sprint -> 4. Sprint)
* Als Spieler möchte ich ein Mündungsfeuer, für optische Reize haben.
* Als Spieler möchte ich ein Rückstoß und ein Kamerashake beim Feuern haben, für mehr juicyness.
* Als Spieler möchte ich ein Wellensystem haben, um ein Game Loop zu haben

In diesem Sprint konnten wir unseren Aufgaben nachgehen und das meiste erledigen. Viele Tickets wurden aus dem vorherigen Sprint übernommen.

Wir haben nun einen Killcounter als Gamescore und eine CI/CD die unser Spiel als eine ausführbare Datei baut. Allerdings muss die CI/CD noch angepasst werden, dass sie noch Unit-Tests machen kann. Wir sind aber am überlegen diesen Schritt wegzulassen, weil wir die Unit-Tests auch im Unity Editor durchführen können. Unsere Gegnervariationen sind in dem Sprint auch fertig geworden und man konnte sie in ein Wavespawner packen, wo man selbst die Welle bestimmen konnte(Anzahl Gegner und Wellen). Wir haben nun auch eine auch eine GUI oder UI, die uns anzeigt, wie viele Kills, Coins und Wellen wir haben. Es wurde auch ein Upgrade System hinzugefügt, dass uns erlaubt Verbesserungen für unseren spielbaren Charakter Fähigkeiten zu verbessern. Es gibt zurzeit nur eine Auswahl zwischen Leben und Schnelligkeit. In Zukunft kommen auf jeden Fall noch mehr Upgrades hinzu wie z.B. Rüstung oder schnellere Feurrate.    

# 5. Sprint

# Tickets
* Als Spieler möchte ich verschiedene Gegner in einer Welle haben für mehr Spielspaß.
* Als Spieler haben wir ein Nachladesystem, damit wir nicht OP sind.
* Als Spieler möchte ich zerstörbare Kisten mit Items drinnen haben, für mehr Spielabwechslung.
* Als Entwickler wissen wir, welche Upgrades wir haben können.
* Als Spieler möchte ich eine Mine setzen können, für mehr Variation zum Schaden machen.
* Als Entwickler wollen wir die CI erweitern mit Unit Tests, damit wir es selber nicht übernehmen müssen.
* Als Entwickler möchte ich die Bugs fixen, weil wir ein flüssiges Spiel haben wollen.

Nun wo das Spiel mit den ganzen Funktionalitäten und Gegner Variationen haben, machten wir uns an die Abwechslung im Spielspaß.

Wir haben unseren Wavespawner so angepasst, dass wir selber die Wellen bestimmen können. Es ist möglich selbst die Anzahl und Variationen an Gegnern
zu bestimmen und diese nach Bedarf im Unity Editor angepasst werden.

# 6. Sprint

# Tickets

7. Sprint

# Tickets



















