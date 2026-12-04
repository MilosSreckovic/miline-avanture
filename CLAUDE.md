# Miline avanture

Platformer igra, igra se na telefonu u vodoravnom položaju. Jedan fajl `index.html` (canvas + vanilla JS, bez biblioteka) i slike u `assets/`.

## Saradnja
- Komunikacija na srpskom (latinica). Tekstovi u igri su na srpskom.
- Radi korak po korak, ne puno izmena odjednom. Posle izmene proveri igru u pregledaču (Playwright) pre nego što javiš da je gotovo.

## Pokretanje i testiranje
- Dovoljno je otvoriti `index.html`, ili `python3 -m http.server` u ovom folderu.
- Za automatsku proveru koristi Playwright (headless Chromium, viewport 800x360). Globalne funkcije igre dostupne iz `page.evaluate`: `start(i)`, `menu()`, `step()`, promenljive `hard`, `n`, `need`, `Lv`, `p`.

## Struktura koda (index.html)
- `TH`: teme svetova (boje, dekoracije, neprijatelj, predmet za skupljanje). `LV`: koji svet je koji nivo (10 nivoa, svaki svoj svet).
- `build(i, hard)`: generiše nivo iz seed-a (tlo, platforme, predmeti, neprijatelji, šiljci, dekoracije).
- `step()` logika, `draw()` crtanje. Svet je pomeren naviše (`translate(-cam,-60)`) da dugmad ne zaklanjaju tlo.
- `EN`: neprijatelji nacrtani kodom (rak, zmija, robot, duh, hobotnica, pingvin, vanzemaljac). Neprijatelji sa slikama: `IMG` (veštica, T-Rex, Morgata). `nat` u `TH` je u koju stranu je slika okrenuta po prirodi (-1 = ulevo).

## Pravila igre
- **Lako (dečiji mod):** bez neprijatelja i šiljaka, dupli skok. Pad u rupu = nivo kreće ispočetka. Za prolaz treba bar 90% predmeta.
- **Teško:** neprijatelji (skok na glavu ili kristal 💎, taster X/Z), šiljci, 3 srca, običan skok. Pad u rupu oduzima srce i vraća na poslednje sigurno mesto. Za prolaz treba bar 80% predmeta.
- Platforme u vazduhu su čvrste: ne može se naskočiti odozdo, samo sa strane (početak ili kraj platforme).
- Svaki nivo počinje sa brojačem 0 (predmeti se ne postavljaju blizu početka).
- Neprijatelji: veštica (Šuma, 1 pogodak), T-Rex (Dinosaurusi, 2), Morgata (Vešticin zamak, 3), ostali 1.
- Predmeti za skupljanje se razlikuju od ukrasa u istom svetu.

## Likovi i slike
- Mila (glavni lik): `assets/mila_idle.png`, `assets/mila_run.png`, okrenuta udesno, samo dve faze (treća slika trčanja je odbačena).
- Vlasnik šalje svoje slike, a ostale neprijatelje je prepustio kodu. Može da zameni nacrtane neprijatelje slikama kasnije.

## Poznata ograničenja
- Težina nivoa nije igrački testirana na telefonu, samo automatskim proverama. Ako neki nivo deluje nemoguć, to je prva stvar za proveru.
