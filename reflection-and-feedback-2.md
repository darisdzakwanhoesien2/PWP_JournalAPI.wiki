# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

**Each student should complete one different reflection section**

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section we would like that you reflect about the work you have done during the course.
<h3>SECTION GOALS:</h3>
<ul>
	<li>Reflect about own learning</li>
	<li>Feedback on course instruction</li>
</ul>
Reflection is individual, so each student must fill his/her own reflection section. 

</bloquote>

</details>


---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing the Analysis and Reflection section. More information in Lovelace return box for Final deadline.
</bloquote>

</details>

---

# Analysis and reflection

## Student name
---



:pencil2: Muhammad Ramish
---
## Future Work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed

</bloquote>

</details>

---



:pencil2: Right now, the client is a CLI, which works but isn’t super intuitive for everyone. I’d build a web-based UI, maybe using Flask or React, so users can interact with the API through a browser. This would make it easier for non-technical users to create journal entries or add comments without learning command-line syntax. It’s needed because a GUI would broaden the app’s audience and improve accessibility. Moreover, deploying to Rahti 2 was manual (building/pushing Docker images, running oc commands). I’d set up a GitHub Actions pipeline to automate building, testing, and deploying images to Docker Hub and Rahti 2 on each push. This would save time, reduce errors like the Dockerfile syntax issue, and make updates smoother.

---

## Lessons learnt
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Discuss in this section the things that you would have done differently if you started the project after this course ends.

</bloquote>

</details>

---


:pencil2: I used SQLite for simplicity, but it’s not ideal for production (e.g., single-pod limitation in Rahti 2). I’d start with PostgreSQL, as shown in Exercise 3’s extra section, to handle concurrent users better. Switching databases mid-project would’ve been tough, so planning for scalability early is key. Also, I added HAL _links late, which meant refactoring journal_entry.py, comment.py, and edit_history.py. Next time, I’d design the hypermedia structure upfront, sketching out relations like comments and history before coding. This would’ve saved time and made the API more consistent.

---



## Comments about the project
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.

</bloquote>

</details>

---

:pencil2: The main difficulty was adding HAL _links to every resource (journal_entry.py, comment.py) was tedious and error-prone. I struggled to ensure all links (self, edit, comments) were consistent and tested, especially since the hypermedia diagram came late. Writing tests was easier than expected. Pytest’s setup (setUp, tearDown) and Flask’s test client made it simple to mock API calls and check responses. Achieving 96% coverage was satisfying, even if I missed a few lines.

---

## Comments about the course
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?


</bloquote>

</details>

---

:pencil2: Taking the Programmable Web course was a real eye-opener, and working on the Journal API project taught me a ton about building and deploying APIs.

The course’s focus on practical, hands-on learning was spot-on. The exercises, like setting up Flask endpoints in journalapi/api.py and writing tests with Pytest in tests/*.py, built my confidence step by step. I loved how the lectures explained REST and hypermedia (HAL with _links like self and comments) clearly, making complex ideas feel approachable. 

The course could also clarify expectations for documentation. Writing the wiki and README.md was fine, but I wasn’t sure how detailed they needed to be or how to format reflections like this one. A template or example wiki page would’ve given me a better starting point.

---

## Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

---

## Resources allocation
|**Task** |**Estimated time**|
|:------: |:----------------:|
|||| 
|||| 
|||| 
|||| 
|||| 
