<p align="center"><img src="images/logo.png" width="120" alt="ReInvent"></p>

<h1 align="center">ReInvent</h1>
<p align="center"><b>3D szken utófeldolgozás és visszaszerkesztés · 3D scan post-processing and reverse engineering</b><br>
Ingyenes · Free · Windows · macOS · Linux</p>

<p align="center">
  <a href="https://github.com/gaberun24/ReInvent-download/releases/latest"><b>⬇ Letöltés / Download</b></a> ·
  <a href="https://gaberun24.github.io/ReInvent-download/"><b>▶ Kipróbálás böngészőben / Try in the browser</b></a> ·
  <a href="TELEPITES.md">Telepítés / Install</a> ·
  <a href="https://github.com/gaberun24/ReInvent-download/issues">Hibabejelentés / Feedback</a>
</p>

![Összevetés CAD modellel](images/compare.png)

## Magyarul

A ReInvent a 3D szkenek feldolgozására és a visszaszerkesztésre (reverse engineering) készült: a szkenből méretes metszet és DXF lesz, amit Fusion 360-ba vagy más CAD-be be tudsz húzni, és össze tudod vetni a legyártott darabot a tervvel.

**Mit tud**
- **Fájlok:** STL, OBJ, PLY; munkamappa, több nyitott modell, projektfájl
- **Utómunka:** tisztítás, kijelölés és törlés, vágás síkkal (lezárással), lyukak kitöltése, normálok javítása, simítás, poligoncsökkentés, ellenőrzés
- **Illesztés:** automatikus XYZ illesztés a sík felületekre, vagy kézzel kijelölt lapra
- **Metszetek és 2D mérés:** távolság, vízszintes, függőleges, kör / Ø (illesztéssel), szög
- **Egyenes- és ívfelismerés (1.1):** a metszet kontúrja egyenesekre, ívekre és körökre bomlik; Shift+kattintással azonnal mérhető, kerek méretet javasol; a küllőkkel szabdalt gyűrű is egyben mérhető és pontos méretre kényszeríthető
- **Metszetek 3D-ben (1.2):** az összes metszet egy forgatható nézetben, a méretekkel együtt, a valódi helyükön vagy egymásra vetítve; a méretfeliratok nem takarják egymást
- **Menetfelismerés (1.2):** kattints egy belső vagy külső menetre, és megkapod a menetemelkedést, a középátmérőt, a forgásirányt, a bekezdések számát, a menetes hosszt és a kúposságot, a legközelebbi szabványos menettel összevetve (pl. M36×3): metrikus, colos (UNC/UNF, BSW), csőmenet (G, R/Rc, NPT), trapéz, zsinór, fűrész. Fusion 360 menetbeállítás, jelölés a metszetekben és a DXF-ben is. Zajos szkenen is működik.
- **Nyomtatás fül (1.2):** a nagy tárgyat feldarabolja a nyomtatód méretére (csak ahol anyag van), nút-féderrel vagy csapokkal a vágásokon, betű+szám jelöléssel (ami A1, az az A1-gyel illik össze); minden darab automatikusan a legjobb helyzetben a tálcán (lapos talp, legkevesebb alátámasztás, legkisebb magasság), tálcánként 3MF vagy darabonként STL
- **Export:** DXF (valódi LINE / ARC / CIRCLE, méretekkel, rétegekkel), SVG (egy lapon az összes metszet, 1:1), STL, OBJ, PLY, 3MF, CSV
- **Összevetés CAD modellel:** best-fit illesztés, eltérés-színtérkép, megfelelt / nem felelt meg, PDF jegyzőkönyv
- Magyar és angol felület, mm és inch

**Letöltés:** a [Releases](https://github.com/gaberun24/ReInvent-download/releases/latest) oldalon
- Windows: `ReInvent-Setup-….exe` (telepítő) vagy `ReInvent-Portable-….exe` (telepítés nélkül)
- macOS: `…-arm64.dmg` (M1/M2/M3…) vagy `…-x64.dmg` (Intel)
- Linux: `….AppImage`

A program nincs digitálisan aláírva, ezért első indításkor a rendszer figyelmeztet. Hogy mit kell ilyenkor tenni: [TELEPITES.md](TELEPITES.md).

**Frissítés:** az 1.1-től a telepített Windows- és a Linux-változat magától frissül (letölti, a következő indításkor telepíti), a hordozható és a macOS-változat szól, ha van újabb. Mi változott: [CHANGELOG.md](CHANGELOG.md), vagy a programban Beállítások → Újdonságok.

**Adatvédelem:** a program mindent a saját gépeden dolgoz fel, semmit nem tölt fel sehova. Az asztali változathoz internet sem kell; ha van, indításkor csak a legújabb verzió számát kérdezi le a GitHubtól (a Beállításokban kikapcsolható).

**Tervek**
- **1.3 – 3D felismerés:** sík, henger, gömb és kúp a 3D hálón, méretekkel (átmérő, tengely, kúpszög, síkok távolsága és szöge)
- Kényszerítésnél a lekerekítések érintőlegességének megtartása, közös középpontú körök, a majdnem vízszintes / függőleges egyenesek kiegyenesítése
- STEP referencia az összevetéshez, lapkijelölés egy kattintással
- Nyomtatás fül: vágósíkok kézi tologatása élő előnézettel, üreges nyomtatás falvastagsággal

Ötleted vagy hibát találtál? Írd meg az [Issues](https://github.com/gaberun24/ReInvent-download/issues) oldalon.

**Licenc:** ingyenes, bárki bármire használhatja és ingyen továbbadhatja, de pénzt kérni érte tilos; a szerző semmilyen felelősséget nem vállal. A teljes szöveg: [LICENSE.txt](LICENSE.txt).

## English

ReInvent is a tool for 3D scan post-processing and reverse engineering: turn a scan into dimensioned sections and DXF files for Fusion 360 or any CAD, and compare a manufactured part against its design.

**Features:** STL/OBJ/PLY, working folder, multiple models, project file · cleanup, select & delete, plane cut with capping, hole filling, normal repair, smoothing, decimation · automatic XYZ alignment · sections with 2D measurements · line, arc and circle recognition on sections with instant measuring, suggested round sizes and exact-size constraints (1.1) · all sections in one rotatable 3D view, in place or projected onto each other, with non-overlapping labels (1.2) · thread detection and measurement: click a thread to get pitch, pitch diameter, hand, starts, length and taper, matched to the nearest standard thread (metric, UNC/UNF, BSW, pipe G/R/NPT, trapezoidal, round, buttress), with Fusion 360 thread settings; works on noisy scans too (1.2) · Print tab: splits large objects to fit your printer (only where there is material), tongue-and-groove or pins on the cuts, letter+number labels (A1 fits A1), each part auto-oriented on the bed, 3MF per plate or STL per part (1.2) · DXF (real LINE / ARC / CIRCLE), SVG, STL, OBJ, PLY, 3MF, CSV export · CAD comparison with best-fit, deviation color map, pass/fail and PDF report · English and Hungarian, mm and inch.

**Download** from [Releases](https://github.com/gaberun24/ReInvent-download/releases/latest). The app is not code-signed; see [TELEPITES.md](TELEPITES.md) for first-launch steps. From 1.1 the installed Windows and Linux versions update themselves; the portable and macOS versions tell you when a new version is out. What changed: [CHANGELOG.md](CHANGELOG.md). Everything is processed locally on your computer; nothing is uploaded. If online, the app only asks GitHub for the latest version number at startup (can be turned off in Settings).

**Planned:** 1.3 – 3D recognition of planes, cylinders, spheres and cones with dimensions · keeping fillets tangent when constraining, concentric circles, straightening nearly horizontal / vertical lines · STEP reference for comparison, one-click face selection · Print tab: moving cut planes by hand with live preview, hollow printing with a wall thickness. Ideas and bugs: [Issues](https://github.com/gaberun24/ReInvent-download/issues).

**License:** free for any use, may be shared free of charge, selling is prohibited, no liability. Full text: [LICENSE.txt](LICENSE.txt).

---

![Metszetek és 2D mérés](images/section-2d.png)

Készítette / Created by **Hájas Gábor / Gábor Hájas**
