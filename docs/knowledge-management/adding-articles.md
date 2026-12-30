# Adding Articles

## Before you Begin

**Articles** are the specific content pieces inside of your Knowledge Base. AI Agents in your contact flows use the information in your articles to answer questions and solve customer issues.

For optimal results, use Markdown written in .txt files for your articles. Markdown is designed to be simple and readable, allowing a Large Language Model (LLM) to easily parse and understand the content. Other content types can contain multiple or complex formats and lead to inaccurate interpretations by the model. In addition to using Markdown, remove all images from your content.

On the articles page you can see all of the articles within your Knowledge Base and the following details:

* **Article Title**: This column displays the title of the article. Articles brought in by a Q in Connect sync are named with their full folder path, and this column shows just the file name for them. A title you set yourself is shown as you typed it, even when it contains a `/`.
* **Path**: This column displays the article's full path in storage, including its folders (for example `policies/hr/leave.pdf`). Long paths are shortened with an ellipsis — hover the cell to read the whole path.
* **Knowledge Base**: This column displays the Knowledge Base where the article resides.
* **Association**: This column displays the association of the content with Connect Contact Flows.
* **Last Updated**: This column displays the date the article was last changed.
* **Modified By**: This column displays the user who last updated the article.
* **Tags**: This column displays the tags on the article.
* **Summary:** This column displays the AI summary of the article contents.
* **Thumbs Up** and **Thumbs Down**: These columns appear when usage metrics are shown, and display how many thumbs-up and thumbs-down ratings agents gave the article in the selected date range. See [Review Usage Metrics and Agent Feedback](#review-usage-metrics-and-agent-feedback).

You can sort the list by **Article Title**, **Path**, **Knowledge Base**, **Association**, **Last Updated**, or **Modified By**, and by **Thumbs Up** or **Thumbs Down** when usage metrics are shown. To resize a column, drag the right edge of its header and double-click the edge to restore the column's default width.

### Switch Between List and Card View

The articles page has a **List view** and a **Card view**. Use the two view buttons to the right of the **Search Articles** box to switch between them. The list view is the table described above. The card view shows each article as a card, in up to three columns depending on the width of the page.

Each card shows:

* The article title. Click it to open the article. Hover a long title to read it in full.
* The article's format and size, for example `PDF · 430.5Kb`.
* **FLOW:** the associated contact flow, when the article has one, and **KB:** the Knowledge Base where the article resides.
* **Summary:** the AI summary of the article contents.
* The tags on the article.
* **Modified** followed by the date the article was last changed, and the user who last updated it.
* The thumbs-up and thumbs-down counts, when usage metrics are shown. Hover a count to see what it measures.

The card view has no column headers, so you sort the cards from the sort button beside the view buttons. The button shows the current order, which is **Last updated (newest)** until you pick another. Open it and click **Title**, **Knowledge base**, **Association**, **Last updated**, or **Modified by**, or **Thumbs up** or **Thumbs down** when usage metrics are shown. Clicking an option repeatedly switches between ascending and descending order and then turns the sort off. Both views use the same sort order, but the cards can't be sorted by **Path**, so a **Path** sort is removed when you switch to the card view.

If you have Admin permissions, each card has a checkbox, and clicking an empty area of the card also selects or clears it. The card's menu has the same actions as a row in the list view.

Your choice of view, the articles you have selected, and where you scrolled to are kept when you open an article and return to the articles page. They are reset when you leave Knowledge Management.

***

## Limits and Constraints

* Supported file formats include .txt, .html, .docx, and .pdf. The file size limit is 1 MB per article.
* .md and .doc file types aren’t supported.
* You can have up to 5,000 articles per Knowledge Base.

***

## Step-by-Step Instructions

### Add an Article

Use the following steps to add a single article to a Knowledge Base:

1. Open **CxPortal**.
2. On the left menu, expand **Knowledge Management** and then click **Articles**.
3. In the upper right corner of the screen, click **Actions**.
4. Click **Add New Article.**
5. Select a Knowledge Base to add the article to and click **Continue**.
6. Enter the article name.
7. Enter content into the content box or click **Upload File** to browse and upload a file from your computer.
   1. You can type and edit directly into the content box. As you input content, you can see the markdown text on the left and a preview of the edited text on the right. The content is saved as a .txt file. Additionally, you can select a template and manually fill in the content sections.
   2. You can upload .txt, .html, .docx, and .pdf files directly from your computer. If you upload a .html file, you can edit the code in the content box.
8. (Optional) To associate the article with a contact flow, in the **Flow Association** card on the right, select a contact flow from the **Association** dropdown.
9. (Optional) To tag the article, in the **Tags** card on the right, click **Add tag +** and add your tags. You can add up to 50 tags to an article. See [Tag Restrictions](managing-tags.md#tag-restrictions) for more information.
10. Once you add your content, click **Create Document**.

When CxPortal displays an .html article, such as in the content preview or on the article details page, it shows the article as formatted content but removes the article's own styling and interactive elements: `<style>` and `<link>` tags, inline `style` and `class` attributes, scripts, and form controls such as buttons, inputs, and text areas. Links set to open in a new tab still open in a new tab. Only the display is affected; the article file isn't changed.

If you added tags or a contact flow association, the article details page shows their sync status while CxPortal applies them in Connect:

* **Syncing tags and flow association to Connect.** The sync is in progress. This usually takes a few seconds.
* **Still syncing tags and flow association to Connect.** The sync is still running and the page has stopped checking automatically. Refresh the page to check again.
* **Tags and flow association could not be applied in Connect.** The sync failed. Edit the article and save to try again.

***

### Upload Multiple Articles  <a href="#edit-articles" id="edit-articles"></a>

Use the following steps to add multiple articles to a Knowledge Base:

1. Open **CxPortal**.
2. On the left menu, expand **Knowledge Management** and then click **Articles**.
3. In the upper right corner of the screen, click **Actions**.
4. Click **Upload Multiple Files**.
5. Under **Files Destination**, select a Knowledge Base from the dropdown.
6. Under **Upload Content**, drag and drop files into the box or browse files on your computer. Supported formats are .docx, .pdf, .txt, and .html, with a size limit of 1 MB per file.
7. Review the files in the **Upload Queue**. You can sort the queue by **Article Title**, **File Type**, or **Size**, click **Add More Files** to add files, or click the trash icon on a row to remove that file. A file with a problem shows an error or warning icon next to its name; hover over or focus the icon to read the full message. If you add 100 or more files, a warning tells you that large batches may take a few minutes.
8. Click **Upload Files**.
9. While the files upload, the **Progress** card shows the overall percentage, how many files have finished out of the total, and the name of the last file uploaded. To stop the upload, click **Cancel**. Files that have already finished uploading are still added; the rest are marked **Cancelled**.
10. When the upload finishes, review the summary. It shows **Bulk upload completed** (or **Bulk upload completed with errors**), the number of files that **Succeeded** and **Failed** (and **Cancelled**, if any), and a status for each file: **Uploaded**, **Awaiting approval**, **Scheduled**, **Failed**, or **Cancelled**. Hover over the icon next to a failed file's status to see why it failed.
11. To try a failed or cancelled file again, click **Retry** on its row.
12. Click **View Articles** to open the articles list filtered to the Knowledge Base you uploaded to, or click **Close**.

If you close the dialog while files are still uploading, you are asked to confirm (**Close upload?**). Click **Close Anyway** to cancel the remaining uploads and close the dialog, or **Keep Uploading** to stay. You can't close the dialog while the uploads are being confirmed or while a retry is running.

If some files in the batch can't be confirmed, the other files in the batch are still processed. A notification names the files that could not be confirmed ("Could not confirm *file name*"), and each of those files is marked **Failed** in the summary, with its reason in the icon next to its status. The dialog stays open after every upload so you can review the results; click **Close** when you're done.

***

### Edit Articles <a href="#edit-articles" id="edit-articles"></a>

1. Open **CxPortal**.
2. On the left menu, expand **Knowledge Management** and then click **Articles**.
3. The articles list page shows all your articles and their associated Knowledge Base. Select the checkbox next to the article you want to edit
4. Click the **ellipsis** on the right side and then **Edit Article**.
5. Edit the article details, contact flow association, and tags. **Note:** Tags have restrictions. See [Tag Restrictions](bookmark://_Tag_Restrictions) for more information.
   1. If the article is a .txt file, edit the content directly in the content box and click **Save Changes**.
   2. If the article is another file type, upload a new version, and click **Save Changes**.

***

### Sync Articles <a href="#sync-articles" id="sync-articles"></a>

You can sync articles directly from Connect Agents to your Knowledge Bases.

1. Open **CxPortal**.
2. On the left menu, expand **Knowledge Management** and then click **Articles**.
3. In the upper right corner of the screen, click **Actions**.
4. Click **Sync Articles**.
5. Select a Knowledge Base to sync articles and then click **Continue**.
6. A pop-up appears with a confirmation message to sync your articles from Connect Agents. Review the warning and click **Continue & Sync**.

***

### Compare Versions   <a href="#compare-versions" id="compare-versions"></a>

1. Open **CxPortal**.
2. On the left menu, expand **Knowledge Management** and then click **Articles**.
3. The articles list page shows all your articles and their associated Knowledge Base. Select the article title of the content you want to view.
4. On the right side of the screen, the **Versions** card lists every version of the article and shows the total in its heading — for example, **Versions (7)**. Scroll the card to reach older versions, then select the versions you want to compare.
5. Click **Compare Versions**.
6. Review the side-by-side comparison.


Note: Tracked changes are only visible in **.txt files**, where additions and deletions are highlighted in red and green. For all other file types, tracked changes are not displayed — both versions are shown side by side for manual comparison.


***

### Generate AI Summary

Articles that are new or updated will automatically generate an AI summary. To view the AI summary for existing articles, follow the steps below to regenerate the summary.

1. Open CxPortal.
2. On the left menu, expand **Knowledge Management** and then click **Articles**.
3. On the articles list page, the Summary column shows the AI generated summary for each article.
4. To regenerate the AI summary, select an **article title** and then click **Regenerate Summary** on the article details page.

***

### Review Usage Metrics and Agent Feedback

Usage metrics and agent feedback show how agents rated your articles. They are available only on instances where article feedback is set up; on other instances the **Show Usage Metrics** option and the **Agent Feedback** card don't appear. 

To show usage metrics on the articles list:

1. Open **CxPortal**.
2. On the left menu, expand **Knowledge Management** and then click **Articles**.
3. In the upper right corner of the screen, click **Actions**.
4. Under **View**, click **Show Usage Metrics**. The **Thumbs Up** and **Thumbs Down** columns appear in the list, and a date range control appears in the filters on the left side of the screen, set to **Last 14 days**.
5. (Optional) In the date range control, choose **Last 7 days**, **Last 14 days**, or **Last 30 days**, or pick a custom range of up to 30 days.
6. (Optional) To list only the articles that need review, in the **Review Status** filter, select **Needs review**. Select **All articles** to list every article again. 
7. To hide the metrics, click **Actions** and then **Hide Usage Metrics**. Hiding the metrics also clears the **Review Status** filter.

The date range and the **Review Status** selection are kept when you return to the articles list; a preset range such as **Last 14 days** always counts back from today. If you don't have Admin permissions, the **Actions** menu shows only the **View** section.

If the metrics can't be loaded, a notification reads *Could not load usage metrics:* followed by the reason. If the articles needing review can't be loaded, a notification reads *Could not load articles needing review:* followed by the reason, and the **Review Status** filter returns to **All articles**.

To review the feedback on an article:

1. On the articles list page, select the article title.
2. On the right side of the screen, the **Agent Feedback** card shows the article's thumbs-up and thumbs-down totals and lists each piece of feedback: the rating, the agent's name, the date, the agent's comment when there is one, and the contact it was given on (*Contact* followed by the contact ID).
3. Feedback that needs review is marked **Needs review**. If you have Admin permissions, click **Mark reviewed** to clear it. Reviewed feedback reads *Reviewed by* followed by the reviewer and the date.

The card shows *No agent feedback yet.* when no agent has rated the article, and *Could not load feedback.* when the feedback can't be loaded.

***

### Delete Articles

You can delete individual articles or multiple articles at once. To delete articles:

1.  Open **CxPortal**.
2. On the left menu, expand **Knowledge Management** and then click **Articles**.
3. The articles list page shows all your articles and their associated Knowledge Base. Select the checkbox next to the article(s) you want to delete.
4. In the Bulk Actions pop up, click **Delete**.
5. Confirm the deletion. When you delete more than one article, the **Delete <n> Articles** dialog lists each selected article with its **Article Name** and **Knowledge Base**. (Optional) Expand **Change Request Details** to add change request information.
6. Click **Delete Articles** (**Delete article** when only one article is selected), or **Cancel** to keep the articles.

After a delete from the Bulk Actions pop up, the **Delete Results** dialog shows the outcome for each article — **Deleted**, **Awaiting approval**, **Scheduled**, or **Failed** — with the reason for any failure. Failed articles stay selected so you can try again. Click **Close** to return to the articles list.
