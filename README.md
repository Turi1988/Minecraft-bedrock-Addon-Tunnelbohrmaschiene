# **Tunnelgrabmaschine**

Das Tunnelbohrer-Add-on für Minecraft Bedrock

**Ein einziger Block, ein Menü und ein fertiger Minecart-Tunnel: Die Tunnelgrabmaschine gräbt, baut und beleuchtet ganze Bahnstrecken ganz von allein.

<img width="256" height="256" alt="54096" src="https://github.com/user-attachments/assets/d5eaaa3d-0e62-49f8-8681-a461a6db18fe" />

![Textur der Tunnelgrabmaschine](tunnel_grabmaschine_scharf_256.png)

---

## Worum geht es?

Wer in Minecraft eine lange Schienenstrecke baut, kennt das: stundenlang graben, Wände setzen, Gleise legen, Fackeln platzieren. Die **Tunnelgrabmaschine** nimmt dir diese Arbeit ab.

Du platzierst einen einzelnen Block vor dir, öffnest per Rechtsklick das Menü, stellst ein, wie dein Tunnel aussehen soll, und drückst auf **Start**. Die Maschine gräbt sich Reihe für Reihe durch das Gestein, baut den kompletten Tunnel hinter sich und rückt dabei selbst vor.

---

## Der Tunnel

Die Maschine baut immer **5 Blöcke hoch**. Die Breite hängt von der Anzahl der Gleise ab: **Breite = 2 × Gleise + 3**.

| Bauteil | Material |
|---|---|
| Boden, Decke und äußere Wände | Bruchstein |
| Seitliche Begrenzung (3 Blöcke hoch) | Zäune |
| Gleise | Antriebsschienen |
| Strom für die Gleise | Redstone-Fackeln, alle 8 Reihen, auf Halbblöcken zwischen den Gleisen |
| Füllung der Fackelreihen | Bruchstein-Halbblöcke |
| Beleuchtung (optional) | frei wählbar, alle 8 Reihen, genau mittig zwischen den Redstone-Fackeln |

Ein Querschnitt mit **2 Gleisen** (7 Blöcke breit) sieht von links nach rechts so aus: Wand, Zaun, Gleis, Fackelreihe, Gleis, Zaun, Wand.

Mit jedem zusätzlichen Gleis wird der Tunnel um 2 Blöcke breiter, und es kommt eine weitere Fackelreihe dazu. Möglich sind **2 bis 10 Gleise**, also bis zu 23 Blöcke Breite.

**Spawnschutz:** Auf Schienen und hinter den Zäunen spawnen keine Gegner. Zusammen mit der optionalen Beleuchtung bleibt der Tunnel sicher.

---

## Das Menü

Rechtsklick auf den Block öffnet das Steuerungsmenü mit vier Punkten:

- **Start / Stopp:** Maschine anwerfen oder anhalten. Gegraben wird in die Richtung, in die du beim ersten Start schaust.
- **Einstellungen:** alle Optionen siehe unten.
- **Material einlagern:** Bruchstein, Zäune, Schienen, Fackeln, Halbblöcke und Leuchtelemente aus deinem Inventar in die Maschine legen. Statt einer Zahl kannst du auch „alle“ eingeben.
- **Material zurückholen:** holt den kompletten Vorrat wieder heraus.

Das Statusfenster zeigt dir außerdem immer den Zustand, die Einstellungen, die bisher gegrabene Strecke und den Vorrat.

---

## Alle Einstellungen

### Reihen pro Schritt
Frei einstellbar von 1 bis 1000. Bei 1 rückt die Maschine Reihe für Reihe vor, bei 100 räumt sie 100 Reihen auf einmal und springt entsprechend weit. So steuerst du die Geschwindigkeit.

### Zieldistanz
Wie viele Reihen insgesamt gegraben werden sollen. Die Maschine hält **exakt** an dieser Stelle an, der letzte Schritt gräbt nur noch den Rest. Bei **0** läuft sie unbegrenzt.

### Anzahl der Gleise
Von 2 bis 10 per Schieberegler. Die Breite passt sich automatisch an.

### Beleuchtung
Ein Schalter für Ja oder Nein. Bei Ja setzt die Maschine alle 8 Reihen ein Licht, genau 4 Reihen versetzt zu den Redstone-Fackeln. Als Leuchtelement stehen zur Wahl:

- Fackel
- Seelenfackel
- Laterne
- Leuchtstein
- Seelaterne
- Glutpilzlicht
- Kürbislaterne

Wenn du die Lichtart wechselst, bekommst du den alten Lichtvorrat automatisch zurück.

### Materialquelle
- **Inventar der Maschine:** Die Maschine baut nur mit dem, was du eingelagert hast. Ist etwas leer, stoppt sie und meldet es im Chat.
- **Automatisch:** Die Maschine versorgt sich selbst. Du kannst sie einfach laufen lassen, ohne dich um Nachschub zu kümmern.

### Sicherheitsstopp
Ein Schieberegler von 0 bis 300 Blöcken. Ist kein Spieler im eingestellten Umkreis, **pausiert** die Maschine von selbst und läuft weiter, sobald du zurückkommst. So rennt sie dir nicht davon, auch nicht nach dem Speichern und Neuladen der Welt. Mit 0 ist der Stopp abgeschaltet.

---

## Sicher gegen Wasser und Lava

Beim Bau füllt die Maschine den Querschnitt zuerst **massiv mit Bruchstein** und höhlt den Gang erst danach aus. Zusätzlich setzt sie vor die letzte Reihe eine **Stirnwand**, die im nächsten Schritt wieder ersetzt wird. So kann in der kurzen Zeit zwischen Graben und Bauen kein Wasser in den Tunnel laufen. Die Füllung und die Stirnwand kosten kein Material.

Bevor die Maschine etwas verändert, prüft sie außerdem, ob alle Blöcke des Bereichs geladen sind. Ist das nicht der Fall, wartet sie, damit kein halber Tunnel entsteht.

---

## Notbremse

Läuft eine Maschine einmal außer Kontrolle, stoppt dieser Chat-Befehl **alle** Maschinen der Welt sofort:

```
/scriptevent tunnel:stop
```

Dafür müssen Cheats in der Welt aktiviert sein.

---

## Installation

1. Gewünschte Version runterladen.
2. Die Datei öffnen. Minecraft importiert das Add-on automatisch.
3. In den Welteinstellungen **Pack aktivieren**.

Der Block liegt im Kreativ-Inventar in der Kategorie **Bauen**.

---

## Technik

- Minecraft Bedrock, Script API mit `@minecraft/server` und `@minecraft/server-ui`
- Behavior Pack mit Block, Skript und Menüs, Resource Pack mit Textur und Sprachdateien (Deutsch und Englisch)
- Der Zustand jeder Maschine wird in der Welt gespeichert und überlebt Neustarts

## Bekannte Einschränkungen

- Das Inventar der Maschine wird über Menüs bedient, nicht über ein Kistenfenster.
- Am Startpunkt gibt es keine Rückwand. Läuft dort Wasser nach, einfach einen Block hinter die Maschine setzen.
- Bei sehr vielen Reihen pro Schritt kann das Spiel kurz ruckeln.

## Geplante Verbesserungen

- Die Möglichkeit das Setzen von Zäunen und halbblöcken zu deaktivieren 
- Crafting Rezept
- Block dropt sich nach Abbau
- während dem betrieb ein kleines Fenster einblenden das die übrigen Vorräte zum bauen anzeigt.

---

*Viel Spaß beim Graben!*
