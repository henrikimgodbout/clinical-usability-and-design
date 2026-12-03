# Usability Evaluation of MyTherapy (medication-management app)

**Question:** Can a first-time user accurately manage a relative's prescription in MyTherapy, a popular iOS pill-reminder app, and find the information they need afterwards?

<img src="../figures/mytherapy_results.png" width="720" alt="Task times and ease ratings for three MyTherapy tasks">

## Method

- **Participant:** one adult with no prior experience of the app. **Moderator:** me, with evaluation partner Emily Boyle.
- **Scenario:** a fictional prescription label (metformin 500 mg extended-release, one tablet twice daily) for a relative.
- **Three tasks, in order:**
  1. Create the medication profile with 8:00 AM and 8:00 PM reminders, 20 tablets remaining and a six-tablet refill threshold, then find and confirm the refill reminder date.
  2. Change only the evening reminder to 9:00 PM and verify the saved schedule.
  3. Mark the morning dose as missed, then find that entry in the medication history.
- **Measures:**
  - task time;
  - completion (complete, partial or failed), checked against the prescription and the expected saved state;
  - the **Single Ease Question** (1–7) after each task;
  - think-aloud notes and a post-task debrief covering navigation, medication-selection, scheduling, saving and logging errors.
- **Reference:** my own times as a practised user, for context only. This is not an optimal benchmark. The moderator gave no navigation help or feedback.

## Results

| Task | First-time user | Practised user | SEQ (1–7) | Outcome |
|---|---|---|---|---|
| Set up medication + find refill date | 4:46 | 1:05 | 2 | Partial: setup correct, refill date never found |
| Edit evening reminder | 0:21 | 0:15 | 6 | Complete |
| Log missed dose + find it in history | 2:46 | 0:20 | 4 | Complete, after a long search |

**Finding information was the problem, not entering it.** The participant set everything up correctly but couldn't find the refill date, and took 8x longer than the practised user to find the missed-dose record. The confusing parts were:

- top versus bottom navigation;
- a calendar view that was hard to find;
- features locked behind a premium tier, plus an advertisement;
- switching between her own profile and the relative's.

In the debrief she said that "certain important things feel hidden." The issues map onto two of Nielsen's heuristics: **recognition rather than recall** and **visibility of system status**.

## Recommendations

1. **A clearly labelled Calendar/History tab**, with the next refill date shown in the medication summary and premium-only features marked before they're selected.
2. **A persistent active-profile indicator** with an easy profile switcher on every medication screen. This reduces the risk of logging a dose against the wrong person.

## Limitations

One inexperienced participant in a simulated scenario. Timing comparisons weren't controlled for familiarity or starting conditions. Next steps: participants with a range of experience, standardised starting states, and retesting after a redesign.

**Takeaway from being a participant myself** (in a partner's study of MyFitnessPal): finishing the tasks easily didn't mean I'd keep using the app. Usability studies should also ask about willingness to keep using a product, not just whether single tasks can be completed.

## References

- Sauro & Dumas (2009), *Comparison of three one-question, post-task usability questionnaires*, CHI '09.
- Nielsen (2012), *Thinking aloud: the #1 usability tool*, Nielsen Norman Group.
- Nielsen (1994, reviewed 2024), *10 usability heuristics for user interface design*, Nielsen Norman Group.
