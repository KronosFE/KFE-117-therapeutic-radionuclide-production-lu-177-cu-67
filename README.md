# KFE-117: Therapeutic-Radionuclide Production (Lu-177 and Cu-67 Precursors) in a Fusion-Neutron Field

- **Paper:** [10.5281/zenodo.24613588](https://doi.org/10.5281/zenodo.24613588)
- **Author:** P. I. Ford, Kronos Fusion Energy ([ORCID 0000-0003-0395-1752](https://orcid.org/0000-0003-0395-1752))
- **Published:** 3 December 2026
- **Collection:** Kronos Fusion Energy, Dec 2026 Edition ([10.5281/zenodo.24852053](https://doi.org/10.5281/zenodo.24852053))
- **Code:** [kronos-ml](https://github.com/KronosFE/kronos-ml), the KODEX code family
- **Licenses:** code Apache-2.0; data, figures and text CC-BY-4.0

## Abstract

> Lutetium-177 and copper-67 are among the most important therapeutic radionuclides in nuclear medicine: each pairs a short-range therapeutic beta with an imaging gamma, so the same chemistry both treats and images, the defining feature of a theranostic. This original record sets out, on established public nuclear data, how a compact fusion breeder can supply the precursors to both. Hyperion is a spherical tokamak whose mission is tritium breeding, which is to say it is first a bright 14.1 MeV neutron source: at the public canon design point it runs a fusion power of 85.04 MW at a gain of 3.076, and about 0.800 of that power (67.79 MW) leaves as DT neutrons, an order of 3e19 per second that follows directly from the public fusion power. Copper-67 follows the fast route 67Zn(n,p)67Cu, a threshold reaction whose cross section is about 50 mb at 14 MeV but only about 0.8 mb averaged over a reactor fission spectrum, so the DT neutron drives it directly and yields no-carrier-added copper-67, half-life 61.83 h, imaging gamma 184.6 keV. Lutetium-177, half-life 6.647 d, imaging gamma 208.4 keV, follows a thermal capture route instead: the direct 176Lu(n,gamma)177Lu, with a very large cross section of about 2090 b but a carrier-added product and a long-lived 177mLu impurity of 160.4 d, or the indirect 176Yb(n,gamma)177Yb that beta-decays via 177Yb, half-life 1.9 h, to no-carrier-added 177Lu. Both thermal routes draw on the moderated, multiplied neutron field a breeding blanket develops by design, so a target station sees a fast flux near the first wall for the (n,p) route and a thermal flux deeper in for the (n,gamma) routes. A conceptual order-of-magnitude copper-67 saturation activity from A = N sigma phi is of order 10 to 100 Ci per 100 g of enriched 67Zn at a fast flux of order 1e13 to 1e14, clearly labelled as an estimate and not a measured yield or plant capacity. The honest limits are stated plainly: the direct lutetium-177 route is carrier-added with a 177mLu impurity, the no-carrier-added ytterbium route needs very high thermal flux and a difficult lutetium-from-ytterbium separation, and the targetry is conceptual. All nuclear data are cited to ENDF/B-VIII.0, the IRDFF-II dosimetry library, the IAEA libraries, and the NNDC and DDEP decay data. The breeder (Hyperion) has a fuel mission and makes no net-electricity claim; therapeutic-isotope production is a co-product of its neutron economy. Public baseline only: no financial, supply-chain, or intellectual-property content.

## What is in this repository

| Path | Contents |
|---|---|
| [`therapeutic-radionuclide-production-lu-177-and-cu-67-precursors.pdf`](therapeutic-radionuclide-production-lu-177-and-cu-67-precursors.pdf) | The paper, print-clean PDF |
| [`therapeutic-radionuclide-production-lu-177-and-cu-67-precursors.html`](therapeutic-radionuclide-production-lu-177-and-cu-67-precursors.html) | The paper as a self-contained web page ([read it online](https://kronosfe.github.io/Publications/KFE-117%20%E2%80%94%20therapeutic-radionuclide-production-lu-177-cu-67/therapeutic-radionuclide-production-lu-177-and-cu-67-precursors.html)) |
| [`KFE-117_package/`](KFE-117_package) | The data and code package: `data/`, `inputs/`, `scripts/`, `figures/`, a README, reproduction notes, provenance, data dictionary and SHA-256 checksums |
| `KFE-117_share.png` | Share image |
| `CITATION.cff` | Citation metadata (GitHub: Cite this repository) |
| `LICENSE` | Apache License 2.0 for the code; data, figures and text are CC-BY-4.0 ([`KFE-117_LICENSE-DATA`](KFE-117_package/KFE-117_LICENSE-DATA)) |

## Reproduce

```bash
cd KFE-117_package
sh KFE-117_verify.sh       # check every file against its SHA-256 checksum
sh KFE-117_reproduce.sh    # regenerate the figures from data/ and re-run the public-canon check
```

Environment, dependencies and expected outputs: [`KFE-117_REPRODUCE.md`](KFE-117_package/KFE-117_REPRODUCE.md).
Provenance and validation: [`KFE-117_PROVENANCE.md`](KFE-117_package/KFE-117_PROVENANCE.md).
Field definitions: [`KFE-117_DATA_DICTIONARY.md`](KFE-117_package/KFE-117_DATA_DICTIONARY.md).

## Cite

Ford, P. I. (2026). *Therapeutic-Radionuclide Production (Lu-177 and Cu-67 Precursors) in a Fusion-Neutron Field*. Kronos Fusion Energy, Dec 2026 Edition. https://doi.org/10.5281/zenodo.24613588

## More from the edition

The other papers are in [KronosFE/Publications](https://github.com/KronosFE/Publications) and at
[kronosfusionenergy.com/publications](https://www.kronosfusionenergy.com/publications).
Kronos Fusion Energy is a family-owned American company; public enquiries go through
[kronosfusionenergy.com/contact](https://www.kronosfusionenergy.com/contact).
