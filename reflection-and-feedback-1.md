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



:pencil2: *Write the name of the student that wrote this section*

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



:pencil2: Despite the application applies modularity, hypermedia (HAL-style) links. There are plenty of things that can be developed in the future. 
1. Implementation of Handler Delegation & DRY Logic: some inline logic to handle database query and error handline can be consolidated, to centralize the business logic, improve testability towards passing 100 percent and maintain consistency across API and CLI
2. Validation Schema: There is a need for separating the input and output schema (like UserSchema and UserOutSchema), and manage the error handling well
3. Authorization & Ownership Enforcement: It's crucial on user authentication, like the modifying journal/comments once the user is authenticated
4. Pagination & Search Query: This is crucial to mitigate excessive memory and execution time due to returning the full lists from the endpoints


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


:pencil2: These project is rather new to me, rather than going through the flow, I'll ensure in the first stage that I have a fix architecture in visual diagram fixate, like API routing, handler abstraction, database models, CLI modules, and hypermedia utilities, that helps to reduce cross-dependencies and maintain it more modular. Also, I'll need to test my code iteratively and define the metrics like modularity score, compliance with the requirement (as I've build old-style of HAL) and introduce unit testing early, like Schema validation, Authorization logic. As time goes, I notice that setup .env file is crucial to make the system more portable 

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

:pencil2: My challenge in this project is related to architectural design, consistent hypermedia integration, and balancing security with usability. Like managing the project to be more modular with separation of concerns. Clean interactions between folders (resources/, handlers/, and schemas/) required careful planning. Avoiding logic duplication between CLI, API, and handler layers that make the code debugging more difficult. Next, the Hypermedia support (HAL) implementation. I'm quite new to HAL conceptual and technical implementation, The _links responses need to be implemented and well coordinated between model serialization, response utilities and OpenAPI specification to ensure dynamic API navigation

One of the most managable task, are the Typer-based CLI that are quite straightforward, as it's closely mirrored the REST endpoints and reused the same schema logic. And during the implementation of JWT integration with Flask-JWT-Extended, the library was well-documented and integrated seamlessly into the authentication flow.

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

:pencil2: These courses is interesting, which reinforcing core software engineering practices like modular design, JWT-based security, and REST principles with production-ready workflows and tools Marshmallow, Docker, Typer, OpenAPI that makes this course very practical and aligned with professional development workflows

As someone who new to software engineering practices: more architecture examples early on — like layered diagrams or flowcharts showing how modules (handlers, routes, services, etc.) interact is truly helpful if exists. The flexibility to choose your own project domain was motivating. Applying the principles to a personally meaningful app like a journaling platform made the learning deeper as development goes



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
