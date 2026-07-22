# Module 3 Attention Walkthrough: Barbosa Orthodontics

## Project Overview

This project explains how a Transformer may use self-attention to process a fictional patient consultation workflow from Barbosa Orthodontics. The goal is to identify important token relationships and show how tokenization, embeddings, positional information, queries, keys, values, attention weights, multi-head attention, feed-forward layers, residual connections, normalization, and output probabilities work together.

This project does not train a Transformer model. It is a low-code educational walkthrough designed to demonstrate my understanding of attention and context.

## Professional Domain

- **Domain:** Healthcare administration and orthodontic business operations
- **Organization used as context:** Barbosa Orthodontics
- **Text source:** Fictional paragraph created for this assignment
- **Privacy statement:** No real patient names, private information, protected health information, or confidential business data were used.

## Selected Text Sample

At Barbosa Orthodontics, the treatment coordinator reviewed a new patient consultation because it included questions about Invisalign treatment, insurance coverage, and appointment availability. The patient explained that they wanted to begin treatment before returning to college, but they were unsure whether their insurance would cover part of the cost. The coordinator reviewed the patient's information, discussed the available financing options, and scheduled a consultation with the orthodontist. After the examination, the doctor recommended Invisalign because it best matched the patient's clinical needs and lifestyle. The coordinator prepared the treatment plan, answered additional questions, and explained the next steps. Before leaving the office, the patient confirmed that they wanted to move forward with treatment and scheduled the bonding appointment for the following week.

## Why This Text Was Selected

I selected this text because it represents a realistic orthodontic workflow and contains several relationships that require context. The model must identify who performs each action, connect pronouns to the correct entities, understand treatment-related terminology, and follow the sequence from the first consultation to the patient's decision to begin treatment.

## Important Tokens and Phrases

| Token or phrase | Why it matters |
|---|---|
| consultation | Main event that begins the workflow |
| it | Refers to the new patient consultation |
| patient | Central entity followed across the paragraph |
| they | Refers to the patient |
| treatment coordinator | Staff member who explains options and organizes next steps |
| orthodontist / doctor | Clinical professional who recommends treatment |
| Invisalign | Domain-specific treatment option |
| insurance coverage | Financial concern that affects the patient's decision |
| treatment plan | Connects the clinical recommendation with the next steps |
| bonding appointment | Final action showing that the patient decided to proceed |

## Attention Behaviors

### 1. Pronoun Resolution

The token **“it”** should connect to **“new patient consultation.”** The model needs this relationship to understand what contained the questions about treatment, insurance, and availability.

The token **“they”** should connect to **“the patient.”** This helps the model understand who wanted to start treatment and who was uncertain about insurance coverage.

### 2. Entity Tracking

The model must keep the treatment coordinator, patient, and orthodontist separate. The coordinator discusses financing and scheduling, the orthodontist makes the clinical recommendation, and the patient makes the final treatment decision.

### 3. Cause and Effect

The orthodontist's recommendation and the coordinator's explanation of the treatment plan contribute to the patient's decision to move forward. The later bonding appointment is therefore connected to information presented earlier in the paragraph.

### 4. Sequence and Long-Range Dependency

The workflow follows a meaningful order: questions, consultation, examination, recommendation, explanation, decision, and scheduling. The last sentence depends on information introduced several sentences earlier.

## Queries, Keys, Values, and Attention Weights

- **Query:** What the current token is looking for. For example, “it” is looking for the event it describes.
- **Key:** The signal offered by another token. “Consultation” offers a strong possible match for “it.”
- **Value:** The information carried forward after a relevant match is found.
- **Attention weight:** The strength of the relationship. “It” should give more weight to “consultation” than to “coordinator” or “patient.”

## Transformer Diagram

The repository includes `transformer_diagram.png` and `transformer_diagram.pdf`. The diagram shows the flow from raw text through tokenization, token IDs, embeddings and position, self-attention, queries/keys/values, attention weights, multi-head attention, feed-forward processing, add and normalize operations, output probabilities, and generated output.

## Results and Observations

This walkthrough showed me that self-attention helps a Transformer build meaning by comparing tokens across the entire paragraph. It can connect pronouns with earlier nouns, track multiple people, recognize cause-and-effect relationships, and preserve the order of events. Multi-head attention is useful because different heads may focus on different relationships at the same time.

The walkthrough also showed that attention weights are useful clues, but they are not perfect explanations of every model decision. A complete interpretation should consider the text, model layer, attention head, and surrounding context.

## Files

- `README.md`
- `attention_walkthrough.ipynb`
- `transformer_diagram.png`
- `transformer_diagram.pdf`
- `ai_usage_disclosure.md`

## Student Reflection

Before completing this assignment, I understood that large language models generate text, but I did not fully understand how they connect information across multiple sentences. Applying the Transformer architecture to a Barbosa Orthodontics example helped me see that the model does not treat every word independently. Instead, self-attention allows each token to compare itself with other tokens and use the most relevant context.

For example, the word “it” must connect to the new patient consultation, while “they” must connect to the patient. The model must also keep the treatment coordinator and orthodontist separate because they have different responsibilities. Another important relationship connects the doctor's Invisalign recommendation with the patient's later decision to schedule the bonding appointment.

I also learned why positional information matters. The paragraph follows a sequence from the patient's initial questions to the final appointment. Changing that order could make the workflow confusing. Multi-head attention can examine several relationships at once, such as pronouns, people, treatment terms, and cause and effect.

Overall, this activity made Transformer architecture easier to understand because I connected technical concepts to a familiar professional situation.
