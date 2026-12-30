# Registering and Editing Flows

A flow is the Amazon Connect contact flow, and the number or chat entry point that reaches it, that you want to test. Registering a flow tells Flow Tester how to reach it. Registering a flow does not change anything in Amazon Connect.

## Before You Begin

- Know the name you want to use for the flow in Flow Tester
- For a voice flow, have the phone number the Caller will dial. It can be a number from Amazon Connect or any other number.

## Registering a Flow

1. In the left sidebar, go to **Flow Insights** > **Flow Tester**.
2. Open the **Flow** list.
3. Click **+ Register Flow...** at the end of the list.
4. For **Channel**, select **Voice** or **Chat**.
5. Enter a **Flow name**.
6. For a voice flow, enter the **Phone number** the Caller dials to reach the flow. The Phone number field is a dropdown and text input combined. The dropdown lists phone numbers that are already in use as well as numbers in the CxPortal instance that are not yet registered. Selecting a number that exists in the instance unlocks features such as Auto-Generate and showing the contact ID in the test run view. You can also type any number with a country code that Amazon Connect supports, but those features are not available for it.
7. For a chat flow, pick the Amazon Connect contact flow. You can only select contact flows that exist in this CxPortal instance.
8. Click **Register Flow**.

> [!NOTE]
> Each scenario, tag, and test run belongs to exactly one flow.

## Editing a Voice Flow

1. In the left sidebar, go to **Flow Insights** > **Flow Tester**.
2. Select the flow from the **Flow** list.
3. Click the **Flow actions** (⋯) button, then select **Edit Flow**.
4. Update any of the following fields:

| Field | Description |
|---|---|
| **Flow name** | The name shown in the **Flow** list. This is required. |
| **Phone number** | The number the Caller dials to reach this flow. Select a number from the dropdown or type any number with a country code that Amazon Connect supports. Numbers that exist in this CxPortal instance unlock Auto-Generate and the contact ID in the test run view. This is required. |

5. To change the Preferred Caller ID or concurrency, expand **Advanced Options**. The section starts collapsed.

| Field | Description |
|---|---|
| **Preferred Caller ID** | The number every test call dials from, even after a refusal, unless a scenario sets its own Caller ID. **Automatic** rotates through the available Caller IDs. |
| **Maximum Instance Concurrency** | Shown only when the flow's phone number is in your Amazon Connect instance. See [Setting Concurrency](#setting-concurrency). |
| **Maximum Suite Concurrency** | How many of this flow's tests run at once. See [Setting Concurrency](#setting-concurrency). |

6. Click **Save Changes**.

## Editing a Chat Flow

1. In the left sidebar, go to **Flow Insights** > **Flow Tester**.
2. Select the flow from the **Flow** list.
3. Click the **Flow actions** (⋯) button, then select **Edit Flow**.
4. Update the Flow name.
5. To change concurrency, expand **Advanced Options** and set **Maximum Instance Concurrency** and **Maximum Suite Concurrency**. See [Setting Concurrency](#setting-concurrency).
6. Click **Save Changes**.

## Setting Concurrency

[VERIFY: The Edit dialog labels these fields "Maximum Instance Concurrency" and "Maximum Suite Concurrency", and the code calls a flow a "Suite" (for example, **Edit Suite**). Confirm the live UI terminology matches this page.]

Every chat flow, and every voice flow whose phone number is in your Amazon Connect instance, shares your Amazon Connect instance's capacity. For these flows, **Advanced Options** shows two fields:

| Field | Description |
|---|---|
| **Maximum Instance Concurrency** | The percentage of your Amazon Connect instance's capacity that all flows of the same channel (voice or chat) on the instance may use together, a whole number from 1 to 100. It applies to every one of those flows, not only the one you are editing. At 100%, tests may use every line: while they run, real callers can hear a busy tone, and new customer chats can be refused. |
| **Maximum Suite Concurrency** | The maximum number of this flow's tests that run at the same time. The rest wait in a queue. Select **Automatic** to allow up to the instance's maximum, or **Custom Ceiling** and enter a number the flow never goes above. A Custom Ceiling is a cap, not capacity reserved for the flow. |

For a voice flow whose phone number is not in your Amazon Connect instance, **Maximum Suite Concurrency** is a number field instead. Leave it blank to use the default of 5.

When you change **Maximum Instance Concurrency**, an alert lists the other flows whose limits change when you save. Lowering the percentage also lowers any Custom Ceiling that is above the new maximum, and raising the percentage later does not restore lowered ceilings.

A Custom Ceiling can't be higher than the percentage allows. If it is, the field shows an error in the form *Enter at most 8, the most your Connect instance allows at 40%*, with your instance's numbers. If you enter a ceiling higher than Flow Tester itself can run at once, a warning tells you the most Flow Tester runs at once for all customers.

If CxPortal can't use your instance's capacity yet, the **Maximum Instance Concurrency** field shows one of these messages instead:

| Message | What to do |
|---|---|
| *Reading your Connect quota…* | Wait for the quota to load. |
| *We couldn't read your Connect quota. We'll try again in 15 minutes.* | Try again later. |
| *Update the Flow Tester stack in your AWS account to use your Connect quota.* | Update the Flow Tester stack in your AWS account. |
| *We couldn't load your instance's concurrency.* | Click **Retry**. |

When your Amazon Connect instance has no free line or chat for a test, the test waits and tries again, up to 10 times. While it waits, the result shows *Waiting for a free line on your Connect instance* (*Waiting for a free chat on your Connect instance* for a chat flow). If the instance stays full, the test ends as **Unreachable** and shows the reason.

## Unregistering a Flow

To stop testing a flow, click the **Flow actions** (⋯) button and select **Unregister Flow**.

> [!WARNING]
> Unregistering removes the flow from Flow Tester. Confirm that you no longer need its scenarios and run history before you continue.

## Things to Keep in Mind

- The **Flow actions** menu is the same on the **Scenarios** and **Test Runs** tabs, but **Import Scenarios**, **Create Tag**, and **Delete Tag** are available only on the **Scenarios** tab.
- Use **Maximum Suite Concurrency** to avoid overloading a flow or phone line during large runs, and keep **Maximum Instance Concurrency** below 100% so tests leave lines free for real callers.

## Related Tasks

- [Creating and Editing Scenarios](creating-and-editing-scenarios.md)
- [Running Tests](running-tests.md)

---

