# Fishing license prices in every US state, 2027

[![On GitHub's Eye View](https://img.shields.io/badge/on-GitHub's_Eye_View-39d0ff)](https://johnnythetank.github.io/githubs-eye-view/#layers=us-fishing-licence-prices)

How much an adult fishing license costs in all 50 states: resident and nonresident, freshwater and saltwater, plus
the short-term license a visitor would buy for a trip, required stamps, and a link to each state's licensing page.

I keep this table on my site at **[catchandcook.org/fishing-license-prices](https://catchandcook.org/fishing-license-prices/)**,
where you can pick a state and see the answer. This repo is the same data as plain files, free to reuse.

- [`data/fishing-license-prices-2027.csv`](data/fishing-license-prices-2027.csv)
- [`data/fishing-license-prices-2027.json`](data/fishing-license-prices-2027.json)

Prices were last checked on **December 9, 2026**. They are 2027 prices where the state had published them
(California, Iowa, Nebraska); everywhere else they are the current fees, which carry into 2027 unless the state
announces a change. Increases were pending in Arizona, Tennessee, Michigan and Colorado at that date. Fees change,
so check with the state before you buy.

## How it was checked

Every state was checked against, in this order: the state agency's own fee page, the state's fee law or rule where
fees are written down (Kansas, New Mexico, North Carolina, Ohio, Rhode Island, Maine), and the state's published
regulation guide on eRegulations. Third-party guides were only used to confirm. I did the checking with Claude Code;
33 of the 50 rows changed from the May 2026 version.

A price here is the adult annual license a buyer must have, including stamps or validations the state requires with
it, as each row's notes say. Optional stamps (trout, salmon, Great Lakes and so on) are in the notes.

## Columns

| Column | Meaning |
| --- | --- |
| `state` | US state name. |
| `resident_freshwater` | Annual resident freshwater price. |
| `nonresident_freshwater` | Annual nonresident freshwater price. |
| `resident_saltwater` | Annual resident saltwater price. |
| `nonresident_saltwater` | Annual nonresident saltwater price. |
| `short_term_nonresident` | Price of the cheapest short-term nonresident option shown. |
| `short_term_label` | Duration and any license type shown for the short-term option. |
| `coastal` | Boolean flag for coastal access. |
| `combo_license` | Boolean flag indicating that one license covers both freshwater and saltwater. |
| `free_saltwater` | Boolean flag for free saltwater fishing, which may require registration. |
| `notes` | State-specific details from the source table. |
| `official_url` | Official state licensing page. |
| `last_checked` | Date the prices were last checked, YYYY-MM-DD. |

An empty price cell in CSV or `null` in JSON means no separate license or not
applicable. A price of `0` means free or included in another license
(for example, saltwater in a combined license).

## Older years

`data/fishing-license-prices-2026.*` is the table as it stood in May 2026. Several of its rows were wrong or out of
date; use the 2027 files.

## License and credit

[CC BY 4.0](LICENSE). Use it for anything; just credit **Michael A. Perry, catchandcook.org** and link back to
[the table](https://catchandcook.org/fishing-license-prices/). If you spot a price that's changed, open an issue with
the state's source link.
