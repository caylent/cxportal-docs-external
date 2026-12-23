# Reviewing Agent Scorecards

The **Agent Scorecard** page shows per-agent adherence and activity KPIs for a date range you choose, with a scheduled-vs-actual timeline and an exportable day-by-day detail table.

## Before You Begin

- An Amazon Connect instance must be selected in the **Instance** selector
- Until you pick an agent, the page shows *Select an agent to view their scorecard.*

## Limits and Constraints

- The page shows one agent at a time — there is no side-by-side comparison; use Team Scorecard for cross-agent views
- Schedule Conformance shows awaiting data until conformance data is available for the range
- Change indicators apply to Today (vs. last day) and 7d (vs. last week) only
- The contact-timing KPI cards (Contacts Handled, Avg Handle Time, ACW, Occupancy) are hidden by default and are switched on per instance
- Custom ranges reach back 30 days, today included, because Connect recalculates adherence only 30 days back. The calendar disables older days, and a link whose range starts earlier is held at the oldest day
- **Export CSV** downloads the Adherence detail table only, not the KPI cards or timeline; use **Export PDF** for the whole page
- The **Timezone** dropdown appears only once the Range control does, which is after an agent is selected

## Step-by-Step Instructions

### Selecting an Agent and Date Range

1. In the **Search agent** box, type the agent's name or username (*Type a name or username…*).
2. Select the agent from the matching results.
3. In the Filters panel under **Range**, choose a date range: **Today**, **7d**, **30d**, or **Custom**. The Filters panel also offers a Routing Profile filter.
   - For **Custom**, click a start date in the calendar, then click an end date.
4. (Optional) In the Filters panel's **Timezone** dropdown, choose the time zone to read the day in. The scorecard opens in the Amazon Connect instance's time zone, and your choice is remembered for your next visit. The Adherence Timeline's hours, segment details, and event markers all follow it, and **Today**, **7d**, and **30d** are counted in that time zone. The KPI cards, their per-day charts, the prior-period comparison, and the Adherence detail table's days are all worked out on that time zone's days, and the scorecard reloads when you change it.

You can also land on this page with an agent pre-selected by following a drill-in link. When the agent list cannot load, the page reads *Agent directory unavailable — use a drill-in link to load a scorecard.*


### Reading the KPI Cards

The scorecard shows the two schedule-quality cards by default:

- **Adherence** — The agent's adherence percentage for the selected range, with a change indicator against the prior period (from last day for **Today**, from last week for **7d**) and the total time in and out of adherence (for example 8h 32m in / 46h out). A per-day chart shows the daily adherence values across the range.
- **Schedule Conformance** — The agent's conformance percentage. Shows **—** with *awaiting data* until conformance data is available. Its per-day chart leaves a gap for a day with no online time.

Percentages and change indicators are rounded to two decimals, the way Amazon Connect's report prints them; a change of 0.00 shows as neutral, with no arrow.

Contacts Handled, Avg Handle Time, ACW, and Occupancy are still calculated for the range but are not shown unless they have been switched on for the selected instance. 

### Reading the Adherence Timeline

The **Adherence Timeline** shows the range's overall adherence percentage, the same figure as the **Adherence** card, and one column per day (or per hour when viewing **Today**). Where there are no scored minutes in the range, the header reads **Not scheduled**, **Time off**, **Not started**, or **Not tracked** instead of a percentage; hover the label for the explanation. These are the same labels the Team Scorecard ribbon uses — see [Rows With No Adherence Figure](wfm-team-scorecard.md#rows-with-no-adherence-figure).

Each column has two tracks — **Top: Scheduled · Bottom: Actual**:

- The scheduled track shows the planned activities (for example **Work**, **Break**, **Lunch**)
- The actual track shows what the agent actually did (for example **Available**, **Break**, **Lunch**, **Offline**)

Time out of adherence is marked, in the **Out of adherence / min** color, in a strip above the tracks. Hover a marked stretch, or move to it with the keyboard, to see **Out of adherence**, the reason for the event (or *Out of adherence* when no reason is recorded), and its time range.

The legend defines the colors: **Productive**, **Non-productive**, **Offline**, and **Out of adherence / min**.

### Reviewing and Exporting Adherence Detail

1. Review the Adherence detail table below the timeline — it lists each day in the range.
2. Review the columns: **Date**, **Adherence %**, **Adherent Time**, **Non-adherent Time**, **Conformance %**, **Scheduled Hours**, **Actual Hours**, **Exception Count**, and **Exception Types**. **Actual Hours** is the agent's online time as Connect reports it. **Adherent Time** and **Non-adherent Time** show **—** for a day with no adherence data. **Exception Count** reads *Not available* when there is no exception data for the day, and **0** when there were no exceptions.
3. In the page header, click **Export CSV** to download the table, one row per day in the range. Adherent and non-adherent time export as minutes, and an exception count that is *Not available* exports as an empty cell.
4. (Optional) In the page header, click **Export PDF** to download the scorecard as a PDF. See [Exporting Workforce Management Data](wfm-reference.md#exporting-workforce-management-data).
