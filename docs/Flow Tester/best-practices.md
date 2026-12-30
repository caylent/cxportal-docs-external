# Flow Tester Best Practices

Follow these recommendations to write reliable scenarios, get trustworthy verdicts, and keep test costs under control.

## Recommended Configurations

### Write Specific Judgement Criteria

Spell out what pass, partial, and fail look like. A criterion such as "Pass if the agent verifies the order and states its current status" is testable, while "the agent does the right thing" is not.

### Make the End Point Specific

Say exactly when the Caller should consider the call done. A vague end point keeps the Caller on the line until a timeout ends the call.

### Give the Caller the Facts It Needs

Add every identifier the script spells out, such as an order number or phone number, as a Caller Fact. Write identifiers with spaces between characters so the Caller says them one at a time.

### Write Script Lines in the Scenario's Language

An English line in a Spanish scenario makes the Caller speak English. Match the scenario language to a language your flow supports.

### Use a Goal for Flexibility

Add a **Goal** when you want the Caller to improvise toward an outcome if the flow goes off script. Leave it empty for a strict, repeatable script.

### Set Agent Silence Timeout to at Least 30 Seconds

Silence is measured between finished utterances, so a short value can cut off a long prompt. A value of 30 seconds or more is safest.

### Organize with Tags

Create tags for feature areas or types of test, such as billing, authentication, or edge cases, so you can filter and run related scenarios together.

## Recommended Testing Workflow

### Rerun the Same Scenarios After Every Flow Change

Treat your scenarios as a regression suite. Add a scenario each time you change a flow, and remove scenarios that no longer reflect real caller behavior.

### Use Versions to Compare Results

Each save that changes a call creates a new version, and a run is pinned to the version it started with. Use the version shown with each result to tie it to the scenario you tested.

### Read the Transcript for Low-Confidence Results

A low confidence value means the scenario, the criteria, or the Caller's behavior may be ambiguous. Read the transcript and listen to the audio before you decide the flow is at fault.

### Use Personae to Cover Real Callers

Run important scenarios with personae for each language and speaking style your callers use.

### Schedule Checks for Critical Flows

Create a scheduled test for flows that matter most and send the results to the team that owns them.

## Common Pitfalls

| Avoid | Why |
|---|---|
| Vague judgement criteria | The judge cannot grade the call consistently, and the result has low confidence |
| Combining several behaviors in one scenario | A failure is harder to diagnose. Write one scenario per behavior. |
| A very short **Agent silence timeout** | The call can end while the flow is still speaking |
| Running every scenario with every persona and many repeats | The number of tests grows quickly and so does the cost |
| Leaving old scenarios in the list | Out-of-date scenarios produce failures that do not reflect real callers |

## Performance and Scaling

- Set **Maximum Suite Concurrency** on the flow so test calls do not overwhelm a phone line. Extra scenarios queue until a line is free. For flows on your Amazon Connect instance, keep **Maximum Instance Concurrency** below 100% so tests do not take every line from real callers.
- Check the total number of tests shown in a scheduled test before you save it
- Use **Repeat** to measure how consistently a flow handles a scenario, and keep repeat counts low for large suites

## Security and Compliance

- Use test accounts, order numbers, and phone numbers in Caller Facts instead of real customer data
- Choose report recipients carefully. Everyone under **Report To** receives the results, which can include transcripts.
- Add rules to scenarios, for example "Never give your date of birth," to keep sensitive details out of test calls

---

