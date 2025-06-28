# <b> <u> ICU PTA Predictor: Clinical Decision Support Tool </u> </b>

## **I - Clinical Rationale**

The ICU PTA Predictor applies population pharmacokinetic/pharmacodynamic (PK/PD) modeling to optimize β-lactam dosing in critically ill patients. This tool addresses the altered pharmacokinetic parameters commonly observed in ICU populations and provides probabilistic target attainment analysis based on validated population models.
> ⚠️ This tool only work for continuous infusion at the moment.

### Pharmacodynamic Targets

β-lactam antibiotics exhibit time-dependent bactericidal activity. The primary PD index is the percentage of dosing interval that free drug concentration exceeds the minimum inhibitory concentration (fT>MIC). Therefore, prediction steady-state concentration only require to calculate Drug Clearance.

Target chosen in this application are :  
- 100% <i>f</i>T > MIC
- 100% <i>f</i>T > 4xMIC


## **II - Integrated Population Models**

The application incorporates peer-reviewed population PK models specifically validated in ICU populations when available. 
As of version 1.0.0 only 6 drugs are available :  
- Piperacillin-Tazobactam (3 models)
- Cefepime (1 model)
- Ceftazidime (3 models)
- Meropenem (1 model)
- Cefiderocol (1 model)
- Ceftolozane-Tazobactam (2 models)

While there is several model available for each drugs, only 1 is currently available by default. 
An advanced user mode will be accessible later on.

## **III - Steady-State Concentration Simulation Framework**

The tool employs simulation (n=50 000 patients) to:
1. Sample from the lognomal distributions of population Clearance parameters
2. Apply individual patient covariates (weight, renal function, demographics)
3. Calculate steady state concentration
4. Determine the Css/MIC and CFR accros a range of MIC values and displays expected concentration variability in the population.

## **IV - Clinical Validation & Limitations**

### Strengths
- Models validated in ICU populations with diverse pathophysiology
- Incorporates inter-individual variability through population approaches
- Accounts for major covariates affecting β-lactam disposition (when found in original publication)
- Provides variability quantification through confidence intervals

### Limitations
- Population models may not capture all sources of PK variability
- Does not account for site-specific penetration (CNS, ELF, etc.)
- MIC distributions may not reflect local epidemiology
- Model extrapolation beyond validation ranges increases uncertainty

> **Recommendation**: *Consider therapeutic drug monitoring (TDM) for validation of predicted exposures, particularly in patients with extreme physiological parameters.*

> **Reference**: *[Abdul-Aziz MH, et al. Applying pharmacokinetic/pharmacodynamic principles in critically ill patients: optimizing efficacy and reducing resistance development. Semin Respir Crit Care Med. 2015;36(1):136-153.](https://doi.org/10.1055/s-0034-1398490)*


## **Clinical Decision Integration**

This tool provides PK/PD-based dosing guidance that should be integrated with:
- Institutional antimicrobial guidelines
- Local resistance surveillance data
- Patient-specific factors (immune status, severity of illness)
- Source control considerations
- Antimicrobial stewardship protocols

## **Disclaimer**
> **Professional Responsibility:** This application provides decision support based on population pharmacokinetic modeling. Clinical decisions remain the responsibility of prescribing clinicians who must consider individual patient factors, institutional guidelines, and local resistance patterns. The tool does not replace clinical judgment or therapeutic drug monitoring when indicated.

---


**Credential:** All information about the authors are provided in **General information**   
**Institution:** Hospices Civils de Lyon, Lyon, France  
**Citation:** "ICU PTA Predictor©️, Leyenberger et al ....

