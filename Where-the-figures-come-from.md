Every number in this wiki was measured from the data published in this repository, not
copied from prose. Most were measured on **22 September 2026**; [About the edition](About-the-edition),
[What the data claims](What-the-data-claims) and
[What the data can and cannot support](What-the-data-can-and-cannot-support) were
measured on **5 October 2026**, and say so.

| Figure | Measured from |
|---|---|
| Ladings, cargos, dates, volumes, customs types | `docs/data/ladings/*.json.gz` (46 files) |
| Commodity annotations, exact/fuzzy split, coverage | the same files |
| Name annotations and their resolution rate | the same files |
| Glossary concepts and spelling forms | `docs/data/glossary_data.json` |
| Person groups, mentions, single-mention share | `docs/data/name_index.json.gz` (22 Sep); `docs/data/persons.json.gz` (5 Oct) |
| Cargo records and commodity rows | `docs/data/records/*.json.gz` |
| Figures on [What the data can and cannot support](What-the-data-can-and-cannot-support) (measured 5 October 2026) | the ladings and cargo-record files above |
| Persistent identifier behaviour | live requests to `https://w3id.org/mlca/` |

Figures published elsewhere in the project's own materials disagree with some of these,
because they were written at different times and were not all revised together. Where
this wiki and another project document differ, **this wiki states the date of
measurement and the file measured** — which is the thing to check, rather than which
document looks more official.

---

*This wiki was written by the project team while the edition, the glossary and the name
index were still being curated; the figures on it were measured on 22 September and 5 October 2026 and
will have drifted as that work continued. Project funding ends in March 2027, and the
wiki and the repository are expected to stand as they are from that point rather than to
be maintained. Cite a specific version ([How to cite](How-to-cite)) rather than "the
current data".*
