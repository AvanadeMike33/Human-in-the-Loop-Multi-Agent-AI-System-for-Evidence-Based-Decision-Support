# Human-in-the-Loop-Multi-Agent-AI-System-for-Evidence-Based-Decision-Support

Admin  MockAdminTest2026!

User MockUserTest2026!

Pro MockMedical2026!
    MockTech2026!

**Author:** Michele Giammarini  

## Project overview

This Python/Jupyter prototype helps users submit questions, retrieve traceable external evidence, receive an **unreviewed AI draft**, and request review by an authenticated professional. It demonstrates integration across data preparation, model evaluation, generative AI, and agentic orchestration. **Healthcare is the primary high-stakes case study**, while the same architecture supports technology, legal, finance, and general-knowledge questions.

The project **does not diagnose, provide licensed advice, independently verify professional licenses, or automatically approve answers**.

## Prior capstone integration

| Earlier project | Contribution to Project 7 | Current implementation |
|---|---|---|
| Project I, Data Analysis | Data preparation and quality checks | `DataQualityAgent` filters incomplete/duplicate evidence and retains provenance. |
| Project II, Machine Learning | Evaluation methodology and error analysis | Labeled sector tests, accuracy checks, regression testing, and failure analysis. No prior Random Forest model is deployed here. |
| Project V, Generative AI | Structured prompting and grounded drafting | LLM-based `ClassifierAgent` and `SpecializedAgent`. |
| Project VI, Agentic AI | Agent decomposition, tool use, and orchestration | `SourceRoutingAgent`, `EvidenceRetrievalAgent`, and `Orchestrator`, with human-review gating. |

These are **methodological integrations** where indicated, not a claim that the original models or datasets were copied into this notebook. The integrated workflow and professional-review prototype are new Project 7 work.

## Supported sectors and sources

| Sector | Retrieval sources |
|---|---|
| `tech` | GitHub Issues, Stack Exchange |
| `medical` | PubMed, ClinicalTrials.gov |
| `legal` | EU Publications Office / EUR-Lex-linked records |
| `finance` | SEC EDGAR (requires a company CIK) |
| `general` | Wikipedia |

API availability, returned metadata, and relevance vary. Retrieval success is **not** proof of answer correctness or sufficiency.

## Architecture and data flow

1. A question user registers and logs in.
2. `ClassifierAgent` calls the LLM to classify the question into one sector and request clarification if needed.
3. `SourceRoutingAgent` selects relevant connectors.
4. `EvidenceRetrievalAgent` retrieves real source titles, URLs, and available text/metadata.
5. `DataQualityAgent` cleans evidence; `BiasAssessmentAgent` flags heuristic coverage concerns.
6. `SpecializedAgent` calls the LLM to produce a **preliminary, unapproved** draft.
7. The request, draft, evidence links, and status are saved locally.
8. A professional registers with status `PENDING`. Admin registration confirmation alone does **not** verify qualifications. The prototype can record manual qualification attestation, but it does not query an official licensing registry.
9. An authenticated, sector/jurisdiction-matched, unexpired `VERIFIED` reviewer can choose `APPROVE`, `REQUEST_CHANGES`, or `REJECT`.
10. The original user logs in to view their own question history and review status. Only `HUMAN_APPROVED` is labeled as approved.

## Requirements and setup

- Python **3.9+**, Jupyter Notebook/JupyterLab, internet access.
- Packages include `requests` and `openai`. Install the dependencies from your own environment's requirements file:

```bash
python -m pip install -r requirements.txt
```

For Udacity submission, generate the environment inventory **in the same environment used to run the notebook**:

```bash
python -m pip freeze > requirements.txt
```

Configure the OpenAI-compatible Udacity proxy through environment variables **outside the notebook**:

```text
UDACITY_OPENAI_API_KEY=<your-private-key>
OPENAI_BASE_URL=https://openai.vocareum.com/v1
OPENAI_MODEL=gpt-4o-mini
```

Do not paste keys into notebook cells or HTML exports. **Rotate any credential previously exposed.** Some connectors require an identifiable, valid research contact/User-Agent; SEC EDGAR requests require a CIK and appropriate request identification.

## Running the workflow

1. Open the **`.ipynb` notebook**, not the HTML export, in Jupyter.
2. Run setup, data models, agent definitions, and tests **in order**. Avoid restarting the kernel midway through interactive registration.
3. Put `professional_registry.json` in the notebook working directory. If the notebook has persistent helper functions, run `init()` to initialize the user and response JSON files when missing.
4. Register a question user with `user_register()`; save the generated user ID securely.
5. Submit a question using `ask_question(system)`; authenticate and record the request ID.
6. Register a synthetic professional using `professional_register()`; the initial status must be `PENDING`.
7. Run `admin_review()` to list professionals after admin authentication. **Confirm registration** and **verify qualifications** are distinct actions. Never claim a synthetic attestation is a real professional license check.
8. Run `professional_review()` with a qualified, authenticated reviewer whose sector and jurisdiction match the request. The reviewer can approve, request changes, or reject.
9. Run `my_questions()` as the original user to view their own question and its latest review state.

The local JSON workflow is intended for **single-user, controlled Jupyter demonstrations**. It does not provide database transactions, server-side identity isolation, secure multi-user sessions, or clinical-grade auditing. A `REQUEST_CHANGES` decision records a review request; it does **not** automatically regenerate the AI answer.

## Evaluation: observed results and limits

- **Sector classification:** 15/15 correct labels on a selected 15-question set after prompt refinement. This is a small, in-sample functional check, **not** a generalization estimate.
- **General-category failure and refinement:** the earlier prompt classified 0/3 conceptual AI questions as `general`; after refining the intent-based distinction between `general` and `tech`, 3/3 were correct.
- **Regression:** 9/9 labels correct across technology, medical, and legal scenarios after refinement.
- **Retrieval:** three technology questions returned 10 evidence items each; three medical questions returned 10 each; three general questions returned 5 each. Three legal requests returned zero items after EU endpoint timeouts (15 seconds). A separate Microsoft SEC EDGAR test retrieved five filing records, and three finance questions were correctly classified separately.
- **Medical failure case:** a Type 2 diabetes causes question retrieved five PubMed and five ClinicalTrials.gov items, but the draft correctly flagged insufficient causal evidence. The test reviewer selected `REQUEST_CHANGES`.
- **Human review:** synthetic tests demonstrated registration, login, denial for unverified professionals, and persisted `REQUEST_CHANGES` decisions. **No independently validated real professional approval has been established.**

Retrieved document counts are not relevance scores. Human citation-relevance and answer-support ratings remain to be completed. Legal retrieval timeouts, limited medical metadata, and finance CIK dependence are documented limitations.

## Responsible AI and security boundaries

- AI output is preliminary until explicitly approved by a suitably qualified reviewer.
- Manual admin attestation is **not** independent registry verification. Never represent fictional test professionals as licensed practitioners.
- The bias check produces heuristic warnings, not a fairness certificate.
- The notebook and local JSON storage are **not suitable for real patient/client data**.
- A production version would need an identity provider, verified administrator roles, independent professional credential checks, database transactions, encryption, consent, retention/deletion policies, and incident response.


## Selected references

- Amershi, S., et al. (2019). *Software engineering for machine learning: A case study*. IEEE/ACM ICSE-SEIP. https://doi.org/10.1109/ICSE-SEIP.2019.00042
- Lewis, P., et al. (2020). *Retrieval-augmented generation for knowledge-intensive NLP tasks*. *Advances in Neural Information Processing Systems, 33*. https://proceedings.neurips.cc/paper/2020/hash/6b493230205f780e1bc26945df7481e-Abstract.html
- National Institute of Standards and Technology. (2023). *Artificial intelligence risk management framework (AI RMF 1.0)*. https://doi.org/10.6028/NIST.AI.100-1
- World Health Organization. (2021). *Ethics and governance of artificial intelligence for health: WHO guidance*. https://www.who.int/publications/b/58847

See `module_summary.pdf` for the full APA-style reference list and reflective analysis.
