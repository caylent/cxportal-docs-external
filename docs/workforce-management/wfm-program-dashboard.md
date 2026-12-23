# Monitoring the Program Dashboard

The **Program Dashboard** page shows program-wide adherence and conformance for a chosen date range.

## Before You Begin

- An Amazon Connect instance must be selected in the **Instance** selector
- Agents must have scheduled activities for the selected range — adherence and conformance are only measured against schedules
- Conformance tiles and columns show as unavailable until conformance data exists for the range

## Limits and Constraints

- The adherence and conformance target (92%) and the Adherence status thresholds (On Target ≥ 92% · At Risk 80–92% · Below Target < 80%) cannot be changed in the UI; the instance's configured thresholds are shown read-only on the Workforce Management [Settings](wfm-settings.md) page
- Group Performance rolls up by one Group by dimension at a time
- Schedule Conformance tiles and columns show as unavailable until conformance data exists for the range
- Schedule Conformance is uncapped — it can read above 100% when an agent works beyond their scheduled time, and the Schedule Conformance Trend axis extends past 100% instead of clipping those days
- Adherence and conformance percentages are rounded to two decimals, the way Amazon Connect's report prints them — 60.3269% reads 60.33% and 82.699% reads 82.70%
- Date ranges reach back 30 days, today included, because Connect recalculates adherence only 30 days back. The **Custom** calendar disables older days, and a link whose range starts earlier is held at the oldest day

## Step-by-Step Instructions

### Reading the Page

- **KPI tiles** — Total Agents Active, Scheduled Adherence (with the count of agents in adherence), Schedule Conformance, and Agents Off Schedule, with status badges such as Below Target and Needs Attention. When Connect has no adherence figure for anything in the selection, Scheduled Adherence shows **—** with no status badge rather than 0.0% Below Target, and Agents Off Schedule shows no On Track or Needs Attention verdict until there is a live count. The Total Agents Active, Scheduled Adherence and Schedule Conformance labels carry an information icon that opens the metric's definition, a **How it's calculated** list, and its data **Source**.
- **Trends** — Schedule Adherence Trend and Schedule Conformance Trend charts, each plotted against the target line (Target 92%). The axis runs 0–100% and extends higher when a series reads above 100%, so a day worked beyond schedule is not clipped at the top. Each point is labelled with its percentage — every day on a 7-day range, and at most 8 evenly spaced days, counted back from the latest, on a longer range. Hovering a point shows its value, for example *Adherence 74.76%*; a day with no conformance figure shows **—**.
- **Group Performance** — A table grouped by the Group by dimension (for example LOB, Team (hierarchy), Region, Team (tag), Routing Profile, or Staffing Group) with columns Group Name, Agents, Adherence %, In Adherence, Conformance %, In Conformance (agent-days), and Status. Status thresholds: On Target ≥ 92% · At Risk 80–92% · Below Target < 80%. A group counts as measured when Connect scored any of its time, so past days show figures too; a group Connect scored none of shows — for its percentages and **Not measured** in Status instead of failing the target. Not measured groups are hidden by default; when there are any, a **Show not measured (n)** switch in the table header lists them. When no group was measured in the window, the table reads *No group was measured in this window. Turn on “Show not measured” to list them.* Conformance % shows wherever the group had scheduled time. A final **All groups** row, which still covers every group, including hidden ones, totals the agents and shows Connect's adherence and conformance across all the groups, weighted by time, rather than averaging the groups' percentages. The In Adherence and In Conformance headings explain that the percentage beside each count is Connect's figure for the window. Each row's Actions menu offers **Open in Team Scorecard**, **View in Forecast, Capacity, and Scheduling**, and **View agents**. Agents with no value for the Group by dimension are totalled in an **Unassigned** row below **All groups**, which includes them. The Unassigned row is always listed and does not offer **View in Forecast, Capacity, and Scheduling**, because forecasts belong to a group. The Adherence %, Conformance % and status column headings carry an information icon that opens the metric's definition.
- **Filters** — **+ Filter**, **Date Range** (Today, 7d, 30d, Custom), and a **Timezone** dropdown. The dashboard opens in the instance's time zone, and the time zone and filters you last used are remembered for your next visit.

### Choosing a Date Range

1. In the Filters panel under **Date Range**, click **Today**, **7d**, or **30d**.
2. For a custom range, click **Custom** and pick the start and end dates.
3. (Optional) Choose a timezone in the **Timezone** dropdown.

### Filtering the Program

Click **+ Filter** in the Filters panel to narrow the dashboard to specific groups. Every dimension the instance reports is offered, including one that currently has no values — that dimension opens to **No values** rather than being hidden. KPI tiles, trend charts, and the Group Performance table all reflect the active filters.

!!! info ""

    A selection whose agents all score zero is still a scored population: the dashboard renders, with zeroes. *No adherence data for this selection yet. Widen the date range or clear the filters.* appears only when nothing in the selection was scored at all.

### Grouping the Performance Table

1. In the Group Performance section, open the **Group by** dropdown.
2. Choose **LOB**, **Team (hierarchy)**, **Region**, **Team (tag)**, or **Routing Profile**. The table opens on the instance's **Program Dashboard default Group By**, set on the Workforce Management settings page. A link that names a grouping opens with that one instead.
3. Read each row against the Adherence status thresholds: On Target ≥ 92% · At Risk 80–92% · Below Target < 80%.
4. (Optional) Click a row, or choose **Open in Team Scorecard** from its Actions menu, to open the Team Scorecard filtered to that group. The group name is a link, so you can also open it in a new browser tab. The scorecard keeps the dashboard's other active filters and its time zone. A one-day range opens on that day; a longer range opens on today, because the Team Scorecard shows one day at a time.
5. (Optional) In a row's Actions menu, click **View agents** to list the group's agents, then click an agent to open their Agent 360 profile. The list covers the dashboard's current date range, time zone, and filters, so it shows the agents the row was worked out from. Each agent shows their adherence and conformance, and, where they are available, the panel shows the agent count and the group's adherence and conformance above the list. These are the row's own figures.

The table opens grouped by the instance's default Group by when that dimension is offered and has values. Otherwise it opens grouped by **Staffing Group** where the instance reports it with values, and otherwise by the first dimension that has values.

!!! info ""

    Where an agent's profile cannot be opened, the panel says why rather than doing nothing — *This agent has no identifier yet, so their profile cannot be opened. Try refreshing the page.* or *The Connect instance is still loading. Try again in a moment.*

### Exporting the Program Dashboard

In the page header, click **Export CSV** to download the Group Performance table, one row per group in the table's order — a cell the table shows as — is left empty — or click **Export PDF** to download the dashboard as a PDF. See [Exporting Workforce Management Data](wfm-reference.md#exporting-workforce-management-data).
