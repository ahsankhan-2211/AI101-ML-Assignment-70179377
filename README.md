# AI101-ML-Assignment-70179377

## Student Information

| Field | Value |
|---|---|
| **Name** | Ahsan Shafique Khan |
| **Roll No.** | 70179377 |
| **Section** | A |
| **Course** | Introduction to Artificial Intelligence (AI-101), Fall 2026 |
| **Instructor** | Dr. Muhammad Awais |
| **University** | The University of Lahore, Department of Intelligent Systems |

---

## Graded Tasks (3 — one per pool)

| Pool | Task ID | Task Title | Notebook | Report |
|---|---|---|---|---|
| A | **A1** | Breast Cancer Diagnosis | [A1_notebook.ipynb](A1_Breast_Cancer/A1_notebook.ipynb) | [70179377_A1_Report.pdf](A1_Breast_Cancer/report/70179377_A1_Report.pdf) |
| B | **B1** | Detecting Fraudulent Job Postings | [B1_notebook.ipynb](B1_Fake_Job_Postings/B1_notebook.ipynb) | [70179377_B1_Report.pdf](B1_Fake_Job_Postings/report/70179377_B1_Report.pdf) |
| C | **C2** | Abstractive News Summarisation | [C2_notebook.ipynb](C2_News_Summarisation/C2_notebook.ipynb) | [70179377_C2_Report.pdf](C2_News_Summarisation/report/70179377_C2_Report.pdf) |

---

## Bonus Tasks (All 9)

| Pool | Task ID | Task Title | Notebook | Report |
|---|---|---|---|---|
| A | **A2** | Concrete Compressive Strength | [A2_notebook.ipynb](A2_Concrete_Strength/A2_notebook.ipynb) | [70179377_A2_Report.pdf](A2_Concrete_Strength/report/70179377_A2_Report.pdf) |
| A | **A3** | Dry Bean Variety Recognition | [A3_notebook.ipynb](A3_Dry_Bean/A3_notebook.ipynb) | [70179377_A3_Report.pdf](A3_Dry_Bean/report/70179377_A3_Report.pdf) |
| B | **B2** | Wine Critic Score Prediction | [B2_notebook.ipynb](B2_Wine_Reviews/B2_notebook.ipynb) | [70179377_B2_Report.pdf](B2_Wine_Reviews/report/70179377_B2_Report.pdf) |
| B | **B3** | Clothing Review Star Ratings | [B3_notebook.ipynb](B3_Clothing_Reviews/B3_notebook.ipynb) | [70179377_B3_Report.pdf](B3_Clothing_Reviews/report/70179377_B3_Report.pdf) |
| C | **C1** | English→Urdu Translation | [C1_notebook.ipynb](C1_EN_UR_Translation/C1_notebook.ipynb) | [70179377_C1_Report.pdf](C1_EN_UR_Translation/report/70179377_C1_Report.pdf) |
| C | **C3** | Image Captioning | [C3_notebook.ipynb](C3_Image_Captioning/C3_notebook.ipynb) | [70179377_C3_Report.pdf](C3_Image_Captioning/report/70179377_C3_Report.pdf) |

---

## How to Run the Code

### Prerequisites

```bash
pip install -r requirements.txt
```

### Environment

- Python 3.11+ (Anaconda recommended)
- All notebooks are self-contained and run top-to-bottom
- Random seed: **42** (fixed throughout all tasks)

### Running a Notebook

```bash
cd AI101-ML-Assignment-70179377
jupyter notebook A1_Breast_Cancer/A1_notebook.ipynb
```

> **Note on Datasets:** Datasets are not committed to this repository (files > 50 MB). Each task folder contains a `data/README.md` explaining how to download the data.

### Compute Notes

- **Pool A & B tasks**: Run locally on a standard laptop (< 5 min each)
- **Pool C tasks**: Trained on Google Colab with T4 GPU. Download the executed notebook and find training details inside each notebook.

---

## Repository Structure

```
AI101-ML-Assignment-70179377/
├── README.md
├── AI_DISCLOSURE.md
├── requirements.txt
├── .gitignore
├── A1_Breast_Cancer/
│   ├── A1_notebook.ipynb
│   ├── figures/
│   ├── report/
│   │   ├── 70179377_A1_Report.pdf
│   │   └── source/
│   └── data/README.md
├── A2_Concrete_Strength/     (same layout)
├── A3_Dry_Bean/              (same layout)
├── B1_Fake_Job_Postings/     (same layout)
├── B2_Wine_Reviews/          (same layout)
├── B3_Clothing_Reviews/      (same layout)
├── C1_EN_UR_Translation/     (same layout)
├── C2_News_Summarisation/    (same layout)
└── C3_Image_Captioning/      (same layout)
```

---

*Submitted by Ahsan Shafique Khan (70179377) | AI-101 ML Assignment | Fall 2026*
