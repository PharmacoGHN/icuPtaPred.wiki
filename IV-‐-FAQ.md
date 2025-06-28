# <u> <b> Clinical Application FAQs </u> </b>


### **I - Model Selection and Validation**

<details>
<summary> ▶️ <b> How are population PK models validated for clinical use? </b> </summary>

**A:** Models undergo internal validation (bootstrap, visual predictive checks) and external validation in independent patient cohorts.  
Key metrics include low prediction bias <15%, good precision (CV), and goodness-of-fit.  
Published models in the application meet these criteria.

</details>

---

### **II - Clinical Decision-Making**

<details>
<summary> ▶️ <b> What anthropometric parameters should be used in obese patients? </b> </summary>

**A:** There is no need to chose the right weight, it is automatically calculated based on the best weight descriptor used in the model. Everything is handled by the software.

</details>

---
### **III - Result Interpretation Questions**

<details> 
<summary> ▶️ <b> What PTA percentage should I aim for? </b> </summary>

**A:** Generally aim for ≥90% PTA for serious infections. Some situations may accept 80-90%, while others (immunocompromised patients, CNS infections) may require higher targets. The 90% threshold is shown as a red line on graphs.

</details>

<details>
<summary> ▶️ <b> What does the confidence interval tell me? </b> </summary>

**A:** The confidence interval (shaded area around the PTA curve) represents variability observed for concentrations. Wider intervals indicate more variability. If unsure, or patient seems not responding despite having good predicted concentrations, consider Therapeutic Drug monitoring.
</details>

<details>
<summary> ▶️ <b> My PTA is >90% but the CFR is low. What does this mean? </b> </summary>

**A:** PTA is calculated at a specific MIC, while CFR considers the entire MIC distribution for that bacteria. Low CFR with good PTA suggests the population contains many resistant isolates with higher MICs than your target.
</details>

<details>
<summary> ▶️ <b> Should I always choose the highest dose if it gives better PTA? </b> </summary>

**A:** No. Balance efficacy with safety, considering maximum recommended doses, patient tolerance, and potential toxicity. Sometimes the benefit of higher doses is marginal and not worth the increased risk.
</details>

---

### **IV - Clinical Application Questions**

<details>
<summary> ▶️ <b> Can I use this for oral step-down therapy? </b> </summary>

**A:** No. This tool is designed for intravenous beta-lactam therapy only. Oral bioavailability and absorption factors are not included in the models.

</details>

<details>
<summary> ▶️ <b> What if my institution's guidelines recommend different doses? </b> </summary>

**A:** Institutional guidelines should generally take precedence, as they account for local resistance patterns and patient populations. Use this tool to understand the pharmacokinetic rationale and discuss discrepancies with your antimicrobial stewardship team.

</details>

<details>
<summary> ▶️ <b> How do I document my use of this tool? </b> </summary>

**A:** Document key inputs (patient parameters, selected dose) and results (PTA at relevant MIC) in your clinical notes. Include your clinical rationale for the final dosing decision and plans for monitoring.

</details>

---

### **V - Troubleshooting**

<details>
<summary> ▶️ <b> The application won't load or crashes. What should I do? </b> </summary>

**A:** Try:
1. Refreshing your browser
2. Clearing browser cache
3. Using a different browser
4. Checking your internet connection
5. Reporting the issue via the GitHub link

</details>

<details>
<summary> ▶️ <b> My inputs seem correct but I get an error message. Why? </b> </summary>

**A:** Check that:
- All required fields are completed
- Values are within reasonable physiological ranges
- Units are correct (weight in kg, height in cm, dose in g)
- Your browser supports the application

</details>

<details>
<summary> ▶️ <b> The results seem clinically unreasonable. What should I do? </b> </summary>

**A:** Double-check all inputs for errors. Consider whether your patient characteristics are within the model validation range. If results still seem inappropriate, consult with a clinical pharmacist or use alternative dosing methods.

</details>

<details>
<summary> ▶️ <b> Can I save my results or print them? </b> </summary>

**A:** Use your browser's print function or screenshot capabilities to save results. Consider documenting key findings in your clinical notes for permanent record-keeping.

</details>

---

### **VI - Advanced Usage Questions**

<details>
<summary> ▶️ <b> Can I use this tool for Intermittent infusions? </b> </summary>

**A:** No. The current version focuses on continuous infusions only at the moment.

</details>

<details>
<summary> ▶️ <b> How do I account for drug interactions? </b> </summary>

**A:** The tool doesn't explicitly model drug interactions. Consider interactions that might affect renal function, protein binding, or distribution volume, and adjust inputs accordingly or seek expert consultation.

</details>

<details>
<summary> ▶️ <b> Can I use this for combination therapy? </b> </summary>

**A:** The tool models individual antibiotics only. For combination therapy (e.g., beta-lactam plus aminoglycoside), optimize each component separately and consider potential synergistic effects in your clinical decision-making.

</details>

<details>
<summary> ▶️ <b> What about therapeutic drug monitoring (TDM)? </b> </summary>

**A:** TDM can provide actual drug levels to validate or adjust predictions. If TDM is available, use measured levels to guide further dosing decisions and compare with predicted levels for model validation.

</details>

---

### **VII - Data and Updates Questions**

<details>
<summary> ▶️ <b> How current are the MIC distributions? </b> </summary>

**A:** MIC distributions is always up to date. MIC information are direclty taken from the EUCAST API. However, they may not reflect your local resistance patterns. Consider local antibiograms when interpreting results.

</details>

<details>
<summary> ▶️ <b> Will new antibiotics be added? </b> </summary>

**A:** Yes. The development team continuously evaluates new antibiotics and models for inclusion. Check the changelog for updates, or suggest additions via the GitHub issue reporting system, or direct contact using the contact mail.

</details>

<details>
<summary> ▶️ <b> How can I report bugs or suggest improvements? </b> </summary>

**A:** Use the GitHub issue link available in the application. Provide detailed information about the problem or suggestion, including screenshots if relevant. You can also report bug via the mail contact.

</details>

<details>
<summary> ▶️ <b> Is my data stored or transmitted? </b> </summary>

**A:** The application runs in your browser and doesn't store or transmit patient data. All calculations are performed locally, ensuring patient privacy and data security.

</details>

---

### **VIII - Training and Support Questions**

<details>
<summary> ▶️ <b> Do I need special training to use this tool? </b> </summary>

**A:** Basic understanding of pharmacokinetics, pharmacodynamics, and antimicrobial therapy is helpful. Consider attending training sessions if offered by your institution or consulting with clinical pharmacists for guidance.

</details>

<details>
<summary> ▶️ <b> Where can I learn more about PK/PD principles? </b> </summary>

**A:** Consult clinical pharmacology textbooks, antimicrobial therapy guidelines, or continuing education programs. Many pharmacy and infectious disease organizations offer relevant educational resources.

</details>

<details>
<summary> ▶️ <b> Can I use this tool for teaching? </b> </summary>

**A:** Yes, the tool can be valuable for education about PK/PD principles and antimicrobial dosing. Use it to demonstrate concepts like PTA, dose optimization, and the impact of patient factors on drug exposure. You can cite the publication and the website.

</details>

---

> Remember: When in doubt, always consult with clinical experts and follow your institutional guidelines. This tool is designed to support, not replace, clinical expertise and judgment.
