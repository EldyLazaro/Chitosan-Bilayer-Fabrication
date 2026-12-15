# Chitosan Bilayer Formulation Calculator — Formulation basis and calculation methods

## Scope and methodological background

This calculator was developed from our fabrication workflow for chitosan-based monomaterial bilayers designed for bidirectional actuation in response to pH. It simplifies formulation and batch preparation, a time-consuming part of fabrication, and can also support other chitosan bilayer film formulations based on the same material system.

Chitosan is the film-forming biopolymer, acetic acid facilitates its dissolution, glycerine acts as a plasticizer, and citric acid is used as a crosslinking agent. The calculator allows different citric acid contents to be selected for each layer prepared from a common base mixture.

The preparation of the acidified solvent was informed by the methodology described by Kumar et al. (2022) for a chitosan/carboxymethyl cellulose (CS/CMC) bilayer system, as recorded in our experimental protocol. To support accessible fabrication, the calculator accommodates different acetic acid sources, including white vinegar and vinegar essence.

## 1. Formulation parameters

All formulations are weight-based.

| Parameter | Default | Calculation basis |
| --- | ---: | --- |
| Acetic acid | approx. 1.05% w/w | Initial acidified solvent mass |
| Chitosan | 1.50% | Initial acidified solvent mass |
| Glycerine | 25.00% | Initial chitosan mass |
| Citric acid — first layer | 20.00% | Chitosan mass in the first layer batch |
| Citric acid — second layer | 5.00% | Chitosan mass in the second layer batch |

The chitosan, glycerine and citric acid percentages are adjustable. The calculator supports the preparation of up to ten layer batches from a common base mixture.

## 2. Acidified solvent

The calculator uses a nominal acetic acid content of 1.049 g per 100 g of acidified solvent (displayed as approximately 1.05% w/w). This is the weight-based approximation of the 1.00% v/v condition recorded in our experimental protocol, using a glacial acetic acid density of approximately 1.049 g/mL and an approximate solution density of 1.00 g/mL.

The available acid sources are:

| Acetic acid source | Default input |
| --- | --- |
| White vinegar / vinegar essence | 24.90% w/w acetic acid |
| 1.00 M acetic acid | Solution density of 1.00 g/mL |
| Glacial acetic acid | 99.70% w/w purity |

The acetic acid content of vinegar, the density of the 1.00 M solution and the purity of glacial acetic acid can be adjusted.

Let `S` be the desired acidified solvent mass (g), and `X` the acetic acid content of the selected stock solution expressed as a numerical mass percentage (e.g., 24.9 for 24.9% w/w).

```text
Acid stock mass (g) = S × 1.049 / X
Distilled water mass (g) = S − acid stock mass
```

For 100 g of acidified solvent, the acid stock mass is `104.9 / X`.

For a molar acetic acid stock:

```text
X (% w/w) = M × 60.052 / (10 × ρ)
```

Here `M` is molarity in mol/L (1.00 M in the calculator), 60.052 g/mol is the molar mass of acetic acid, and `ρ` is stock solution density in g/mL.

## 3. Combined base mixture

Let `P_CS` and `P_G` be the selected chitosan and glycerine percentages, respectively.

```text
Initial chitosan mass, C = S × P_CS / 100
Initial glycerine mass, G = C × P_G / 100
Initial base mixture mass, I = S + C + G
```

Prepare a homogeneous base mixture of acidified solvent, chitosan and glycerine. Citric acid is added separately to each layer batch after splitting the base mixture.

## 4. Measurement after preparation

Before preparation, weigh the empty original beaker with its magnetic stir bar and record the combined tare mass `T`. After preparation, weigh the same beaker with its magnetic stir bar and finished base mixture, before adding citric acid, and record the gross mass `W`.

The weighing fields in the calculator are:

- Empty beaker + magnetic stir bar (g)
- Beaker + magnetic stir bar + finished mixture (g)

Use the same beaker and stir bar for both measurements. Remove any other items (e.g., foil or a temperature probe) before weighing.

```text
Available base mixture mass, A = W − T
Net preparation mass loss = I − A
Relative mass loss (%) = 100 × (I − A) / I
```

If the actual initial chitosan or glycerine weights differ from the calculated formulation, they can be entered in the optional ingredient weight fields. The calculator uses these recorded values for `C` and `G` and updates `I` accordingly, using the specified solvent mass `S`.

## 5. Layer allocation

Let `B_i` be the measured net base mixture mass assigned to layer batch `i`, before adding citric acid. The sum of the assigned masses must not exceed the measured available mass `A`.

For the final layer batch, the calculator provides two options.

### Use a specific amount of mixture

Enter the net weight of the mixture assigned to the batch. Record only the mixture weight, excluding the beaker and magnetic stir bar. This weighing procedure also applies to the preceding layer batches.

```text
Remaining unallocated mixture = A − sum(B_i)
```

### Use the remaining mixture in the original beaker

Enter the weight in the field **Beaker + magnetic stir bar + remaining mixture (g)** before adding citric acid. Let this gross mass be `W_last`. The calculator automatically deducts the combined beaker and stir bar weight recorded in Section 4.

```text
Final layer base mixture mass = W_last − T
Expected remaining mass = A − sum(previous layer base mixture masses)
Mass difference during transfer = expected remaining mass − final layer base mixture mass
```

Possible causes of the mass difference include spillage, material adhering to utensils or containers, additional evaporation, or weighing discrepancies.

When all remaining mixture in the original beaker is used, the calculator displays this difference as **Mass difference during transfer** rather than **Remaining unallocated mixture**.

## 6. Citric acid and final layer formulation

Let `P_CA,i` be the selected citric acid percentage relative to the chitosan mass in layer batch `i`.

The calculation assumes a homogeneous base mixture, so the chitosan and glycerine contents of each batch are proportional to its share of the measured base mixture mass.

```text
Calculated chitosan in layer batch i = C × B_i / A
Calculated glycerine in layer batch i = G × B_i / A
Citric acid to add, CA_i = (C × B_i / A) × P_CA,i / 100
Final batch mass after adding citric acid = B_i + CA_i
```

The recorded initial chitosan and glycerine masses are used unchanged in these calculations. The denominator `A` is the measured base mixture mass before splitting and is the same for every layer batch.

## 7. Worked example (calculator example values)

With 200.00 g acidified solvent, 24.90% w/w vinegar essence, 1.50% chitosan and 25.00% glycerine:

| Initial component | Mass (g) |
| --- | ---: |
| Distilled water | 191.57 |
| Vinegar essence | 8.426 |
| Chitosan | 3.000 |
| Glycerine | 0.750 |
| Total initial mixture | 203.75 |

If the empty beaker and magnetic stir bar together weigh 105.00 g and the beaker with the same stir bar and finished mixture weighs 300.00 g, the available mixture is 195.00 g and the net preparation mass loss is 8.75 g.

If 55.00 g is transferred to the first layer batch, and the original beaker subsequently weighs 235.00 g with its magnetic stir bar and remaining mixture, the second layer batch contains 130.00 g. The difference between the expected and measured remainder is 10.00 g.

| Layer formulation | First layer | Second layer |
| --- | ---: | ---: |
| Base mixture (g) | 55.00 | 130.00 |
| Calculated chitosan (g) | 0.846 | 2.000 |
| Calculated glycerine (g) | 0.212 | 0.500 |
| Citric acid (%) | 20.00 | 5.00 |
| Citric acid to add (g) | 0.169 | 0.100 |
| Final batch mass after adding citric acid (g) | 55.17 | 130.10 |

These are the illustrative values available through the calculator's **Load example measurements** button.

## 8. Display precision

Acetic acid stock, chitosan, glycerine and citric acid masses are displayed to three decimal places. Water, beaker, mixture and total masses, and percentages are displayed to two decimal places. The calculator rounds the net masses obtained by subtracting the combined beaker and stir bar tare to two decimal places and retains intermediate ingredient calculation precision before display rounding.

## Using the calculator

Open `index.html` in a browser. Select the acetic acid source and desired solvent mass, adjust the formulation parameters, and follow the weighing and layer allocation steps described above. The initial formulation can be copied, and the complete formulation can be copied or saved for the laboratory record.

## Reference

Kumar et al. (2022). Engineering the Nonmorphing Point of Actuation for Controlled Drug Release by Hydrogel Bilayer across the pH Spectrum. *ACS Applied Materials & Interfaces*. https://doi.org/10.1021/acsami.2c16658
