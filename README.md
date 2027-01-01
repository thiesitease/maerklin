# Märklin Spur Z – Wandanlage

3D-gedruckte Gleisanlage für den Bambu Lab H2D. Ein erster Testdruck der zweigleisigen Tunnel liegt vor (Ergebnis siehe Variante 4). **Der Rest ist nicht gedruckt, belastet wurde noch nichts.**

| Ordner | Inhalt | Online |
|---|---|---|
| `variante-1` | Zwei Gleise nebeneinander, eine einseitige Schleife | https://claude.ai/artifact/L7GbaVU9bGW3rQUnnQSCaK |
| `variante-2` | Zwei Ebenen übereinander, zwei Wände, zwei Schleifen | https://claude.ai/artifact/UcrdYUvAibv6dtKSXPtCzk |
| `variante-3` | Wie Variante 2, aber zweigleisig (Archiv, wird nicht mehr geändert) | https://claude.ai/artifact/3ZLuavaMufjv8L2fy1rEdp |
| `variante-4` | Umbau auf ein Gleis je Ebene, mit Überholgleisen ab der Ecke (aktueller Stand) | https://claude.ai/artifact/BdtzxMx6Ugo22ZLcKvqgCC |
| `druck` | Probeplatte für den H2D (Tunnel 300, Front, zwei Kurven; Stand vor dem Umbau der Ecke) | |

## Dateien
Die `*.part.txt` und `main.asm.txt` sind der Quelltext der Modelle für den 3D-Builds-Editor in Claude.
Sie sind keine STL/STEP-Dateien und lassen sich nicht direkt slicen. Berechnete Netze (`*.mesh.txt`) sind nicht enthalten.

## Variante 4, einspurig
Der erste Testdruck hat gezeigt, dass man das hintere Gleis in den zweigleisigen Tunneln kaum sieht. Variante 4 hat deshalb auf jeder Ebene nur ein Gleis. Die Strecke ist weiter ein geschlossener Kreis: obere Ebene, Kehre, untere Ebene, Kehre.

- **Überholgleis:** auf beiden Ebenen gleich. Es beginnt mit einer Bogenweiche (8569, rechts) in der Ecke von Wand 1 und 2, läuft durch T13 und endet mit einer 8562 genau am Ende von T14, rund 60 cm an Wand 2. Rechnerisch passt ein Zug bis etwa 59 cm hinein.
- **Tunnel:** 38,5 statt 63,6 mm tief, nur T13 und T14 sind so tief wie vorher. T6 bis T11, T15 und T16 sind baugleich; T12 hat wegen der Bogenweiche eine Aussparung in der Rückwand.
- **Ecke und Kehren:** Standardradius 195 mm. Beide Kehren ragen rund 45 cm in den Raum, Steigung etwa 1 %. Die Laschen L5 und L7 entfallen.
- **Bahnhof rechts:** Gleis 1 und die Gleise 2 bis 5 hängen an der Weiche W1 (8563) in der Kehre. Die Doppelkreuzungsweiche entfällt.
- **Untere Strecke rechts (N1):** Radius 195 mm statt 145 mm mit weichem Einlauf, liegt damit genau unter B8 und kommt mit Standardgleisen aus. Ast A9 steigt dafür innen neben N1 auf, B8 hat dort eine Nase für die Schraube. Am Anfang von N1 fehlt auf der Wandseite das Geländer, weil dort lange Wagen ausschwenken und Hänger und Haube dicht daneben liegen.
- **Übrige untere Strecke rechts und obere Rangierebene links:** wie in Variante 3, siehe unten.
- **Unterer Rangierbahnhof links:** beginnt 46 cm früher als in Variante 3. Die Weichen W8 und W9 liegen schon in T1, dessen untere Fahrbahn dafür nach vorn breiter wird. Die drei Gleise laufen über N5 (jetzt dreigleisig) und M5 bis zum Wandende; hinter den Weichen sind sie rund 62 bis 64 cm lang statt 18 cm. Die Weichen liegen im Gefälle von 1,9 %, eben sind die letzten rund 40 cm. Ast A1 läuft unter den Gleisen hindurch und stützt T1 mit, die neue Lasche L9 verbindet T1 und N5.
- **Platz für lange Wagen:** Gerechnet mit 120 × 12,8 mm (Drehzapfenabstand 86 mm) bleibt überall Luft, an der engsten Stelle 0,35 mm (Anfang von B4), meist über 1 mm. Direkt an den Tunnelenden haben B1, B4, B5 und B8 deshalb auf der Tunnelseite kein Geländer.
- **Nach dem Gleisbett-Test (1.1.2027):** Das Gleis wird nicht geklebt, sondern mit Blumendraht an den Schwellen befestigt: je Bauteil und Gleis zwei Rautenlöcher (3 mm) in der Gleismitte, 10 mm auseinander, in der Mitte des Teils oder daneben, wenn dort eine Weiche liegt. Nur das kurze Gleis 2 in M1 hinter W3 hat keine. Die Einspeiserille läuft in jedem Tunnel ganz unter dem Gleis durch (in T13 und T14 auf beiden Ebenen unter beiden Gleisen) und ist an den Gleisrändern breiter, damit man von beiden Seiten anlöten kann. In den Kehren ist zum Geländer 2 mm mehr Platz, auch in N1. Zwischenboden und Dach der Tunnel und der Ecke sind 1 mm dicker, nach unten: 35 mm lichte Höhe bleiben, nur an den Kanten des LED-Kanals sind es 34 mm.
- **Teilenummern:** Übersicht in `variante-4/teilekarte.pdf`, 264 Druckteile. Neu ist F9 (Front der Eckhälfte an Wand 2), F6 gibt es nicht mehr. Bei den Rampentunneln T1 bis T5 und T17 bis T21 steht die Nummer 14 mm hoch außen auf der untersten Platte, damit man sie auch am fertigen Aufbau von unten lesen kann.
- **LED-Streifen hinten:** Die Rückwand aller Tunnel und der Ecke (T1 bis T21, E1, E2) reicht 14 mm tiefer. Hinten, zur Wand hin, läuft eine Nut (11 × 2,5 mm) für einen LED-Streifen bis 10 mm Breite durch, zusammen rund 6,5 m. Der Abstand zur Wand beträgt dort 7,5 mm; Leitungen passen verdeckt hinter die Rückwand.
- **Docklöcher:** T1 und T21 haben keine Rautenlöcher zum Andocken mehr, weil direkt davor die untere Strecke läuft.
- **Dachkante auf dem Wandabsatz:** Die Kabelraum-Deckel K1 bis K3 und die Hauben P1 und P2 reichen oben 5 mm weiter nach hinten (4,6 mm über die Wandfläche hinaus) und liegen auf dem Absatz der Wand. Die Unterseite liegt 48 mm über der Oberkante der U-Schiene, der Absatz darf also nicht höher sein.

### Offen (Variante 4)
- Die Bogenweiche ist nur als Platzhalter gezeichnet. Geometrie und Antrieb an einer echten 8569 nachmessen, bevor die Ecke E1 gedruckt wird.
- Mit Radius 195 rückt die Kehre rechts weiter hinaus: Wand 2 ist rechnerisch 12 bis 13 cm zu lang (Variante 3: 6 cm). Das gehört ins Ausgleichsstück oder in einen kürzeren Tunnel.
- Einige Taschen an den Stößen der Bögen haben kurze Überhänge (bis etwa 230 mm² bei B7). Stützen sind dafür nicht eingeplant, gedruckt ist noch nichts davon.
- Die Weichenantriebe sind als angenommene Kästen gezeichnet, 8,5 mm hoch. Lange Wagen schwenken in der Rechnung bis 4,5 mm über diese Kästen. Mit einer echten Weiche prüfen, ob das passt.
- Traglast und Festigkeit sind nicht geprüft. Die übrigen offenen Punkte von Variante 3 gelten weiter, außer denen zu W2, K und Kehre 1.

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
