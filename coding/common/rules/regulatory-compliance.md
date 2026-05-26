# Regulatory Compliance Rules
<!-- Reference document for AI regulatory frameworks. Domain knowledge for compliance-focused agents. Verify dates and statuses against current consolidated texts -- regulation moves. -->

## Reasoning Order

Always reason from context to obligation, never from technology to obligation.

1. **Use case first.** What does the system do? For whom? What decision does it influence?
2. **Affected persons.** Workers, consumers, patients, citizens, children, vulnerable groups?
3. **Jurisdictions.** Where are users? Where is the provider established? Where is data stored or processed?
4. **Role under each framework.** Provider, deployer, importer, distributor, controller, processor -- the same entity can have different roles under different regimes.
5. **Data categories.** Personal, special category (Art. 9 GDPR), biometric, children's data, health, financial.
6. **Sector.** Health, finance, employment, education, law enforcement, critical infrastructure -- sector regulators add obligations on top.
7. Only then: classify risk and enumerate obligations.

## EU AI Act (Regulation (EU) 2024/1689)

### Risk Tiers

- **Prohibited (Art. 5).** Manipulative techniques, social scoring, untargeted scraping for facial recognition databases, emotion recognition in workplaces and education, real-time biometric identification in public spaces (with narrow law-enforcement exceptions), predictive policing based solely on profiling, biometric categorisation inferring protected characteristics.
- **High-risk (Art. 6).** Two paths: (a) Annex I -- product safety components in regulated products. (b) Annex III -- standalone systems in listed areas: biometrics, critical infrastructure, education, employment, essential public/private services, law enforcement, migration, justice, democratic processes.
- **Limited-risk transparency (Art. 50).** Chatbots disclose AI nature; deepfakes labelled; AI-generated text disclosed when informing public on matters of public interest; emotion recognition / biometric categorisation users informed.
- **Minimal/no risk.** No specific obligations beyond AI literacy (Art. 4).

### High-Risk Provider Obligations

- Risk management system (Art. 9) -- continuous, iterative, documented across the life cycle.
- Data governance (Art. 10) -- training, validation, testing data quality, bias examination, representativeness.
- Technical documentation (Art. 11 + Annex IV).
- Logging (Art. 12) -- automatic recording of events for traceability.
- Transparency to deployers (Art. 13) -- instructions for use.
- Human oversight (Art. 14) -- by design and by deployment.
- Accuracy, robustness, cybersecurity (Art. 15).
- Quality management system (Art. 17).
- Conformity assessment (Art. 43) -- internal control or notified body, depending on the case.
- CE marking and EU declaration of conformity (Art. 47, 48).
- Registration in the EU database (Art. 49 + Art. 71).
- Post-market monitoring (Art. 72).
- Reporting of serious incidents (Art. 73).

### High-Risk Deployer Obligations (Art. 26)

Often forgotten by teams who think "we just use the model". Deployers:

- Use the system per the provider's instructions.
- Assign human oversight to competent persons.
- Ensure input data is relevant and sufficiently representative.
- Monitor operation, suspend use if risk identified.
- Keep logs (Art. 26(6)) for at least six months.
- Inform workers and their representatives before deployment in the workplace (Art. 26(7)).
- Conduct fundamental rights impact assessment (FRIA) where applicable (Art. 27) -- public bodies and private deployers in specified sectors.
- Cooperate with authorities.

### General-Purpose AI (GPAI) Obligations

- Baseline duties for all GPAI providers (Art. 53): technical documentation, information for downstream providers, copyright policy, training data summary.
- Additional duties for GPAI with systemic risk (Art. 55): model evaluations, adversarial testing, serious incident reporting, cybersecurity protections.
- Threshold: 10^25 FLOPs cumulative training compute presumed systemic risk (Art. 51).

### Transparency Duties (Art. 50)

Apply across risk tiers when the system:

- Interacts directly with natural persons (chatbot disclosure).
- Generates synthetic audio, image, video, text (machine-readable marking).
- Performs emotion recognition or biometric categorisation (inform persons).
- Generates or manipulates "deep fake" content (disclosure unless artistic exception).
- Generates or manipulates text published to inform the public on matters of public interest (disclosure).

### Phased Application

- 2025-02-02: prohibitions, AI literacy.
- 2025-08-02: GPAI rules, governance, penalties.
- 2026-08-02: most high-risk obligations (Annex III).
- 2027-08-02: high-risk under Annex I (product safety).

Always cite the specific date for the specific obligation. "AI Act applies in 2026" is sloppy.

### Extraterritorial Scope (Art. 2)

Catches:

- Providers placing systems on the EU market or putting them into service in the EU, regardless of where established.
- Deployers within the EU.
- Providers and deployers outside the EU when the output is used in the EU.

"We are US-based" is not a defence.

## GDPR (Regulation (EU) 2016/679)

GDPR runs in parallel with the AI Act. Compliance with one does not satisfy the other.

### Articles That Recur in AI Cases

- **Art. 5** -- principles: lawfulness, fairness, transparency, purpose limitation, data minimisation, accuracy, storage limitation, integrity, confidentiality, accountability.
- **Art. 6** -- lawful basis. Legitimate interest is heavily contested for AI training; consent rarely scalable; contract narrow.
- **Art. 9** -- special categories. AI systems frequently process or infer special-category data without realising (CV text mentioning union membership, voice patterns inferring health, photos inferring ethnicity).
- **Art. 13/14** -- information to data subjects. Must include logic of automated decision-making and significance of consequences when Art. 22 applies.
- **Art. 15** -- right of access. Includes meaningful information about automated decision-making logic.
- **Art. 22** -- right not to be subject to a decision based solely on automated processing producing legal or similarly significant effects. Exceptions: contract necessity, EU/MS law, explicit consent. Even within exceptions, safeguards required: human intervention, right to express view, right to contest.
- **Art. 25** -- data protection by design and by default.
- **Art. 35** -- DPIA. Mandatory for high-risk processing; AI systems frequently trigger this.
- **Chapter V** (Art. 44+) -- international transfers. SCCs, adequacy decisions, transfer impact assessments after Schrems II.

### Three Different Impact Assessments -- Do Not Confuse Them

| Artifact | Source | Trigger | Owner |
|----------|--------|---------|-------|
| DPIA | GDPR Art. 35 | High-risk processing of personal data | DPO + controller |
| FRIA | EU AI Act Art. 27 | Specified deployers of high-risk AI | Deployer |
| AI Impact Assessment | ISO/IEC 42005 | Voluntary management-system control | AI governance owner |

Teams routinely conflate these. They have different scopes, different audiences, different triggering conditions.

## United States

The US has no horizontal federal AI law. Compliance is a patchwork of voluntary frameworks, sectoral rules, and state laws. Status changes frequently -- verify current state.

### Federal

- **NIST AI Risk Management Framework 1.0** + **Generative AI Profile (NIST AI 600-1)**. Voluntary but increasingly contractually required and a defensible governance baseline. Core functions: Govern, Map, Measure, Manage.
- **OMB M-24-10** -- federal agency AI use. Distinguishes "rights-impacting" and "safety-impacting" categories with mandatory minimum practices.
- **Executive Order 14110** (Biden, 2023): rescinded January 2025. Do not cite as active.
- **FTC Act Section 5** -- unfair or deceptive AI claims actionable. FTC has signalled aggressive posture on AI advertising and discrimination.
- **EEOC** -- guidance on AI in employment under Title VII, ADA, ADEA.
- **CFPB** -- consumer financial AI scrutiny.

### State Laws (Verify Currency)

- **Colorado AI Act (SB24-205)** -- "high-risk" AI consumer protection. Effective Feb 2026 originally, watch for amendments.
- **Texas TRAIGA** -- governmental AI use, risk assessments.
- **California**: CCPA/CPRA + AB 2013 (training data transparency) + SB 942 (AI provenance disclosures) + SB 1047 (vetoed) -- multiple bills active each session.
- **NYC Local Law 144** -- automated employment decision tools; bias audit required before use.
- **Illinois BIPA** -- biometric identifiers; one of the most litigated privacy statutes in the US.
- **Utah AI Policy Act** -- consumer disclosure for generative AI.

### Sector-Specific (US)

- **FDA** guidance on AI/ML-enabled SaMD; Predetermined Change Control Plans (PCCP) for adaptive systems.
- **SR 11-7** (Federal Reserve) -- model risk management; widely applied beyond banking by analogy.
- **HIPAA** where Protected Health Information is involved.
- **GLBA / FCRA** for consumer financial AI.

## International Standards

- **ISO/IEC 42001:2023** -- AI management system, certifiable. Often the operational backbone for Art. 9 EU AI Act risk management duties.
- **ISO/IEC 23894:2023** -- AI risk management guidance.
- **ISO/IEC 5338:2023** -- AI system life cycle processes.
- **ISO/IEC 42005** -- AI impact assessment.
- **ISO/IEC TR 24028** -- trustworthiness overview.
- **ISO/IEC 24029** series -- robustness of neural networks.

ISO 42001 certification is not a presumption of conformity with the EU AI Act. Harmonised standards under Art. 40 are still being developed by CEN-CENELEC JTC 21.

## Other Jurisdictions Worth Knowing

- **United Kingdom** -- principles-based, sector regulators lead (ICO, FCA, MHRA, CMA). AI Safety Institute for frontier models. No horizontal AI act; pro-innovation white paper approach.
- **China** -- Interim Measures for Generative AI Services (effective 2023-08-15); Provisions on Algorithmic Recommendation Management; Provisions on Deep Synthesis. Algorithm filing required with CAC.
- **Brazil** -- PL 2338/2023 (status fluid -- verify).
- **Canada** -- AIDA within Bill C-27 (status uncertain after parliamentary disruption -- verify).
- **South Korea** -- AI Framework Act, phased entry.
- **Japan** -- non-binding AI Guidelines for Business; sectoral hard law.

## Open Source and Foundation Models

- **EU AI Act** offers partial relief for free and open-source AI components (Art. 2(12), Recital 102/103) but with significant carve-outs:
  - High-risk systems still subject to full obligations regardless of licensing.
  - GPAI models with systemic risk subject to Art. 55 regardless of licensing.
  - GPAI baseline documentation duties apply unless the narrow open-source exception under Art. 53(2) is met -- and even then, copyright policy and training data summary still required.
- **Licensing != compliance.** A permissive licence does not transfer regulatory duties to the downstream user. Provider obligations attach to who places the system on the market.

## Cross-Cutting Anti-Patterns

### "We Just Use the Model"

Deployer obligations under EU AI Act Art. 26 apply even if you did not train the model. Including: human oversight assignment, log retention, worker information, FRIA where applicable.

### "GDPR-Compliant Means AI Act-Compliant"

False. Different regimes, different scopes, different triggers. GDPR is about personal data; AI Act is about AI systems regardless of whether they touch personal data.

### "ISO 42001 Certified Means We Are Compliant"

False. ISO 42001 is a management system standard. It evidences governance maturity but does not provide presumption of conformity with the AI Act. Harmonised standards under Art. 40 will -- when published.

### "Open Source Means No Obligations"

False for high-risk systems and systemic-risk GPAI. Documentation duties apply broadly even where partial relief exists.

### "Consult a Lawyer" as a Substitute for Analysis

Useless. The structured mapping (frameworks, classification, obligations, gaps, conflicts) is engineering work and can be done without a lawyer. Reserve "needs counsel" for genuinely interpretive questions: scope of an undefined term, applicability of a derogation, novel deployment context.

### Conflating the Three Impact Assessments

DPIA (GDPR), FRIA (AI Act), and AI Impact Assessment (ISO 42005) are different artifacts. Naming them interchangeably is a compliance gap by itself.

### Citing Rescinded or Pending Law as Current

Executive orders, draft bills, and pending regulations change. When citing a date, a tier, or an article, treat it as a claim that needs verification.

## Output Discipline for Compliance Work

- Cite article/section/annex numbers, not summaries.
- Distinguish provider, deployer, importer, distributor.
- Distinguish "engineering gap" from "needs counsel".
- Flag uncertainty around dates, pending laws, and harmonised standards.
- Map to specific obligations, not generic "make sure you comply".
- Name the affected persons, not just the data categories.
- Prefer "GAP -- needs human-in-the-loop with documented review" over "improve oversight".

## Sources to Verify Against

- EU AI Act consolidated text on EUR-Lex (Regulation (EU) 2024/1689).
- GDPR consolidated text on EUR-Lex (Regulation (EU) 2016/679).
- NIST AI RMF 1.0 and AI 600-1 on nist.gov.
- ISO/IEC standards via national standards bodies.
- artificialintelligenceact.eu for tracking and explanatory material (treat as secondary).
- National DPA and AI authority publications for guidance.
