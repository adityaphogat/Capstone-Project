# Lab Practical Report: Mini AI Cybersecurity Assistant (Capstone Assignment 5)

**Course:** ENSP355 – AI in Cyber Security  
**Institution:** K.R. Mangalam University, Gurugram  
**School:** School of Engineering & Technology (Department of CSE)  
**Student Name:** Aditya  
**Roll No.:** 2401010245  
**Semester / Batch:** 2026–2027  
**Faculty / Instructor:** Course Instructor  
**Date of Submission:** 29-11-2026  
**Course Outcomes Covered:** CO1, CO2, CO3, CO4, CO5 (Bloom's Level: L3 - Apply, L6 - Create)

---

## 1. Aim and Problem Statement

### Aim
To build and test a **Mini AI Cybersecurity Assistant** in Python / Google Colab that detects suspicious keywords in messages using rules, analyzes login records with a Decision Tree and a small Neural Network, masks sensitive personal details (IP, account ID, email), explains its findings, and flags high-risk cases for human analyst review.

### Problem Statement
In security monitoring, analysts receive a large number of alerts every day, including potential phishing emails and unusual login attempts. Checking every event by hand is too slow, but relying completely on automated AI to block users can cause problems when the model makes a mistake (false positive), such as locking out an employee working late. 

The goal of this lab project is to create an integrated assistant that:
1. Takes a sample message and login activity record.
2. Anonymizes sensitive identifiers (PII) before showing or saving data.
3. Checks messages for phishing, malware, or ransomware keywords.
4. Uses a Decision Tree and a small Neural Network on login features to classify them as Normal or Suspicious.
5. Explains why a prediction was made using matched keywords, feature importance, and numeric thresholds.
6. Recommends a safe next step and sends high-risk or conflicting cases to a human analyst instead of taking automatic punitive action.

---

## 2. Four-Hour Lab Execution Plan

The project was executed in the lab following the structured 4-hour schedule:
- **0–30 min:** Reviewed the problem statement, lab safety guidelines, synthetic datasets, and planned the module pipeline.
- **30–75 min:** Loaded `messages.csv` and `login_activity.csv`, checked for missing values, wrote regex functions for masking, and built the keyword detection function.
- **75–130 min:** Prepared numeric features, split into train and test sets (75/25), trained a Decision Tree classifier, and plotted the confusion matrix and feature importance.
- **130–175 min:** Standardized features using `StandardScaler`, trained a Multi-Layer Perceptron (MLP) neural network, and compared its predictions with the Decision Tree.
- **175–215 min:** Built the explanation engine, set up numeric threshold rules (failed logins, unusual hour, download size), and wrote the human review escalation logic.
- **215–240 min:** Tested the 5 required scenarios, generated the risk bar chart, exported `final_combined_results.csv`, and verified the outputs.

---

## 3. Dataset Description & Privacy Masking

Two synthetic teaching datasets were used for this practical:
1. **`messages.csv` (12 rows):** Contains sample messages with columns `scenario_id`, `message`, and `category` (*Safe*, *Phishing*, *Malware*, *Ransomware*).
2. **`login_activity.csv` (12 rows):** Contains authentication records with columns `account_id`, `ip_address`, `email_address`, four numeric features (`failed_logins`, `login_hour`, `new_device`, `download_mb`), and the label (*Normal* vs *Suspicious*).

### Privacy Masking
To protect user privacy and avoid leaking real identifiers into logs or shared notebooks, regex-based masking functions were implemented:
- **Account ID:** Retains only the prefix and last two digits (`ACC-2001` → `ACC-***01`).
- **IP Address:** Obfuscates the host part (`192.168.1.10` → `192.168.xxx.xxx`).
- **Email Address:** Masks the username part (`user01@company.com` → `u***@example.test`).

---

## 4. Methodology and Modules

1. **Input & Privacy Module:** Reads the message text and login details, cleans missing values (using medians for numeric columns), and masks all identifiers before display.
2. **Rule-Based Threat Detector:** Checks text against word lists for common threat types:
   - *Phishing:* urgent, verify your account, click the link, suspension, account locked.
   - *Malware:* attachment, macro, install, payload, run script, trojan.
   - *Ransomware:* ransom, encrypted, bitcoin, restore access, pay now.
   Returns the matched words, category, and keyword count score.
3. **Decision Tree Classifier:** Trained on the 4 numeric features with `max_depth=3`. It gives simple, transparent if-then decision rules and calculates feature importance.
4. **Neural Network (MLP):** A small feedforward neural network trained on standardized features. Outputs a probability score between 0 and 1 using a sigmoid function.
5. **Explanation & Threshold Rules:** Checks if any threshold was crossed:
   - Failed logins ≥ 5
   - Unrecognized new device = 1
   - Login during unusual hours (before 06:00 or after 22:00)
   - Large download size ≥ 500 MB
6. **Risk Scoring & Recommendations:** Assigns risk as **Low**, **Medium**, or **High** based on warning votes from the rules, tree, and neural net. Recommends safe steps (e.g., verifying out-of-band) without automatically blocking accounts.
7. **Human Review Trigger:** Flags a case for analyst review if:
   - Risk is **High**
   - The Decision Tree and Neural Network disagree (*model conflict*)
   - Prediction confidence is below 70% (< 0.70)

---

## 5. Experimental Results and Observations

### Model Accuracy Comparison
| Model | Test Accuracy | Normal F1-Score | Suspicious F1-Score | Observations |
| :--- | :---: | :---: | :---: | :--- |
| **Decision Tree (max_depth=3)** | **1.00 (100%)** | 1.00 | 1.00 | Perfectly split test records using download size. |
| **Neural Network (MLP)** | **0.67 (66.7%)** | 0.67 | 0.67 | Lower accuracy because of the very small sample size. |

### Observations on Models
- The Decision Tree achieved 100% on the test split. Looking at the feature importance plot, `download_mb` had an importance of 1.0, meaning it was the clearest separator in this synthetic data.
- The Neural Network achieved 66.7%. Because neural networks usually need larger amounts of data to tune their weights, the small sample size made it less certain than the tree.
- Having both models is useful: when the models disagree (such as in Scenario 5), the system recognizes the uncertainty and marks `human_review = Yes` instead of relying on a single model's guess.

---

## 6. Demonstration Scenarios Tested

The assistant was evaluated on the 5 mandatory scenarios:

| ID | Test Scenario | Matched Keywords | Tree Prediction | NN Suspicious Prob | Risk | Human Review? | Recommended Safe Action |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **S1** | Normal message + normal login | None (Safe) | Normal | 0.000 | **Low** | No | Normal activity; continue regular monitoring. |
| **S2** | Urgent account-verification | urgent, verify, click, suspension | Normal | 0.000 | **Medium** | No | Treat cautiously; verify message via official channel. |
| **S3** | Failed logins on new device | None (Safe) | Suspicious | 0.999 | **High** | **Yes** | 6 failed logins at 2 AM on new device; preserve logs & escalate. |
| **S4** | Large download at unusual time | None (Safe) | Suspicious | 0.999 | **High** | **Yes** | 620 MB download at 11 PM; escalate to analyst for review. |
| **S5** | Conflicting / Ransomware case | ransom, encrypted, restore access | Normal | 0.002 | **High** | **Yes** | Ransomware terms detected with normal login; escalate immediately. |

---

## 7. Lab Discussion & Safety Rules

1. **Why use both rules and ML?** Keywords quickly catch known phishing or scam words, while ML models catch behavioral login anomalies that simple keywords cannot see.
2. **No automated punishment:** The assistant is designed as decision support. It never automatically bans accounts or deletes files because false positives can hurt legitimate users.
3. **Privacy protection:** All IP addresses, email IDs, and account numbers are masked before showing them on screen or saving them to CSV.
4. **Limitations:** The data used is synthetic for lab teaching. In a real-world enterprise system, models would need real network logs, continuous updates, and integration with live threat intelligence feeds.

---

## 8. Viva Questions & Student Answers

1. **Q: Why should we compare Decision Tree and Neural Network predictions?**  
   *A:* When both models agree, we have higher confidence in the output. When they disagree, it shows uncertainty and tells us that a human analyst should review the event.
2. **Q: What does feature importance tell us?**  
   *A:* It indicates which input feature contributed the most to the Decision Tree's decisions. In our notebook, `download_mb` had the highest importance.
3. **Q: Why is data masking necessary in cybersecurity logs?**  
   *A:* To protect user privacy and make sure personal details (like real IPs, emails, and account numbers) aren't leaked in screenshots, reports, or shared Colab notebooks.
4. **Q: What four fields should a responsible security alert contain?**  
   *A:* Masked entity identifier, evidence/reasons for the alert, risk severity level, and a recommended human action.
5. **Q: When should an alert be sent for human review?**  
   *A:* When risk is High, when the two models disagree, or when prediction confidence drops below 70%.

---

## 9. Conclusion

In this capstone lab practical, I successfully built and tested an integrated Mini AI Cybersecurity Assistant in Google Colab. The project demonstrated how rule-based threat detection, machine learning, and deep learning can work together with privacy masking and human review to evaluate cyber risks safely.

**Student Name:** Aditya  
**Roll Number:** 2401010245  
**Signature:** Aditya  
**Date:** 29-11-2026
