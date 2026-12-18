# Reviewing Test Results

The **Test Run Results** panel shows live and completed results for a run: a summary, one entry per scenario, and for each scenario the audio, transcript, call metrics, and the judge's reasoning.

## Opening a Run

You can open a run in three ways:

- On the **Test Runs** tab, click **View →** beside the run
- On the **Scenarios** tab, click the result in the **Last result** column
- On a scenario's page, click a result in **Recent Test Results**

## The Run Summary

The header shows the number the Caller dialed, the run name, when the run started, who started it, and its duration. The tiles below it summarize the run:

| Tile | What it shows |
|---|---|
| **Queued** | Scenarios waiting to start |
| **In Progress** | Scenarios on a call or chat now, or being analyzed and judged |
| **Pass** | Scenarios the judge passed |
| **Partial** | Scenarios the judge partially passed |
| **Fail** | Scenarios the judge failed |
| **Finished** | Scenarios finished out of the total |
| **Avg Confidence** | How confident the judge is in its verdicts, from 0 to 100. Lower values suggest ambiguous scenarios, unclear judgement criteria, or a call where the Caller did not behave reliably. |

Click **Repeat Run** to run the same scenarios again.

## Reading a Scenario Result

The left-hand list shows each scenario in the run with its version and verdict. Click a scenario to open it.

### The Scenario Header

- The scenario name and version. Click the version link to open that version of the scenario.
- The **audio player**, with play, a timeline, a playback speed control (for example **1x**), and a restart button
- The verdict badge, which shows the verdict and the judge's certainty, for example Passed, 93%
- **Persona** — The persona used, or **N/A**
- **Language** — The language of the call
- **Translate Mode** — Show a translation of the transcript
- **Dialed**, **Connected**, **Ended**, and **Duration** — The call's timestamps

### Reasoning

Click **Reasoning** to read the judge's explanation of the verdict. It points to specific turns in the transcript, for example [T9], so you can check each claim against the conversation.

### The Transcript

The transcript shows each **Agent** and **Caller** turn with its timestamp.

- Click the play button on a turn to play the audio from that moment
- Click **Caller's reasoning** on a Caller turn to see why the Caller said or did that

> [!NOTE]
> Treat a low-confidence verdict as a signal to read the transcript and listen to the call yourself instead of relying on the verdict alone.

### Call Metrics

Click **Call Metrics** to expand a detailed breakdown of the call. A dash means there was nothing to measure.

## Troubleshooting

| Problem | Cause | Solution |
|---|---|---|
| The scenario list shows a tint and no verdict yet | The call is still in progress or the result is being judged | Wait for the scenario to finish. The page updates automatically. |
| The verdict has low confidence | The scenario or its judgement criteria are ambiguous, or the Caller behaved unreliably | Read the transcript, tighten the judgement criteria, and rerun |
| The call ended early | A timeout or the duration cap was reached | Check **Ended because** in **Call Metrics**, and adjust the scenario's [**Call Settings**](creating-and-editing-scenarios.md#call-settings) |

---

[← Running Tests](running-tests.md) Â· [Overview](README.md) Â· [Managing Personae →](managing-personae.md)
