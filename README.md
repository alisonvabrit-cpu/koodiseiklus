# Koodiseiklus 🎮

Eestikeelne Pythoni õppemäng. Linn on vigade tormis katki läinud ja mängija parandab seda koodi kirjutades. Iga lahendatud ülesanne muudab mängumaailma: süttivad laternad, parandatakse pink, avaneb värav jne.

**▶ Mängi:** https://alisonvabrit-cpu.github.io/koodiseiklus/
**🧪 3D prooviversioon (pooleli):** https://alisonvabrit-cpu.github.io/koodiseiklus/koodiseiklus_3d.html

## Mis see on

Ülesanded põhinevad TLÜ kursusel **HKI5025.HK Programmeerimise alused**. Linnas on seitse linnaosa ja iga linnaosa vastab ühele praktikumile:

| Linnaosa | Teema |
|---|---|
| P1 Algajate park | muutujad, `print`, `input`, arvutused |
| P2 Tingimuste ristmik | `if` / `elif` / `else` |
| P3 Tsüklite lõbustuspark | `for`, `while` |
| P4 Sõnade raamatukogu | sõned |
| P5 Sadam | listid |
| P6 Arhiiv | failid |
| P7 Funktsioonide torn | funktsioonid, eksamiülesanne |

Kokku on 53 ülesannet: koodi kirjutamine, väljundi ennustamine ja valikvastused. Iga ülesande juures on lühike teooria (miks, kuidas ja milleks) ning vihjed.

## Kuidas mängida

- **WASD** – liigu, **Shift** – jookse
- **E** – räägi tegelasega või ava terminal
- **M** – linnakaart (siit saad teise linnaossa sõita)
- **Esc** – menüü

Terminalis kirjuta kood ja vajuta **Käivita**, et seda proovida. **Kontrolli** testib programmi mitme erineva sisendiga.

## Omadused

- XP, tasemed, saavutused ja salvestamine brauseris
- Tulemusi saab salvestada JSON-faili
- Pärast igat lahendust toimub maailmas sündmus
- Töötab ilma internetita, kõik on ühes HTML-failis

## Turvalisus

Mäng ei saada kuhugi andmeid ega pääse ligi kasutaja arvutile:

- Pythoni kood käivitatakse mängu sees oleva oma tõlgiga (MiniPy), mitte päris arvutis.
- Lehel on range sisuturbepoliitika (CSP): välised päringud on keelatud.
- Edenemine salvestub ainult selle brauseri `localStorage`'isse.

## Tehnoloogia

HTML, CSS, JavaScript (Canvas 2D). 3D versioonis Three.js.

## Autorid ja litsentsid

- Autor: Alison Vabrit, TLÜ Haapsalu kolledž, rakendusinformaatika
- Arendatud AI-assistendi (Claude) abiga
- Graafika: [Kenney.nl](https://kenney.nl) (CC0), tegelased: Neo Zero – yaninyunus
- 3D: [Three.js](https://threejs.org) (MIT litsents)
