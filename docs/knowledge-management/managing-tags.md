# Managing Tags

## Before you Begin

**Tags** set filters on your articles. Tags allow the AI agent in Connect Agents to easily find the correct information when searching for a question in an article. Tags should be detailed to help retrieve relevant information for different questions.

### Tag Keys and Values <a href="#tag-keys-and-values" id="tag-keys-and-values"></a>

Tag keys and tag values are components of a metadata labeling system used to organize, track, and control content in a knowledge base. A tag is the category or attribute name. It defines what aspect of the resource you're describing. The tag value is the specific information or label assigned to that key. It defines the specific instance of that category.

**Examples:**

* Key: Environment, Value: Production
* Key: Owner, Value: Engineering
* Key: Audience, Value: Internal

***

## Limitations and Constraints <a href="#tag-restrictions" id="tag-restrictions"></a>

See the following restrictions for tags assigned to a resource:

* Maximum number of tags that you can assign to a resource is 50
* Maximum tag key length is 128 Unicode characters
* Maximum tag value length is 256 Unicode characters
* Valid characters for tag key and value include a-z, A-Z, 0-9, space, and the following characters: \_ . : / = + - and @
* Tag keys and values are case sensitive.
* Don't use aws: as a prefix for tag keys. It is reserved for AWS use.

***

## Step-by-Step Instructions

### Add Tags <a href="#add-tags" id="add-tags"></a>

Use the following steps to add tags to an individual article or bulk add tags to multiple articles at once:

1. Open **CxPortal**.
2. On the left menu, expand **Knowledge Management** and then click **Articles**.
3. The articles list page shows all your articles and their associated Knowledge Base. Select the checkbox next to the article(s) you want to add tags to.
4. In the Bulk Actions pop up, click **Add Tags**.
5. Choose an existing tag or add a new tag.
   1. To add an existing tag, select the checkbox of the tag(s) and click **Apply**.
   2. To add a new tag, click **Add New** and enter the **Tag Name** and **Value**.
      1.  Click **Add Tag**.
      2. Choose the new tag from the dropdown and click **Apply**.

When you add tags from the Bulk Actions pop up, the **Add Tags Results** dialog shows the outcome for each article — **Tags updated**, **Awaiting approval**, **Scheduled**, or **Failed** — with the reason for any failure. Failed articles stay selected so you can try again. Click **Close** to return to the articles list.

***

### Edit Tags on the Article Details Page <a href="#edit-tags-article-details" id="edit-tags-article-details"></a>

The article details page always shows a **Tags** card, even when the article has no tags. If you have Admin permissions, you can edit an article's tags from this card:

1. Open **CxPortal**.
2. On the left menu, expand **Knowledge Management** and then click **Articles**.
3. Click an article title to open its details page.
4. In the **Tags** card, click the article's tags, or click **Add tag +** if the article has no tags yet.
5. Select the checkbox of each tag the article should have, or add a new tag as described in [Add Tags](#add-tags). To remove a tag from the article, clear its checkbox.
6. Click **Apply**.

If you don't have Admin permissions, the **Tags** card lists the article's tags, or shows **No tags** when the article has none.

***

### Remove Tags <a href="#delete-tags" id="delete-tags"></a>

Use the following steps to remove tags on an individual article or bulk remove tags on multiple articles at once:

1. Open **CxPortal**.
2. On the left menu, expand **Knowledge Management** and then click **Articles**.
3. The articles list page shows all your articles and their associated Knowledge Base. Select the checkbox next to the article(s) you want to remove tags from.
4. In the Bulk Actions pop up, click **Remove Tags**.
5. Choose the tag(s) you want to remove.
6.  Click **Apply**.

The **Remove Tags Results** dialog shows the outcome for each article — **Tags removed**, **Awaiting approval**, **Scheduled**, or **Failed** — with the reason for any failure. Failed articles stay selected so you can try again. Click **Close** to return to the articles list.
