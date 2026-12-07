+++
date = '2026-12-07'
draft = false
title = 'An antidote for autoimmune CAR-T?'
description = "As IEC-HS deaths stall autoimmune CAR-T, what Roche's CRS label tells us about the business of treating CAR-T toxicity"
summary = "how Roche turned a post-patent biologic into a must-stock item at every CAR-T centre, and who is running the same play for IEC-HS"
+++

CAR-T's push into autoimmune disease looks shaky. On August 24, Novartis [paused all eight of its autoimmune trials](https://www.fiercebiotech.com/biotech/novartis-bristol-myers-squibb-halt-car-t-cell-trials-due-immune-events) of rap-cel (rapcabtagene autoleucel), its CD19 CAR-T, after three patients died from immune effector cell-associated hemophagocytic syndrome (IEC-HS). Around the same time, BMS paused enrollment in its autoimmune trials of zola-cel, another CD19 CAR-T, citing "transient and reversible inflammatory events." IEC-HS is rare, often fatal, and has no approved treatment, so everything doctors use for it is off-label.

That raises two questions. First, would a safe, proven way to treat or prevent IEC-HS restore confidence in CAR-T for autoimmune disease? There is a precedent that says it might: CAR-T in oncology was not derailed by cytokine release syndrome (CRS), another immune effector cell (IEC) toxicity, partly because there was a drug for it. Second, and this is what this post is about: is there money in being that drug?

## The tocilizumab playbook

CRS and IEC-HS are distinct, independent syndromes, but CRS is the closest precedent we have. CRS has an FDA-approved treatment, tocilizumab (Roche's Actemra), which is increasingly used earlier, including preventively. Tocilizumab was first approved for rheumatoid arthritis, and its original US patent expired in 2015.

Then CAR-T came along. On August 30, 2017, the FDA approved tocilizumab for CAR-T-induced CRS, the same day it approved Kymriah, the first CAR-T. Under the CAR-T Risk Evaluation and Mitigation Strategy (REMS), every treatment centre had to keep at least two doses of tocilizumab on site for each patient. So Roche got to turn a post-patent biologic into a mandatory stocking item at every CAR-T centre in the country for about eight years, until the FDA [scrapped the CAR-T REMS](https://www.fda.gov/vaccines-blood-biologics/safety-availability-biologics/fda-eliminates-risk-evaluation-and-mitigation-strategies-rems-autologous-chimeric-antigen-receptor) in June 2025.

And it was cheap. The approval rested on [a retrospective analysis of 45 patients](https://pmc.ncbi.nlm.nih.gov/articles/PMC6156173) drawn from CAR-T trials that Roche didn't even run (they were Novartis's). Because CRS is rare, severe and life-threatening, the FDA granted the application both Orphan Drug Designation and Priority Review.

So how much was it worth? Roche doesn't break out the CRS indication, so I estimated it: revenue from the two mandatory REMS doses per patient plus the doses actually administered, priced using Medicare Part B, across the number of US CAR-T patients since 2016 reported by the Center for International Blood and Marrow Transplant Research (CIBMTR) (Table 1; method in Annex 1). That comes to roughly $300 million in the US, cumulatively. Not bad, but a drop in the ocean for Actemra, which did [around $1.3 billion](https://pharmaphorum.com/news/biogen-claims-first-fda-nod-biosimilar-actemra) in US sales in 2022 alone.

{{< figure src="table1-revenue-estimate.png" link="table1-revenue-estimate.png" alt="Table of estimated US tocilizumab revenue linked to CAR-T by year, 2016 to 2024, totalling about 312 million dollars" caption="Table 1: Estimated US tocilizumab revenue linked to CAR-T, 2016–2024 (click to enlarge)" >}}

Incyte appears to be playing the same game with ruxolitinib (Jakafi), its JAK inhibitor approved for myelofibrosis, polycythemia vera and graft-versus-host disease. The [ASTCT consensus](https://pmc.ncbi.nlm.nih.gov/articles/PMC10330221/) already lists ruxolitinib as a second-line option for IEC-HS. [RISE (NCT07424222)](https://clinicaltrials.gov/study/NCT07424222), a Phase 1 pilot of ruxolitinib for IEC-HS, aims to enroll 16 evaluable adults over two years, with primary completion due July 2028. In a nice echo of Roche, Incyte isn't running this one either: the sponsor is Johns Hopkins, with Incyte as a collaborator.

The prospective design also gets at something the retrospective literature can't. An exploratory endpoint tracks CAR-T expansion and persistence under ruxolitinib by flow cytometry, which speaks to the obvious worry: does calming the inflammation also blunt the CAR-T?

## The harder road: a new drug for IECs

Small biotechs are trying with new drugs, too. Electra Therapeutics is recruiting for SURPASS, the Phase 2/3 part of [NCT05416307](https://clinicaltrials.gov/study/NCT05416307), testing ELA026, a first-in-class antibody against signal regulatory proteins (SIRPs) that depletes the myeloid and T cells driving the inflammation. The target is secondary HLH, the broader syndrome that IEC-HS resembles. The registrational cohort is adults with malignancy-associated HLH, other triggers sit in an exploratory cohort, and IEC-HS isn't broken out as a subgroup.

On the CRS side, there is Poolbeg Pharma, a Dublin-based, AIM-listed biotech running TOPICAL, a Phase 2a trial of POLB 001, an oral p38 MAP kinase inhibitor, to prevent CRS in multiple myeloma patients receiving the bispecific teclistamab. The bet is that CRS will grow as T-cell engager bispecifics grow.

Even with the convenience of a pill over an IV infusion, I'm skeptical this makes financial sense with tocilizumab as the incumbent. By my estimate, proving a reduction in the most severe, life-threatening grades of CRS would take more than a thousand patients per arm (1:1 randomization, 80% power, two-sided α = 0.05). That is probably unworkable for a small biotech. Poolbeg seems to know this, which is presumably why it is so keen on pharma partnerships.

## So, is there money in treating CAR-T toxicity?

In short: I wouldn't develop a drug just to treat IEC toxicities. But if I already had a drug that hits a target somewhere on an IEC pathway, it doesn't hurt to try. There's not much to lose, and a label expansion could be worth a couple of hundred million dollars.

## Annex 1: How I estimated the revenue

CIBMTR says its registry captures 60–70% of US CAR-T infusions, so I scaled its yearly counts up using a 65% capture rate. As a cross-check, CIBMTR's 2018 count is about 61% of the National Inpatient Sample estimate for that year. Figure 1 shows the CIBMTR series.

For each patient, I counted the two standby doses kept on site under the REMS, plus actual use: half of patients received tocilizumab, at 1.5 doses each, with each dose at the label 8 mg/kg for an 80 kg patient (Table 2). I priced each milligram at that year's Medicare Part B price, using the 2020 price for 2016 to 2019 (Table 3).

{{< figure src="assumptions-per-patient.png" link="assumptions-per-patient.png" alt="Per-patient assumptions: 80 kg patient, 8 mg/kg dose, two standby doses under the REMS, 50% of patients treated, 1.5 doses per treated patient, 4.97 dollars per mg" caption="Table 2: Per-patient assumptions" >}}

{{< figure src="tocilizumab-medicare-part-b.png" link="tocilizumab-medicare-part-b.png" alt="Tocilizumab (J3262) Medicare Part B price per mg and total Part B spending, 2020 to 2024" caption="Table 3: Tocilizumab (J3262) Medicare Part B price per mg and spending, 2020–2024" >}}

{{< figure src="cibmtr-cellular-therapies.png" link="cibmtr-cellular-therapies.png" alt="Line chart of first cellular therapies in the US per year from 1980 to 2024, showing CAR-T rising from 2017 to about 5,500 in 2024" caption="Figure 1: First cellular therapies in the US per year, 1980–2024. Source: CIBMTR" >}}

## Annex 2: Could Poolbeg go after IEC-HS?

As an aside: POLB 001 is aimed at preventing CRS, but I'm curious whether Poolbeg would expand into IEC-HS, where the need is high and there is no incumbent. CRS and IEC-HS are independent, but severe CRS is likely a risk factor: almost every reported IEC-HS patient had prior or ongoing CRS. And tocilizumab won't fill the gap, since the ASTCT [specifically advised against](https://pmc.ncbi.nlm.nih.gov/articles/PMC10330221/) using it for IEC-HS without CRS features.

The biology is at least plausible. p38 is the signaling node that turns TLR and cytokine-receptor engagement in macrophages into TNF, IL-1β and IL-6 output. In an LPS-challenge trial, oral POLB 001 cut monocyte p38 phosphorylation by up to 61%, and reduced circulating IL-6, IL-8, TNF and IL-10, along with CRP (by about 33%). It also suppressed recruitment of monocytes, neutrophils and T cells into inflamed tissue by 56–82% (de Bruin 2026).
