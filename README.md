# ISFPGA Authors Atlas

**Open the atlas: https://atlas-science.github.io/ISFPGA_atlas/**

A map of the people of **ISFPGA, the ACM/SIGDA International Symposium on Field-Programmable Gate Arrays** (its own
short name is just "FPGA"): the main yearly meeting on FPGAs. An FPGA is a chip whose circuit can be changed after it is
made: the same chip can be a video filter today and a network card tomorrow.

- Every circle is a person who took part in ISFPGA.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.
- People linked by a chain of co-authors (a co-author of a co-author, and so on) form a *group*.
  The colours show the largest groups.

Click a circle to see the person's ISFPGA papers and co-authors.
Type a name or a word of a title in the search box.

## What is inside

Every ISFPGA from 1995 to 2026. The exact numbers of the current build are in [`data/stats.json`](data/stats.json).

- **Papers** of the proceedings, full and short.
- **Posters**: works printed as one page or as an abstract, and works shown in a poster session. They are counted apart
  from the papers.
- **Programmes**: sessions and their chairs, keynotes, invited talks, tutorials, panels and the workshop day before
  the symposium, where a programme was found (see below).
- **Workshops** with organizers of their own are atlases of their own: see [WORKSHOPS.md](WORKSHOPS.md).

## Where the data come from

- [dblp](https://dblp.org/db/conf/fpga/), the computer science bibliography (dump of 2026-12-21, licence CC0).
  dblp gives every author an id of their own, so two people with the same name stay two circles.
- [Crossref](https://www.crossref.org/): every year was compared with it on 2026-12-22, and the five papers
  dblp lacks were added (`data/sources/extra-isfpga.tsv`). The session chairs of 2004, 2005, 2007 and 2013 are from there too.
- [isfpga.org](https://www.isfpga.org/), the site of the symposium: the programmes of 2001-2010 and 2014-2026.
- The [compendium of the design automation conferences](https://cecs.uci.edu/~papers/compendium94-03/) of the University
  of California, Irvine: the programmes of 1995-2000.

## What is missing

- The first two meetings, the workshops of 1992 and 1994 in Berkeley: no list of papers was found.
- The programmes of 2011, 2012 and 2013: only the workshop day, the panels and (2013) the session chairs are known.
- The session chairs of 2009, and the poster sessions of 1998-2000 and 2003-2005 (the posters themselves are here).
- A few names of panelists and tutors fit no single person in dblp and are written as printed.

Do you know something that is missing or wrong? Press "Suggestions & corrections" on the page, or open an
[issue](https://github.com/ATLAS-science/ISFPGA_atlas/issues).

## Files

| File | What it is |
|---|---|
| `docs/` | the web page |
| `data/programs/isfpga<year>.txt` | the papers and the programme of one symposium, one line each ([format](data/programs/README.md)) |
| `data/workshops.yaml` | the list of the meetings: number, dates, place |
| `data/sources/extra-isfpga.tsv` | the papers dblp lacks |
| `data/sources/kinds.tsv` | which records are posters, keynotes, invited talks, tutorials or panels |
| `data/programme/`, `tools/add_programme.py` | the programmes, and the tool that adds them to the programme files |
| `tools/import_dblp.py` | writes the programme files |
| `<workshop>/data/`, `docs/<workshop>/` | the data and the page of one workshop |
| `tools/import_items.py`, `tools/build_workshops.sh` | write and build the workshops |
| `tools/build_atlas.py`, `tools/check_atlas.py` | build and check the atlas (the same in all [conference atlases](CONFERENCE-ATLAS.md)) |

To rebuild: `pip install -r requirements.txt`, then `python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
