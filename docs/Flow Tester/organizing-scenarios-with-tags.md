# Organizing Scenarios with Tags

Tags are colored labels that you attach to scenarios so you can filter them and run them together, for example by feature area or by type of test.

## Before You Begin

- Select a flow on the **Flow Tester** page
- Tags belong to a flow. Each flow can have up to 20 custom tags, and each scenario can carry up to 10 tags. There are four default tags including Happy path, Negative path, Edge case, and Adversarial.

## Creating a Tag

1. In the left sidebar, go to **Flow Insights** > **Flow Tester**.
2. Click the **Flow actions** (⋯) button, then select **Create Tag**.
3. Enter a **Name** (up to 48 characters).
4. Select a **Colour**. Choose **Auto** to use the color that this flow uses least, or pick one of the available colors.
5. (Optional) Enter a **Description** (up to 280 characters).
6. Click **Create Tag**.

> [!NOTE]
> The dialog shows how many of the 20 custom tags your flow has used.

## Adding or Removing Tags on Scenarios

You can tag one scenario or many at once.

1. On the **Scenarios** tab, select one or more scenarios, or open a single row menu.
2. Click **Manage tags**.
3. Select **Add tag** or **Remove tag**.
4. Select the tag from the **Tag** list.
5. Confirm the scenarios listed in the dialog. You can search the list, filter it, or click **Select all**. You can select up to 200 scenarios.
6. Click the confirmation button, for example **Add to 1 scenario**.

> [!NOTE]
> Scenarios that already carry the maximum of 10 tags are left unchanged.

You can also add tags while editing a scenario by clicking **Add tags** or **Edit tags**, and remove a tag by clicking the **x** on it.

## Filtering and Running by Tag

- On the **Scenarios** tab, click **Show filters** and select one or more values under **Tags**
- In the **Run Tests** dialog, click **Filter by tag** to narrow the list of scenarios to run together

## Deleting a Tag

Click the **Flow actions** (⋯) button and select **Delete Tag**.

## Related Tasks

- [Managing Scenarios](managing-scenarios.md)
- [Running Tests](running-tests.md)

---

[← Managing Scenarios](managing-scenarios.md) Â· [Overview](README.md) Â· [Running Tests →](running-tests.md)
