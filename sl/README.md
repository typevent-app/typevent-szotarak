# Slovenian (sl) — TypEvent dictionary file and its sources

## Why this folder exists

The word list of the Slovenian dictionary comes from **Sloleks 3.1 — Čibej, Gantar, Dobrovoljc, Krek, Holozan, Erjavec, Romih, Arhar Holdt, Krsnik, Robnik-Šikonja (CLARIN.SI, http://hdl.handle.net/11356/2080)**. Sloleks 3.1 is under CC BY-SA 4.0 (confirmed in writing by its publisher, 2026-12-01). The files made from it are under CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/legalcode).

The CC BY-SA licence asks that the files used and the files made from them be available, with their exact versions and the recipe. They are all here.

## Source files, unmodified — `source/`

| file | bytes | sha256 | downloaded from |
|---|---|---|---|
| `Sloleks.3.1.zip` (not copied here: over GitHub’s 25 MiB limit; freely available from its publisher, downloaded 2026-11-12) | 275429063 | `e53727a06b7b3a19b53637475bb111476a6746fe31b6bc8378a497d933c2398c` | https://www.clarin.si/repository/xmlui/bitstream/handle/11356/2080/Sloleks.3.1.zip?sequence=1&isAllowed=y |
| `LICENSE-CC-BY-SA-4.0-legalcode.txt` | 20138 | `28a9529c7d0bb4dc51f4bf5c116a3d16ef247a052f7591466768ddf563fd1cf5` |  |

## Files made from them

| file | bytes | sha256 | what it is |
|---|---|---|---|
| `sl-alakok.txt.gz` | 6875224 | `9f562f06df82e6afd449267d38859ed27460dcbc1951d1d54b69dd73173cb198` | every written form of Sloleks 3.1 (the orthography/form fields of all 103 XML files, MANUAL and AUTOMATIC entries); lower-cased, NFC, unique; gzip-compressed for GitHub’s 25 MiB browser limit — unpacked, its sha256 is `aabb5cc1f6b6defc9fabdef66fa1dfc06c25d43a705169094e497e801a120870` |
| `sl-alakok.txt.meta.json` | 974 | `98b901eae67bc9daace25b923ca38d2b352f068adc53c49a9d440f64c0f6ca11` | build record of the file above (JSON) |
| `sl-l1.tsv` | 7444868 | `a8578d45d1b4cb0b6a30dfb24201924676e7e1cb006cf898582f89d301722da6` | the word forms that also occur in the ranking corpus, with their counts (word, tab, count) |
| `sl-l1.tsv.meta.json` | 1731 | `42a4c2ad3e5367769aed2b82073b7139110cfe40768efe75478df58eb0f3baa5` | build record of the file above (JSON) |
| `kisbetus-sl.txt` | 239 | `16fe30a3643f8a0f89b335aa3eded81340419eeff1dee7c507357e8433f0754c` | words the dictionary keeps lower-case (interjections, from the source's INT tag); one per line |
| `kisbetus-sl.txt.meta.json` | 1129 | `b3df95d6d4da91847ed54d3a3e430da7897a11e32ec8cb764efe5a207d95ede5` | build record of the file above (JSON) |
| `sl.typd` | 18857984 | `dbe7987f4ce7ba2533bc8793d1579bcb8652e49ecc4c5efe4565e30e03cb9e5d` | the dictionary file exactly as it ships in the app (binary) |
| `sl.typd.meta.json` | 1247 | `5132fc84497e997d5ab4a16fb021391dde157570bf52286d7dfe64a4630f7c8c` | build record of the file above (JSON) |
| `ketnyelv-sl.tsv` | 148608 | `5d62849c085abf2708df82da2ad84b5dc9c9edb87e03ae09fe7611571e1c1959` | words of this language that the keyboard must (`ved`) or must not (`javit`) keep while two languages are on; one line per other language (language, tab, kind, tab, words) |

`sl.typd` is byte-identical to the file in the app (`TypEvent/TypEventExtension/Szotarak/sl.typd` in TypEvent, commit `589da0af`).

## Recipe

1. `for each of the 103 XML files: unzip -p nyers/nyelvek/sl/Sloleks.3.1.zip Sloleks.3.1/<f>.xml | python3 -I nyers/nyelvek/sl/eszkozok/sl_sloleks_kivonat.py <f>.tsv; then the form column of all files (MANUAL and AUTOMATIC), lower-cased, NFC, unique`
2. `python3 tools/nyelvi_tabla.py --nyelv sl --tagsag nyers/nyelvek/sl/sl-alakok.txt --tagsag-alak sima --tagsag-fejlec 0 --rangsor nyers/nyelvek/sl/korpusz-sl-leipzig-szurt.tsv --ki nyers/sl-l1.tsv`
3. `python3 tools/nyelvi_kisbetus.py … (the list and its build record: kisbetus-sl.txt.meta.json)`
4. `python3 tools/typd_konverter.py … (the build record: sl.typd.meta.json)`
5. `python3 tools/ketnyelv_lista_kapu.py … (the words of ketnyelv-sl.tsv, selected from sl.typd)`

The tools named here belong to TypEvent and are not published; the commands and the build records are here so that every step and every file version can be checked.

## Changes

The files in `source/` are not modified. The files made from them are filtered (only forms that occur in the ranking corpus), given frequency counts, and compiled into TypEvent’s own binary format.

## Other data inside `sl.typd`

- Frequency ranking: Leipzig Corpora Collection, Universität Leipzig. Licence: CC BY 4.0. Only word counts, no text.
- Some words are marked so that the keyboard does not offer them on its own. That list itself is not published.

## Licence of this folder

The files in `source/` keep their own licences. The files TypEvent made from them are available under the same Creative Commons BY-SA licence as their source; the data from other sources inside them stays under the licences listed above.
