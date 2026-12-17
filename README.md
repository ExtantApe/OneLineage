# OneLineage

<picture><source media="(prefers-color-scheme: dark)" srcset="brand/oneorigin/marks/onelineage-dark.svg"><img src="brand/oneorigin/marks/onelineage-light.svg" alt="" width="96" height="96"></picture>

The tree-of-life tool in the OneOrigin suite. Not built yet.

> **Status: not built yet** (confirmed 2026-12-17). This repo holds the name, the license, the suite's brand files, a few audit notes and a decision log. There's no code and no plan yet, so nothing has been tested. The plan and its decisions get written here first, before any code.

## Where it fits

OneLineage is one of four independent tools in the [OneOrigin suite](https://github.com/ExtantApe/OnePhylogeny/blob/main/docs/oneorigin/README.md), from EXTANT APE. The suite runs from the widest view to the closest: [OneTaxonomy](https://github.com/ExtantApe/OneTaxonomy), OneLineage, [OnePhylogeny](https://github.com/ExtantApe/OnePhylogeny) and [OnePedigree](https://github.com/ExtantApe/OnePedigree). OneLineage sits between OneTaxonomy, which shows what sources claim about how life is classified, and OnePhylogeny, which tests DNA against reference panels.

Like the others, it will work on its own, with no account and no subscription, and keep your work in plain files you can read without it.

## Install

There's nothing to install yet. The repo has no code.

## Use it

There's nothing to use yet. Today the repo holds the license and notice, the suite's brand files in `brand/`, notes and decisions in `docs/`, and a leak-check script in `scripts/`.

## Test it

There's nothing to test yet, because there's no code. The only checks are a leak check, `bash scripts/leak-check.sh`, and a check that the brand copy is unchanged. CI runs both. A pass is the leak check exiting 0.

## Contributing

Work on a branch and open a pull request. CI must pass before it can merge. The project that owns this repo reviews and merges every pull request. Code from outside contributors comes by pull request too. Update this README in the same pull request when a change makes it wrong. Studio standards are at [github.com/ExtantApe/standards](https://github.com/ExtantApe/standards).

## License

AGPL 3.0 only (AGPL-3.0-only). Copyright (C) 2026 EXTANT APE. See [LICENSE](LICENSE) and [NOTICE](NOTICE). This is an open source license.

### What this means for you

A plain summary, not the license itself. The LICENSE file is what counts.

- **Researchers, keepers, students and hobbyists:** use it for anything, free. Changes you keep to yourself stay yours.
- **If you share or sell a copy, changed or not:** give everyone who gets it the full source code under AGPL 3.0, and keep the copyright and license notices.
- **If you run a changed copy that people use over a network,** such as a website, a Payload site or an app that talks to your server: offer those people the source of your changed version under AGPL 3.0. Running it unchanged needs nothing extra.
- **If you build it into a larger program and share or host that:** the larger program generally has to be AGPL 3.0 too.
- **Businesses:** you can use it on these terms, commercial use included. To keep your changes private, ask EXTANT APE about a separate license.
- **Earlier releases:** nothing was released under the old license, so nothing stays behind.
