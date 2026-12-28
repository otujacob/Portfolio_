# Otu Samuel Jacob: Portfolio

**Digital Product Manager · Fintech · AI & Data**

From banking products to AI that explains itself.

I have 7 years of experience in financial services, across data analysis, mobile banking, POS acquiring and internet banking, and an MSc in Data Science & Big Data Analytics (Distinction) from Wrexham University. I am based in Liverpool, UK.

## What's in the portfolio

The site tells the story in chapters:

| Section | What you'll find |
|---|---|
| Case studies | Assay (flagship), RailSense, OpenBank Connect – independent product work |
| About | Who I am and how I work |
| Experience | Product roles at TAJBank, Ecobank Nigeria and FSDH Merchant Bank; data analysis at FirstBank |
| Research | My MSc dissertation, with an example of an explained fraud alert |
| Projects | Banking products, machine learning projects and MSc coursework |
| Skills | Product, delivery, data and AI skills |
| Education | Degrees and professional certifications |
| Contact | How to reach me |

## Dissertation

**Explainable AI with Human-in-the-Loop Feedback for Real-Time Fraud Detection in Nigerian Inter-Bank Payment Systems**

A fraud detection framework that explains each decision with SHAP and learns from analyst feedback. It was evaluated on synthetic transaction data, with the feedback loop simulated.

## Featured product management case studies

| Project | Case study | Evidence |
|---|---|---|
| **Assay – flagship AI product** | [Explainable fraud investigation & model governance](assay.html) | [Case study PDF](evidence/assay/Assay_AI_Product_Management_Case_Study.pdf) · [GitHub](https://github.com/otujacob/Assay) · [Supporting package](evidence/assay/Assay_AI_Product_Case_Study_Package.zip) |
| **RailSense** | [Intelligent payment orchestration](payments.html) | [Prototype](evidence/railsense/RailSense_Stage4_Prototype.html) · [Validation report](evidence/railsense/RailSense_Stage5_Product_Validation_Report.pdf) |
| **OpenBank Connect** | [Pay by Bank & receipt confirmation](openbank.html) | [Prototype](evidence/openbank/OpenBank_Connect_Prototype.html) · [Case study PDF](evidence/openbank/OpenBank_Connect_Portfolio_Case_Study.pdf) |

These independent projects use synthetic data and secondary research. They are not commercial launches, primary customer studies, real payment services or realised financial outcomes. Assay's frontend and targeted core QA were independently tested; the full backend and live runtime were not re-run. RailSense is an operations-first prototype, not an automatic payment router. Pay by Bank remains an offline mock.

## Machine learning and data projects

- **Digital Bank Churn Predictor:** [live demo](https://churn2predictor.streamlit.app/) · [code](https://github.com/otujacob/churn_predictor)
- **Credit Card Customer Churn** (group project, team lead): [code](https://github.com/otujacob/Credit-Card-Customer-Churn)
- **NYC Airbnb Geospatial Analysis:** [code](https://github.com/otujacob/Visualising-Geospatial-Data)

## Built with

The original [portfolio.html](portfolio.html) remains the single-page home, with three dedicated case pages, an evidence folder and a small companion stylesheet. Static HTML, CSS and JavaScript; Google Fonts. No build step. Open `portfolio.html` directly, or use `index.html` as a static host entry point. Case-study documents and synthetic prototypes are bundled; external code/demo links need internet access.

## Run it locally

```bash
git clone https://github.com/otujacob/Portfolio_.git
cd Portfolio_
```

Then open `portfolio.html` in your browser.

## Contact

- Email: otujacob4@gmail.com
- LinkedIn: [linkedin.com/in/otu-jacob](https://www.linkedin.com/in/otu-jacob)

## Stage 7 – comparative product evaluation (28 December 2026)
Assay remains the flagship. This update adds 19,200 generated cases across three separate studies (not a pooled performance measure). 
| Product | Paired cases | Candidate agreement | Weak reference | Critical safety decision |
|---|---:|---:|---:|---|
| [Assay](assay.html#stage7) | 9,600 | 78.02% | 27.39% risk-only | 25 wrong closes vs 3 stricter comparator; hold |
| [RailSense](payments.html#stage7) | 4,800 | 90.00% | 38.33% arrival-last | 480 wrong closes vs 320 checklist; hold |
| [OpenBank Connect](openbank.html#stage7) | 4,800 | 92.50% | 31.67% shortcut | 360 critical wrong permissions; hold |

[Assay report](evidence/assay/Assay_Stage7B_Comparative_Evaluation_Report.pdf) · [Assay dashboard](evidence/assay/Assay_Stage7B_Results_Dashboard.html) · [Assay evidence package](evidence/assay/Assay_Stage7B_Comparative_Validation_Package.zip)
[Payments report](evidence/stage7/Payments_Stage7_Comparative_Validation_Report.pdf) · [Payments dashboard](evidence/stage7/Payments_Stage7_Results_Dashboard.html) · [Payments evidence package](evidence/stage7/Payments_Stage7_Synthetic_Validation_Package.zip)

The payments study executes the existing offline engines. Assay compares a hypothetical policy analogue; not a runtime test. All comparators and intended outcomes are constructed; no participants, live execution, production safety, achieved conversion or realised operational cost/time savings. Each product failed the full zero-critical-error gate. Previous evidence and visuals retained.
