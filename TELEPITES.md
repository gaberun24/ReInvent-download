# ReInvent telepítése / Installing ReInvent

Készítette: Hájas Gábor · Ingyenes licenc
Created by Gábor Hájas · Free license

Az alkalmazás nincs digitálisan aláírva, ezért az első indításkor a rendszer figyelmeztet. Ez várható, a program biztonságos.
The app is not digitally signed, so the system warns on first launch. This is expected.

---

## Windows

**Portable (telepítés nélkül):** `ReInvent-Portable-x.y.z.exe` – dupla kattintás, és indul. Az első indítás pár másodperc.
**Telepítő:** `ReInvent-Setup-x.y.z.exe` – Start menü és asztali ikon; az STL / OBJ / PLY fájlok „Megnyitás ezzel” listájában is megjelenik.

Ha ez jön fel: *„A Windows megvédte a számítógépet”* → **További információ** → **Futtatás mindenképp**.
If you see *“Windows protected your PC”* → **More info** → **Run anyway**.

## macOS

`ReInvent-x.y.z-arm64.dmg` (Apple Silicon: M1, M2, M3…) vagy `ReInvent-x.y.z-x64.dmg` (Intel).
Nyisd meg a .dmg-t, és húzd a ReInvent ikont az **Alkalmazások** (Applications) mappába.

Első indítás: **jobb klikk** a ReInventen → **Megnyitás** → **Megnyitás**.
First launch: **right-click** ReInvent → **Open** → **Open**.

Ha azt írja, hogy *„sérült, nem nyitható meg”* („is damaged and can’t be opened”), a Terminálban:

```
xattr -cr /Applications/ReInvent.app
```

## Linux

`ReInvent-x.y.z-x86_64.AppImage`:

```
chmod +x ReInvent-*.AppImage
./ReInvent-*.AppImage
```

Ha nem indul, Ubuntun lehet, hogy kell a FUSE: `sudo apt install libfuse2`.

---

Internet nem kell a használathoz. / No internet connection is needed.

Felhasználási feltételek / Terms of use: [LICENSE.txt](LICENSE.txt) – ingyenes, bármire használható, ingyen továbbadható, eladni tilos, felelősségvállalás nélkül. / Free, use for anything, share free of charge, selling prohibited, no liability.
