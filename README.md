# Märklin Spur Z – Wandanlage

3D-gedruckte Gleisanlage für den Bambu Lab H2D. Ein erster Testdruck der zweigleisigen Tunnel liegt vor (Ergebnis siehe Variante 4). **Der Rest ist nicht gedruckt, belastet wurde noch nichts.**

| Ordner | Inhalt | Online |
|---|---|---|
| `variante-1` | Zwei Gleise nebeneinander, eine einseitige Schleife | https://claude.ai/artifact/L7GbaVU9bGW3rQUnnQSCaK |
| `variante-2` | Zwei Ebenen übereinander, zwei Wände, zwei Schleifen | https://claude.ai/artifact/UcrdYUvAibv6dtKSXPtCzk |
| `variante-3` | Wie Variante 2, aber zweigleisig (Archiv, wird nicht mehr geändert) | https://claude.ai/artifact/3ZLuavaMufjv8L2fy1rEdp |
| `variante-4` | Umbau auf ein Gleis mit einem Überholgleis (in Arbeit, bisher eine Kopie von Variante 3) | https://claude.ai/artifact/BdtzxMx6Ugo22ZLcKvqgCC |
| `druck` | Probeplatte für den H2D (Tunnel 300, Front, zwei Kurven; Stand vor dem Umbau der Ecke) | |

## Dateien
Die `*.part.txt` und `main.asm.txt` sind der Quelltext der Modelle für den 3D-Builds-Editor in Claude.
Sie sind keine STL/STEP-Dateien und lassen sich nicht direkt slicen. Berechnete Netze (`*.mesh.txt`) sind nicht enthalten.

## Variante 4, einspurig
Der erste Testdruck hat gezeigt, dass man das hintere Gleis in den zweigleisigen Tunneln kaum sieht. Variante 4 wird deshalb einspurig, mit einem Doppelgleis zum Überholen ab der Ecke von Wand 1 und 2, an Wand 2 rund 50 cm lang, und mit Standardbögen in der Ecke. Ausgangspunkt ist eine unveränderte Kopie von Variante 3; der Umbau folgt.

## Teilenummern (Variante 3)
Jedes Druckteil trägt eine eingeprägte Nummer: Buchstabe für den Typ, dann laufende Nummer entlang der Wände. Sie steht auf der Unterseite, bei Fronten auf der Rückseite. Jeder Tunnel hat eine eigene Nummer (T1 bis T21), weil später einzelne angepasst werden; bei allen anderen Typen haben gleiche Teile dieselbe Nummer. T7 bis T14 und T16 sind bisher baugleich, 300 mm lang. Wo was hinkommt, zeigt `variante-3/teilekarte.pdf`. Die Gleisdübel G1 (Ø 2 mm, 19,6 mm lang, wahlweise an den Stößen) sind zu klein für eine Prägung.

## Abstellbahnhof (Variante 3, Wand 3)
Die rechte Kehre ist um ein gerades Stück verlängert und ragt etwa 57 cm von Wand 2 in den Raum. Aus beiden Kehrengleisen zweigen die Weichen W1 und W2 (8563) ab, dahinter liegt die Doppelkreuzungsweiche K (8560). W3 (8563), W4 und W5 (8562) verteilen auf die Gleise 2 bis 5, Gleis 1 hängt direkt an W1. Der Bahnhof endet 130 cm von der Zimmerecke. Darunter liegt eine Ablage für Trafos und Schaltpulte.

### Untere Strecken
Rechts zweigt in T17 vom wandnahen unteren Gleis die Weiche W6 (8563) ab. Geradeaus fällt die Strecke mit 1,9 % an der Wand unter der Rampe hindurch (T17 bis T21), läuft mit Radius 145 mm durch die Zimmerecke (sanfter Einlauf mit 400 mm, damit lange Wagen nicht an die Rückwand ausschwenken) und endet unter Gleis 1, 32 mm unter der Tunnelebene und 31 mm von Wand 3 entfernt, offen zum Weiterbauen. N1 bis N4 liegen auf Stamm 2, einem Zweig von Ast A9, Stamm 3 und Absätzen an C2 bis C5; Lasche L8 verbindet N1 und N2. Die Naht zwischen B8 und M1 trägt Ast A10 über den Querträger C1. N1 bis N4 werden vor B8 und den Bahnhofsplatten M1 bis M4 verschraubt. Eine Nummer C6 gibt es nicht mehr.

Links gespiegelt: Weiche W7 (8562) in T5, dann unter der Rampe (T5 bis T1) und als N5 geradeaus unter Kehre 1 bis zum linken Ende von Wand 1. N5 liegt auf Stamm 1 und der Konsole C7.

### Abstellbahnhof links
Hinter N5 folgen auf 400 mm drei Gleise (Platten M5 und M6) mit den Weichen W8 (8562) und W9 (8563), Gleisabstand rund 25 mm. C7 trägt den Stoß zwischen N5 und M5. C7, C8 und C9 hängen in der nach links verlängerten U-Schiene (im Modell bis 414 mm links vom Ende von N5). Die Haube P1 ist an der Stirnseite unten offen, damit die Schiene durchläuft.

Darüber liegt eine zweite Rangierebene mit ebenfalls drei Gleisen (Platten M7 und M8, Weichen W11 (8562) und W12 (8563)). Dafür zweigt vor Kehre 1 vom wandseitigen Gleis die Weiche W10 (8562) ab: geradeaus geht es an der Wand entlang auf die obere Ebene, abzweigend in die Kehre. Die Gleise oben liegen 7,2 mm weiter von der Wand als unten, weil die Weichenantriebe an der U-Schiene vorbei müssen. C7, C8 und C9 tragen beide Ebenen; über dem unteren Gleis bleiben rund 35 mm frei.

Kehre 1 ist dafür neu gerechnet: Radien 145 und 171 mm, rund 138 mm weiter links als vorher, 395 mm tief, Steigung 1,23 %. Sie hängt an zwei Stämmen, S1 (Äste A1, A2) und dem neuen S4 (Äste A3, A4) mit eigenem Hänger H1 und Keil W1. An ihren Stößen sitzen nur noch L6 und L7; die Nummern L1 bis L4 gibt es nicht mehr.

## Offen (Variante 3)
- In T17 (hinterer Teil) bis T20 und in T5 (hinterer Teil) bis T2 entfallen die Rautenlöcher zum Andocken, weil dort die untere Strecke an der Rückwand sitzt; in T1 entfällt eines.
- Lage der Antriebe von W2 und K: Neben W2 ist nach den angenommenen Maßen kein Platz für den seitlichen Antrieb. Beide sind im Modell ohne Antrieb gezeichnet; an echten Weichen nachmessen.
- Mit dem Bahnhof reicht die Anlage an Wand 2 rechnerisch bis 3,16 m. Das Ausgleichsstück an Wand 2 muss also rund 6 cm einsparen, wenn die Wand 3,10 m lang ist.
- Traglast der Konsolen und der Ablage ist nicht geprüft.
- Längenausgleich: Mit durchweg 300 mm langen Tunneln ist die Anlage je Wand 16 mm länger. Die linke Tunnelmündung ist damit rechnerisch 7 mm weiter links als geplant; Kehre 1 reicht etwa 15 cm und der Abstellbahnhof links 40 cm über die angenommenen 4,0 m hinaus (Wand 2 siehe oben). Ausgleichsstück festlegen, sobald die U-Schienen angebohrt sind.
- Maße der Weichenantriebe sind angenommen. Bei W10, W11 und W12 bleibt zur U-Schiene nur rund 1 mm Luft.
- Die Spitze der Ecke ist 10 mm je Wand abgeschrägt (Zimmerecke ist nicht scharf). Vor dem Druck an der echten Ecke nachmessen.
- Ein- und Aushängen der Eckhälften, Festigkeit von Verbindungen und Befestigung sind ungeprüft.
- U-Profil: Wand 1 3894 mm, Wand 2 2994 mm, Wand 3 1005 mm ab 290 mm von der Ecke (vor Bestellung am Modell prüfen).
