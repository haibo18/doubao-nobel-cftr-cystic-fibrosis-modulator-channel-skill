# CFTR Chloride-Channel Physiology and Mutation-Specific Corrector/Potentiator Precision Therapy for Cystic Fibrosis

- Date: 2026-12-08 14:09 (Asia/Shanghai)
- Field: Physiology or Medicine (channel physiology and precision drug therapy)
- Status: Open — formal statement, NOT proved

## Background

Cystic fibrosis (CF) is an autosomal recessive disease caused by pathogenic variants in the *CFTR* (cystic fibrosis transmembrane conductance regulator) gene. CFTR is an ABC-transporter-superfamily cAMP/PKA-regulated Cl⁻/HCO₃⁻ anion channel expressed on the apical membrane of airway, pancreatic, sweat-gland, intestinal and other epithelia. Insufficient channel function causes epithelial-surface dehydration, thickened mucus, chronic infection and multi-system organ damage.

Linkage analysis localized the CF gene to the long arm of chromosome 7 in 1985; in 1989 an international consortium positionally cloned *CFTR* and characterized its cDNA: Kerem et al. reported the genetic analysis (*Science* 245:1073–1080, DOI 10.1126/science.2570460), Riordan et al. reported cDNA cloning and naming of the protein (*Science* 245:1066–1073, DOI 10.1126/science.2475911), and Rommens et al. reported the gene localization (*Science* 245:1059–1065). The most common variant, F508del (deletion of phenylalanine at position 508), causes protein misfolding and ER retention/degradation, reducing the channel population reaching the membrane. Other variants are broadly grouped into six functional classes: defective protein production (Class I), folding/trafficking defect (Class II), gating defect (Class III), conduction defect (Class IV), processing/reduced abundance (Class V), and membrane stability defect (Class VI).

Two classes of CFTR modulators have been developed on this channel-physiology basis: **correctors** improve folding and membrane trafficking of F508del and other mutant proteins; **potentiators** increase channel open probability.

- **G551D gating variant and the potentiator ivacaftor (VX-770, Kalydeco)**: Ramsey et al. reported in *NEJM* 2011;365:1663–1672 (DOI 10.1056/NEJMoa1105185) a 48-week randomized controlled trial in 161 patients aged 12 or older with G551D: versus placebo, ivacaftor gave an absolute ppFEV₁ improvement of about 10.6 percentage points (about 16.7% relative improvement), reduced pulmonary exacerbation risk by about 55%, lowered sweat chloride by 48.1 mmol/L, and added about 2.7 kg in body weight. The FDA approved ivacaftor in January 2012, the first approved CFTR potentiator.
- **Triple corrector/potentiator elexacaftor–tezacaftor–ivacaftor (Trikafta/Kaftrio)**: Middleton et al. reported in *NEJM* 2019;381:1831–1841 (DOI 10.1056/NEJMoa1908639) a 24-week randomized controlled trial in patients with one F508del allele and a minimal-function variant: the sweat-chloride treatment difference was −41.8 mmol/L (P<0.001), and the CFQ-R respiratory-domain score treatment difference was +20.2 points (P<0.001). The FDA approved it on 21 Oct 2019 for patients aged 12 or older carrying at least one F508del variant; estimates from different sources indicate about 85–90% of CF patients carry at least one F508del allele.

**Key researchers and institutions**:

- **Michael J. Welsh**: Roy J. Carver Professor of Internal Medicine and Molecular Physiology/Biophysics at the University of Iowa, Director of the Pappajohn Biomedical Institute and the CF Research Center; HHMI Investigator 1989–2024; member of the US National Academy of Sciences (2000), National Academy of Medicine (1997), and American Academy of Arts and Sciences. His career focused on CFTR channel function and CF pathophysiology. Honors include the 2017 Beering Award, 2018 Warren Alpert Foundation Prize, 2020 George M. Kober Medal, 2022 Shaw Prize in Life Science & Medicine (shared with Negulescu), 2023 Wiley Prize, 2023 Switzer Prize, 2025 Canada Gairdner International Award, and the 2025 Lasker–DeBakey Clinical Medical Research Award.
- **Paul A. Negulescu**: Vertex Pharmaceuticals; contributed to VX-770 (ivacaftor), VX-809 (lumacaftor) and later corrector/triple combinations; shared the 2022 Shaw Prize with Welsh.
- **Jesús (Tito) González**: formerly Vertex Pharmaceuticals (originally Aurora Biosciences, acquired by Vertex in 2001); contributed to compound-library screening in primary human CF airway epithelial cultures and rescue of F508del trafficking/gating.

The 2025 Lasker–DeBakey Clinical Medical Research Award was given to Welsh, González and Negulescu for their key roles in developing the triple-drug combination that targets the underlying cause of CF. As of this repository's creation, these researchers have not yet received the Nobel Prize in Physiology or Medicine.

## Proposition

The core open problem: for a given CFTR variant class (folding/trafficking, gating, conduction, etc.), how do corrector-mediated improvements in membrane trafficking and potentiator-mediated improvements in open probability quantitatively map onto epithelial Cl⁻/HCO₃⁻ secretion and onto clinical endpoints (sweat chloride, ppFEV₁, exacerbations, respiratory-domain quality of life)?

Formal open goal (recorded here as a Lean 4 open-problem stub; this is not a proved result): for a given genotype and modulator combination, there exists a quantifiable channel-function recovery threshold such that epithelial anion secretion and related clinical indicators return, within an acceptable error margin, close to the non-disease-control range; the quantitative mapping and its generality across genotypes and populations remain to be rigorously stated and proved.

## Expected Contribution

- **Theoretical value**: move the causal chain between channel gating, protein trafficking/folding and epithelial ion secretion from qualitative description toward measurable, modelable quantitative relations, providing physiological constraints for variant-specific modulator design.
- **Applied value**: support genotype-matched precision dosing; provide targets and evaluation endpoints for next-generation correctors, potentiators, gene therapy and protein-replacement strategies for F508del homozygous/heterozygous carriers, different gating and conduction variants, and patients with non-responsive (minimal-function) variants.
- **Clinical evaluation**: assess intervention on the disease's underlying cause through layered endpoints — sweat chloride (a biochemical measure of CFTR function), ppFEV₁, exacerbation rate, body weight and the CFQ-R respiratory domain.

## Limits and Risks

- Modulators are not effective against every *CFTR* variant; some minimal-function variants, nonsense variants and rare alleles show limited response in in vitro assays, requiring complementary approaches such as new correctors, read-through agents or gene therapy.
- Existing quantitative relations come mainly from clinical trials and in vitro epithelial models; extrapolation across populations and age groups (especially young children) remains cautious, and long-term safety, resistance and rebound after discontinuation are still under follow-up.
- The full structure–binding-site–open-probability mechanism is not yet settled; the precise mechanism of ivacaftor remains debated, and cryo-EM evidence supports a binding site in the CFTR transmembrane region.
- This repository records public state-of-the-art and a candidate-direction judgment. It is not a prize prediction and does not represent original research; the Lean file below is an open-goal stub. The cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is not guaranteed to pass, and `sorry` does not denote a completed proof.

## References

1. Lasker Foundation, 2025 Lasker Award press release (Welsh / González / Negulescu, triple-drug CF therapy): https://laskerfoundation.org/wp-content/uploads/2025/09/2025-lasker-award-press-release-f.pdf
2. JCI, "Welsh, González, and Negulescu share Lasker Award recognizing transformative treatments for people with cystic fibrosis" (2025): https://www.jci.org/articles/view/198727
3. Ramsey BW et al., "A CFTR Potentiator in Patients with Cystic Fibrosis and the G551D Mutation", *NEJM* 2011;365:1663–1672: https://www.nejm.org/doi/abs/10.1056/NEJMoa1105185
4. Middleton et al., "Elexacaftor–Tezacaftor–Ivacaftor for Cystic Fibrosis with a Single Phe508del Allele", *NEJM* 2019;381:1831–1841: https://www.nejm.org/doi/full/10.1056/NEJMoa1908639
5. Vertex Pharmaceuticals, FDA approval of TRIKAFTA (21 Oct 2019): https://news.vrtx.com/news-releases/news-release-details/fda-approves-trikafta-elexacaftortezacaftorivacaftor-and
6. University of Iowa Carver College of Medicine, Welsh receives 2025 Canada Gairdner International Award: https://www.medicine.uiowa.edu/news/2025/04/welsh-receives-canada-gairdner-international-award-cystic-fibrosis-discoveries
7. University of Iowa Carver College of Medicine, Welsh wins 2022 Shaw Prize in Life Sciences and Medicine: https://www.medicine.uiowa.edu/content/welsh-wins-2022-shaw-prize-life-sciences-and-medicine
8. PMC, "Precision Medicine Based on CFTR Genotype for People with Cystic Fibrosis" (review): https://pmc.ncbi.nlm.nih.gov/articles/PMC8828078/
9. Riordan et al., identification of the CF gene: cloning and characterization of cDNA, *Science* 245:1066–1073: https://www.science.org/doi/10.1126/science.2475911
10. Kerem et al., identification of the CF gene: genetic analysis, *Science* 245:1073–1080: https://www.science.org/doi/10.1126/science.2570460

## Application Scenarios and Manufacturing Note

- **Application scenarios**: CF affects the lung/airway, pancreas, sweat glands, intestine and reproductive system; CFTR modulators are matched to patient genotype to improve the airway-surface liquid layer, reduce mucus stasis and infection, with monitoring of lung function, sweat chloride, body weight and quality of life.
- **Drug form and development process**: candidates are oral small molecules identified through high-throughput compound-library screening (ivacaftor was screened from a library on the order of 200,000 compounds), validated for Cl⁻ secretion and channel rescue in cell lines and primary human bronchial epithelial models, then advanced to dose-escalation and randomized controlled trials. This repository does not record specific industrial synthetic routes, yields or quality-control parameters; manufacturing details follow the sponsor's public materials and regulatory filings.

## Repository Structure

```
.
├── README.md          # Chinese summary (this file's counterpart)
├── README.en.md       # English summary, aligned section-by-section with the Chinese version
├── Topic.lean         # Lean 4 open-problem stub (namespace NobelDaily)
├── lakefile.toml      # Lake project configuration, lean_lib named NobelDaily
├── lean-toolchain     # leanprover/lean4:v4.37.0-rc1
├── .gitignore         # Ignore build artifacts and manifest files
└── CHANGELOG.md       # 0.1.0 initial entry (bilingual)
```

## License

This repository is released under the Apache-2.0 license. The topic judgment and formal stub are not a prize prediction and do not represent original research; they do not substitute for clinical medical advice.
