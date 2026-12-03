---
description: >-
  Select multiple items in an entity and edit or delete them through a single
  change request.
---

# Bulk Editing and Deleting Items

Bulk actions let you change or remove many items at once instead of submitting a separate change request per record. You select items in an entity's items view, apply a shared edit or a delete, and the whole batch is submitted as one change request. An approver can then approve or reject the batch in one action, or act on individual items inside it.

***

## Key Terms

| Term                    | Definition                                                                                                                               |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **Bulk edit**           | A single edit applied to every selected item. Only the fields you set are changed; untouched fields keep their existing per-item values. |
| **Bulk delete**         | A single action that removes every selected item, behind its own confirmation.                                                           |
| **Bulk change request** | The single change request that bundles every item in the batch through the standard approval flow.                                       |
| **Inbound reference**   | A link from another item to one of your selected items. Items with inbound references block a bulk delete.                               |
| **Criticality**         | The priority you assign to the change request at submission: **Normal** (default) or **Urgent**.                                         |

***

### Permissions

Before you can bulk edit or bulk delete:

* Your role must have the **Bulk editing** capability enabled in DFC Permissions. Without it, the row checkboxes and bulk controls are not shown and any bulk attempt is refused. See [Managing DFC Permissions.](managing-dfc-permissions.md)
* Roles with the **Admin** permission level always have bulk editing — it's enabled automatically and can't be turned off.
* You also need the item edit rights (for bulk edit) or delete rights (for bulk delete) on the entity. The bulk-editing capability doesn't add access beyond your existing item permissions.
* To copy items to another entity, you need view rights on the items in the source entity and a permission level that allows creating items. Create rights on the target entity are checked when you choose it.

!!! note

    Roles that existed before this feature default to bulk editing off. An administrator must turn it on per role.

***

### Limits and Constraints

* **500-item maximum.** A single bulk edit or bulk delete can cover up to 500 items. Larger submissions are rejected.
* **Three fields can't be bulk edited.** The item's primary field, the schedule (hours of operation) field, and the closure field are shown read-only in the **Bulk Edit** modal with a note that they must be edited on individual items. All other fields, including references and Amazon Connect resources, can be bulk edited.
* **Selection follows the filter.** The header select-all checkbox selects every item currently shown. If the active filter matches more items than are shown, a banner lets you select all matching items.
* **Selection is kept when column filters change.** Items you selected stay selected when you change or clear a column filter, even if the filter now hides them. Items you select under a new filter are added to your earlier selection, and a bulk edit or delete applies to every selected item, including hidden ones. Switching to a different entity starts a fresh selection.
* **Bulk delete is all-or-nothing on references.** If any selected item still has inbound references, the whole submission is blocked before a change request is created — including the items that aren't referenced.
* **Changes apply after approval.** Bulk edits and deletes route through the standard DFC change-request flow. Nothing changes until the request (or an item within it) is approved.
* **Copies skip existing items and can't be reverted.** When you copy items to another entity, items that already exist in the target are skipped. A copy can't be reverted from the audit log — delete the copied items from the target entity instead.

***

## Step-by-Step Instructions

### **Select Items**

Start every bulk action by selecting items in the entity's items view.

1. In the **DFC Browser**, select the entity and open its items view.
2. Tick the checkbox on each row you want to include, or tick the header checkbox to select all items currently shown.
3. If your filter matches more items than are shown, a banner appears offering **Select all \[N] items matching the filter**. Click it to include every matching item.
4. A bulk-action toolbar appears above the table showing the selection count — **Bulk Edit: \[N]** — with **Bulk Edit**, **Delete**, and **Clear** actions.

**Note:** Changing or clearing a column filter doesn't clear your selection — the toolbar count and the **Bulk Edit** modal include items the current filter hides. Click **Clear** to deselect everything and hide the toolbar.

***

### **Bulk Edit Items**

Apply the same field values to every selected item in one action.

1. In the bulk-action toolbar, click **Bulk Edit**.
2. The **Bulk Edit** modal opens. It lists the selected items — click the **x** next to any item to remove it from the batch — and shows every field blank.
3. Set a value on each field you want to change. Any field you set is applied to every selected item; fields you leave untouched are unchanged on each item.
4. Click **Review changes**. Each value you set is checked against its field's rules before the confirmation step opens. If a value is invalid, the modal stays on this step and the message appears under the field — correct it and click **Review changes** again.
5. The confirmation step lists the change for each selected item. Enter an optional **Description**, set the **Criticality** (**Normal** or **Urgent**), and optionally set **Schedule For** to schedule the change.
6. Click **Yes, Submit Changes**.

The batch is submitted as a single change request and appears in the approval queue.

!!! note

    The primary field, schedule (hours of operation) field, and closure field appear read-only with a short note — edit these on individual items instead. Reference fields in the confirmation summary display the referenced item's key name.

***

### **Bulk Delete Items**

Remove every selected item in one action, behind its own confirmation.

1. In the bulk-action toolbar, click **Delete**.
2. The **Delete \[N] items** modal opens with a destructive-action warning. It lists the items to delete — click the **x** next to any item to remove it from the batch.
3. Expand **Change Request Details** to add a description, criticality, and optional schedule.
4. Click **Delete \[N] items**.

The deletion is submitted as a single change request. Items are permanently removed only after approval.

!!! warning

    Bulk delete is a destructive action. If any selected item is still referenced by other items, the whole submission is blocked and nothing is deleted. The error message names the blocking items by their primary key so you can remove them from the selection and retry.

***

### **Copy Items to Another Entity**

Copy every item from one entity into another entity in the same instance. You don't select items for a copy — the whole entity is copied.

1. In the **DFC Browser**, select the entity you want to copy from.
2. Click **More** (ellipsis) next to the entity's name, then click **Copy items to…**.
3. The **Copy items to…** dialog opens. Choose the target entity from the entity list. Expand an entity to show its sub-entities, or use the search box to find an entity among the expanded ones.
4. CxPortal checks the entity you chose and shows a summary, for example "12 items: 10 will be copied, 2 skipped (already exist)". Click **[N] skipped** to see which items are skipped.
5. Click **Review copy**. The button is unavailable when there are no items to copy.
6. The **Confirm copy** step shows how many items will be copied from the source to the target, and how many are skipped because they already exist there. Enter an optional **Description**, set the **Criticality**, and optionally set **Schedule For** to schedule the change.
7. Click **Copy items**. To change the target, click **Back**.

The copy is submitted through a change request.

!!! info ""
    You can't choose the entity you're copying from — it's shown as **Current entity**. If the target can't receive the copy, the entity is unavailable and the reason appears below its name. 

!!! warning ""
    If a copy stops partway, some items may already have been written to the target. The error lists the items that weren't copied, and the summary is refreshed to show what's left to copy.

***

### **Approve or Reject a Bulk Change Request**

Approvers review the whole batch as one request and can act on it at either level.

1. Go to **Change Management** > **Change Requests**.
2. Open the bulk change request. The details show the change type (for example, **Bulk Delete Items**), requester, criticality, and a **Change Summary** with the number of records affected and the list of affected records.
3. Choose one of the following:
   * **Approve Bulk** — approves every item in the batch.
   * **Reject Bulk** — rejects every item in the batch. No items are changed.
   * **View Individual Records** — steps through each record in the batch. Approve or reject each one, and use **Back to Bulk View** to return to the batch.

Only approved items are changed or deleted. Rejected items keep their previous values.

!!! note

    For bulk deletes, the individual record view shows the **Before State** of each item so you can review exactly what will be removed.

***

### **Review Bulk Actions in the Audit Log**

Every item in an actioned batch is recorded in the audit history.

* The audit record shows the requester, approver, approval date, description, criticality, that the request was a bulk request, and a **Change Summary** listing the affected records.
* Use **View Individual Records** on the audit record to see the per-item outcomes.
* An approved bulk action can be reverted from the audit record with **Revert Bulk**.

***

### Common Use Cases

The following scenarios highlight when bulk actions are commonly used.

??? note "Update a shared value across similar records"

    Set the same queue, flag, or routing value on a whole set of items — for example regional holidays or agent skills — in one submission instead of editing each record.

??? note "Clean up an obsolete set of items"

    Select and delete a group of records that are no longer needed, with reference safety preventing you from removing anything that's still in use.

??? note "Keep records consistent across an entity"

    Correct a value that has drifted across many items so every record matches, reviewed by an approver as a single change.

***

### Troubleshooting

| Problem                                                                             | Cause                                                                                             | Solution                                                                                                                |
| ----------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| **Row checkboxes and bulk controls don't appear**                                   | Your role doesn't have the **Bulk editing** capability, or lacks edit/delete rights on the entity | Ask an administrator to enable **Bulk editing** for your role in DFC Permissions.                                       |
| **Bulk delete fails with "Cannot delete: item(s) still referenced by other items"** | One or more selected items have inbound references                                                | The error names the blocking items by primary key. Remove them from the selection (or remove the references) and retry. |
| **A field in the Bulk Edit modal is read-only**                                     | Primary, schedule (hours of operation), and closure fields can't be bulk edited                   | Edit these fields on individual items.                                                                                  |
| **Submission is rejected for batch size**                                           | The selection exceeds 500 items                                                                   | Split the work into batches of 500 items or fewer.                                                                      |
| **Review changes doesn't open the confirmation step**                               | A value you set doesn't meet its field's validation rules                                         | The message appears under the affected field. Fix the value and click **Review changes** again.                         |
| **Copy items to… doesn't appear in the More menu**                                  | Your role doesn't have the **Bulk editing** capability, can't view items on the entity, or can't create items | Ask an administrator to check your role in DFC Permissions.                                                             |
| **A target entity is unavailable in the Copy items to… dialog**                     | It's the entity you're copying from, or the copy check rejected it                                 | Read the reason shown below the entity name, and choose another target.                                                 |

***
