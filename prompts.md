# 🏥 Zero-Shot Prompts for Hospital Operations
### Lab 1.2 | Prompt Engineering, AI & Machine Learning | CLO02

## Project overview
This collection contains five reusable zero-shot prompts for common hospital front-office and operations tasks. Each strong prompt follows the **R-T-C-F-C** structure:

- **R — Role:** Define the AI's role.
- **T — Task:** State the exact task.
- **C — Context:** Provide the hospital and audience context.
- **F — Format:** Specify the required output structure and length.
- **C — Constraints:** State what the AI must avoid or preserve.

> **How to use:** Run each weak prompt first, then run the corresponding strong prompt with the same AI tool and same input. Compare the outputs and record actual scores in `Zero_Shot_Prompt_Log.xlsx`.

---

## Task 1: Explain Bed Occupancy Rate

**Weak prompt:**

```text
Explain bed occupancy rate.
```

**Strong prompt (R-T-C-F-C):**

```text
Role: Act as a hospital operations trainer.

Task: Explain bed occupancy rate to a newly appointed hospital front-desk employee.

Context: The employee works in a 300-bed multispecialty hospital in Punjab and has no previous hospital management experience.

Format: Explain in simple English using bullet points, one formula and one worked example. Keep the explanation under 150 words.

Constraints: Avoid complex medical terminology. Clearly distinguish occupied beds from available beds. Do not invent hospital-specific figures; label any example numbers as illustrative.
```

**What changed:** Added a clear teaching role, beginner-level audience and hospital context; requested a formula and worked example; limited length and prevented confusion between occupied and available beds.

---

## Task 2: Summarise a Public NABH News Paragraph

**Weak prompt:**

```text
Summarize NABH news.
```

**Strong prompt (R-T-C-F-C):**

```text
Role: Act as a healthcare quality analyst.

Task: Summarise the public news paragraph about NABH provided below.

Context: The summary is for MBA Healthcare Management students learning about hospital quality and accreditation.

Format: Provide a short title, five key bullet points and a one-sentence takeaway. Keep the summary within 120 words.

Constraints: Use only information stated in the paragraph. Do not add outside facts, assume that accreditation guarantees perfect care, or invent dates, statistics or claims. If the paragraph is missing, ask me to paste it.

News paragraph:
[PASTE THE PUBLIC NABH NEWS PARAGRAPH HERE]
```

**What changed:** Specified the analyst role, learner audience, concise structure and word limit; required faithful summarisation without adding unsupported facts.

---

## Task 3: Classify a Patient Complaint

**Weak prompt:**

```text
Classify this patient complaint.
```

**Strong prompt (R-T-C-F-C):**

```text
Role: Act as a hospital patient-experience analyst.

Task: Classify the patient complaint into exactly one primary category:
- Billing
- Waiting Time
- Staff Behaviour
- Cleanliness

Context: A multispecialty hospital receives patient feedback and needs consistent complaint categorisation for service-quality monitoring.

Format: Return a compact table with three columns: Complaint, Category, Reason. Add one practical next action after the table.

Constraints: Choose only from the four categories. Do not infer details that are not stated. If the complaint genuinely fits more than one category or is unclear, select the strongest primary category and briefly flag the ambiguity.

Complaint:
"The patient waited 90 minutes before meeting the doctor." 
```

**What changed:** Defined the allowed labels, output table, operational purpose and rules against unsupported assumptions; added a way to flag ambiguity.

---

## Task 4: Translate Pre-surgery Fasting Instruction

**Weak prompt:**

```text
Translate fasting instructions into Hindi.
```

**Strong prompt (R-T-C-F-C):**

```text
Role: Act as a hospital patient-communication assistant.

Task: Translate the pre-surgery fasting instruction below into simple, respectful Hindi that a patient and family member can understand.

Context: The instruction is for a patient preparing for surgery in an Indian hospital.

Format: Give the Hindi translation in short bullet points. Keep the original timings and conditions exactly as written.

Constraints: Do not add, remove or change any medical instruction, fasting duration or timing. Do not provide additional medical advice. If the source instruction does not specify a fasting duration or is ambiguous, preserve that ambiguity and advise the patient to confirm the exact instructions with their anaesthesia or surgical team.

Instruction:
"Do not eat solid food for the period specified by your anaesthesia team before surgery." 
```

**What changed:** Added patient-friendly audience and respectful language; preserved clinical meaning and timings; prevented the model from inventing fasting durations or advice.

---

## Task 5: Draft Email to TPA for Delayed Cashless Claim

**Weak prompt:**

```text
Write an email to TPA.
```

**Strong prompt (R-T-C-F-C):**

```text
Role: Act as a hospital insurance-desk executive.

Task: Draft a polite, professional email to a Third Party Administrator (TPA) requesting an update on a delayed cashless claim approval.

Context: A patient is admitted to a 300-bed multispecialty hospital. The cashless claim approval is pending, and the hospital insurance desk needs a status update to coordinate the next steps.

Format: Include a clear subject line, greeting, brief explanation of the pending approval, request for current status and any pending documents, a polite closing, and placeholders for patient name, UHID, claim/reference number, admission date and hospital contact details.

Constraints: Do not invent patient identifiers, claim numbers, dates, amounts, diagnosis or policy details. Do not disclose unnecessary patient information. Keep the tone courteous and avoid threatening language.
```

**What changed:** Defined the sender's role, purpose and context; specified a complete email structure; used placeholders and privacy constraints instead of inventing sensitive claim details.

---

## 📊 Evaluation
Score each output from 1 to 5 using the same rubric:

| Score | Meaning |
|---:|---|
| 1 | Poor — inaccurate, incomplete or unusable |
| 2 | Weak — major gaps or unclear output |
| 3 | Adequate — partly useful, but needs edits |
| 4 | Good — clear and mostly complete |
| 5 | Excellent — accurate, relevant and ready with minimal editing |

Use the Excel prompt log to calculate the average weak-prompt and strong-prompt scores. Do not invent scores; rate the actual outputs you receive.

## ⚠️ Responsible-use notes
- Treat bed occupancy examples as illustrative unless real hospital data is supplied.
- Summarise NABH news only from the paragraph provided; do not invent accreditation claims.
- Complaint classification supports service monitoring and does not replace investigation.
- Patient fasting instructions must be approved by the treating/anaesthesia team. Never invent or alter fasting times.
- TPA emails must use placeholders for patient and claim identifiers. Share only necessary information through approved hospital channels.

## 🧰 Tools
ChatGPT or Claude • Google Sheets • Google Docs • GitHub

## 🎓 Learning outcome
Practised writing structured zero-shot prompts, controlling output format and constraints, and documenting prompt performance through a prompt log.

**Course:** Prompt Engineering, AI & Machine Learning  
**Program:** MBA Healthcare Management  
**Institution:** Chitkara Business School, Chitkara University  
**Lab:** 1.2 — Zero-Shot Sprint for Hospital Operations  
**Author:** Athrv Arora
