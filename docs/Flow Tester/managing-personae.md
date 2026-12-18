# Managing Personae

A persona is a character the Caller plays throughout a test call. Use personae to test how your flow handles different languages, voices, and speaking styles without writing a new scenario for each one.

## Before You Begin

- Know the language the persona should speak. A persona only runs with scenarios in the same language, unless it is **Multilingual**.
- Decide who the persona is and how they answer calls

## Opening the Personae Page

In the left sidebar, go to **Flow Insights** > **Flow Tester Personae**.

The page lists every persona with these columns:

| Column | What it shows |
|---|---|
| **Persona Name** | The persona's name. Click it to open the persona. |
| **Identity** | A summary of who the persona is |
| **Traits** | The personality traits attached to the persona |
| **Language** | The language the persona speaks |
| **Voice** | The Amazon Connect voice the persona uses |
| **Tests** | How many tests have used the persona |
| **Enabled** | A toggle that turns the persona on or off |

Use **Search Personae** to find a persona by name, and **Show filters** to filter by **Traits** or **Languages**.

## Creating a Persona

1. Click **Create Persona**.
2. Enter a **Name** (up to 40 characters).
3. Select a **Language**: **English (US)**, **Spanish (US)**, **French (France)**, or **Multilingual**.
4. Enter an **Identity**. Describe who the persona is, for example a 54-year-old woman in a hurry. English is not her first language and she has a thick accent. The Caller plays this persona on every line it says, scripted lines included. You can use up to 1,000 characters.
5. (Optional) Enter a **Response Behavior**. Describe how the persona answers, for example gives short answers, interrupts when kept waiting, and asks for a manager if it takes too long. It changes how things are said, never what is said or done. You can use up to 1,000 characters.
6. (Optional) Click **Add Personality Trait** and select one or more traits.
7. Select an **Amazon Connect Voice**. The list depends on the language you chose.
8. Click **Save**.

A to-do indicator at the top of the page shows what is still needed.

> [!NOTE]
> The voice applies to voice calls. A chat test does not use it.

## Creating a Personality Trait

A personality trait is a word or two that tells the Caller about its character, for example Impatient. Any persona can carry a trait.

1. On the **Flow Tester Personae** page, click the **Persona actions** (⋯) button.
2. Select **Create Trait**.
3. Enter a **Name** (up to 40 characters).
4. Click **Create Trait**.

The dialog shows how many traits you have created. You can create up to 100.

## Editing a Persona

1. Click the persona's name on the **Flow Tester Personae** page.
2. Change any field. The page shows a status such as **Ready to Test** and a **Saved** indicator.
3. Use the **Enabled** toggle to turn the persona on or off.

The panel on the left shows when the persona was created and updated, its ID, and its most recent tests.

> [!NOTE]
> Disabled or deleted personae are left out of runs and scheduled tests that include them.

## Deleting Personae and Traits

Use the **Persona actions** (⋯) menu to select **Delete Persona** or **Delete Trait**. You can also use the delete button on a persona's page.

## Using a Persona in a Test

- In the **Run Tests** dialog, turn on **Persona** and select personae (see [Running Tests](running-tests.md))
- In a scheduled test, add personae under **Personae** (see [Scheduling Flow Tests](scheduling-flow-tests.md))

---

[← Reviewing Test Results](reviewing-test-results.md) Â· [Overview](README.md) Â· [Scheduling Flow Tests →](scheduling-flow-tests.md)
