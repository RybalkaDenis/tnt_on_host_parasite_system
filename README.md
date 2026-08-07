# Toxicity of nitroaromatic explosives for the host-parasite system *Tenebrio molitor*–*Gregarina* spp. at different temperatures

[![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/RybalkaDenis/tnt_on_host_parasite_system/blob/main/LICENSE)


## Abstract

Trinitrotoluene (TNT, 2,4,6-trinitrotoluene) is the most common explosive in ammunition from the last century, which continues to pollute ecosystems due to sunken ammunition in the seas (the Baltic Sea, the Adriatic Sea), remnants at former military training grounds, and leaks from ammunition factories. This study investigated the effect of TNT and its incomplete detonation products (o-NT, 2,4-DNT) on the relationship between *Tenebrio molitor* Linnaeus, 1758 (Coleoptera: Tenebrionidae) and its parasites at temperatures of 21–23 °C and 26–28 °C. Six hundred *T. molitor* larvae (300 at each temperature) were divided into ten groups (control and three concentrations of three compounds: 30, 90, 270 mg/kg of substrate) at two temperatures (21–23 °C, 26–28 °C). During the 5-day exposure, mortality, body weight changes and the intensity of parasitic invasion by three species of *Gregarina* were assessed. The results showed concentration-dependent toxicity with a differentiated gradation: TNT (most toxic) > o-NT > 2,4-DNT (least toxic). At a maximum concentration of 270 mg/kg and a temperature of 26–28 °C, mortality was 40% for TNT, 27% for o-NT, and 10% for 2,4-DNT. Nitroaromatic compounds did not affect the intensity of *Gregarina* spp. parasitic invasion for 2,4-DNT or TNT, while for o-NT parasite counts increased with concentration but remained within the range spanned by the control groups. At the same time, exposure to nitroaromatic compounds induced premature transformation of larvae into pupae – approximately one in ten larvae in the experimental groups underwent metamorphosis, while in the control groups there was no transformation (p = 0.002). Elevated temperature (26–28 °C) increased the toxicity of nitroaromatic compounds (p = 4.76×10⁻⁴) and reduced the number of parasites by 26–36% compared to lower temperatures.


### Material and methods

The following repository contains all data and metadata for conducting the next analyses:

The compounds were applied to the substrate of a container holding ten larvae rather than to individual larvae, so the container was the experimental unit. Every model therefore carries container identity as a random intercept, and replication is at the level of the container.

We conducted all statistical analyses using R version 4.4.2 (R Core Team, 2024) in RStudio version 2024.12.0+467. We used the following R packages: dplyr (version 1.1.4), ggplot2 (version 4.0.1), lme4 (version 1.1.37) and lmerTest (version 3.2.1) for mixed models, glmmTMB (version 1.1.14) for zero-inflated mixed models, emmeans (version 1.11.2.8) and multcomp (version 1.4.28) for contrasts and compact letter displays, MASS (version 7.3.65) and pscl (version 1.5.9) for the distribution comparison, car (version 3.1.3) for Levene's test, pwr (version 1.3-0) for power analysis. Body-mass change was analysed with a linear mixed model (temperature, treatment group and their interaction as fixed effects, initial body mass as a covariate), mortality and pupation with binomial generalised linear mixed models, and parasite counts with a zero-inflated negative binomial mixed model. Differences from the control were estimated as Dunnett contrasts; letters on the figures are Tukey-adjusted pairwise contrasts of the same models. We considered differences statistically significant at P < 0.05.

### Results

![Mortality rate. Figure 1](Figure1_MortalityRate.png)
Figure 1. Mortality of *T. molitor* larvae after 5 days of exposure to three nitroaromatic compounds (o-NT, 2,4-DNT, TNT) in the feed substrate at two temperatures.

![Pupation rate. Figure 2](Figure2_PupationRate.png)
Figure 2. Frequency of *T. molitor* larvae pupation during 5-day exposure to nitroaromatic compounds (o-NT, 2,4-DNT, TNT) in the feed substrate depending on concentration.

![o-NT weight change. Figure 3](Figure3_oNT_WeightChange.png)
Figure 3. Effect of o-nitrotoluene on daily changes in body weight of *T. molitor* larvae during a 5-day experiment: A – temperature 21–23 °C, B – temperature 26–28 °C; see Figure 3 for explanation of visual elements.

![2,4-DNT weight change. Figure 4](Figure4_DNT_WeightChange.png)
Figure 4. Effect of 2,4-dinitrotoluene on daily changes in body weight of *T. molitor* larvae during a 5-day experiment: A – temperature 21–23 °C, B – temperature 26–28 °C; see Figure 3 for explanation.

![TNT weight change. Figure 5](Figure5_TNT_WeightChange.png)
Figure 5. Effect of 2,4,6-trinitrotoluene on daily changes in body weight of *T. molitor* larvae during a 5-day experiment: A – temperature 21–23 °C, B – temperature 26–28 °C; see Figure 3 for explanation.

![Total parasites. Figure 6](Figure6_TotalParasites.png)
Figure 6. Effect of nitroaromatic compounds on the total parasite load (sum of all three *Gregarina* species) in *T. molitor* larvae during a 5-day experiment.

![Supplementary Figure S1](FigureS1_oNT_Parasites.png)
Supplementary Figure S1. Effect of o-nitrotoluene on individual *Gregarina* species in *T. molitor* larvae.

![Supplementary Figure S2](FigureS2_DNT_Parasites.png)
Supplementary Figure S2. Effect of 2,4-dinitrotoluene on individual *Gregarina* species in *T. molitor* larvae.

![Supplementary Figure S3](FigureS3_TNT_Parasites.png)
Supplementary Figure S3. Effect of 2,4,6-trinitrotoluene on individual *Gregarina* species in *T. molitor* larvae.

#### Keywords:

*Tenebrio molitor*; *Gregarina steini*; trinitrotoluene (TNT); nitroaromatic explosives; host-parasite interactions; ecological toxicology.

#### Contributors:

Project lead, biological and ecological reasoning:

Viktor Brygadyrenko

E-Mail: brigad@ua.fm

Research and development, data visualization and aggregation:

Denis Rybalka

E-Mail: denisrybalka89@gmail.com
