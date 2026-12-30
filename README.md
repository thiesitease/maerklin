# Märklin Spur Z – Wandanlage

3D-gedruckte Gleisanlage für den Bambu Lab H2D. **Nichts davon ist gedruckt oder belastet worden.**

| Ordner | Inhalt | Online |
|---|---|---|
| `variante-1` | Zwei Gleise nebeneinander, eine einseitige Schleife | https://claude.ai/artifact/L7GbaVU9bGW3rQUnnQSCaK |
| `variante-2` | Zwei Ebenen übereinander, zwei Wände, zwei Schleifen | https://claude.ai/artifact/UcrdYUvAibv6dtKSXPtCzk |
| `variante-3` | Wie Variante 2, aber zweigleisig (aktueller Stand) | https://claude.ai/artifact/3ZLuavaMufjv8L2fy1rEdp |
| `druck` | Probeplatte für den H2D (Tunnel 300, Front, zwei Kurven; Stand vor dem Umbau der Ecke) | |

## Dateien
Die `*.part.txt` und `main.asm.txt` sind der Quelltext der Modelle für den 3D-Builds-Editor in Claude.
Sie sind keine STL/STEP-Dateien und lassen sich nicht direkt slicen. Berechnete Netze (`*.mesh.txt`) sind nicht enthalten.

## Teilenummern (Variante 3)
Jedes Druckteil trägt eine eingeprägte Nummer: Buchstabe für den Typ, dann laufende Nummer entlang der Wände. Sie steht auf der Unterseite, bei Fronten auf der Rückseite. Jeder Tunnel hat eine eigene Nummer (T1 bis T21), weil später einzelne angepasst werden; bei allen anderen Typen haben gleiche Teile dieselbe Nummer. T7 bis T14 und T16 sind bisher baugleich, 300 mm lang. Wo was hinkommt, zeigt `variante-3/teilekarte.pdf`. Die Gleisdübel G1 (Ø 2 mm, 19,6 mm lang, wahlweise an den Stößen) sind zu klein für eine Prägung.

## Offen (Variante 3)
- Längenausgleich: Mit durchweg 300 mm langen Tunneln ist die Anlage je Wand 16 mm länger. Die Kehren stehen damit rechnerisch rund 7 mm über die angenommenen 4,0 m und 3,1 m hinaus. Ausgleichsstück festlegen, sobald die U-Schienen angebohrt sind.
- Maße der Weichenantriebe sind angenommen.
- Die Spitze der Ecke ist 10 mm je Wand abgeschrägt (Zimmerecke ist nicht scharf). Vor dem Druck an der echten Ecke nachmessen.
- Ein- und Aushängen der Eckhälften, Festigkeit von Verbindungen und Befestigung sind ungeprüft.
- U-Profil: Wand 1 3894 mm, Wand 2 2994 mm (vor Bestellung am Modell prüfen).
