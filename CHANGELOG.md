# ReInvent – változásnapló / changelog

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
