# Managing Scheduled Changes

The **Scheduled Changes** page lists approved changes that have not executed yet.

Columns: **Change Type**, **Bulk** (a **Bulk (n)** badge on bulk changes), **Target**, **Description**, **Requester**, **Approver**, **Scheduled Date**, and a row actions menu. A change back carries a **Change back** label under its **Change Type** (see [Scheduling a Change Back](#scheduling-a-change-back)). **Target** names the item the change applies to; hover it to copy it or to see the full value. A change that is one record inside a bulk operation carries a **Bulk** badge beside its target, and its row menu offers only **View bulk change**.

For a scheduled update to a single DFC entity or item (**Update Entity**, **Update Sub-Entity**, or **Update Item**), hovering the target also shows an **Open in DFC** button, which opens that entity or item in DFC in a new tab. Scheduled creates don't show the button, because the entity or item doesn't exist in DFC until the change runs. If your browser blocks the new tab, a notification reads *Allow pop-ups to open this in a new tab*. If the entity or item can't be found, a notification reads *Could not find this entity in DFC. It may have been renamed or deleted.* (or *item*).

## Filtering and Searching

1. Use the **Filters** panel on the left to narrow the list:
    - **Target** — the exact name of one item, to list that item's scheduled changes (see [Searching a Target's History](#searching-a-targets-history))
    - **Change type** — the operation that will be performed
    - **Requester** — the user who submitted the change
    - **Approver** — the user who approved it
    - **Change type**, **Requester**, and **Approver** are searchable multi-selects, and each lists only the values present in the loaded changes. Selecting several values in one filter matches any of them; selections in different filters must all match.
2. Type in the **Search by keyword...** box above the table to filter the changes currently in the table.
3. Click **Clear Filters** to remove all filter selections and the target search, or **Hide filters** to collapse the panel.

### Searching a Target's History

The **Target** field in the Filters panel lists every scheduled change for one item, rather than filtering the scheduled changes already in the table.

1. In the **Filters** panel, type the item's name in the **Target** box.
2. Press **Enter**. The table lists the scheduled changes recorded for that target.
3. (Optional) Use the date range button below the **Target** box to limit the results to a period. It reads **All time** until you apply a range, and stays disabled until you have entered a target — hovering it beforehand shows *Enter a target first.*
4. Click the **X** in the **Target** box to clear both the search and its date range.

The target search counts as one active filter, and **Refresh data** reloads its results.

!!! info ""
    The target must be an exact match. When nothing matches, the table shows *No scheduled changes found* with the hint *Target must be an exact match.*

## Reviewing or Cancelling a Scheduled Change

1. In the left sidebar, click **Change Management** > **Scheduled Changes**.
2. Click the row menu (**Open menu**) on the change, then click **Review change**.
3. The **Scheduled Change Details** shows **Change Type**, **Item**, **Requester**, **Requester ID**, **Creation Date**, **Scheduled Date**, **Description**, and the **Before State** / **After State** diff. **Item** names the specific item the change applies to, such as a phone number, and shows a dash (**-**) when the change doesn't have one.
4. Click **Cancel** to cancel the scheduled change, or **Close** to leave it scheduled.

> **Warning:** Cancelling a scheduled change means it will not execute at its scheduled date.

## Scheduling a Change Back

A change back is a scheduled change that undoes a pending scheduled change at a later date and time.

1. In the left sidebar, click **Change Management** > **Scheduled Changes**.
2. Click the row menu (**Open menu**) on the change, then click **Change back**.
3. In the **Change back** dialog, set **Schedule change back for** to a date and time. It must be after the current scheduled date of the change, to the minute; otherwise the helper text *Must be after the current scheduled date* turns red.
4. (Optional) Enter a **Description (Optional)**.
5. Click **Schedule**, or **Cancel** to close the dialog without scheduling.

When the change back is scheduled, a notification reads *Change back scheduled* and the list refreshes. The change back appears in the list with a **Change back** label under its **Change Type**. If it can't be scheduled, a notification reads *Failed to change back*.

The dialog also shows **Priority** as **Medium**. You can't change it.

!!! info ""
    **Change back** appears only if you have Change Management admin permission [VERIFY: the user-facing name of the `gracl-admin` permission that shows this action]. It isn't offered on a change that is itself a change back, or on a single record inside a bulk change. It's disabled on a change that already has a pending change back.

## Exporting Scheduled Changes

1. In the left sidebar, click **Change Management** > **Scheduled Changes**.
2. (Optional) Narrow the list with the **Filters** panel, the target search, or the **Search by keyword...** box. The export contains the scheduled changes currently listed, in the order shown in the table.
3. Click **Export Scheduled Changes** in the page header.

The file is named `scheduled-changes-export-<YYYY-MM-DD>.csv` and includes the columns **Change Type**, **Target**, **Description**, **Requester**, **Approver**, and **Scheduled Date**. For a bulk change, **Change Type** includes the record count, for example *(Bulk: 4)*. Empty cells export as a dash (**—**).

!!! info ""
    **Export Scheduled Changes** appears once the list has loaded, and is unavailable when no scheduled changes match the current filters.

# Updating a Record's Description

Records on all three pages have an editable description.

1. Click the row menu (**Open menu**) on the record.
2. Click **Update description**.
3. The **Update Description** dialog opens ("Add or edit the description for this entry.").
4. Enter or edit the **Description**.
5. Click **Save**, or **Cancel** to discard your edits.
