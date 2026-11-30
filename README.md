# Osječka Biblija

Hrvatski prijevod cijele Biblije, stih po stih, s hebrejskim i grčkim izvornikom i transliteracijom. Isti tekst čita se na [biblija.hr](https://biblija.hr).

- **Verzija:** 2.1
- **Datum:** 30. 11. 2026.
- **Datoteka:** `osjecka_biblija.json` (UTF-8)
- **Opseg:** 66 knjiga, 31.304 zapisa
- **Licenca:** [CC BY-SA 4.0](LICENSE)

## Sadržaj datoteke

Datoteka je jedan JSON niz, a svaki zapis u nizu je jedan stih. Zapisi su poredani po knjizi, poglavlju i stihu.

```json
{
  "id_stiha": 1,
  "id_knjige": 1,
  "knjiga": "Postanak",
  "poglavlje": 1,
  "stih": 1,
  "tekst": "U početku stvori Bog Nebesa i Zemlju.",
  "jezik": "heb",
  "izvornik": "בראשית ברא אלהים את השמים ואת הארץ׃",
  "transliteracija": "be.re.Shit ba.Ra' 'E.lo.Him 'et ha.sha.Ma.yim ve.'Et ha.'A.retz",
  "verzija": "2.1",
  "datum": "2026-11-30"
}
```

| Polje | Značenje |
| --- | --- |
| `id_stiha` | ID stiha; služi za spajanje izmjena između verzija (vidi iznimku u odjeljku *Promjene u verziji 2.1*) |
| `id_knjige` | redni broj knjige (1 = Postanak … 66 = Otkrivenje) |
| `knjiga` | naziv knjige na hrvatskom |
| `poglavlje`, `stih` | mjesto stiha po engleskoj (zapadnoj) numeraciji |
| `tekst` | tekst Osječke Biblije |
| `jezik` | jezik izvornika: `heb` (hebrejski, Stari zavjet) ili `grk` (grčki, Novi zavjet) |
| `izvornik` | tekst stiha na izvornom jeziku, riječi odvojene razmakom |
| `transliteracija` | izgovor izvornika latinicom, riječ po riječ |
| `verzija`, `datum` | verzija i datum izvoza; naziv datoteke ostaje isti kroz verzije, a ranije verzije dostupne su u povijesti repozitorija |

## Napomene

**Numeracija slijedi englesku podjelu stihova**, kakvu imaju KJV i većina programa za proučavanje Biblije (npr. Logos). Gdje se hebrejska podjela razlikuje od engleske, postoje zapisi s tekstom `#`, npr. Izl 7,26–29, Br 17,14–28, Job 40,25–32 (u hebrejskoj podjeli) i Mal 3,19–24. Takvih je 202. Oni nemaju svoj sadržaj, a postoje da bi se Osječka Biblija mogla stih po stih poravnati s prijevodima koji slijede hebrejsku podjelu. Sadržaj tih stihova nalazi se pod engleskim brojem.

Dvije iznimke od engleske numeracije:

- **Dj 19,40** sadrži i stih 19,41, kao i hrvatski prijevodi. Zaseban zapis za 19,41 ne postoji.
- **2 Kor 13** ima 13 stihova, kao Nestle-Aland. Ono što je u KJV-u 13,14, ovdje je 13,13.

**Naslovi psalama** nisu zasebni zapisi, jer ih engleska numeracija ne broji kao stihove.

**Izvornik** ima svaki stih, osim zapisa s tekstom `#`.

**Grčki izvornik** je tekst Nestle-Alanda, kako je označen u podacima STEPBible. Za stihove kojih u Nestle-Alandu nema uzet je Textus Receptus, npr. Mt 17,21; Mt 18,11; Mt 23,14; Mk 7,16; Mk 9,44.46; Mk 11,26; Mk 15,28; Mk 16,9–20; Lk 17,36; Lk 23,17; Iv 5,4; Iv 7,53–8,11; Dj 8,37; Dj 15,34; Dj 24,7; Dj 28,29; Rim 16,24. Dvostruke uglate zagrade `[[ ]]` označavaju odlomke koje izdavači smatraju kasnijim dodatkom (Mk 16,9–20; Iv 7,53–8,11).

**Hebrejski izvornik** je tekst Lenjingradskog kodeksa, sa znakom kraja stiha `׃`. Za Jš 21,36–37, kojih u tom kodeksu nema, uzet je tekst iz drugih hebrejskih rukopisa, prema podacima STEPBible.

**Transliteracija** slijedi zapis STEPBible: točka dijeli slogove, a veliko slovo označava naglašeni slog (`be.re.Shit` = be-re-šit, naglasak na zadnjem slogu).

**Tekst** je čist, bez podnaslova, kurziva, oznaka poezije i fusnota.

## Promjene u verziji 2.1

**Razdvojeno 18 stihova Starog zavjeta.** Na sedam mjesta, gdje se hebrejska podjela razlikuje od engleske, stih bez vlastitog zapisa bio je spojen sa susjednim stihom, pa su u jednom zapisu stajala dva stiha. Sada svaki ima svoj zapis, a oba su prevedena iznova:

| mjesto | stih koji je dobio svoj zapis | stih s kojim je bio spojen |
| --- | --- | --- |
| Brojevi | 29,40 | 30,1 |
| 1. Samuelova | 23,29 | 24,1 |
| Job | 41,27–34 | 41,19–26 |
| Pjesma nad pjesmama | 6,13 | 7,1 |
| Ezekiel | 20,45–49 | 21,1–5 |
| Hošea | 11,12 | 12,1 |
| Jona | 1,17 | 2,1 |

U dijelu tih mjesta jedan od dvaju spojenih stihova prije nije bio preveden, pa ga na biblija.hr nije bilo (npr. Br 29,40 i 1 Sam 23,29).

**Pomak `id_stiha`.** Broj zapisa i raspon `id_stiha` nisu se promijenili, ali je unutar sedam pogođenih poglavlja sadržaj premješten na susjedne ID-ove, kako bi svaki stih stajao pod svojim engleskim brojem. Primjer: Jona 2,2 bio je u verziji 2.0 pod `id_stiha` 22739, a u 2.1 je pod 22740. Pogođeni rasponi:

| mjesto | `id_stiha` |
| --- | --- |
| Br 29,40–30,16 | 4681–4697 |
| 1 Sam 23,29–24,22 | 7879–7901 |
| Job 41,1–34 | 13980–14013 |
| Pj 6,13–7,13 | 17786–17799 |
| Ez 20,45–21,32 | 21102–21138 |
| Hoš 11,12–12,14 | 22420–22434 |
| Jon 1,17–2,10 | 22738–22748 |

Tko spaja verziju 2.0 s 2.1, za te raspone treba spajati po knjizi, poglavlju i stihu, a ne po `id_stiha`. Za sve ostale stihove `id_stiha` je nepromijenjen.

**Ispravljeni znakovi u tekstu:** 1 Kr 18,45 (arapsko slovo), 2 Kr 19,7 i Jr 6,11 (prijelom retka usred stiha), Dj 7,54 (indijsko pismo usred riječi), Post 9,13 (naglasak i malo početno slovo), Izr 20,25 i Mt 26,56 (ujednačen dužinski znak), Heb 7,3 (češko slovo).

Zahvaljujemo čitatelju koji nam je prijavio dio ovih grešaka.

## Primjer korištenja

Python:

```python
import json

with open("osjecka_biblija.json", encoding="utf-8") as f:
    biblija = json.load(f)

stih = next(s for s in biblija if s["knjiga"] == "Ivan" and s["poglavlje"] == 3 and s["stih"] == 16)
print(stih["tekst"])
print(stih["izvornik"])
```

## Izvori i atribucija

| Dio | Izvor | Licenca |
| --- | --- | --- |
| Hrvatski tekst | Osječka Biblija, izmijenjena inačica ekumenskog prijevoda T. Dretara, [biblija.hr](https://biblija.hr) | CC BY-SA 4.0 |
| Hebrejski tekst | Westminster Leningrad Codex (WLC) | javno vlasništvo |
| Hebrejski i grčki tekst po riječima, transliteracija | [STEPBible Data](https://github.com/STEPBible/STEPBible-Data), Tyndale House, Cambridge | CC BY 4.0 |
| Hebrejska morfologija | [Open Scriptures Hebrew Bible (OSHB)](https://github.com/openscriptures/morphhb) | CC BY 4.0 |

Tko koristi ove podatke, navodi: „Osječka Biblija, biblija.hr, CC BY-SA 4.0” i izvore iz tablice. Izmijenjena djela dijele se pod istom licencom (CC BY-SA 4.0).

Cjelovite licence i uvjeti: [biblija.hr/licenca-i-izvori](https://biblija.hr/licenca-i-izvori).

## Kontakt

Laus Deo d.o.o., Osijek · [biblija.hr](https://biblija.hr) · info@biblija.hr

---

## English summary

The Osječka Biblija is a complete Croatian translation of the Bible. This repository holds it as one UTF-8 JSON file, one record per verse, with the Hebrew or Greek source text and a transliteration. Numbering follows the English (KJV-style) versification; records whose text is `#` exist only to align with Hebrew versification. Exceptions: Acts 19:40 includes 19:41, and 2 Corinthians 13 has 13 verses, as in Nestle-Aland.

Version 2.1 splits 18 Old Testament verses that had been merged with a neighbouring verse (Num 29:40, 1 Sam 23:29, Job 41:27–34, Song 6:13, Ezek 20:45–49, Hos 11:12, Jonah 1:17). Within the affected chapters, `id_stiha` values shifted; merge those ranges by book, chapter and verse rather than by ID. The Croatian text is licensed under CC BY-SA 4.0; source-text attributions are listed above.
