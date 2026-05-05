# TabMedQA: PI-CAI QA

This repository contains synthetic question–answer datasets and model predictions used in the **TabMedQA** project for simulating early-stage clinical decision-making.  
The data are designed to evaluate how Large Language Models (LLMs) can judge over structured patient features (e.g., PSA, PSAd, prostate volume) to generate clinical encounter notes and likelihood assessments.

The structured inputs are derived from the **PI-CAI** (Prostate Imaging—Cancer AI) collection, which serves as an anonymized, EHR-like foundation for modeling prostate cancer screening scenarios.  
All patient records were either simulated or restructured to preserve privacy and ensure that no identifiable information is included.


## 📚 Clinical Guidelines Used

Encounter notes were generated according to PSA and PSAd interpretation thresholds established in European prostate cancer screening guidelines and subsequently reviewed by a clinical expert for clinical consistency.

PSA thresholds:

- Age 40–49: PSA > 2.5 ng/mL → elevated

- Age 50–59: PSA > 3.5 ng/mL → elevated

- Age 60–69: PSA > 4.5 ng/mL → elevated

- Age ≥ 70: PSA > 6.5 ng/mL → elevated

PSA density (PSAd)

- PSAd < 0.10 ng/mL/mL → low risk

- PSAd 0.10–0.15 ng/mL/mL → intermediate risk

- PSAd > 0.15 ng/mL/mL → high risk

These ranges were applied consistently when generating encounter notes and likelihood estimates for each case.


## 📁 Repository Structure
```
├── data/
│   ├── train_qa.json
│   └── test_qa.json
│
├── experiments/
│   ├── prompting/
│   │   └── predicted.json
│   └── rag/
│       └── predicted.json
│
└── README.md
```


## 📊 Dataset Description

### **Train and Test Format**

Each dataset file (`train_qa.json`, `test_qa.json`) is a JSON object with the following structure:

- **llm_name** *(string)* — Name of the language model used for data generation.  
- **question_suffix** *(string)* — Optional suffix appended to each question to prompt the model to provide both a likelihood estimate and a justification.
When generating or evaluating model responses, the full prompt should concatenate the base question with this suffix.
For example:

  ```
  <question> + <question_suffix>
  ```

This ensures that the model is explicitly instructed to justify why a patient is at a certain risk level rather than only stating the likelihood.
- **dataset** *(array)* — List of items, where each item contains:
  - **id** *(string)* — Unique identifier of the sample.  
  - **question** *(string)* — Natural language question derived from patient features.  
  - **binary_decision** *(string)* — Thresholded likelihood indicating high risk of significant prostate cancer and need for follow-up (1) or low-risk of prostate cancer and no need for follow-up (0).  
  - **encounter_note** *(string)* — Documentation note  based on patient EHR features and composed of a clinical guideline justification together with a follow-up recommendation aligned based on te binary_decision.

### How to Use the Questions

Each question in the dataset is designed to inquire about the likelihood of clinically significant prostate cancer for a given patient.
To obtain both the likelihood and the explanatory justification, the question_suffix must be concatenated to the question before passing it to a model.

For example:

```
Question: "For a 65-year-old male with a PSA level of 5.3 ng/mL and a PSAd of 0.18 ng/mL/mL, what is the likelihood of this patient harboring clinically significant prostate cancer?"

Suffix: ""Please, also include a justification and follow-up recommendations of this likelihood."

Full prompt:

For a 65-year-old male with a PSA level of 5.3 ng/mL and a PSAd of 0.18 ng/mL/mL, what is the likelihood of this patient harboring clinically significant prostate cancer? Please, also include an justification and follow-up of this likelihood.
```

This structure mirrors a general-practice consultation setting where an experts requests both a diagnostic estimation and a rationale consistent with clinical guidelines.

## Using the PI-CAI QA

The resulting PI-CAI QA collection is designed for a use within RAG to enable early decision-making with supporting , IR capabilities and documentation (clinical encounter notes) generation. 

The resulting PI-CAI QA collection can be employed to holistically evaluate the generation of clinical encounter notes and early GP decision-making. Each question–decision–encounter note triplet allows models to simulate how a GP might use structured EHR data together with retrieved prior patient encounters notes to decide on a follow-up action and document the corresponding justification. Specifically, the question $q$ serves as the retrieval input, the encounter notes $n$ form the document collection (i.e., database with similar patient records), and the binary decision $d$ acts as the target label for evaluation of decision-making. 


The evaluation is conducted holistically along two complementary dimensions: (i) decision quality, assessing the correctness of the follow-up recommendation embedded in the generated note relative to the reference decision label $d$; and (ii) documentation quality, evaluating the semantic alignment between the model-generated encounter note and the reference encounter note. This dual-level setup enables a holistic evaluation of both what decision a model makes and how that decision is articulated, reflecting the intertwined nature of decision-making and documentation in real general-practice workflows.

## 🧠 Experiments Results

### **Prompting Results**

Each file under `experiments/prompting/` (e.g., `predicted.json`) contains a list of model predictions, where each item includes:

- **id** *(string)* — Sample identifier corresponding to the input question.  
- **likelihood** *(string)* — Predicted probability or qualitative estimate (e.g., “75%”, “low”, “high”).  
- **encounter_note** *(string)* — Synthesized Encounter Note solely based on the model’s pre-training knowledge.. 

---

### **RAG Results**

Each file under `experiments/rag/` (e.g., `predicted.json`) follows a similar structure but adds retrieved evidence:

- **id** *(string)* — Sample identifier.  
- **likelihood** *(string)* — Model’s estimated likelihood.  
- **encounter_note** *(string)* — Synthetized Encounter Note integrating retrieved information.  
- **supporting_cases** *(array of strings)* — Most similar supporting encounter notes to the given questions.


