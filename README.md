# 🏥 Zero-Shot Prompts for Hospital Operations
### 🤖 Applying Prompt Engineering in Healthcare Management

**Course:** Prompt Engineering, AI & Machine Learning  
**Program:** MBA Healthcare Management  
**Institution:** Chitkara Business School, Chitkara University  
**Day:** Day 1 – Zero-Shot Prompting  
**Author:** Athrv Arora

---

## 🌟 Project Overview

Zero-shot prompting is a Prompt Engineering technique in which an AI model is given a task without any prior examples.

In this project, I explored how clear and structured instructions can help AI perform different hospital operations and administrative tasks.

I used the **R-T-C-F-C framework** to design effective prompts and compared weak prompts with strong prompts to understand how prompt quality affects AI-generated outputs.

### 🧠 What is R-T-C-F-C?

| Component | Meaning | Purpose |
|---|---|---|
| 🎭 R | Role | Define who the AI should act as. |
| 🎯 T | Task | Clearly explain what the AI needs to do. |
| 🏥 C | Context | Provide relevant hospital-related information. |
| 📝 F | Format | Specify the expected output structure. |
| 🚫 C | Constraints | Define limitations and rules to follow. |

---

## 🎯 The Five Hospital Operations Tasks

I designed and tested five zero-shot prompting tasks based on practical healthcare management scenarios.

| No. | Task | Weak Prompt | Strong Prompt |
|---|---|---|---|
| 1 | Bed Occupancy Rate | Explain bed occupancy rate. | Explain bed occupancy rate to front-desk staff using simple language, a formula, and a practical hospital example. |
| 2 | NABH News Summary | Summarise this news. | Summarise the given NABH-related news paragraph into five important points using simple language for MBA Healthcare Management students. |
| 3 | Patient Complaint Classification | Classify this complaint. | Act as a hospital operations manager and classify the patient complaint into a suitable category with High, Medium, or Low priority and a brief reason. |
| 4 | Medical Instruction Translation | Translate into Hindi. | Translate the given fasting instructions into simple, patient-friendly Hindi or Punjabi while preserving the original medical meaning and timings. |
| 5 | TPA Email Drafting | Write an email to TPA. | Act as a hospital billing executive and draft a professional email to a Third-Party Administrator (TPA) regarding a delayed insurance claim. Include a subject, claim details, reason for follow-up, and request for an update. |

---

## 📊 Weak vs Strong Prompt Evaluation

Each prompt was evaluated on a scale of 1 to 5 based on clarity, relevance, accuracy, completeness, and output format.

| Task | Weak Score | Strong Score |
|---|---:|---:|
| Explain Bed Occupancy Rate | ___ / 5 | ___ / 5 |
| Summarise NABH News | ___ / 5 | ___ / 5 |
| Classify Patient Complaint | ___ / 5 | ___ / 5 |
| Translate Fasting Instructions | ___ / 5 | ___ / 5 |
| Email TPA About Delayed Claim | ___ / 5 | ___ / 5 |

*Note: Scores should be filled in after testing both prompts using the same AI model.*

---

## ⭐ Best Strong Prompt – Patient Complaint Classification

One of my strongest prompts was designed for classifying patient complaints in hospital operations.

**Prompt:**

> **Role:** You are an experienced Hospital Operations Manager.
>
> **Task:** Analyse and classify the given patient complaint.
>
> **Context:** A multispeciality hospital receives different complaints related to waiting time, staff behaviour, billing, cleanliness, facilities, and patient services.
>
> **Format:** Provide the output in the following structure:
> - Category: Relevant complaint category
> - Priority: High / Medium / Low
> - Reason: One-line explanation
> - Suggested Action: One practical corrective action.
>
> **Constraints:**
> - Use only the information provided in the complaint.
> - Do not assume additional facts.
> - Keep the response short and professional.
> - Assign priority according to the potential impact on patient safety and hospital services.
>
> **Input:** Patient complains that the discharge process took 4 hours.

---

## 📚 What I Learned

- Learned that zero-shot prompting allows AI to perform tasks without providing examples.
- Understood how the R-T-C-F-C framework improves prompt clarity and output quality.
- Discovered that specific roles, context, formats, and constraints help generate more accurate and relevant healthcare-related responses.
- Understood the importance of comparing weak and strong prompts through systematic evaluation.

---

## 📂 Project Files

| File Name | Description |
|---|---|
| 📄 `prompts.md` | Collection of all five strong zero-shot prompts, ready to reuse. |
| 📊 `Zero_Shot_Prompt_Log.xlsx` | Excel sheet containing weak vs strong prompt comparisons and evaluation scores. |

---

## 🛠️ Tools & Technologies

- 🤖 ChatGPT – AI-generated responses and prompt testing.
- 🧠 Prompt Engineering – Zero-shot prompting techniques.
- 📊 Microsoft Excel – Prompt evaluation and logging.
- 🏥 Healthcare Operations – Real-world hospital administrative scenarios.

---

## 🎓 Skills Demonstrated

- Zero-Shot Prompting
- R-T-C-F-C Framework
- Prompt Design and Optimisation
- Healthcare Administration
- Hospital Operations Management
- Patient Complaint Classification
- Medical Communication
- Prompt Evaluation and Logging

**Course Learning Outcome:** CLO02

---

## 🤖 AI Usage Declaration

AI-generated outputs were created using **ChatGPT**.

The prompts were designed and tested as part of my learning activity. Prompt comparisons and evaluation scores were recorded by me.

---

## 🚀 Future Scope

Zero-shot prompting can be extended to several hospital management activities:

- Automated patient complaint analysis.
- OPD waiting-time explanation.
- Discharge delay classification.
- Insurance claim follow-up communication.
- Hospital performance reporting.
- Patient feedback summarisation.

---

### 🙌 Final Takeaway

**"Better instructions lead to better AI responses."**

This activity helped me understand how Prompt Engineering can support hospital administration, improve communication, and simplify routine healthcare management tasks.

#ZeroShotPrompting #PromptEngineering #HealthcareAI #HospitalOperations #MBAHealthcareManagement #ChitkaraUniversity #ArtificialIntelligence #GenerativeAI #ChatGPT #HealthcareInnovation
