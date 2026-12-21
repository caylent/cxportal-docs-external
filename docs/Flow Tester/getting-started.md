# Getting Started with Flow Tester

This page walks you through opening Flow Tester, finding your way around the workspace, and running your first scenario.

## How to Access Flow Tester

1. Log in to CxPortal.
2. In the left sidebar, click **Flow Insights** to expand it.
3. Click **Flow Tester**.

Flow Insights also contains **Flow Analyzer**, [Flow Tester Personae](managing-personae.md), and [Schedule Flow Tests](scheduling-flow-tests.md).

**Note**: Flow Tester works within the instance shown at the top of the page. If you manage more than one instance, confirm that the correct one is selected before you begin.

## The Flow Tester Workspace

The **Flow Tester** page is organized around one suite at a time. A suite is tied to a phone number that is attached to the contact flow you want to test, or to a contact flow directly for web chat. Everything below the header applies to the suite you select.

### Suite and Phone Number

- **Suite** — Select the suite you want to work with. The list shows every suite for the instance, each with its phone number or, for a chat suite, its contact flow; a check marks the selected suite. At the bottom of the list, choose **A - Z** to sort the suites by name or **By #** to group them by phone number, with chat suites in a last **Web chat** group. Click **Add New Suite** to add a new one.
- **Phone Number** — Shows the number the Caller dials for the selected suite.
- **Chat** — Shows the contact flow being tested

### Scenarios Tab

The **Scenarios** tab lists every scenario for the selected suite. The number beside the tab name is the scenario count.

| Column | What it shows |
|---|---|
| **Scenario** | The scenario name and its short description. Click the name to open the scenario. |
| **Tags** | The tags attached to the scenario |
| **Last result** | The verdict of the most recent run and its date, or Never run. Click the result to open the run that produced it. |
| **Language** | The language the Caller speaks |
| **Version** | The latest version number of the scenario |
| **Updated** | When the scenario was last updated and who updated it |

Each row also has a run button and an **Open menu** (⋯) button. The toolbar above the table contains **Run Tests**, **Add Scenario**, and a **Suite actions** (⋯) menu. Use **Search Scenarios** to find a scenario by name, and **Show filters** to filter the list by **Tags** or **Languages**.

### Test Runs Tab

The **Test Runs** tab lists the past runs for the selected suite, with their status, outcomes, pass rate, duration, start time, and personae. Use the search box to find a run by name or ID.

## Your First Task: Run a Scenario

Try it: run an existing scenario and read the result.

1. On the **Flow Tester** page, select a suite from the **Suite** list.
2. On the **Scenarios** tab, select the checkbox beside a scenario.
3. Click **Run Tests**.
4. In the **Run Tests** dialog, confirm the scenario is selected, then click **Run 1 scenario**.
5. Wait for the run to finish. The scenario's verdict and confidence appear in the left-hand list.
6. Read the transcript and the judge's reasoning.

Each test run places a real call or chat to the suite's number, so a run takes a few minutes to complete. A typical short call takes about two to three minutes.

## What to Do Next

Now that you have run a scenario, here is what to do next:

- Add your own suite to Flow Tester → [Creating and Editing Suites](registering-and-editing-flows.md)
- Write a new scenario → [Creating and Editing Scenarios](creating-and-editing-scenarios.md)
- Understand every part of a result → [Reviewing Test Results](reviewing-test-results.md)
- Run tests automatically → [Scheduling Flow Tests](scheduling-flow-tests.md)

---


