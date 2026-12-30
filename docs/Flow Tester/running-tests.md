# Running Tests

A test run places the Caller's calls or chats to your flow and records the result of each scenario. You can run a single scenario, a selection, or a whole set, with or without personae, and repeat them.

## Before You Begin

- You have a flow selected and at least one saved scenario (see [Creating and Editing Scenarios](creating-and-editing-scenarios.md))
- If you want to run with personae, at least one enabled persona exists (see [Managing Personae](managing-personae.md))

## Running Scenarios

1. In the left sidebar, go to **Flow Insights** > **Flow Tester**.
2. Select the flow from the **Flow** list.
3. On the **Scenarios** tab, select the checkbox beside each scenario you want to run.
4. Click **Run Tests**. You can also click **Run** in the bulk toolbar.
5. In the **Run Tests** dialog, review the **Scenarios** list. You can search it, click **Filter by tag**, or click **Select all**. You can select up to 200 scenarios.
6. (Optional) For each scenario, use the version list to choose a specific version. The default is **Latest**.
7. (Optional) Enter a **Run name**, for example Nightly regression or billing flow.
8. (Optional) Turn on **Persona** and select the personae to use (see [Running with Personae](#running-with-personae)).
9. (Optional) Select a **Repeat** count from **Repeat 1×** to **Repeat 10×**.
10. Click the **Run** button, which shows the number of scenarios, for example **Run 1 scenario**.

To run a single scenario quickly, click the run button at the end of its row.

> [!NOTE]
> Each scenario runs its latest version, or the one you pick, with that version's call settings.

## Running with Personae

When **Persona** is on, the dialog shows a list of personae with their language and a description.

1. Turn on **Persona**.
2. Search or filter the list by language, or click **Select all**.
3. Select one or more personae.

Each scenario runs once for every selected persona of its language, and once for every Multilingual persona. If no selected persona matches, the scenario runs once without a persona. You can run a maximum of 200 scenarios so the number of personae must be 200 or less.

> [!WARNING]
> The number of tests grows quickly with scenarios, personae, and repeats. Each test is inexpensive, but the cost of running many tests adds up.

## Monitoring a Run

After you start a run, open it from the **Test Runs** tab to watch progress. In-progress scenarios show a tint that sweeps around them in the scenario list, and the summary tiles update as scenarios finish. See [Reviewing Test Results](reviewing-test-results.md).

## Run Status

| Status | Meaning |
|---|---|
| **Queued** | The scenario is waiting for a free line. Scenarios queue when the flow's **Maximum Suite Concurrency** limit is reached, or when your Amazon Connect instance has no free line or chat. In that case the result shows *Waiting for a free line on your Connect instance*. |
| **In Progress** | The scenario is on a call or chat right now, or is being analyzed and judged after it ends. |
| **Completed** | The run has finished and every scenario has a result. |

## Test Runs Tab

The **Test Runs** tab lists every run for the selected flow.

| Column | What it shows |
|---|---|
| **Test run** | The run name, or an automatic ID if you did not enter one. Runs started by a schedule use the schedule's name. |
| **Status** | The run status, for example **Completed** |
| **Scenarios** | How many scenarios have finished out of the total, for example 1/1 |
| **Outcomes** | The count of each verdict |
| **Pass rate** | The percentage of scenarios that passed |
| **Duration** | How long the run took |
| **Started** | When the run started and who started it |
| **Personae** | The personae used, or a dash if none |

Click **View →** to open a run.

When you view a run, you can see the scenario and results. If you have a test run using a non-English scenario, translate mode allows you to view the transcript side-by-side with it translated to English. This is if you need to validate a test case in a different language.

## Troubleshooting

| Problem | Cause | Solution |
|---|---|---|
| **Run Tests** is unavailable | No scenario is selected | Select one or more scenarios |
| Scenarios stay **Queued** | The flow's **Maximum Suite Concurrency** limit is reached, or your Amazon Connect instance is full | Wait for lines to free up, or raise **Maximum Suite Concurrency** or **Maximum Instance Concurrency** in [**Edit Flow**](registering-and-editing-flows.md#setting-concurrency) |
| A persona does not appear in the list | The persona is disabled or its language does not match | Enable the persona or select a persona of the scenario's language |

---


