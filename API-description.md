# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a WEB API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

# JournalAPI

The **JournalAPI** allows users to manage daily journaling activities such as to add, view, edit, and delete journal entries. Moreover, it is integrated with sentiment analysis for emotional tagging. While users are creating journals, the API also analyzes the emotional sentiment of the text. By looking at specific keywords and/or emojis, the API will put sentiment tags on the journal entry. A user can also keep their journals either private or public so that everyone can view them and make comments. The API also supports searching and filtering by date range, tags, or sentiment scores.

This API is not only useful for helping users create, manage, and share journals but the data being generated from it can be used in mental wellness applications such as mood tracking tools, collaborative platforms such as shared team journals, and for behavioural studies.

## Key Functionality

The CRUD operations being provided by the API are that a user can create, view, edit, and delete journal entries. Then there is sentiment analysis which uses an external API to which the text is sent, which then analyzes the content of the text for emotional sentiment while storing the score of the text with tags, and send back the response for the score of the text. Moreover, the users can search their entries or public entries by other users by keyword and filter entries by date range, sentiment score, or any custom tag. The public entries allow all users to comment on it.

---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

# Key Concepts

- ⁠User: with their personal information inserted into the system (id, username, email, password) allows them to make their profile visible for all/certain people/private
- ⁠Journal Entry: The user can create, manage, and interact with journal entries in the text format with the hashtag, to which the Sentiment Analysis and Tagging will be applied automatically to define the feeling of these particular posts, the post can be set for the public, restricted partially, or completely private. The created time and modified time will be tracked as well
- ⁠Comment: Other users can interact with other’s posts that are opened for them (partially restricted like close friends or public)
- ⁠Dashboard: User can evaluate their input and to understand their emotion across time, to find the optimal period of working

![Alt text](concept_graph.png "Relational Database Phase 1")
- ⁠**User ↔ Journal Entry:** Each journal entry belongs to exactly one user, where the user can create multiple journal entries.
- ⁠**Journal Entry ↔ Sentiment Analysis:** Sentiment analysis is automatically generated for each entry is created or updated, and return the score and list of emotional tagging
- ⁠**Journal Entry ↔ Comment:** A journal entry (if public or partially restricted) can have multiple* comments, where each comment is linked to exactly one* journal entry.
- ⁠**User ↔ Comment:** A user can create multiple comments on journal entries, where each comment belongs to exactly one user.
- ⁠**Journal Entry ↔ Tag:** A journal entry *can have multiple* tags, also a tag can be associated with multiple journal entries (many-to-many relationship).
- ⁠**User ↔ Dashboard:** each user has one dashboard to track emotional trends, and it’s aggregates data from journal entries and sentiment analysis.

---

## API uses
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

## Client: Journal Web Application

### Functionality
- Provides a user-friendly interface for:
  - Adding, editing, and deleting journal entries.
  - Viewing sentiment trends over time (e.g., graphs or pie charts).
  - Searching and filtering entries by sentiment, date, or tags.
  - Allowing users to collaborate by commenting on shared entries.

### Integration
- Interacts with the API to:
  - **Create Journal Entries**: `POST /entries/`
  - **Retrieve All Entries**: `GET /entries/`
  - **Add Comments to Entries**: `POST /entries/{id}/comments/`

---

## Service: Sentiment Analysis Microservice

### Functionality
- Analyzes the sentiment of journal content and generates:
  - Emotional tags.
  - Sentiment scores.

### Integration
- The main API interacts with the service by:
  - Sending journal text for analysis: `POST /analyze`
  - Receiving sentiment data to store in the database.

## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---

# Example API: Google Cloud Natural Language API

## Functionality
Google Cloud Natural Language API provides both traditional REST/HTTP and gRPC interfaces. They also provide their built-in client libraries to access the API. However, it allows others to write their own client libraries that use its REST/HTTP or gRPC API. 

The key features of **RPC API** includes sentiment analysis, entity recognition, entity sentiment analysis, syntax analysis, text classification and content moderation features. RPC API interacts through resource-based URLs and focuses on invoking specific operations. This API offers specific function-oriented methods such as AnalyzeEntities, AnalyzeSentiment, etc. This also provides different versions such as v1, v1betav2 and v2. 

The **Rest API** provides natural language processing (NLP) capabilities such as sentiment and syntax analysis, entity recognition, text classification, text annotation and content moderation. This helps finding out the meaning of text by providing machine learning models in REST API which is easy to use. It can be used to extract information about blog posts, events, news articles to understand sentiment about product on social media. This RestAPI provides different versions such as v1, v1betav2 and v2. Each of them offers different methods for text analysis. Some key methods include AnalyzeEntities, AnalyzeSentiment, AnnotateText, etc. The RestAPI uses HTTP POST methods for text analysis. And interaction with the API involves sending JSON payloads to the endpoints and receiving JSON response with text analysis results.

## API Type
Google Cloud Natural Language API provides both REST/HTTP and RPC API.
The REST API follows a **pure REST** architecture, because it focuses on processing and analyzing text.

## Example Client
Audience: Mental Health Patients. Based on the AI LA / MIT Hacking Medicine Hackathon in 2019, project called Mirror, 3 therapist be interested in their technology, which in JournalAPI aims to documented user’s daily life as their daily reflection. Setting up in private for their own reflection and public to gather better insights on the better ways to solve their issue

Other Hackathon called JournalBuddy, have wider users that utilize this, aiming for everyone with the intention of: 

- ⁠Stress Relief by writing down thoughts and feelings, as the act of calmness and relaxation
- ⁠⁠Creativity Boost: Journaling provides a space for exploring ideas, brainstorming, and reflection, fostering creativity
- ⁠⁠Stream of Consciousness and Improve Confidence : Engaging into self-awareness activities, allows user to connect with their inner thoughts and feelings on a deeper level, , providing insights into emotions and behavior pattern that lead to boost self-esteem and confidence
- ⁠⁠Gratitude Journaling: Cultivating a gratitude journal promotes positive brain changes, helping individuals focus on blessings, gain clarity, and alleviate stress

References:
- ⁠https://github.com/markwk/mindset_journaling_app 
- https://lablab.ai/event/leap-2024-hackathon/team-noir/journal-buddy
---

## Comparison

| **Feature**                     | **Google Cloud Natural Language API**                   | **JournalAPI**                                      |
|----------------------------------|---------------------------------------------------------|---------------------------------------------------|
| **Purpose**                      | General-purpose text analysis                          | Specialized for journaling with built-in CRUD operations |
| **Sentiment Analysis**           | Measures polarity and magnitude                        | Analyzes sentiment and integrates results directly into journal entries |
| **Additional Features**          | Syntax analysis, entity recognition                    | Collaboration, search/filtering, and tagging     |
| **System Integration**           | Standalone analysis tool                               | Full CRUD system with sentiment insights         |

---

## Use of AI

---

ChatGPT to refine the wording 

---


## Resources allocation
| **Task**                           | **Student**     | **Estimated Time** |
|:----------------------------------:|:---------------:|:------------------:|
| Set up project repository and version control | All students    | 1 day              |
| Design API endpoints and overall architecture | Person A & D    | 2 days             |
| Define database schema             | Person C        | 2 days             |
| Research sentiment analysis tools  | Person D        | 2 days             |
| Implement CRUD operations for journal entries | Person A        | 4 days             |
| Set up frontend project structure  | Person B        | 2 days             |
| Develop database schema and create tables | Person C        | 3 days             |
| Create sentiment analysis microservice | Person D        | 5 days             |
| Integrate sentiment service with API | Person A & D    | 3 days             |
| Implement user authentication and role-based access | Person A        | 3 days             |
| Develop frontend journal entry UI components | Person B        | 5 days             |
| Add sentiment analysis visualization to frontend | Person B        | 4 days             |
| Add search and filter functionality to API | Person A        | 3 days             |
| Extend database schema for comments and shared journals | Person C        | 3 days             |
| Implement collaboration and commenting features in API | Person A        | 4 days             |
| Build frontend interface for comments and collaboration | Person B        | 4 days             |
| Perform unit and integration testing for API | Person A        | 3 days             |
| Test and refine database queries  | Person C        | 3 days             |
| Test and optimize sentiment analysis service | Person D        | 3 days             |
| Conduct usability testing for frontend | Person B        | 3 days             |
| Deploy API to the cloud            | Person A        | 2 days             |
| Deploy database to cloud platform  | Person C        | 2 days             |
| Deploy sentiment analysis service  | Person D        | 2 days             |
| Deploy frontend application        | Person B        | 2 days             |
| Write API and technical documentation | Person A        | 2 days             |
| Document database and queries      | Person C        | 2 days             |
| Document sentiment service and integration | Person D        | 2 days             |
| Create user guide and demo video   | Person B        | 2 days             |
| Prepare final presentation         | All students    | 1 day              |
