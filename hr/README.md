# Croatian (hr) — TypEvent dictionary file and its sources

## Why this folder exists

The word list of the Croatian dictionary comes from **Inflectional lexicon hrLex 1.3 — Nikola Ljubešić (CLARIN.SI, http://hdl.handle.net/11356/1232)**. hrLex 1.3 is under CC BY-SA 4.0 (its author confirmed in writing, 2026-12-04, that this covers the whole list). The files made from it are under CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/legalcode).

The CC BY-SA licence asks that the files used and the files made from them be available, with their exact versions and the recipe. They are all here.

## Source files, unmodified — `source/`

| file | bytes | sha256 | downloaded from |
|---|---|---|---|
| `hrLex_v1.3.gz` (not copied here: over GitHub’s 25 MiB limit; freely available from its publisher, downloaded 2026-12-06) | 54477922 | `94fcccc237cccf2256f382ece8d4ccc523bf80fd73f5e32b858f43412f46f9df` | https://www.clarin.si/repository/xmlui/bitstream/handle/11356/1232/hrLex_v1.3.gz |
| `LICENSE-CC-BY-SA-4.0-legalcode.txt` | 20138 | `28a9529c7d0bb4dc51f4bf5c116a3d16ef247a052f7591466768ddf563fd1cf5` |  |

## Files made from them

| file | bytes | sha256 | what it is |
|---|---|---|---|
| `hr-alakok.txt` | 19945662 | `7a0dd073dae62ea53f43aee2b5b885e80541671e6a2d1729ceffa3e1553c6379` | every word form of hrLex 1.3 (the first column, without punctuation entries and forms with digits); lower-cased, NFC, unique |
| `hr-alakok.txt.meta.json` | 856 | `36a6fbda5d4e281c6ebf11a9a131134ec46951241c7950bc40d7a9eff58ede06` | build record of the file above (JSON) |
| `hr-l1.tsv` | 5947474 | `f8ea647e355f418abad7e2744f202473bfbfa4d67105853c8c3423a72dc2d7df` | the word forms that also occur in the ranking corpus, with their counts (word, tab, count) |
| `hr-l1.tsv.meta.json` | 1668 | `3387918d97c405fe4efae7522fb8d41bb7f4fd334ad688c1a7fc7398be6822b2` | build record of the file above (JSON) |
| `kisbetus-hr.txt` | 236 | `00ac644a579874985802125d2c467af08ac51e6b6a13af76d705005222a95d72` | words the dictionary keeps lower-case (interjections, from the source's INT tag); one per line |
| `kisbetus-hr.txt.meta.json` | 1189 | `b7f12389573d1387d4fc0848547c9050aa40bd27519a3fec2d3b1dc51599ac80` | build record of the file above (JSON) |
| `hr.typd` | 14041088 | `4b8b101a2cb3ec1a9b9af50d775554a5eb8d94c656fc2d92f8ce6d95241b572a` | the dictionary file exactly as it ships in the app (binary) |
| `hr.typd.meta.json` | 1247 | `e3f45ee086dd78b17e914faa71a14e24efb7d2ef4fd30fed3817efc5f99b47a3` | build record of the file above (JSON) |
| `ketnyelv-hr.tsv` | 137358 | `68b9a0d68bd10a692f81a7aac9084f799ab263372f163124bec97c6d057a40c6` | words of this language that the keyboard must (`ved`) or must not (`javit`) keep while two languages are on; one line per other language (language, tab, kind, tab, words) |

`hr.typd` is byte-identical to the file in the app (`TypEvent/TypEventExtension/Szotarak/hr.typd` in TypEvent, commit `589da0af`).

## Recipe

1. `python3 -I nyers/nyelvek/hr/eszkozok/hr_hrlex_kivonat.py nyers/nyelvek/hr/hrlex-1.3/hrLex_v1.3.gz nyers/nyelvek/hr/hr-alakok.txt nyers/nyelvek/hr/hr-hrlex-cimke.tsv`
2. `python3 tools/nyelvi_tabla.py --nyelv hr --tagsag nyers/nyelvek/hr/hr-alakok.txt --tagsag-alak sima --tagsag-fejlec 0 --rangsor nyers/nyelvek/hr/korpusz-hr-leipzig-szurt.tsv --ki nyers/hr-l1.tsv`
3. `python3 tools/nyelvi_kisbetus.py … (the list and its build record: kisbetus-hr.txt.meta.json)`
4. `python3 tools/typd_konverter.py … (the build record: hr.typd.meta.json)`
5. `python3 tools/ketnyelv_lista_kapu.py … (the words of ketnyelv-hr.tsv, selected from hr.typd)`

The tools named here belong to TypEvent and are not published; the commands and the build records are here so that every step and every file version can be checked.

## Changes

The files in `source/` are not modified. The files made from them are filtered (only forms that occur in the ranking corpus), given frequency counts, and compiled into TypEvent’s own binary format.

## Other data inside `hr.typd`

- Frequency ranking: Leipzig Corpora Collection, Universität Leipzig. Licence: CC BY 4.0. Only word counts, no text.
- Some words are marked so that the keyboard does not offer them on its own. That list itself is not published.

## Licence of this folder

The files in `source/` keep their own licences. The files TypEvent made from them are available under the same Creative Commons BY-SA licence as their source; the data from other sources inside them stays under the licences listed above.
