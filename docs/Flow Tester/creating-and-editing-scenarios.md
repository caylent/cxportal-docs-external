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
7. Complete the **Scenario content** sections described below.
8. Click **Save**.

A to-do indicator at the top of the page shows which required step is next, and **Save** is available once the required fields are complete.

## Scenario Content

### What Entity is Being Called?

Describe who or what the Caller believes it has phoned, in a few words, for example a city service request line. This frames everything else the Caller does. Required. You can use up to 500 characters.

### Caller Facts

Add the details the Caller can give when asked, such as an account number, a name, or a date. Enter a **Name** and a **Value** for each fact, and click **Add Fact** to add another. You can add up to 30 facts, and each name must be unique. You can also reference these facts in other scenario fields

> [!NOTE]
> If a script line spells out an identifier that no fact holds, you see a warning when you save, because the Caller may invent one.

### Goal

Describe what the Caller is trying to achieve. With a goal, the Caller improvises toward it when the flow goes off script. Leave the goal empty to have the Caller follow the script only. You can use up to 500 characters.

### Auto-Generate Script and End Point

Click **Generate** to have Flow Tester read the selected flow in your Amazon Connect instance, including everything it reaches (transfers, modules, bots, prompts, and AI agents), and write a script and an end point that reach your goal.

- The entity being called and the Caller Facts shape the result when they are filled in
- Generating replaces the existing script and end point, and adds any facts the route needs
- Nothing is saved until you click **Save**
- Generated text appears in purple until you change it

> [!NOTE]
> If **Generate** is unavailable, the page explains why, for example when the flow's phone number does not exist in the selected instance.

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
| **Save** is unavailable | A required field is empty | Complete the name, what entity is being called, end point, and judgement criteria |
| **Generate** is unavailable | The flow's phone number does not exist in the selected instance | Edit the flow and choose a number from the instance, or write the script manually |
| Warning about an identifier when you save | A script line spells out a number or code that no Caller Fact holds | Add a Caller Fact for that value |
| The Caller speaks the wrong language | A script line is written in a different language than the scenario | Rewrite the line in the scenario's language |
| The call ends before the flow finishes speaking | **Agent silence timeout** is too short | Increase it to at least 30 seconds |

---

[← Registering and Editing Flows](registering-and-editing-flows.md) Â· [Overview](README.md) Â· [Managing Scenarios →](managing-scenarios.md)
