# ReInvent – változásnapló / changelog

## 1.2.0 (2026-12-04)

- Új Nyomtatás fül: a nagy modellt feldarabolja úgy, hogy minden darab beférjen a nyomtatódba (gyakori nyomtatók beépítve, vagy egyedi méret, ráhagyással). Csak ott vág, ahol anyag van: az üres részekből nem lesz darab, a szilánkokat visszaolvasztja a szomszédba.
- Illesztés: nút-féder, csap a darabon, vagy furat és külön nyomtatott csap, beállítható hézaggal. A tálcán fekvő lap mindig furatot vagy hornyot kap, a kiálló rész a másik darabra kerül.
- Jelölés: az összeillő két lapon ugyanaz a kód áll (pl. A1 és A1), bemélyítve, kívülről olvashatóan.
- Automatikus tájolás: minden darab a lapos oldalával lefelé, a lehető legkevesebb alátámasztással és a legkisebb magassággal kerül a tálcára.
- Tálcák és export: a darabok és a külön csapok tálcákra rendezve; tálcánként 3MF (Bambu Studio, PrusaSlicer, OrcaSlicer) vagy darabonként STL, összeállítási listával. Az előnézet összerakva vagy tálcánként mutatja a darabokat, az alátámasztást igénylő részeket pirossal.
- Nagyítás: egy kicsinyített modellt (pl. 1:100) nagyobb méretben (pl. 1:5) is feldarabolhatsz.
- Menetfelismerés és -mérés (új eszköz, T billentyű): kattints egy belső vagy külső menetre, és megkapod a menetemelkedést, a középátmérőt, a forgásirányt, a bekezdések számát, a menetes hosszt és a kúposságot, a legközelebbi szabványos menettel összevetve (pl. M36×3). Választható menetcsalád: metrikus (ISO 261 / DIN 13), colos (UNC/UNF, BSW), csőmenet (G, R/Rc, NPT), trapéz (DIN 103), zsinór (DIN 405) és fűrész (DIN 513). Profilábra a szabványos profillal, jelölés a 3D nézetben, Fusion 360 menetbeállítás és másolás a vágólapra. Zajos szkenen is működik.
- Metszetek 3D-ben (3D gomb a 2D nézetben): az összes látható metszet egy forgatható nézetben, a méretekkel együtt. A Távköz csúszkával a metszetek egymásra vetíthetők (0%), a valódi helyükön (100%) vagy széthúzva látszanak; nézetgombok: felül, elöl, oldal, izometrikus, merőleges a kijelölt metszetre. Kattintás: metszet kijelölése, dupla kattintás: megnyitás 2D-ben.
- A felismert menet a metszetekben is látszik, műszaki rajzi jelöléssel (pl. M36×3): a tengelyre merőleges metszetben a mag- és a külső átmérő köre, a tengely menti metszetben a menetes szakasz és a középvonal. A DXF-be külön MENET rétegre, az SVG-be is bekerül.
- A méretfeliratok nem takarhatják egymást: ha két felirat (pl. két koncentrikus kör átmérője) egymásra esne, a program elforgatja vagy eltolja az egyiket. A 2D nézet, a DXF és az SVG ugyanígy rajzolja, és a Teljes nézet a feliratokat is belefoglalja.

- New Print tab: splits a large model so every part fits your printer (common printers built in, or a custom size, with a margin). It only cuts where there is material: empty regions make no parts, and slivers are merged back into their neighbour.
- Joints: tongue and groove, pins on the part, or holes with loose printed dowels, with adjustable clearance. A face that lies on the bed always gets holes or a groove; the protruding part goes on the other piece.
- Labels: both mating faces carry the same code (e.g. A1 and A1), engraved and readable from outside.
- Auto-orientation: every part goes on the bed flat side down, with as little support and as low a height as possible.
- Plates and export: parts and loose dowels are arranged on plates; export one 3MF per plate (Bambu Studio, PrusaSlicer, OrcaSlicer) or one STL per part, with an assembly list. The preview shows the parts assembled or on their plates, with overhangs in red.
- Scale: split a scaled-down model (e.g. 1:100) at a bigger size (e.g. 1:5).
- Thread detection and measurement (new tool, T key): click an internal or external thread to get the pitch, pitch diameter, hand, number of starts, threaded length and taper, compared with the closest standard thread (e.g. M36×3). Choose the thread family: metric (ISO 261 / DIN 13), inch (UNC/UNF, BSW), pipe (G, R/Rc, NPT), trapezoidal (DIN 103), round (DIN 405) or buttress (DIN 513). Profile chart with the standard profile, marking in the 3D view, Fusion 360 thread settings and copy to clipboard. Works on noisy scans too.
- Sections in 3D (3D button in the 2D view): all visible sections in one rotatable view, with their dimensions. The Spacing slider projects them onto each other (0%), shows them in their true position (100%) or spreads them apart; view buttons: top, front, side, iso, normal to the selected section. Click selects a section, double-click opens it in 2D.
- A detected thread also shows in the sections, drawn the way technical drawings mark threads (e.g. M36×3): circles at the minor and major diameter in a section across the axis, the threaded length and the centre line in a section along the axis. It goes to a separate THREAD layer in the DXF and into the SVG as well.
- Dimension labels no longer overlap: if two labels (e.g. the diameters of two concentric circles) would land on each other, one is rotated or shifted. The 2D view, the DXF and the SVG draw them the same way, and Fit view includes the labels.

## 1.1.1 (2026-12-01)

- Linux: az AppImage most már magától, a --no-sandbox kapcsoló nélkül is elindul (újabb Ubuntu és más disztribúciók).

- Linux: the AppImage now starts by itself, without the --no-sandbox switch (newer Ubuntu and other distributions).

## 1.1.0 (2026-12-01)

- Egyenes- és ívfelismerés a metszeteken: a kontúrt egyenesekre, ívekre és körökre bontja, közös csatlakozásokkal és érintőleges lekerekítésekkel. A DXF-be valódi LINE, ARC és CIRCLE kerül, így Fusionben azonnal méretezhető és kihúzható; az SVG-ben is valódi ívek vannak.
- Gyorsmérés: Shift+kattintás egy felismert körre, ívre vagy egyenesre azonnal mér, és kerek méretet javasol (pl. Ø12,07 → Ø12).
- Szétdarabolt körök (pl. küllőkkel szabdalt gyűrű): Shift+kattintás az ugyanarra a körre eső összes ívet egyben méri, Ctrl+kattintással kézzel is válogathatók az ívek. A Kényszerít gombbal a kör pontos átmérőt kap, a csatlakozó egyenesek hozzáigazodnak, és a DXF is így készül.
- Összevetés: jóval megbízhatóbb best-fit törött, csonka és majdnem szimmetrikus darabokra (pl. fogaskoszorú), mindkét irányban (szken a CAD-re vagy CAD a szkenre). Új: „Másik megoldás” gomb, illesztés 3 vagy több pontpárral, illesztés csak a kijelölt részen.
- Új, átláthatóbb oldalsáv: 5 fül ikonokkal, összecsukható szakaszok rövid állapottal, súgó az (i) gomb mögött; az egész menü balra becsukható. Visszavonás és Újra gomb a fejlécben (Ctrl+Z, Ctrl+Y).
- Eszközsor a 3D nézetben minden fülön: Nézet, Pontok, Mérés, Doboz, Lasszó, Darab (az Illesztés fülön Mozgatás és Forgatás is), így a kijelölés és a mérés bárhonnan elérhető.
- A Metszetek és a 2D egy fülre került: a metszet nevére kattintva a 2D nézet a 3D mellett nyílik meg, a kettő közti választóvonal húzható. Az Auto rajz gombbal a felismert elemek a 2D nézetből is ki-be kapcsolhatók. Az Illesztés fülön módválasztó: Automatikus / Felület alapján / Kézi.
- Automatikus frissítés: a telepített Windows- és a Linux-változat magától letölti az új verziót, és a következő indításkor települ; a hordozható és a macOS-változat szól, ha van újabb. A Beállításokban kikapcsolható.
- „Újdonságok” ablak: frissítés után megmutatja, mi változott (a Beállításokból bármikor elérhető).

- Line and arc recognition on sections: the contour is split into lines, arcs and circles with shared joints and tangent fillets. The DXF gets real LINE, ARC and CIRCLE entities, so Fusion can dimension and extrude it right away; the SVG has real arcs too.
- Quick measure: Shift+click a recognized circle, arc or line to measure it at once, with a suggested round size (e.g. Ø12.07 → Ø12).
- Split circles (e.g. a ring cut by spokes): Shift+click measures all arcs on the same circle together, and Ctrl+click lets you pick the arcs by hand. The Constrain button gives the circle an exact diameter, the connecting lines follow, and the DXF uses it.
- Compare: much more reliable best-fit for broken, incomplete and almost symmetric parts (e.g. gear rims), in both directions (scan to CAD or CAD to scan). New: "Next solution" button, align by 3 or more point pairs, fit using only the selected area.
- New, cleaner side panel: 5 tabs with icons, collapsible sections with a short status, help behind the (i) button; the whole panel can be hidden to the left. Undo and Redo buttons in the header (Ctrl+Z, Ctrl+Y).
- A toolbar in the 3D view on every tab: View, Points, Measure, Box, Lasso, Piece (plus Move and Rotate on the Align tab), so selecting and measuring work from anywhere.
- Sections and 2D are one tab now: click a section name and the 2D view opens next to the 3D view, with a draggable divider between them. The Auto draw button turns the recognized elements on and off right from the 2D view. The Align tab has a mode switch: Automatic / By a face / Manual.
- Automatic updates: the installed Windows and Linux versions download a new version by themselves and install it at the next start; the portable and macOS versions tell you when one is out. Can be turned off in Settings.
- "What's new" window: after an update it shows what changed (also available from Settings anytime).

## 1.0.0 (2026-11-30)

- Első nyilvános változat

- First public release
