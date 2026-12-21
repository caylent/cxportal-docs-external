# Creating and Editing Suites

A suite tells Flow Tester how to reach the Amazon Connect contact flow you want to test: by a phone number (the number the Caller dials) that is attached to the contact flow, or by the contact flow directly for web chat. Creating a suite does not change anything in Amazon Connect.

## Before You Begin

- Know the name you want to use for the suite in Flow Tester. Each suite needs its own name.
- For a voice suite, have the phone number the Caller will dial. It can be a number from Amazon Connect or any other number.

## Creating a Suite

1. In the left sidebar, go to **Flow Insights** > **Flow Tester**.
2. Open the **Suite** list.
3. Click **Add New Suite** at the bottom of the list.
4. For **Channel**, select **Voice** or **Chat**.
5. Enter a **Suite name**. The name must not match another suite's name, ignoring case; otherwise the dialog reads *The name '<name>' is already taken by another Suite*.
6. For a voice suite, enter the **Phone number** the Caller dials to reach the contact flow. The Phone number field is a dropdown and text input combined. The dropdown lists the numbers in the CxPortal instance and the numbers other suites already use. Several suites can use the same number: a number that other suites use shows how many, and picking or typing it shows *Also used by* and their names. Selecting a number that exists in the instance unlocks features such as Auto-Generate and showing the contact ID in the test run view. You can also type any number with a country code that Amazon Connect supports, but those features are not available for it.
7. For a chat suite, pick the Amazon Connect contact flow. You can only select contact flows that exist in this CxPortal instance. Several suites can use the same contact flow.
8. Click **Create Suite**.

> [!NOTE]
> Each scenario, tag, and test run belongs to exactly one suite.

## Editing a Voice Suite

1. In the left sidebar, go to **Flow Insights** > **Flow Tester**.
2. Select the suite from the **Suite** list.
3. Click the **Suite actions** (⋯) button, then select **Edit Suite**.
4. Update any of the following fields:

| Field | Description |
|---|---|
| **Suite name** | The name shown in the **Suite** list. This is required. |
| **Phone number** | The number the Caller dials to reach this suite. Select a number from the dropdown or type any number with a country code that Amazon Connect supports. Numbers that exist in this CxPortal instance unlock Auto-Generate and the contact ID in the test run view. This is required. |
| **Max concurrent calls** | How many calls this number can take at once. Scenarios queue until a line is free. Amazon Connect limits concurrent calls for the whole instance, not per phone number, so set a value that keeps the total across all your phone numbers within the instance limit. Exceeding the limit can cause test runs to fail. The default is 5. |
| **Preferred Caller ID** | The number every test call dials from, even after a refusal, unless a scenario sets its own Caller ID. **Automatic** rotates through the available Caller IDs. |

5. Click **Save Changes**.

## Editing a Chat Suite

1. In the left sidebar, go to **Flow Insights** > **Flow Tester**.
2. Select the suite from the **Suite** list.
3. Click the **Suite actions** (⋯) button, then select **Edit Suite**.
4. Update the **Suite name**.
5. Click **Save Changes**.

## Deleting a Suite

To stop testing with a suite, click the **Suite actions** (⋯) button, select **Delete Suite**, and then click **Delete Suite** in the confirmation dialog. Nothing changes in Amazon Connect.

> [!WARNING]
> Deleting a suite permanently removes its scenarios, with every version, and its custom tags. Its test runs and their results are kept, but no list shows them. Confirm that you no longer need its scenarios before you continue.

If a scheduled test still names a deleted suite, it shows **Deleted suite** in place of the suite's name. [VERIFY: whether deleting a suite also removes it from scheduled tests, and disables a scheduled test left with no suites, as the API description in this release states.]

## Things to Keep in Mind

- The **Suite actions** menu is the same on the **Scenarios** and **Test Runs** tabs, but **Import Scenarios**, **Create Tag**, and **Delete Tag** are available only on the **Scenarios** tab.
- Use **Max concurrent calls** to avoid overloading a contact flow or phone line during large runs.

## Related Tasks

- [Creating and Editing Scenarios](creating-and-editing-scenarios.md)
- [Running Tests](running-tests.md)

---

