# <u> <b> Patient Characterization for PK/PD Modeling </u> </b>


You need to provide basic characteristics to accuratly calculate all of the necessary covariates in order to estimates the concentration range.

All of the index calculated under the hood are described hereafter.

---



## **I - Weight and Height**

The height and the total body weight (TBW) are use to calculate the following metrics :

> **Note**: Height should **Always be in centimeters** (not inches!)  
>   &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Weightt should **Always be in kg** (not lbs!)  

**Quick Conversion**
- **Feet to cm**: (feet × 12 + inches) × 2.54
- **lbs to kg**: weight[lbs] ÷ 2.205

**Alternative Weight Descriptors**:

**Ideal Body Weight (IBW):**
- Males: 50 + 2.3 × (height[inches] - 60)
- Females: 45.5 + 2.3 × (height[inches] - 60)

**Adjusted Body Weight (ABW):**
- ABW = IBW + 0.4 × (TBW - IBW)

**Lean Body Weight (Janmahasatian):**
- Males : 9270 * TBW / (6680 + 216 * BMI)
- Females : 9270 * TBW / (8780 + 244 * BMI)


> **Key References**:
> - [Pai MP, Bearden DT. *Pharmacotherapy.* 2012.](https://doi.org/10.1592/phco.27.8.1081) (Obesity dosing)
>- [Janmahasatian S, et al. *Clin Pharmacokinet.* 2012.](https://doi.org/10.2165/00003088-200544100-00004) (LBW formula)


---

## **II - Renal Function Assessment**

### Serum Creatinine Interpretation

**Unit Standardization**:
- **US Convention**: mg/dL (multiply by 88.4 → μmol/L)
- **SI Convention**: μmol/L (divide by 88.4 → mg/dL)

**Reference Ranges** (KDIGO Guidelines):
- **Males**: 0.7-1.3 mg/dL (62-115 μmol/L)
- **Females**: 0.6-1.1 mg/dL (53-97 μmol/L)

### **Custom Renal Clearance Option**

#### **When to Use**
- **Measured creatinine clearance** available
- **24-hour urine collection** done recently  
- **Significant discrepancy** between calculated and clinical picture
- **Post-kidney transplant** patients

#### **⚠️ Use With Caution**
- Models were developed using **calculated clearance**
- **Custom values** may modify predicted value.


---

## 💊 **III - Optional: Measured Drug Concentrations**

### 🩸 **When You Have TDM Results**

#### **How to Use**
- Enter **last measured concentration**
- Use **trough levels/Steady State concentration** 
- Ensure **steady state if possible** (>5 half-lives)


#### **Interpretation Help**
- **Higher than expected**: Reduce dose or check kidney function
- **Lower than expected**: Increase dose or check compliance
- **Variable levels**: Check sampling times and kidney function

> **Note**: These are general ranges - individualize based on infection severity and patient factors!

---


## ✅ **Quick Reference Checklist**

### **Before Each Calculation**
- [ ] **Height in centimeters** ✓
- [ ] **Weight in kilograms** ✓  
- [ ] **Creatinine units correct** ✓
- [ ] **Most recent values used** ✓
- [ ] **Clinical context considered** ✓


---

> **Remember**: The app provides dosing guidance, but your clinical assessment of the patient is irreplaceable. When in doubt, start conservatively and monitor closely!
