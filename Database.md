# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---

:pencil2: *The table can have the following structure*

Here are the list of table in these API
✔️ **Users** can **write journal entries, edit them, and add comments**.  
✔️ **Journal entries** store **sentiment analysis scores and tags**.  
✔️ **Edit history** keeps track of changes, linking them to users and journal entries.  
✔️ **Comments** allow discussions on journal entries.  
✔️ **Timestamps** are automatically updated for creation and modification.  

## **1. User Model (`users`)**

| **Name**   | **Type**      | **Restrictions**                     | **Description**               | **Characteristics** | **Links** |
|-----------|-------------|---------------------------------|------------------------------|--------------------|-----------|
| `id`      | Integer     | Primary Key, Auto-increment    | Unique identifier for user   | Unique            | -         |
| `username` | String(50)  | Not Null                        | Username of the user        | -                 | -         |
| `email`    | String(100) | Unique, Not Null               | Email for authentication    | Unique, Required  | -         |
| `password` | String(255) | Not Null                        | Hashed password             | -                 | -         |

The user model represents all the users of the JournalAPI. Each user will have a unique id, a username, an email, and a password. A user can create and edit multiple journal entries, and can post multiple comments. In terms of relationships with other models, the user model has **One-to-Many** relations with 'JournalEntry', 'EditHistory', and 'Comment' models.

---

## **2. Journal Entry Model (`journal_entries`)**

| **Name**          | **Type**        | **Restrictions**                 | **Description**                  | **Characteristics** | **Links**          |
|------------------|--------------|---------------------------------|--------------------------------|--------------------|----------------|
| `id`            | Integer      | Primary Key, Auto-increment    | Unique identifier for entry   | Unique            | -              |
| `user_id`       | Integer      | Foreign Key (`users.id`)       | User who created the entry    | Required          | 🔗 `users.id`  |
| `title`         | String(200)  | Not Null                        | Title of the entry           | -                 | -              |
| `content`       | Text         | Not Null                        | Content of the entry         | -                 | -              |
| `date`          | DateTime     | Default: `datetime.utcnow`     | Timestamp of creation        | Auto-generated    | -              |
| `tags`          | String (JSON) | Default: `[]`                  | Custom labels from user      | Stored as JSON    | -              |
| `sentiment_score` | Float       | Nullable                        | Sentiment analysis score     | -                 | -              |
| `sentiment_tag` | String (JSON) | Default: `[]`                  | Sentiment-based categories   | Stored as JSON    | -              |
| `last_updated`  | DateTime     | Auto-update                     | Timestamp of last edit       | Auto-updated      | -              |

The journal entry model represents all the journal entries a user can make in the JournalAPI. Each journal entry will have a unique id, a user_id it is associated to, and other attributes such as title, content, date, tages, sentiment_score, sentiment_tag, and last_updated. Each journal entry belongs to only one user, and it can have multiple edits and comments. In terms of relationships with other models, the journal entry model has **One-to-Many** relations with 'EditHistory' and 'Comment' models, and **Many-to-One** relation with 'User' model.

---

## **3. Edit History Model (`edit_history`)**

| **Name**         | **Type**        | **Restrictions**                 | **Description**                | **Characteristics** | **Links**              |
|-----------------|--------------|---------------------------------|--------------------------------|--------------------|----------------------|
| `id`           | Integer      | Primary Key, Auto-increment    | Unique identifier for edit    | Unique            | -                    |
| `journal_entry_id` | Integer | Foreign Key (`journal_entries.id`) | Journal entry that was edited | Required          | 🔗 `journal_entries.id` |
| `user_id`      | Integer      | Foreign Key (`users.id`)       | User who edited the entry    | Required          | 🔗 `users.id`         |
| `edited_at`    | DateTime     | Default: `datetime.utcnow`     | Timestamp of edit            | Auto-generated    | -                    |
| `previous_content` | Text    | Not Null                        | Content before the edit      | -                 | -                    |
| `new_content`  | Text         | Not Null                        | Updated content              | -                 | -                    |

The edit history model represents all the edits made to a particular journal entry by a user in the JournalAPI. Each edit will have a unique id, journal_entry_id, a user_id it is associated to, and other attributes such as edited_at, previous_content, and new_content. Each edit belongs to only one journal entry, and it can only have one user. In terms of relationships with other models, the edit history model has **Many-to-One** relations with 'User' and 'JournalEntry' models.

---

## **4. Comment Model (`comments`)**

| **Name**         | **Type**        | **Restrictions**                 | **Description**              | **Characteristics** | **Links**              |
|-----------------|--------------|---------------------------------|------------------------------|--------------------|----------------------|
| `id`           | Integer      | Primary Key, Auto-increment    | Unique identifier for comment | Unique            | -                    |
| `journal_entry_id` | Integer | Foreign Key (`journal_entries.id`) | Journal entry the comment belongs to | Required          | 🔗 `journal_entries.id` |
| `user_id`      | Integer      | Foreign Key (`users.id`)       | User who made the comment    | Required          | 🔗 `users.id`         |
| `content`      | Text         | Not Null                        | Text of the comment         | -                 | -                    |
| `timestamp`    | DateTime     | Default: `datetime.utcnow`     | Timestamp of comment        | Auto-generated    | -                    |

The comments model represents all the comments made to a particular journal entry by a user in the JournalAPI. Each comment will have a unique id, journal_entry_id, a user_id it is associated to, and other attributes such as content and timestamp. Each comment belongs to only one journal entry, and it can only have one user. In terms of relationships with other models, the comments model has **Many-to-One** relations with 'User' and 'JournalEntry' models.

---

## 📊 **Entity-Relationship Diagram (ERD)**

![Database ERD](database-schema.png "Entity-Relationship Diagram for the Journal System")


:pencil2: *Do not forget to include a diagram presenting the relations*

---

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

## Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

---

## Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|||| 
|||| 
|||| 
|||| 