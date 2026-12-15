# Chitosan Bilayer Formulation Calculator — Formulation basis and calculation methods

## Scope and methodological background

This calculator supports the preparation of a chitosan–chitosan bilayer system from a common chitosan–glycerine base mixture. Individual layer batches can receive different citric acid loadings. The calculator estimates ingredient requirements, incorporates measured mass changes during preparation, and calculates the citric acid required for each layer batch.

The chitosan solvent preparation draws on the acidification condition of the chitosan/carboxymethyl cellulose (CS/CMC) bilayer system described by Kumar et al. (2022), as communicated in the project protocol. The present chitosan–chitosan system, configurable formulation parameters and common-batch calculation workflow are distinct from the CS/CMC system described in that reference. The citation identifies a methodological reference for solvent preparation; it does not attribute the present system or calculator to that publication, nor establish priority for the acidification method.

The choice of acetic acid source is intended to support accessible fabrication, including the use of locally available white vinegar or vinegar essence instead of laboratory-grade acetic acid. These sources are matched by nominal acetic acid mass, not by demonstrated equivalence of film performance.

## 1. Formulation parameters

All percentages are mass-based unless explicitly stated otherwise.

| Parameter | Default | Calculation basis | Origin |
| --- | ---: | --- | --- |
| Acetic acid | approx. 1.05% w/w | Initial acidified solvent mass | Weight-based adaptation of the approximately 1.00% v/v condition specified in the project protocol |
| Chitosan | 1.50% | Initial acidified solvent mass | Current experimental formulation; adjustable |
| Glycerine | 25.00% | Initial chitosan mass | Current experimental formulation; adjustable |
| Citric acid — first layer | 20.00% | Chitosan mass in the first layer batch | Current experimental formulation; adjustable |
| Citric acid — second layer | 5.00% | Chitosan mass in the second layer batch | Current experimental formulation; adjustable |

These defaults describe the current project formulation, not universal optimum concentrations or a validated range of working conditions.

## 2. Acidified solvent

The nominal solvent acidification target is 1.049 g of pure acetic acid per 100 g of acidified solvent (displayed as approximately 1.05% w/w). This is an approximate conversion from 1.00% v/v, using a glacial acetic acid density of approximately 1.049 g/mL and an assumed dilute final solution density of approximately 1.00 g/mL. The exact conversion depends on temperature, purity and final solution density.

Let `S` be the desired acidified solvent mass (g), and `X` the acetic acid content of the selected stock solution expressed as a numerical mass percentage (e.g., 24.9 for 24.9% w/w).

```text
Acid stock mass (g) = S × 1.049 / X
Distilled water mass (g) = S − acid stock mass
```

For 100 g of solvent, the stock mass is `104.9 / X`. This equation applies to white vinegar, vinegar essence and glacial acetic acid when their acid content is known in % w/w. If a vinegar label specifies acidity as grams of acetic acid per 100 mL of stock, divide that numerical value by the stock density in g/mL to obtain % w/w. If a label instead specifies % v/v, conversion also requires the density of pure acetic acid. Verify the label convention rather than assuming it is w/w.

For a molar acetic acid stock:

```text
X (% w/w) = M × 60.052 / (10 × ρ)
```

Here `M` is molarity in mol/L, 60.052 g/mol is the molar mass of acetic acid, and `ρ` is stock solution density in g/mL. The calculator uses 1.00 M and an adjustable default density of 1.00 g/mL. Use the actual stock specification where available. Equivalent nominal acid content does not guarantee identical pH across stocks or formulations.

## 3. Combined base mixture

Let `P_CS` and `P_G` be the selected chitosan and glycerine percentages, respectively.

```text
Initial chitosan mass, C = S × P_CS / 100
Initial glycerine mass, G = C × P_G / 100
Initial base mixture mass, I = S + C + G
```

Citric acid is not included in the initial combined mixture. Prepare and homogenize the base mixture before allocating it to individual layer batches.

## 4. Measurement after preparation

Record the empty original beaker mass `T` and the mass `W` of that same beaker containing the finished base mixture, before adding citric acid.

```text
Available base mixture mass, A = W − T
Net preparation mass loss = I − A
Relative mass loss (%) = 100 × (I − A) / I
```

If the actual weighed chitosan or glycerine differs from the planned amount, use the actual values for `C` and `G`. The initial mass calculation assumes the planned solvent quantity was weighed. No fixed evaporation rate is assumed. The calculation assumes negligible chitosan and glycerine loss before the finished mixture is weighed; it does not determine the amount of water versus acetic acid that evaporated.

## 5. Layer allocation and original-beaker workflow

Let `B_i` be the measured net base mixture mass assigned to layer batch `i`, before adding citric acid. The sum of the assigned masses must not exceed `A`.

For the final layer, either weigh a specified amount of mixture into a separate container or use all material remaining in the original beaker. In the latter case, reweigh the original beaker with its remaining mixture before adding citric acid. Let that gross mass be `W_last`.

```text
Final layer base mixture mass = W_last − T
Expected remaining mass = A − sum(previous layer base mixture masses)
Mass difference during transfer = expected remaining mass − final layer base mixture mass
```

The mass difference can arise from spills, material adhering to utensils or containers, further evaporation, or weighing discrepancies. It is not necessarily a confirmed material loss and is not treated as an available extra batch when all remaining material in the original beaker has been allocated.

When a specific mass is used for the last layer, `A − sum(B_i)` is the nominal unallocated mixture mass, assuming no additional transfer losses.

## 6. Citric acid and final layer formulation

Let `P_CA,i` be the desired citric acid loading for layer batch `i`, expressed as a percentage of its chitosan mass.

```text
Estimated chitosan in layer batch i = C × B_i / A
Estimated glycerine in layer batch i = G × B_i / A
Citric acid to add, CA_i = (C × B_i / A) × P_CA,i / 100
Nominal final wet batch mass = B_i + CA_i
```

The denominator `A` remains the measured base mixture mass before splitting; the calculation does not redistribute missing material among the measured layer batches. The citric acid percentage represents a formulation loading, not a measured degree of chemical crosslinking. Final wet batch mass is not dry film mass or layer thickness.

## 7. Worked example (illustrative, not experimental data)

With 200.00 g acidified solvent, 24.90% w/w vinegar essence, 1.50% chitosan and 25.00% glycerine:

| Initial component | Mass (g) |
| --- | ---: |
| Distilled water | 191.57 |
| Vinegar essence | 8.426 |
| Chitosan | 3.000 |
| Glycerine | 0.750 |
| Total initial mixture (nominal) | 203.75 |

If the empty beaker weighs 105.00 g and the beaker with the finished mixture weighs 300.00 g, the available mixture is 195.00 g and the net preparation mass loss is 8.75 g.

If 55.00 g is transferred to the first layer batch, and the original beaker subsequently weighs 235.00 g with the remaining mixture, the second layer batch contains 130.00 g. The difference between the expected and measured remainder is 10.00 g.

| Layer formulation | First layer | Second layer |
| --- | ---: | ---: |
| Base mixture (g) | 55.00 | 130.00 |
| Estimated chitosan (g) | 0.846 | 2.000 |
| Estimated glycerine (g) | 0.212 | 0.500 |
| Citric acid loading (%) | 20.00 | 5.00 |
| Citric acid to add (g) | 0.169 | 0.100 |
| Nominal final wet batch mass (g) | 55.17 | 130.10 |

## 8. Precision, assumptions and limitations

- Acetic acid stock, chitosan, glycerine and citric acid masses are displayed to three decimal places. Water, beaker, mixture and nominal total masses and percentages are displayed to two decimal places. Intermediate ingredient calculations retain numerical precision; independently rounded displayed masses may not sum exactly to the displayed total.
- Use actual weighed ingredient and portion masses, and balances with appropriate accuracy and minimum sample weight. Display resolution is not measurement accuracy.
- The base mixture must be homogeneous. Chitosan and glycerine losses during initial preparation must be negligible for the estimates to hold. Any transfer loss is assumed to have the same composition as the base mixture; substantial extra evaporation during splitting invalidates that approximation.
- Citric acid is assumed to be added as a solid. The calculated amounts refer to the citric acid reagent as weighed, with no purity or hydrate correction; document the reagent form and purity for comparisons.
- The calculator provides a mass-balance formulation, not a prediction of crosslinking efficiency, pH, actuation, curing conditions, or film properties. It is not a complete fabrication protocol.

## Using the calculator

Open the HTML file in a browser. Enter the acid source and desired solvent mass, adjust chitosan and glycerine, and weigh the ingredients according to Section 3 of the interface. After mixing, enter the measured beaker weights, select the number of layer batches, and enter the actual portion masses and citric acid loadings. For the last layer, choose a specified mass or reweigh the original beaker with its remaining mixture. The tool automatically subtracts the original tare. Copy or save the complete formulation for the laboratory record. The example values are illustrative, not experimental data.

## Reference

Kumar, A., Rajamanickam, R., Hazra, J., Mahapatra, N. R., & Ghosh, P. (2022). Engineering the Nonmorphing Point of Actuation for Controlled Drug Release by Hydrogel Bilayer across the pH Spectrum. *ACS Applied Materials & Interfaces*, 14(50), 56321–56330. https://doi.org/10.1021/acsami.2c16658

The publication's abstract confirms the CS/CMC bilayer and citric acid crosslinking. The exact acidification condition is recorded here on the basis of the project protocol and should be checked against the original experimental methods before public release. The other formulation defaults and mass-balance workflow are documented as project-specific decisions, rather than attributed to Kumar et al.
