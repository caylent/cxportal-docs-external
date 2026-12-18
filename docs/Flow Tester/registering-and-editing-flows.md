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
| **Max concurrent calls** | How many calls this number can take at once. Scenarios queue until a line is free. Amazon Connect limits concurrent calls for the whole instance, not per phone number, so set a value that keeps the total across all your phone numbers within the instance limit. Exceeding the limit can cause test runs to fail. The default is 5. |
| **Preferred Caller ID** | The number every test call dials from, even after a refusal, unless a scenario sets its own Caller ID. **Automatic** rotates through the available Caller IDs. |

5. Click **Save Changes**.

## Editing a Chat Flow

1. In the left sidebar, go to **Flow Insights** > **Flow Tester**.
2. Select the flow from the **Flow** list.
3. Click the **Flow actions** (⋯) button, then select **Edit Flow**.
4. Update the Flow name.
5. Click **Save Changes**.

## Unregistering a Flow

To stop testing a flow, click the **Flow actions** (⋯) button and select **Unregister Flow**.

> [!WARNING]
> Unregistering removes the flow from Flow Tester. Confirm that you no longer need its scenarios and run history before you continue.

## Things to Keep in Mind

- The **Flow actions** menu is the same on the **Scenarios** and **Test Runs** tabs, but **Import Scenarios**, **Create Tag**, and **Delete Tag** are available only on the **Scenarios** tab.
- Use **Max concurrent calls** to avoid overloading a flow or phone line during large runs.

## Related Tasks

- [Creating and Editing Scenarios](creating-and-editing-scenarios.md)
- [Running Tests](running-tests.md)

---

[← Getting Started with Flow Tester](getting-started.md) Â· [Overview](README.md) Â· [Creating and Editing Scenarios →](creating-and-editing-scenarios.md)
