# Being Understood: Language Access in Healthcare

**Inclusive design project (BMEG 455, UBC, Group 14: Henri Kim Godbout, Josh Njongwe, Sanad Badawi, Ehi Itua, Jimmy Tsai and Jun Jang).** Design specifications to help Spanish-speaking adults with limited English proficiency communicate with healthcare providers in Metro Vancouver.

## The problem

About 3% of City of Vancouver residents have Spanish as their mother tongue, and 6% of residents can't hold a conversation in English. Existing supports each leave a gap:

- **Professional interpreters** are booked by the provider, not the patient.
- **Translation apps** made potentially harmful errors in about 2% of translated medical sentences in one study.
- **Translated materials** are general, not about the patient's own symptoms or visit.

**All three translate words. None checks that the patient feels understood.**

## Method

1. **Research values** relevant to the user group: trust, privacy, family roles, independence.
2. **Five neutral, open interview questions**, revised with the teaching assistant.
3. **Trust and consent:** an initial call, signed consent, and no recording.
4. **Interview in the participant's preferred language (Spanish).**
5. **Themes:** what the participant said compared with what the team had assumed.

## What changed after listening

| Before the interview, we focused on | After, the real problem was |
|---|---|
| Understanding medication labels and follow-up steps | **Being understood** when describing symptoms |
| Interpreter availability | Feeling comfortable asking questions and going back |
| | Having time to understand before deciding |
| | Not depending on family to communicate |

A translation tool doesn't guarantee that a patient feels understood. When a translated symptom description doesn't get through, the patient can be too embarrassed to return.

## From needs to measurable specifications

**User needs**, ranked by how often the participant raised them across five answers:

| ID | Need | Priority |
|---|---|---|
| UN1 | Be understood describing symptoms (4 of 5) | High |
| UN2 | Feel comfortable asking and returning (3 of 5) | High |
| UN3 | Understand information in simple Spanish (2 of 5) | High |
| UN4 | Have time before making decisions (2 of 5) | Medium |
| UN5 | Communicate without family (inferred) | Medium |

Stakeholder needs (inferred, to be confirmed with professionals):

- **Healthcare professionals:** accurate symptom information that fits normal appointment times.
- **Family members:** helping by choice, not as the only interpreter.
- **Health organisations:** privacy and safe communication.

**Pass/fail requirements**

- **R1:** 100% of safety-critical symptom details received correctly.
- **R2:** All five key information items available in Spanish at a grade-8 reading level or below.
- **R3:** Repeat or clarify at every key step, with teach-back.
- **R4:** Core tasks usable alone and privately, with nothing shared without consent.

**Weighted evaluation criteria** (to choose between designs that pass):

<img src="../figures/language_access_criteria.png" width="560" alt="Evaluation criteria weights: accuracy 35%, comfort 30%, comprehension 25%, added time 10%">

Each criterion has a **satisfaction curve**. For example, accuracy scores 0 at a general-purpose translation app's ~92% and full marks at 100%. Added time scores 0 at 10 extra minutes, about two-thirds of a typical visit.

**Traceability.** Every need maps to at least one requirement or criterion, for example the participant's words → UN1 → R1 → EC1 (35%). This makes it possible to check later whether a design meets what the user actually asked for.

## Limitations and next steps

One participant, with answers summarised from Spanish. Next steps are to confirm the criterion weights with the participant and check the added-time limit with healthcare professionals.
