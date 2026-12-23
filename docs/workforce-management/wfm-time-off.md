# Reviewing Team Time Off

The **Time Off** page shows who is out, and which time-off requests are waiting on a decision, for the agents in the selected instance. Use it to see today's and upcoming leave, check a day's forecasted coverage before you act on pending requests, and look up the requests decided on a given day.

## Before You Begin

- An Amazon Connect instance must be selected in the **Instance** selector
- Your role must carry the Time Off permission. It is separate from the Agent Status permission and access to Agent Status, even at admin level, does not open Time Off.

## Limits and Constraints

- The page opens on **All**: every pending request, whatever its dates, plus approved, denied, and cancelled leave from 90 days back to 90 days ahead. The other date ranges look ahead: **Today**, **Next 7d**, **Next 30d**, or a custom range on the calendar
- The table opens on **Pending** requests only; click **Show all statuses** to list every status
- On **All**, **Pending** counts every pending request, whatever its dates. Under any other range, the page shows only the requests whose dates off overlap the range, pending requests included, and **Pending** counts only those
- Hours on the **Out today** and **Out on selected dates** tiles count approved leave only, and are an estimate for requests that run past the window: Connect reports one total per request, so each request is split in proportion to how much of it falls inside
- Connect publishes a request's hours only once the request is approved. A pending request shows an estimate from the agent's scheduled paid time, marked **est.**, where the schedule is published; where it is not, the request shows the time its dates span, marked **requested**, which is not the hours that will be deducted and is not added to any total. A request denied before approval has no hours. When an approved request counted on the **Out today** or **Out on selected dates** tile has no published hours, the tile reads *Hours not published yet* instead of a total
- Dates and times are shown in the time zone chosen in the Filters panel's **Timezone** dropdown. The page opens in the time zone you last chose on a Workforce Management page, or in the instance's time zone when you have not chosen one
- Connect does not publish who approved or denied a request, so the page does not show it
- The forecasted coverage chart reaches about a week ahead; requests after the last forecast day are in the table only
- Coverage is shown for the whole contact center, or for one forecast or staffing group; other filter selections show the agents-off chart instead
- **Decided on** looks back up to 89 days and cannot pick a future day
- The table shows all of its columns at every width; when they do not fit, scroll the table sideways. The **Agent** column stays pinned on the left and the column headings stay at the top as you scroll
- **Headroom by forecast group** covers a year at most

## Step-by-Step Instructions

### Reading the Summary Tiles

The tiles across the top of the page summarize the selected range:

| Tile | What it shows |
| --- | --- |
| **Out today** | Agents on approved leave today, with their hours of leave beneath (or *No leave today*, or *Hours not published yet*). The information icon explains how the hours are counted. |
| **Out on selected dates** | Agents on approved leave across the selected range, with their hours (or *No leave on selected dates*, or *Hours not published yet*). |
| **Pending** | Requests waiting on a decision, subtitled **All dates** on the **All** range and **In selected range** on any other range. |
| **Approved**, **Denied**, **Cancelled** | Requests in each outcome, subtitled **In selected range**. |

Tiles count agents, not requests: one agent with two requests is one agent off. Click **Pending**, **Approved**, **Denied**, or **Cancelled** to filter the table to that status, and click it again to clear the filter.

### Reading the Calendar

Between the summary tiles and the requests table, a month calendar shows how many agents are off on each day of the selected range. Each day shows an approved count (for example *12 approved*) and a pending count, outlined with a dashed border, for agents whose only leave that day is pending. An agent with approved and pending leave on the same day counts as approved only, and denied and cancelled requests are not counted.

- The counts follow the page's **Status**, **Agents**, group, and category filters, so on the default Pending view the calendar counts pending agents only. Click **Show all statuses** to count approved leave too.
- Today's date is highlighted. Use the previous and next month arrows to move through the range; days outside the range are muted.
- Click a day to narrow the table to it. The table reads *Showing requests on <day>* with a **Clear** link; click the day again or **Clear** to remove it.
- The calendar is hidden while you review requests by **Decided on**.

### Reading the Per-Day Chart

The per-day chart sits in the **Forecast and coverage** section below the requests table. The section is closed when the page opens; its header names the busiest day ahead (for example *Busiest day ahead: <day>, 5 off (2 pending)*). Click **Show** to open it and **Hide** to close it. The chart does not appear for a single-day range.

- **Forecasted coverage per day** — Where the forecast reaches the range, each bar shows the day's coverage at its busiest moment (scheduled agents over required agents), read against a **100% coverage** line. A day at or above the line is **Covered** (green); a day **Under 100%** is red and marked with **!**. Pending leave sits on top of a bar as a yellow slice: the coverage approving it all would take away. Weekends are shaded, and a day inside the forecast span without data is banded *No forecast yet*. Where the forecast ends before the range does, a note reads *The forecast reaches <day>. Requests after that are in the table below.*
- **Agents off per day** — Where the forecast reaches none of the range, the chart shows approved agents per day with pending agents stacked on top, names the **Busiest** day, and says why no coverage is shown.

Hover a day to see its full date, its approved, pending, and denied counts, and, where forecast, a **Forecast** section — for example *100% at 2:00 PM: 14 of 14 needed* and *93% if pending is approved, 1 short*. A line under 100% shows in red.

To narrow the table to one day, click its bar. The table reads *Showing requests on <day>* with a **Clear** link; click the bar again or **Clear** to remove it. Changing the date range drops a chosen day.

### Reading Headroom by Forecast Group

Below the chart in the **Forecast and coverage** section, **Headroom by forecast group** shows approved and pending leave per day against the forecast, for one forecast group at a time.

1. Choose a group in the **Forecast group** dropdown. **No forecast group** is offered when agents without a forecast group have leave in the range. Days are shown in the time zone named beside the dropdown (*Days in <zone>*).
2. Read each day's row: **Day** · **Approved** · **Pending (est.)** · **Headroom** · **If pending approved**, in hours and minutes. A negative headroom figure is a shortfall and shows in red with a minus sign, and a day that would fall short if the pending leave were approved is highlighted. A line such as *+2 requests not estimated* or *+1 request without hours* counts leave the hours leave out. A day with no forecast shows —.

Headroom is shown for the whole contact center, or for one forecast or staffing group; other filter selections show a note instead of figures.

### Filtering the Requests

In the Filters panel:

1. Under **Dates off**, click **All**, **Today**, **Next 7d**, or **Next 30d**, or click **Custom** and pick a start and an end date.
2. Under **Timezone**, choose the time zone the page reads in. The range bounds, the calendar, the day filter, the table's dates, and the exports all follow it.
3. Under **Group Filters**, click **+ Filter** to narrow to a team or other group. 
4. Under **Agents**, type in **Search agents…** and select one or more agents.
5. In the **Status** dropdown, select one or more statuses. The page opens with **Pending** selected. 
6. In the **Category** dropdown, select one or more leave categories. The list is searchable and always offers every category in the range.
7. To reset every filter, click **Clear Filters** at the top of the panel.

When a status filter is active, a line above the table reads, for example, *Showing Pending only*. On the default Pending view the line ends in **Show all statuses**, which lists every status; once you choose statuses yourself, it ends in a **Clear** link that removes just that filter. The time zone, group filters, categories, and table order are remembered for your next visit, and the time zone you choose carries to the other Workforce Management pages; the date range, statuses, agents, and time zone are kept in the page address, so a copied link shows its recipient the same view.

### Reviewing Requests Decided on a Day

1. In the Filters panel under **Decided on**, click **Today**, or click **Pick a day** and choose a date.
2. The table lists the requests decided that day, whatever their leave dates. The date range and the per-day chart are hidden, and the tiles show only **Approved**, **Denied**, and **Cancelled**, subtitled **Decided that day**.
3. To return to the leave-date view, click **Clear** on the *Requests decided on <day>* line above the table.

### Reading the Requests Table

When requests carry staffing groups, the table is titled **Requests by staffing group** and lists one row per staffing group, alphabetically, with **No staffing group** last. Every group is closed when the page opens: click a group's row to list its requests beneath it, or click **Expand all** or **Collapse all**. A group row shows its request count, the next pending start (*Next is <date>*), its pending hours (marked **est.** when they include an estimate), *+N not estimated* when some pending requests have no hours, and an *N pending* chip when the group also holds other statuses. Without staffing groups, the table is titled **Requests** and lists one row per request.

By default, pending requests come first, then approved, denied, and cancelled, with the soonest start first within each group. A pending request whose dates have passed is tinted and marked **Date passed**.

| Column | What it shows |
| --- | --- |
| **Agent** | The agent's name, with their Connect username beneath when available. Click the name to open the agent's Agent 360 profile. |
| **Category** | The leave category from Connect. |
| **Dates off** | The days the request covers. The year is left out for the current year. When leave starts or ends part-way through a day, the clock times show beneath the dates. |
| **Duration** | The request's length in hours and minutes (for example 8h 30m). Hover the figure, or move to it with the keyboard, to see what it counts: Connect's hours read *Hours Connect deducted for this request.*, and a pending request's estimate, marked **est.**, reads *Scheduled paid time inside the request; unpaid breaks, lunches and unscheduled days aren't counted.* Where the request reports when its hours fall, the tooltip first lists the hours by day, in the page's time zone. A pending request with no estimate shows the time its dates span, marked **requested** — hover it for *No published schedule covers these dates yet. This is the time requested, not the hours that will be deducted.* Shows — when there is no figure; hover it for the reason: *Schedule not published for these dates, so no estimate is available.* (pending) or *Connect has not published hours for this request.* |
| **Status** | **Pending**, **Approved**, **Denied**, or **Cancelled**. |
| **Submitted** | When the request was made. |
| **Supervisor** | The agent's supervisor, from the agent's **Supervisor** user tag in Amazon Connect. Shows — when the agent has no Supervisor tag. Appears when at least one agent in the table has a supervisor, whether or not requests carry staffing groups. |
| **Decided** | When the request reached its current decision. Shows — while the request is pending or when Connect does not have the time. |
| **Last changed** | When the request last changed in Connect. |
| **Staffing group** | The agent's staffing group. Appears when requests carry staffing groups. |

Click a column heading to sort by it, click it again to reverse the order, and click it a third time to return to the default order. Requests with no value in the sorted column, such as no time or no published duration, are listed last whichever way the column is sorted. To return to the default order, click **Default order** above the table.

### Exporting Time Off

In the page header:

- Click **Export CSV** to download every request under the current filters, in the table's order. A request without published hours has an empty duration cell; a pending request's estimate is in its own **estimated_duration_minutes** column. Each row also carries the agent's **staffing_group** and **supervisors** (separated by semicolons).
- Click **Export PDF** to download the tiles, calendar, table, and **Forecast and coverage** section as a PDF; every group and the forecast section are opened for the capture. The first page lists the **Dates off** range (on **All**, *All pending; decided <from> – <to>*) or the decided-on day, time zone, request count, grouping (*Grouped by: Staffing group*), and active filters.

See [Exporting Workforce Management Data](wfm-reference.md#exporting-workforce-management-data).

## Troubleshooting

| Message | What it means |
| --- | --- |
| *Time off could not be loaded. Check your connection and try again.* | The request for the page's data failed. Click **Retry**. |
| *No pending requests.* | Nothing is waiting on a decision in the default Pending view. On a range other than **All**, the line beneath reads *None has dates off in the selected range.* — pending requests may exist outside the range. Click **Show all statuses** to list approved, denied, and cancelled requests. |
| *No time off requests for this range.* | No requests fall in the selected range. Try a longer date range. |
| *No requests match the active filters.* | Your filters exclude every request. Widen the selection or click **Clear all filters**. |
| *No requests were decided on this day.* | Nothing was decided on the chosen **Decided on** day. |
| *Headroom could not be loaded.* | The headroom request failed. Click **Retry**. |
| *Headroom covers a year at most. Pick a shorter range to see it.* | The selected range is longer than a year. |
| *No forecast reaches these dates, so headroom cannot be shown.* | The forecast reaches about a week ahead; pick nearer dates. |
