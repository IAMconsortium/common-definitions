# CO<sub>2</sub> emissions and carbon removal

This guide shows how the variables for CO<sub>2</sub> emissions and carbon removal in this folder relate to each other, with the terms for agriculture, forestry and other land use (AFOLU) in more detail. Their definitions are in the YAML files. In the figure, AFOLU terms are $\color{#4c8c3f}{\textsf{green}}$ and all other terms $\color{#9370DB}{\textsf{purple}}$. The signs show how each term enters net emissions.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 600}}}%%
flowchart LR
  G["+&nbsp;Gross Emissions|CO2"] --> E["Emissions|CO2 (net)"]
  C["− Carbon Removal"] --> E
  N["+&nbsp;Net Carbon Cycling"] --> E
  GA["+&nbsp;Gross Emissions|CO2|AFOLU<br/>e.g. permanent deforestation"] --> G
  GE["+&nbsp;Gross Emissions|CO2|Energy and Industrial Processes, ..."] --> G
  CL["− Carbon Removal|Land Use<br/>e.g. re/afforestation"] --> C
  CT["− Carbon Removal|Long-Lived Materials|Timber<br/>sawnwood, wood-based panels"] --> C
  CO["− Carbon Removal|Geological Storage, ...<br/>e.g. BECCS, DACCS"] --> C
  NA["+&nbsp;Net Carbon Cycling|AFOLU<br/>e.g. wood harvest and regrowth"] --> N
  NO["+&nbsp;Net Carbon Cycling|Other"] --> N
  classDef afolu fill:#e3f1df,stroke:#4c8c3f
  class GA,CL,CT,NA afolu
```

```
Emissions|CO2       = Gross Emissions|CO2       - Carbon Removal          + Net Carbon Cycling
Emissions|CO2|AFOLU = Gross Emissions|CO2|AFOLU - Carbon Removal|Land Use
                      - Carbon Removal|Long-Lived Materials|Timber          + Net Carbon Cycling|AFOLU
```

`Carbon Removal` is reported as a positive number and subtracted. `Net Carbon Cycling` has the sign of `Emissions|CO2` and can be positive or negative. It holds CO<sub>2</sub> fluxes that are neither gross emissions nor carbon removal, e.g., wood harvest followed by regrowth, growth of timber plantations (including their first rotation) and decay of wood products, reported as one net value so that they do not inflate gross emissions and carbon removal. Its wood harvest part can optionally be split into emissions and removals. The carbon in newly produced sawnwood and wood-based panels counts as `Carbon Removal|Long-Lived Materials|Timber` and, with the same amount, as an emission in `Net Carbon Cycling|AFOLU`.

`Emissions|CO2|AFOLU` follows the model definition of AFOLU. For values aligned with national greenhouse gas inventories, see `Emissions|CO2|AFOLU [NGHGI]`.

## Main changes in common-definitions v1.0.0 compared with the definitions used for the ScenarioMIP v0.1 data release

- `Gross Removals|CO2`, `Gross Removals|CO2|AFOLU` and its sub-variables `Intentional` and `Unintentional` were removed. The identity `Emissions|CO2 = Gross Emissions|CO2 + Gross Removals|CO2` is replaced by the one above, with `Carbon Removal` and the new `Net Carbon Cycling` ([#473](https://github.com/IAMconsortium/common-definitions/pull/473), [#479](https://github.com/IAMconsortium/common-definitions/pull/479)).
- `Gross Emissions|CO2|AFOLU` and `Carbon Removal|Long-Lived Materials|Timber` were redefined under the same names, which also changes `Gross Emissions|CO2` and `Carbon Removal|Long-Lived Materials` ([#479](https://github.com/IAMconsortium/common-definitions/pull/479)). Emissions from wood harvest and from the decay of wood products are now in `Net Carbon Cycling|AFOLU`. `Timber` now covers sawnwood and wood-based panels, counted in the year of production.
- `Carbon Removal|Land Use|Re/Afforestation` (and with it `Carbon Removal|Land Use` and `Carbon Removal`) was also redefined under the same name: it now includes natural regrowth of forest on permanently abandoned agricultural land, with the new sub-variable `Natural Regrowth` ([#479](https://github.com/IAMconsortium/common-definitions/pull/479)). The definitions used for ScenarioMIP v0.1 counted regrowth after land abandonment as an unintentional removal outside `Carbon Removal`. Biochar should be reported separately in `Carbon Removal|Biochar`, if possible ([#473](https://github.com/IAMconsortium/common-definitions/pull/473)).
