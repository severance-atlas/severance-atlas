# Severance Atlas

Severance Atlas is an open dataset of the times one country cut a tie with another. Each row says which country cut what with which country, on what date, for what stated reason, whether the cut is still in force, which official document proves it, and who checked it.

Ties are grouped by kind: diplomatic relations, movement of people and goods, energy and water, international organisations, companies and technology, trade and investment, military and security, legal and treaty ties, knowledge and culture, and aid. Sea links (cables, ship seizures, ports) will sit in a sibling dataset with the same format.

## Status

Nothing is published yet. The first release, v1.0, is planned for early April 2027. This repository holds only the licence files for now. The pipeline code arrives over the next few months.

## Rules the data follows

- Every published row cites at least one official document from one of the two countries, and shows how strong that proof is.
- Suspected cases are kept apart from proven ones and are never mixed into the same file.
- A person signs off each published row after automated checks pass.
- Each release reports its measured error rate and lists every correction.

## Licence

Data: CC0 1.0, full text in [the data licence file](LICENSE-DATA). Short quotes from sources stay under their own terms.
Code: AGPL-3.0, full text in [the code licence file](LICENSE). A paid commercial licence is also available for anyone who cannot meet the AGPL terms, described in [the commercial licence note](COMMERCIAL-LICENSE.md).

## Contributing

Contributors sign a short agreement so the code can be offered under both licences. Details in [the contributing guide](CONTRIBUTING.md).
