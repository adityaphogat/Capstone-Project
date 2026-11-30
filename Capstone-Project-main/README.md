# Mini AI Cybersecurity Assistant (Capstone Project)

**Course:** ENSP355 – AI in Cyber Security  
**Institution:** K.R. Mangalam University  
**Student:** Aditya  
**Roll No.:** 2401010245  

---

## Overview
An integrated, explainable AI cybersecurity assistant built in Python / Jupyter Notebook for **Capstone Lab Assignment 5**. 

The assistant evaluates security events using a multi-layer defense workflow:
1. **Rule-Based Threat Detector:** Scans messages for phishing, malware, and ransomware keywords.
2. **Machine Learning & Neural Network:** Uses a **Decision Tree** and an **MLP Neural Network** on login telemetry (`failed_logins`, `login_hour`, `new_device`, `download_mb`) to detect anomalous behavior.
3. **Privacy Masking:** Obfuscates sensitive identifiers (IPs, account numbers, emails) using regex before displaying or saving results.
4. **Explainability & Risk Scoring:** Flags numeric threshold breaches (e.g., downloads ≥ 500 MB, off-hour logins), assigns a risk level (**Low**, **Medium**, **High**), and mandates human analyst review for high-risk or conflicting cases without taking automatic punitive actions.

---

## Project Structure & Deliverables

| File | Description |
| :--- | :--- |
| `Mini_AI_Cybersecurity_Assistant.ipynb` | Fully executed notebook with all outputs, tables, and plots. |
| `Capstone_Report.pdf` | 3-page practical report with workflow, metrics, visual charts, and viva answers. |
| `Capstone_Demo_Presentation.pptx` | 5-slide live demonstration slide deck. |
| `Capstone_Report.md` | Full markdown version of the practical report. |
| `messages.csv` | Synthetic dataset of security communications (Safe, Phishing, Malware, Ransomware). |
| `login_activity.csv` | Synthetic dataset of authentication logs and features. |
| `final_combined_results.csv` | Exported evaluation results across the 5 required demonstration scenarios. |
| `Responsible_Use_Checklist.md` | Completed safety, privacy, and responsible AI governance checklist. |
| `Individual_Contribution_Statement_Template.md` | Individual work contribution declaration. |
| `requirements.txt` | Python library dependencies. |

---

## Quick Start

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
2. **Run notebook:**
   Open and run `Mini_AI_Cybersecurity_Assistant.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab.

---

## Demonstration Scenarios

- **Scenario 1:** Normal message + normal login → **Low Risk** (Routine monitoring)
- **Scenario 2:** Urgent verification message → **Medium Risk** (Phishing indicator; verify via official channel)
- **Scenario 3:** Repeated failed logins on a new device → **High Risk** (Analyst review required)
- **Scenario 4:** Large download at unusual time → **High Risk** (Data exfiltration indicator; analyst review required)
- **Scenario 5:** Ransomware indicator with normal login → **High Risk** (Critical threat & model conflict; immediate human review)
