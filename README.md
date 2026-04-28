# UChicago Radiology Recommendation Letter Bias Exploration
### GenAI-Powered Analysis of Personalness from Radiology Residency Letters of Recommendation and Investigation of Implicit Biases

⚠️ _This project is currently under development._

Despite efforts to diversify healthcare, women have made up only 25% of the radiology workforce for the past two decades. This project investigates whether stagnant inequity is influenced by implicit gender bias and quality differences in Letters of Recommendation. Using Large Language Models and Natural Language Processing, we aim to quantify the "personalness" of letters and evaluate the use of communal versus agentic terminology to assess their impact on residency matriculation.  

#### Our Team
Xander Deanhardt, Gabe Horas, Qiqi Huang, Payton Stewart, Cynthia Wang
- Supervisor: Batuhan Gundogdu

#### Technical Pipeline
The current workflow utilizes a multi-stage NLP pipeline to ensure data privacy and analytical rigor:

- **De-identification (NER)**: A custom Named Entity Recognition (NER) model, assisted by Claude, identifies and redacts applicant names. All names are replaced with the neutral placeholder "Riley" to maintain high precision.

- **Degendering**: Using Spacy’s Part-of-Speech (POS) tagger, gendered pronouns are mapped to gender-neutral forms (e.g., they/them).

- **Vectorization**: Sentence-level embeddings are generated using MPNET to facilitate downstream clustering and classification tasks.

- **Topic Modeling**: We employ BERTopic to identify thematic clusters across 5,000+ sentences, refining unassignable noise through iterative passes.

- **Sentiment Analysis**: Descriptors are analyzed for emotional valence and intensity to measure the "strength" of recommendations.

#### Data Structure
Data is managed via a modular CSV system to ensure efficiency and traceability.

#### Project Goals

- **Quantify Personalness**: Develop a metric via prompt engineering to identify personal anecdotes versus templated language.

- **Investigate Bias**: Correlate linguistic patterns with the Match Outcomes of the ~95 interviewed candidates.

- **AI Impact Study**: Compare older datasets with current ones to detect if GenAI tools are influencing letter writing patterns.
