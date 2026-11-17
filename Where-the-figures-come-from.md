Every number in this wiki was measured from the data published in this repository, not
copied from prose. All were re-measured together on **17 November 2026**. The one
exception is the persistent-identifier check on [Getting the data](Getting-the-data),
which was made live on 22 September 2026.

| Figure | Measured from |
|---|---|
| Ladings, cargos, dates, volumes, customs types | `docs/data/ladings/*.json.gz` (47 files) |
| Commodity annotations, exact/fuzzy split, coverage | the same files |
| Name annotations and their resolution rate | the same files |
| Glossary concepts and spelling forms | `docs/data/glossary_data.json` |
| Person groups, mentions, single-mention share | `docs/data/persons.json.gz` |
| Cargo records and commodity rows | `docs/data/records/*.json.gz` |
| Account types, directions, values and statuses on [What the data can and cannot support](What-the-data-can-and-cannot-support) | the ladings and cargo-record files above |
| Persistent identifier behaviour | live requests to `https://w3id.org/mlca/` |

Figures published elsewhere in the project's own materials disagree with some of these,
because they were written at different times and were not all revised together. Where
this wiki and another project document differ, **this wiki states the date of
measurement and the file measured** — which is the thing to check, rather than which
document looks more official.

---

*This wiki was written by the project team while the edition, the glossary and the name
index were still being curated; the figures on it were measured on 17 November 2026 and
will have drifted as that work continued. Project funding ends in March 2027, and the
wiki and the repository are expected to stand as they are from that point rather than to
be maintained. Cite a specific version ([How to cite](How-to-cite)) rather than "the
current data".*
