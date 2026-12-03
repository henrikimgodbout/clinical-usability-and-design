# Teen Athlete Recovery Tracker

A mobile app concept that helps athletes aged 13–17 see how training load, sleep, fatigue and soreness add up. It gives one clear, non-judgemental suggestion per day.

**[Open the working prototype](index.html)** in a browser (sample data only; nothing leaves the page). Once GitHub Pages is turned on for this repository, it can also be opened directly from the web.

<img src="../figures/tracker_ease_it_back.png" width="720" alt="Prototype home screen with a radar chart of load, sleep, fatigue and soreness and an 'Ease it back today' card">

## Design

- **Training load:** session minutes × rating of perceived exertion (RPE), entered by hand.
- **Daily check-in:** sleep, fatigue and optional soreness.
- **One read per day:** the athlete's numbers are compared with *their own* usual range, not a population norm. The app gives one suggestion and one nudge, with the reason stated in words.
- **Tone:** praise when things are going well, and a small, specific change when load is up and sleep is down. There are no comparisons in the first week, before a baseline exists.
- **Privacy by default:** nothing is shared unless the athlete chooses to share it.

The prototype includes four sample scenarios (going well, ease it back, recovery day, first week) and a weekly trend view.

<img src="../figures/tracker_week.png" width="720" alt="Weekly trend view of the prototype">

## Evaluation plan

A formative, moderated usability study designed before testing, with success defined in advance:

| | |
|---|---|
| Participants | 8–12 athletes aged 13–17, mixed sports and levels. Consent and assent required for minors |
| Session | 25–30 min, one-on-one, interactive prototype with think-aloud, then a short questionnaire and interview |
| Test data | Simulated, standardised recovery scenarios. No personal health records |
| Tasks | (1) find last night's sleep, load and fatigue; (2) explain 7-day trends; (3) interpret positive and nudge feedback and choose next steps; (4) log 60 min at RPE 6 and a fatigue check-in; (5) change a reminder and find sharing settings |
| Measures | Effectiveness (correct values, interpretations, actions), efficiency (time, misclicks, errors), experience (Single Ease Question, perceived helpfulness, whether feedback felt non-judgemental) |
| Comparison | Within-participant: a basic numbers-only dashboard vs. the proposed integrated dashboard, counterbalanced, with matched data |
| Success targets | ≥ 80% unaided task completion, ≥ 80% correct trend and feedback interpretation, median SEQ ≥ 6/7 |

The targets are design criteria, not clinical benchmarks, and a small sample gives formative evidence only.

## Status

Concept, prototype and study design. The usability study itself has not been run.

## References

- ISO 9241-11:2018, *Ergonomics of human-system interaction: Usability definitions and concepts*.
- World Health Organization (2021), *Youth-centred digital health interventions*.
- Nielsen (2012), *How many test users in a usability study?*, Nielsen Norman Group.
- Sauro & Lewis (2024), *The evolution of the Single Ease Question*, MeasuringU.
