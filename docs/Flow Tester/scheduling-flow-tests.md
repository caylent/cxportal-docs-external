# Scheduling Flow Tests

A scheduled test runs your flows automatically on a schedule and emails the results to your team. Use scheduled tests for regular checks on critical flows.

## Before You Begin

- At least one flow is registered with at least one scenario
- Decide whether to include personae
- Know who should receive the results email

## Opening Schedule Flow Tests

In the left sidebar, go to **Flow Insights** > **Schedule Flow Tests**.

The page lists each scheduled test as a card showing:

- The schedule name and an **Enabled** or **Disabled** toggle. A schedule that has finished shows **Ended**.
- When it runs, for example Every day, 11:53 am PST
- The flow, the scenarios (with a count of any additional scenarios), and the languages
- **Results** — A strip of bars for recent runs, with the latest run's count of passes, partials, fails, and errors

Use **Search by name** to find a scheduled test.

## Creating a Scheduled Test

1. Click **Create Scheduled Test**.
2. Enter a **Name**.
3. Under **Schedule**, choose **Repeat** or **On Date**.
    - For **Repeat**, set **Repeat every** to a number of days, weeks, or months. For weekly schedules, select the days of the week (**S M T W T F S**).
    - For **On Date**, choose the date the test runs once.
4. Set the time and the **Timezone**.
5. Under **Ends**, select **Never** or **On**, and enter an end date and time.
6. Under **Report To**, review the recipients. Your own address is added by default. Click **Add Teammate** to add more.
7. Under **Flow**, select a flow.
8. Under **Scenario(s)**, add at least one scenario. You can add several.
9. (Optional) Under **Personae**, add personae. The page shows the total number of tests that will run with your current selection.
10. Click **Add Flow** to add another flow to the same scheduled test. You can test up to 10 flows in one scheduled test.
11. Click **Save**.

> [!NOTE]
> Each time a schedule runs, every flow in it gets its own test run, which appears on that flow's **Test Runs** tab using the schedule's name.

## Choosing Scenario Versions

Each scenario you add runs the version shown beside it. **Latest** runs whatever version is newest when the test fires. If a scenario is deleted before then, it is left out and the results email says so.

## Who Receives the Results

Teammates in **Report To** receive an email with the results each time the test runs. Someone who is disabled or leaves stops getting it.

## Turning a Schedule On or Off

Use the toggle on a scheduled test's card to enable or disable it. A disabled schedule shows the date and time it was disabled.

> [!NOTE]
> A schedule that has ended shows **Ended**. Open it and change when it runs to run it again.

## Limits and Cost

- A scheduled test can include up to 10 flows
- A flow can run at most 200 tests at once
- Each test is inexpensive, but running many tests adds up. Check the total number of tests shown under **Personae** before you save.

## Troubleshooting

| Problem | Cause | Solution |
|---|---|---|
| **Scenario(s)** is unavailable | No flow is selected | Choose a flow first |
| A scenario or persona is missing from the results | It was deleted or disabled before the test ran | Restore it, or update the scheduled test |
| A teammate is not receiving emails | They are disabled or have left | Update **Report To** |

---

[← Managing Personae](managing-personae.md) Â· [Overview](README.md) Â· [Flow Tester Best Practices →](best-practices.md)
