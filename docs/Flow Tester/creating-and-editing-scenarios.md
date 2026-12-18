# Creating and Editing Scenarios

A scenario describes one test call or chat: who the Caller believes it has phoned, what it knows, what it says, when it hangs up, and how the judge decides whether the flow did its job.

## Before You Begin

- Select a flow on the **Flow Tester** page (see [Getting Started with Flow Tester](getting-started.md))
- Decide the single behavior you want to confirm, for example "the caller checks an order status" or "the caller asks for a human agent"
- Gather any details the Caller will need to give the flow, such as an account number or date of birth

## Creating a Scenario

1. In the left sidebar, go to **Flow Insights** > **Flow Tester**.
2. Select the flow from the **Flow** list.
3. Click **Add Scenario**.
4. Enter a **Name**. You can use up to 200 characters.
5. Select a **Language**: **English (US)**, **Spanish (US)**, or **French (France)**. Choose a language that the flow supports. The caller will only speak the language specified in the scenario.
6. (Optional) Click **Add tags** and select one or more tags.
7. Choose how to write the scenario with the tabs above the scenario content: **Write From Scratch**, **Auto-Generate**, **Record a Call**, or **Upload a Call** (see [Choosing How to Write the Scenario](#choosing-how-to-write-the-scenario)).
8. Complete the **Scenario content** sections described below.
9. Click **Save**.

A to-do indicator at the top of the page shows which required step is next, and **Save** is available once the required fields are complete. The required steps depend on the tab:

| Tab | Required steps, in order |
|---|---|
| **Write From Scratch** | Add Name, Choose Language, Add What Entity is Being Called, Complete the Script, Add End Point, Add Judgement Criteria |
| **Auto-Generate** | Add Name, Choose Language, Add Goal, Generate, then Complete the Script, Add End Point, and Add Judgement Criteria. If the entity being called is still empty after generating, you are also asked to add it. |
| **Record a Call** | Add Name, Choose Language, Conduct Call, Generate, Add What Entity is Being Called, Complete the Script, Add End Point, Add Judgement Criteria |
| **Upload a Call** | Add Name, Choose Language, Upload Call, Generate, Add What Entity is Being Called, Complete the Script, Add End Point, Add Judgement Criteria |

## Choosing How to Write the Scenario

The tabs above the scenario content offer different ways to write a scenario. A tab only appears when the flow supports it.

| Tab | What you do | Available for |
|---|---|---|
| **Write From Scratch** | Fill in every section yourself | All flows |
| **Auto-Generate** | Enter a goal and click **Generate**; Flow Tester reads the flow and fills in the rest | Flows that are not known to be outside your Amazon Connect instance |
| **Record a Call** | Call the flow from the page as if you were a real customer; the recording is converted into a scenario | Voice flows |
| **Upload a Call** | Upload an audio file of a call; the recording is converted into a scenario | Voice flows |

On **Auto-Generate**, **Record a Call**, and **Upload a Call**, the fields that Generate writes are greyed out until you have clicked **Generate**. Hover over them to see what to do first, for example *Provide a goal and click Generate first* or *Upload a call and click Generate first*. On **Record a Call** and **Upload a Call**, the entity being called, the Caller Facts, and the goal are greyed out too, because Generate writes them from the recording. A saved version opens on the tab it was saved from, with its content in place.

When you switch to another tab, you are asked to confirm (**Switch to <tab>?**). Switching clears what is written on the current tab — who is being called, the Caller Facts, the goal, the script, the end point, the rules, the judgement criteria and the call settings — and any recording made or uploaded. The name, tags, and language stay, and a saved version is not changed. You cannot switch tabs while a save, a call, an upload, or a generation is under way, or while you are viewing an older version.

!!! info ""
    AI makes mistakes. Review everything Generate writes before you save. Generated text appears in purple until you change it, and nothing is saved until you click **Save**.

### Auto-Generate

1. Enter a **Goal**. On this tab the goal is required to generate, and is marked with a red badge. Optionally, fill in **What Entity is Being Called?** and the **Caller Facts** too.
2. Under the goal, click **Generate**. Flow Tester reads the selected flow in your Amazon Connect instance, including everything it reaches (transfers, modules, bots, prompts, and AI agents).
3. Wait for the generation to finish. It usually takes 6 to 20 seconds, and can take up to a few minutes. The fields are locked and saving waits until it finishes. Click **Cancel** to stop it.
4. Review what was written. Generating writes the script, the end point, the rules, and the judgement criteria, and adds any Caller Facts the flow needs. The goal, and the entity being called if you filled it in, stay as they are. The name is filled in only if it is empty. Any assumptions the generator made are listed under the button.

To generate again, click **Generate** and confirm **Replace what was generated?**. If the flow does not seem to reach your goal, the page says so; try rewording the goal.

### Record a Call

1. On the **Record a Call** tab, choose a **Caller ID** (**Automatic**, or a number from the list) and click **Call**.
2. Wait for the call to connect. The page shows the call's progress: *Placing the call*, *Waiting for a free line*, *Connecting*, *Ringing*, and *Connected* with a timer and a microphone level. Keep the tab open while you wait for a free line.
3. Talk to the flow as a real customer would. Once the flow answers, use the keypad to press keys. Click **Mute** or **Unmute** as needed, and click **Hang up** to end the call (**Cancel** while the call is still waiting for a line).
4. When the call ends, the page reads **Call recorded.** with a player for the recording (*Preparing recording…* until it is ready). Click **Retry** to call again.
5. Click **Generate**. Generating from the call writes who is being called, the Caller Facts, the goal, the script, the end point, the rules, and the judgement criteria. The name is filled in only if it is empty.

[VERIFY: Whether the browser asks for microphone permission before the first call, and what the page shows if it is refused — not visible in this diff.]

### Upload a Call

1. On the **Upload a Call** tab, click **Choose File** and select an audio file: wav, mp3, m4a, flac, or ogg, up to 100 MB and 15 minutes long.
2. The file uploads as soon as you choose it, and the page shows the upload's progress. Click the remove button beside the file name to remove the file, or to stop an upload under way.
3. When the upload finishes, the page reads **Call uploaded.** with the file's name, size, and length, and a player for the recording.
4. Click **Generate**. Generating from the recording writes who is being called, the Caller Facts, the goal, the script, the end point, the rules, and the judgement criteria. The name is filled in only if it is empty.

!!! warning ""
    Do not include any Personally Identifiable Information (PII) in a call you record or a file you upload.

Each recording can be generated from once. If a generation from a recording is cancelled or fails, call again or choose the file again to generate. When you generate again over content that is already there, you are asked to confirm **Replace what is here?**.

When you save, the recording is kept with the version. If the call's audio is not in place yet, the page reads *Waiting for the call's audio…* and the scenario saves as soon as it arrives. When you open a version saved from **Record a Call** or **Upload a Call**, you can play its recording on the tab; click **Replace** to record or upload a new one. If your browser cannot play the file type, click **Download recording** instead.

## Scenario Content

### What Entity is Being Called?

Describe who or what the Caller believes it has phoned, in a few words, for example a city service request line. This frames everything else the Caller does. Required. You can use up to 500 characters.

### Caller Facts

Add the details the Caller can give when asked, such as an account number, a name, or a date. Enter a **Name** and a **Value** for each fact, and click **Add Fact** to add another. You can add up to 30 facts, and each name must be unique. You can also reference these facts in other scenario fields

> [!NOTE]
> If a script line spells out an identifier that no fact holds, you see a warning when you save, because the Caller may invent one.

### Goal

Describe what the Caller is trying to achieve. With a goal, the Caller improvises toward it when the flow goes off script. Leave the goal empty to have the Caller follow the script only. You can use up to 500 characters.

> [!NOTE]
> On the **Auto-Generate** tab, the **Generate** button sits under the goal (see [Auto-Generate](#auto-generate)). If **Generate** is unavailable, hover over it to see why, for example when no goal is defined yet or when the flow's phone number does not exist in the selected instance.

### Script

The script is the ordered list of steps the Caller follows. You can add up to 50 steps.

Each step has two parts:

- **When** — The moment the step applies, for example "the agent asks how it can help"
- **Then** — What the Caller does: **Say** a line, or **Press** keys (0 to 9, * and #)

To work with steps:

- Click **Add Step** to add a step at the end
- Click **Insert a step before…** to insert a step above an existing one
- Use the **Move step up** and **Move step down** buttons to reorder steps
- Click **Remove step** to delete a step
- Click **Add a condition** to make a step conditional with an "Only if" condition

> [!WARNING]
> Write each line in the scenario's language. An English line in a Spanish scenario makes the Caller speak English.

When a script line is an identifier, such as an order number, write it with spaces between characters (for example, A C A 9 A A 0 8 4 1 0) so the Caller says it one character at a time.

### End Point

Describe when the Caller should consider the call done and hang up. Required. You can use up to 500 characters. Be specific: a vague end point keeps the Caller on the line until a timeout ends the call.

### Rules

Add behavior the Caller must follow throughout the call, whatever happens, for example "Never give your date of birth." Click **Add Rule** to add a rule. You can add up to 20 rules.

### Judgement Criteria

Describe how the judge scores the call. Define what must happen for the call to pass, partially pass, or fail. Required. You can use up to 20,000 characters.

> [!NOTE]
> A clear structure works best, for example: "Pass if the agent logs the report and reads back a reference number. Partial if it logs the report without a reference. Fail if it transfers without logging anything."

### Call Settings

Call settings belong to the scenario, not to the test run. All of them are optional.

| Setting | What it does | Range |
|---|---|---|
| **End timeout** | How long the Caller waits after deciding the call is complete | 500 to 10,000 ms |
| **Silence timeout** | Hang up after no speech from either side for this long. Turn it on to use it. | 40 to 300 seconds |
| **Agent silence timeout** | Hang up after no speech from the flow for this long. This catches queues and hold music. | 10 to 600 seconds |
| **Duration cap** | A hard stop for the call | 60 to 840 seconds |
| **End confidence** | How sure the Caller must be that the end point was reached | 0.5 to 0.9 |
| **Caller ID** | The number the Caller dials from. **Automatic** starts with the first number and tries the next after a refusal. | Select from list |

> [!NOTE]
> Set **Agent silence timeout** to 30 seconds or more. Silence is measured between finished utterances, so a short value can cut off a long prompt.

For chat flows, you can also set contact attributes: key-value pairs that are set on the contact when each chat starts, so the flow can branch on them as $.Attributes.key. You can add up to 50 attributes. Keys use letters, digits, - and _ (up to 128 characters), and values can be up to 1,024 characters.

## Reviewing the Caller Prompt

Click **View caller prompt** to see the full instructions Flow Tester sends to the Caller, built from your scenario content and any persona. Click **Copy** to copy the text, and **Back to the scenario** to return to the editor.

## Working with Versions

Every save that changes the call (the scenario content, judgement criteria, call settings, or language) creates a new version. Renaming a scenario or changing its tags does not.

- The **Versions** panel lists each version with the sections that changed, the date, and a **Latest** label on the newest version
- Click an older version to open it. Older versions are read-only and appear as they were.
- A test run uses the version each scenario was at when the run started, so editing a scenario during a run never changes that run

## Recent Test Results

The **Recent Test Results** panel lists the latest runs of the scenario with the version and the judge's confidence. Click a result to open its run. Click **All** to see every result.

## Scenario Actions

Use the buttons at the top right of the scenario to work with the scenario you have open:

- **Test this Scenario** — Run the scenario
- **Duplicate scenario** — Create a copy of the scenario
- **Export scenario** — Export the scenario
- **Delete scenario** — Delete the scenario

## Troubleshooting

| Problem | Cause | Solution |
|---|---|---|
| **Save** is unavailable | A required step is not done yet | Complete the step the to-do indicator names. On **Auto-Generate**, **Record a Call**, and **Upload a Call**, click **Generate** first |
| **Generate** is unavailable | No goal is defined yet (Auto-Generate), no call or file is ready yet (Record a Call, Upload a Call), or the flow's phone number does not exist in the selected instance | Enter a goal, make the call or choose the file, or edit the flow and choose a number from the instance. You can also write the scenario on **Write From Scratch** |
| The fields are greyed out | On **Auto-Generate**, **Record a Call**, and **Upload a Call**, the fields stay locked until you click **Generate** | Hover over the fields to see what to do first |
| **Record a Call** and **Upload a Call** tabs are missing | The flow is a chat flow | Use **Write From Scratch** or **Auto-Generate** |
| An uploaded file is refused | The file is not wav, mp3, m4a, flac, or ogg, is empty, is over 100 MB, or is over 15 minutes | Choose a file that meets the limits |
| Warning about an identifier when you save | A script line spells out a number or code that no Caller Fact holds | Add a Caller Fact for that value |
| The Caller speaks the wrong language | A script line is written in a different language than the scenario | Rewrite the line in the scenario's language |
| The call ends before the flow finishes speaking | **Agent silence timeout** is too short | Increase it to at least 30 seconds |

---

