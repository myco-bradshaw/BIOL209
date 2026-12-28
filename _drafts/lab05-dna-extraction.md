---
title: "Week 5: DNA extraction & quality check (wet lab)"
date: 2027-02-17 10:25:00 -0500
categories: [Lab tutorials]
tags: [week 5, wet lab, dna extraction, nanopore]
---

**Lab dates:** Feb 17 (Sec. 901) / Feb 18 (Sec. 902)

> **Objectives**
>
> 1. Extract high-molecular-weight (HMW) genomic DNA from bacterial cultures.
> 2. Understand the biochemistry of cell lysis, DNA binding and elution.
> 3. Judge whether an extraction is good enough for Nanopore long-read sequencing.
{: .prompt-info }

> **Record your work as you go.** Write down your measurements, observations and any changes to the protocol. You submit them on Canvas with your report.
{: .prompt-tip }

The DNA you extract today is what we'll sequence on the Oxford Nanopore MinION in Friday's class.

We use the **Monarch Genomic DNA Purification Kit** (NEB T3010). The full manual is on Canvas. **Read pages 4–5 and 12–13 before you come to lab.**

> Wear gloves and a lab coat. Lysis and binding buffers contain chaotropic salts: keep them off your skin, and never mix them with bleach.
{: .prompt-danger }

## Extraction with spin columns

1. Pellet up to 2 × 10<sup>9</sup> Gram-negative bacterial cells by centrifuging for 1 min at > 12,000 × g. Discard the supernatant.
2. Add 90 µL cold PBS (or 10 mM Tris-Cl, pH 8.0) and resuspend the pellet by vortexing or pipetting.
3. Add 10 µL lysozyme (25 mg/mL) and vortex briefly, then add 100 µL Tissue Lysis Buffer and vortex thoroughly.
4. Incubate at 37 °C for 5 min or until clear. Most lysates clear fully; a slight haze may remain for some bacteria.
5. Add 10 µL Proteinase K, vortex briefly, and incubate at 56 °C for at least 30 min in a thermal mixer at full speed.

   > While this incubates, go to [Analytical gel](#analytical-gel-for-dna-integrity-and-size) and pour your gel.
   {: .prompt-tip }

6. Add 3 µL RNase A, vortex briefly, and incubate for at least 5 min at 56 °C at full speed (~1,400 rpm).
7. Add 400 µL gDNA Binding Buffer and mix thoroughly by pulse-vortexing for 5–10 s. Thorough mixing is essential.
8. Transfer the whole lysate/binding mix (~600 µL) to a gDNA Purification Column in a collection tube, without touching the upper part of the column. Don't reload the same column with more sample.

   > Lysate or foam on the upper column wall can cause salt contamination in your final DNA. Pipette straight onto the membrane.
   {: .prompt-warning }

9. Close the cap and centrifuge 3 min at 1,000 × g (to bind the DNA), then 1 min at maximum speed (> 12,000 × g) to clear the membrane. No need to empty the tube between the two spins.
10. Discard the flow-through and collection tube. Keep the column in the same orientation in the centrifuge at every spin (e.g. hinge facing outward); it slightly improves yield and consistency.
11. Put the column in a new collection tube, add 500 µL gDNA Wash Buffer, close the cap and invert a few times so the buffer reaches the cap. Spin 1 min at maximum speed and discard the flow-through.
12. Add another 500 µL gDNA Wash Buffer, spin 1 min at maximum speed, and discard the collection tube and flow-through.
13. Place the column in a DNase-free 1.5 mL tube. Add 35–100 µL gDNA Elution Buffer **pre-heated to 60 °C**, close the cap and incubate 1 min at room temperature. 100 µL is recommended; smaller volumes give more concentrated DNA but 20–25% less of it (at 35 µL).
14. Spin 1 min at maximum speed (> 12,000 × g) to elute your DNA. Label the tube with your isolate, team and date, and keep it on ice.

> Pre-heated elution buffer raises yield by about 20–40% and removes the need for a second elution. The elution buffer (10 mM Tris-Cl pH 9.0, 0.1 mM EDTA) protects DNA well for long-term storage.
{: .prompt-info }

## DNA yield and purity

### Qubit (concentration of double-stranded DNA)

1. Add 198 µL of 1× dsDNA HS Qubit reagent to a Qubit tube.
2. Add 2 µL of your DNA.
3. Vortex 15 s and incubate 2 min at room temperature.
4. On the Qubit: **dsDNA → 1× dsDNA HS → sample volume 2 µL → Read**.
5. Record the concentration.

### NanoDrop (purity)

1. Take your DNA and the kit's gDNA Elution Buffer (for the blank) to the NanoDrop with your TA or instructor.
2. Blank with elution buffer, then measure 1–2 µL of your DNA.
3. Record the **concentration**, the **260/280** ratio and the **260/230** ratio.
4. Take a picture of the absorbance curve.

## Analytical gel for DNA integrity and size

1. Mix 0.3 g agarose into 60 mL 1× TAE (a 0.5% gel, good for large DNA).
2. Microwave in short bursts (about 30 s total, 5 s at a time), swirling between bursts, until fully clear.
3. Let it cool a little, then add 5 µL SYBR Safe and swirl.
4. Pour into the gel tray with the comb in place. **Ask your TA or instructor for help.**
5. Let it set for 20–30 min.
6. Load 10 µL of 1 kb DNA ladder in the first and last wells.
7. Mix 3 µL of your DNA with 6 µL loading dye and load it in a free well.
8. Run for 30 min at 95 V.
9. Image the gel on the blue-light transilluminator and save the picture for your report.

## Questions

> **Questions**
>
> 1. Is your NanoDrop concentration higher than your Qubit concentration? Why would it be?
> 2. What does each instrument actually measure, and when would you trust one over the other?
> 3. What do your 260/280 and 260/230 ratios say about protein and salt contamination?
> 4. Is your DNA high molecular weight? How can you tell from the gel?
> 5. Did you extract enough DNA, of good enough quality, for Nanopore sequencing? (Check the amount the ligation sequencing kit asks for.)
{: .prompt-question }

## What to turn in

Submit a short report on **Canvas** with:

- your Qubit concentration, NanoDrop concentration, 260/280 and 260/230 ratios, and the NanoDrop curve
- your recorded observations and any changes to the protocol
- your gel picture, with the ladder sizes marked and the size of your DNA indicated
- your answers to questions 1–5

---

<small>Adapted from *The Genome Project* exercise guidebook by Javier F. Tabima Restrepo (MIT license) and the NEB Monarch Genomic DNA Purification Kit manual.</small>
