# A-Frame 3D-Szene

Eine interaktive WebVR-/3D-Szene auf Basis des [A-Frame Frameworks](https://aframe.io/) (Version 1.6.0). Die Szene stellt eine Außenumgebung mit verschiedenen 3D-Modellen, Texturen sowie dynamischer Beleuchtung und Schattenwurf dar.

## Features & Szenenaufbau

* **Beleuchtung & Schatten (`pcfsoft`):**
  * **Ambient Light:** Sorgt für eine gleichmäßige Grundhelligkeit in der Szene.
  * **Directional Light:** Simuliert das Sonnenlicht (Position `200 100 100`) und wirft hochauflösende Echtzeitschatten (`2048x2048` Shadow-Map) über das gesamte Terrain.
* **Umgebung & Objekte:**
  * **Boden & Himmel:** Eine grüne Bodenfläche (`200x200` Einheiten), die Schatten empfängt, kombiniert mit einem stahlblauen Himmel (`steelblue`).
  * **Texturierter Quader:** Eine Holzbox (`10x5x20`), versehen mit einer eigenen Bildtextur (`holz.JPG`).
  * **3D-Modelle (`.glb`):** Integration mehrerer glTF-Assets inklusive Skalierung, Rotation und Schattenwurf:
    * Baum (`baum.glb`)
    * Gebäude (`building.glb`)
    * Stuhl (`stuhl.glb`)
    * Tisch (`table.glb`)
    * Sonne (`sun.glb` – visuell an der Position der gerichteten Lichtquelle platziert)

## Projektstruktur

Damit alle Texturen und 3D-Modelle korrekt geladen werden, müssen alle Dateien im selben Verzeichnis liegen:

```text
├── index.html       # Hauptdatei mit dem A-Frame HTML-Markup
├── holz.JPG         # Textur für den Quader
├── baum.glb         # 3D-Modell: Baum
├── building.glb     # 3D-Modell: Gebäude
├── stuhl.glb        # 3D-Modell: Stuhl
├── table.glb        # 3D-Modell: Tisch
└── sun.glb          # 3D-Modell: Sonne
```

## Lokale Ausführung

> **Wichtig:** Da externe 3D-Modelle (`.glb`) und Texturen nachgeladen werden, blockieren moderne Browser das direkte Öffnen der HTML-Datei per Doppelklick (`file://`-Protokoll) aufgrund von **CORS-Sicherheitsrichtlinien**. 

Starte das Projekt daher über einen lokalen Webserver:

* **Mit VS Code:** Installiere die Erweiterung *Live Server*, mache einen Rechtsklick auf die HTML-Datei und wähle *"Open with Live Server"*.
* **Mit Python:** Führe im Projektordner folgenden Befehl aus und öffne anschließend `http://localhost:8000` im Browser:
  ```bash
  python -m http.server 8000
  ```
* **Mit Node.js:**
  ```bash
  npx serve
  ```

## Steuerung im Browser

* **Umsehen:** Linke Maustaste gedrückt halten und Maus bewegen (oder VR-Headset / Smartphone-Gyroskop nutzen).
* **Bewegen:** `W`, `A`, `S`, `D` oder die Pfeiltasten auf der Tastatur verwenden.