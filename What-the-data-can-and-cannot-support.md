This page is for anyone who wants to **write from the data**: to make a claim, draw a
chart or publish a figure. It sets out what kinds of question the London customs accounts
can answer well, where they need handling with care, and a few things they cannot tell
us at all.

None of this is a reason not to use the data. Most of it is a reason to **say how you
used it**, so that a reader can judge your figures for themselves.

It complements [What the data claims](What-the-data-claims), which goes field by field
through what the data asserts about places, people, goods and money. This page takes the
historian's angle instead: *if I want to ask this question, can the data bear it?*

> **This page is meant to grow.** It began as a short note circulated to the team on
> 3 October 2026. Anyone on the project can amend or extend it, and questions raised at
> workshops are especially welcome here.

---

## 1. What you are working with

The data has two parts, and it helps to keep them apart in your mind and in your
citations.

**The text of the accounts.** Everything starts from Stuart Jenks's transcriptions of
the surviving London particular customs accounts, 1380–1560 (46 account-book files; see
[About the edition](About-the-edition)). The words are his. What the project has done is
divide that text into **ladings** (a ship's entry in the account) and **cargos** (one
merchant's goods within it): 33,742 ladings and 215,810 cargos at the time of writing.

**The project's categorisation and linkages.** On top of the text the project has added
its own readings, made largely by computer and then checked and corrected by the team:

- which **commodity** each phrase refers to, linked to a glossary of 2,453 concepts;
- the **quantities**, **measures** and **values** written next to each item;
- the **merchants** and **shipmasters** named, with an automatic grouping of mentions into
  possible persons, and their recorded **status** (denizen, alien, Hanse);
- **ships**, and **places** with identifiers that put them on a map.

The text is fixed. The readings are not: they improve as curation continues, and a figure
you calculate today may come out slightly differently next month. That is why it matters
to say **when** you took your data, and **which entries** a claim rests on (see §5).

---

## 2. What the data supports well

- **When goods appear and disappear.** The presence, absence and timing of a commodity in
  London's recorded trade: when it is first recorded, when it becomes common, when it
  fades. This is among the most robust uses of the data.
- **What made up the trade in a given account and decade.** What share of an account's
  items, or of its declared value, a group of goods accounts for — for example, how
  much of the alien import trade in the 1480s was cloth, compared with spices.
- **The relative value of goods within one account.** The customs officials' valuations
  rank goods sensibly against each other, even though they are not market prices (§3d).
- **Merchants, shipmasters and ships.** Careers, partnerships, which ships and masters a
  merchant used, where ships came from — with the cautions about identifying individuals
  in §3g.
- **Finding and citing particular entries.** Every lading and cargo has a permanent web
  address, and every lading links to its page in Jenks's printed edition, so a reader can
  always go back to the text you relied on.

---

## 3. What needs care

Each point below says what the issue is, why it arises, and what to do about it.

### a. Totals and trends over time

**The issue.** It is tempting to count ladings, cargos or goods per decade and read the
result as a rise or fall in trade. These accounts cannot support that.

**Why.** The data covers only the port of London, and only those particular accounts that
happen to survive and were transcribed. Survival is very uneven. For petty-custom exports,
for instance, only 14 ladings survive from the whole of the 1450s and one from the 1520s;
in the 1550s no petty-custom lading is marked as an export at all (807 have no recorded
direction). At the other extreme, two registers of 1544–48 (files IV-19 and IV-21) supply
over 8,000 petty-custom export ladings — more than all the other decades put together.
A chart of counts over time is mostly a chart of which documents survive.

**What to do.** Compare **shares within a decade** (what proportion of the goods were
cloth, say) rather than raw counts across decades. Leave out decades with very little
evidence, and say that you have. For London's total or annual trade, use the crown's
enrolled accounts as published by Carus-Wilson and Coleman; the site's Chart view lets you
set a filtered selection against those totals to see how small a share it is.

### b. Mixing different kinds of account

**The issue.** The corpus contains several different customs, which taxed different
merchants and different goods. Adding them together can double-count.

**Why.** Petty custom was paid by alien merchants on their goods; tunnage and poundage was
paid by all merchants, on wine by the tun and on most other goods by value; the wool custom
was paid on wool by the sack. The same shipment can therefore be recorded in two accounts.
For example, Lopi de Ogarte's 1,630 bags of alum, valued at £1,630, appear in the petty
custom account ([4-11-A-0093](https://w3id.org/mlca/4-11-A-0093)) and again in the
tunnage and poundage account ([4-11-B-0021](https://w3id.org/mlca/4-11-B-0021)) in
December 1513.

**What to do.** Analyse each type of account separately. If you need to combine them,
first identify and remove shipments recorded twice, and explain how you did it.

### c. Counting entries versus weighing by value

**The issue.** "How important was this commodity?" can be answered by counting how often it
appears, or by adding up what it was worth, and the two can give opposite answers.

**Why.** A cheap good shipped often will outnumber an expensive one shipped rarely. Rank
the goods in an account by number of entries and then by value, and the order can reverse.

**What to do.** Where values exist, prefer shares weighted by value. If the two measures
tell different stories, report both — the difference is often interesting in itself.

### d. Declared values

**The issue.** The values in the accounts look like prices, but they are not.

**Why.** They are the officials' valuations for tax purposes, often conventional (round
sums, standard rates per piece) rather than what the goods would have fetched. Often a
single value covers several different goods in one cargo: around 46% of all declared value
is of this kind, and it cannot be split between the goods without an assumption. Some
goods are hardly valued at all: the wool custom was charged by quantity, and none of its
32,651 cargos carries a value; wine paid tunnage by the tun rather than by its worth.

**What to do.** Use values for **ranking** goods and for **shares** within an account, not
as a price series. If your figures divide a shared value between several goods, say how
(equally, in proportion to quantity, or some other way).

### e. Quantities and measures

**The issue.** Quantities are recorded in the measures the clerks used — sacks, cloths,
pipes, lasts, bales, pounds and many more — and have not been converted to common units.

**Why.** Many of these measures varied by commodity, place and period, and converting them
reliably is a research task in its own right. The project's companion catalogue of units
(HECTOR) is still an early, unfinished version and should not be cited.

**What to do.** Compare quantities only where they are in the **same measure**. If you
convert, do it yourself, and state the conversion you used and its source.

### f. Which commodity is meant

**The issue.** The identification of each phrase as a particular commodity was made by
computer and then curated. Most are right; some are not.

**Why.** Medieval spelling is variable, and one spelling can stand for two different words,
so the computer may pick the wrong one. Occasionally a surname is read as a commodity.
Curation corrects these as they are found, so readings shift a little between versions.

**What to do.** If a claim rests on **a few entries**, read those cargos in full and check
the reading yourself. If it rests on thousands, small errors matter less, but expect your
figures to move slightly as curation continues. See also *Commodity identifications are
curatorial* on [What the data claims](What-the-data-claims#commodity-identifications-are-curatorial-and-still-moving).

### g. People

**The issue.** The site gathers mentions of a name into a "person", but no historian has
decided that these mentions are one individual.

**Why.** Mentions are grouped automatically, by identical name within a span of years. No
one has reviewed the groups: one group may hold two different men who shared a name, and
one man spelt two ways will appear as two people. A merchant's status (denizen, alien,
Hanse) records how that particular account classed him, so it depends partly on which
accounts survive.

**What to do.** Treat a person on the site as a **candidate**, not an identification;
check the individual entries before building an argument on one career. Do not read a
change in the mix of statuses over time as a change in who was trading, without first
checking which accounts survive for those years. More detail: *A shared person identifier
is a hypothesis* on [What the data claims](What-the-data-claims#a-shared-person-identifier-is-a-hypothesis-not-a-finding).

### h. Occupations

**The issue.** The accounts very rarely say what a merchant's trade was.

**Why.** Fewer than 700 merchants in the whole corpus are given a trade or occupation, and
more than nine in ten of those are in a single register of 1546–47 (file IV-20), which
names 395 mercers and 109 grocers.

**What to do.** These accounts alone cannot give a picture of occupations over time; see §4.

### i. Places

**The issue.** Places named in the accounts have been identified and mapped, but not every
identification is certain.

**Why.** Place-names were spelt variously and some are ambiguous. Doubtful identifications
are flagged as such. Note also that a place named in a commodity's description ("Holland
cloth") is part of the name of the goods, not evidence of where they came from — see
[What the data claims](What-the-data-claims#a-place-named-with-goods-is-not-evidence-of-where-they-came-from).

**What to do.** Before building an argument on a single place, check how it was identified
and whether it is flagged as doubtful.

---

## 4. Occupational structure

The customs accounts do not record the occupational structure of London or of England,
and the few stated occupations (§3h) are far too few to measure it. The goods that passed
through the port can at most **hint** at the trades behind them — a rise in imported dyes
may suggest something about cloth-finishing — but any such inference should be presented
as a suggestion, never as a measurement of who was employed in what.

## 5. Linking to other sources: the example of CP40

The public **Mackman–Stevens index** of the plea rolls of the Court of Common Pleas (CP40,
1399–1500, on British History Online) is free to use with citation, and is an obvious
partner for the customs data. Two things to bear in mind:

- CP40 records **people who went to law**, not a cross-section of the population. Traders
  and townspeople are over-represented compared with those who worked the land, so it shows
  *where* trades were found better than *in what proportion*.
- The index is thin outside the larger towns.

**Linking individuals between sources** — saying that a merchant in the customs accounts is
the same man as a litigant in CP40, or anyone in any other record — needs particular care.
There is no shared identifier, spellings vary, common names abound, and the customs
"persons" are themselves automatic groupings (§3g). **A matching name is not an
identification.** Any linkage should say how matches were made, and should be checked by
hand against a sample before its results are relied on.

## 6. Licence, attribution and images

- **Licence.** Stuart Jenks has granted a **CC BY 4.0** licence on his transcriptions, as
  reproduced in the project's datasets, and on all data derived from them. Anyone may reuse
  them, including commercially, provided they give attribution.
- **Attribution**, in the words he asked for: *"Derived from Stuart Jenks's transcriptions
  of the London customs accounts and the Tudor books of rates. Licensed CC BY 4.0."* Cite
  the project alongside it — see [How to cite](How-to-cite).
- **Not covered.** The printed and online editions *as publications*, and anything the
  publisher holds in them (typesetting, page images, introductions). The site links to the
  page images on the Hansischer Geschichtsverein's website rather than copying them, and
  anyone reusing the data should do the same.
- **Outside identifiers** keep their own terms: Getty AAT (ODC-By), Wikidata (CC0).
- **HECTOR** (the companion catalogue of commodities, units and rates) is an early public
  version, there for discussion rather than citation; its web addresses may change until
  its first formal release.

The full position, component by component, is on [Licence and reuse](Licence-and-reuse).

---

## 7. Before you publish a figure: a checklist

Each question below refers back to the section that explains it.

1. **Is it from one kind of account?** If you combined petty custom, tunnage and poundage,
   or the wool custom, have you removed shipments recorded in more than one? (§3b)
2. **Are you comparing like with like over time?** Shares within a decade are safer than
   counts across decades. Have you left out decades with very little surviving evidence,
   and said that you did? (§3a)
3. **Counts or values?** Say which you used. If values, and some values covered several
   goods at once, explain how you divided them. If counts and values disagree, consider
   reporting both. (§3c, §3d)
4. **Measures.** Are all the quantities you compare in the same measure, or have you stated
   your conversions? (§3e)
5. **Have you read the entries?** If your claim rests on a handful of cargos, have you read
   their full text and confirmed the commodity reading? (§3f)
6. **People.** Have you treated the site's "persons" as candidates rather than established
   individuals, and checked any individual career you discuss? (§3g)
7. **Can a reader check it?** Give the date you took the data, and the web address of any
   lading or cargo a specific claim depends on (for example
   `https://w3id.org/mlca/4-11-A-0093`). See [How to cite](How-to-cite).
8. **Linking to other records?** If you matched people to another source such as CP40, have
   you described the matching method and checked it by hand against a sample? (§5)
9. **Attribution.** Have you credited Stuart Jenks's transcriptions under CC BY 4.0, using
   the wording in §6? (§6)

---

<sub>Figures on this page were measured on 5 October 2026 from the files listed on
[Where the figures come from](Where-the-figures-come-from); they are a little newer than
those elsewhere in this wiki, which were measured on 22 September.</sub>
