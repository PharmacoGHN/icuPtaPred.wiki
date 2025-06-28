# <u> <b> PK/PD Analysis and Clinical Interpretation </u> </b>

## Computational Outputs and Clinical Translation

> **Important**:  
> All graph are interactive. Precise information is displayed when hovering over the differents elements.  
> It is possible to zoom in or out on demand.  
> The plot can be **downloaded** by clicking on the 📷 icon




## **I - Probability of Target Attainment (PTA) Analysis**

This graphical output can help the user to know which dose to chose by looking at the computed concentration for a given dosing (in g)

Here the curve display the median concentration and the light ribbon shows the 90% variability of doses.   
This Confidence interval can be adjusted by user with the slider bar.



**Graphical Interpretation**:
- **X-axis**: MIC distribution (mg/L, log₂ scale)
- **Y-axis**: PTA (0-1.0 probability scale)
- **Css/MIC**: The green line represent the median Css/MIC concentration for the selected dose
- **Confidence Intervals**: Monte Carlo-derived uncertainty bounds (typically 90% by default, can be adapted by the user)
- **Css/MIC line**: The range provided represent the 1xCss/MIC and 4xCss/MIC target
- **Toxicity**: If toxicity threshold is known a red curve will display the toxicity level


> **Note**: The user can add the last observed concentration if TDM has been performed. The concentration will be displayed on the graphical output. This can help to see how far the patient is from the expected range of concentration.

> **Note**: If the TDM result is not displayed despite entering the value, you need to click on "Compute PTA" Again.





## **II - Multi-doses PTA Analysis**

This graphical output is similar to the PTA (I) for single dose. However, this one act as simultaneous evaluation of dose alternatives.  
In this case, 5 differents dosing are computed, which allow user to have an idea of concentration obtain for 2 doses higher and lower.  
> **Note**: Dose range can be modified by changing the wanted starting dose.

**Graphical Interpretation**:
- **X-axis**: MIC distribution (mg/L, log₂ scale)
- **Y-axis**: PTA (0-1.0 probability scale)
- **Colored Lines**: represent the different doses (corresponding doses is set in legend)
- **Dashed line**: The range provided represent the 1xCss/MIC and 4xCss/MIC target
- **Toxicity**: If toxicity threshold is known a red curve will display the toxicity level


> Higher and lower doses are computed based on the lowest amount available.  
> For instance, since Cefepim is only available in 1g and 2g vial the dosing range for a select dose of 3g/q24h would be  
> [1g, 2g, 3g, 4g, 5g] per 24h.





## **III - Cumulative Fraction of Response (CFR)**

⚠️ This Graphical output provide additionnal information **if the pathogen is known (and selected in the first tab)**.
The CFR represent the cumulative probability of being effective given the MIC distribution for a given pathogen, it compute the probability of reaching the PK/PD target of interest for a given dose ans pathogen.

It will compute the CFR by automatically retrieving the correspond MIC distribution for the selected  \beta-lactamine.

> if available toxicity will also be computed and probability will be given on the same output as the CFR 

**Graphical Interpretation**:
- **X-axis**: Daily dose (g)
- **Y-axis**: CFR (proportion of pathogen population achieving target)
- **horizontal Line**: Threshold for a CFR ≥0.9 for empirical therapy

**Epidemiological Considerations**:
- **Surveillance Data**: Based on EUCAST MIC distributions
- **Local Ecology**: May differ from modeled populations
- **Temporal Trends**: Resistance patterns evolve over time

>**Key References**:  
> - [EUCAST. *Clinical Breakpoints.*](https://www.eucast.org/clinical_breakpoints/) (Annual updates on MIC distributions)



## **⚠️ Limitations**


#### 1. MIC Breakpoints
- **Clinical breakpoint:** The MIC value used to define susceptible vs. resistant
- **Epidemiological cutoff:** The MIC value that separates wild-type from resistant populations
- **Your target:** The MIC range most relevant to your patient's infection

#### 2. Model Limitations
- Estimates are based on model taken from the litterature, however, thi may not account for all covariates which is specified in model part of the software.
- Adding a concentration won't change the predictions by the tools since there is not bayesian calculation. 

#### 3. Clinical Limitations
This software only provided plasma concentrations predictions, this does not account for:
- Site-specific penetration
- Immune status
- Source control
- Combination therapy effects
- Local resistance patterns

#### 4. Data Limitations
- MIC distributions may not reflect local epidemiology
- Model uncertainty increases at extreme values (if confidence interval (lower and upper bound values) selected are close to 0 or 100%)
- Limited data in special populations


### Result assesment

#### Double-Check Your Inputs:
- Patient weight, height, age, and sex
- Creatinine level and units
- Selected antibiotic and dose
- Target pathogen or probabilistic setting


> Remember: This tool provides decision support, but clinical judgment, patient monitoring, and institutional guidelines should always guide final treatment decisions.
