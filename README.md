# MSPC (MSP) Authors Atlas

**Open the atlas: https://atlas-science.github.io/MSPC_atlas/**

A map of the people of **MSPC (MSP), the Workshop on Memory Systems Performance and Correctness**: a workshop on computer memory: how to make it fast and how to be sure that programs use it rightly; until 2005 it was the Workshop on Memory System Performance (MSP).

- Every circle is a person who took part in MSPC (MSP).
- A line joins two people who wrote a paper together; a thicker line means more joint papers.

Click a circle to see what the person did at MSPC (MSP).
Type a name or a word of a title in the search box.

## Where it was held

MSPC (MSP) has its own organizers. It met with PLDI, and in 2006 and 2008 with ASPLOS, a conference where hardware, languages and operating systems meet.

| Host | Conference | Years in this atlas |
|---|---|---|
| PLDI | The ACM SIGPLAN Conference on Programming Language Design and Implementation | 2002, 2004, 2005, 2011, 2012, 2013, 2014 |
| ASPLOS | The ACM International Conference on Architectural Support for Programming Languages and Operating Systems | 2006, 2008 |

## Where the data come from

- The papers and the names of the chairs come from dblp (https://dblp.org/db/conf/ACMmsp/ and https://dblp.org/db/conf/pldi/). Each file in `data/programs/` names its source.
- The people are matched with [dblp](https://dblp.org/), which gives every author an id of their own. A name that
  fits no single person in dblp is written as printed.
- **Not complete yet**: the chairs of 2002 and 2013, and the talks without a paper.

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, page |
| `data/sources/items.tsv` | one row per paper or talk: year, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each year, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
