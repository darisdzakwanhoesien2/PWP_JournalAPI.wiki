# Important information for Deadline 5


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP or JSP).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4. 

In addition, you can either

* Include an auxiliary service that interacts with your API (and possibly the client). More information in Exercise 4.
* Deploy your web api in a production environment, as explained in Exercise 3

</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Deploy an API in a production environment </li>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
<li>Implement an auxiliary service that interacts with your API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 26 points)</strong>
</summary>

<bloquote>
You can get a maximum of 26 points after completing this section. You can check more detailed assessment criteria in the Lovelace return box for Deadline 5. 
</bloquote>

</details>

---

# RESTful Client


## Client application description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the application. You must clarify which are the goals of the application and why a user would like to use this application. <strong>You must also state what is the functionality provided by the RESTful API used by this application.</strong>


</bloquote>

</details>

---
The PWP Journal Client is a Python-based CLI application that interacts with the RESTful PWP Journal API. It allows users to register, log in, create journal entries, edit or delete them, comment on entries, and view the edit history. The primary goal of the client is to provide a quick, text-based interface for journaling and note-taking with secure authentication via JWT tokens.

It is intended for developers, students, and writers who prefer a terminal-based interface or wish to automate journaling tasks via scripts. This CLI client demonstrates full integration with the API and supports token management, error handling, and entry/comment workflows.

The client utilizes typer, requests, and rich libraries for a modern CLI experience.

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a use case diagram of your application. For each case, specify which is the API resource/s that cover the given functionality

</bloquote>

</details>

---


![Alt text](Functional_Requirements.png "Relational Database Phase 1")
- Each user use case is tied to a corresponding RESTful API resource.
- The authentication flow is mandatory before interacting with secured resources (entries/comments).
- Users can manage their own entries and view relevant details using command-line flags.

---


## Client design
### GUI layout

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from <a href="https://www.hostinger.com/tutorials/best-wireframing-tools">https://www.hostinger.com/tutorials/best-wireframing-tools</a>. <a href="http://pencil.evolus.vn/Default.html">Pencil </a>is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.
</bloquote>

</details>

---

![Alt text](Client_Design.png "Relational Database Phase 1")
- The CLI is organized into modules: auth, entry, and comment
- Each module corresponds to commands and subcommands available via Typer.
---

### Screen workflow

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw the screen workflow of your client (which are the possible screens that you can access from one specific screen?)

</bloquote>

</details>

---

![Alt text](Screen_Workflow.png "Relational Database Phase 1")
- The workflow reflects typical journaling interactions.
- Navigation between entry views, comments, and edit forms follows a clean, linear flow.
- CLI command patterns follow main.py auth login, main.py entry list, etc.

## Client implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the client application.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the application (if it exists).</li>
	<li>We recommend to include a set of scripts to run your application and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the client</li>
			<li>How to configure and run the client</li>
			<li>How to run the different tests of your client (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

The client application is implemented in Python using the Typer library for CLI, along with Requests for HTTP calls and Rich for styled output. The CLI supports the following functionalities:
- Register a user
- Log in / log out
- View current login state
- List, create, edit, delete journal entries
- Add, list, delete comments
- View edit history

All source code is in the /client folder, with modules like auth_cli.py, entries_cli.py, comments_cli.py, and main.py integrating them under one CLI interface.

```bash
# Register a new user
$ python client/main.py auth register --username alice --email alice@example.com --password secure123
✅ Registered!

# Log in as the user
$ python client/main.py auth login --email alice@example.com --password secure123
✅ Logged in

# List journal entries (none at first)
$ python client/main.py entry list
[]
```

![Alt text](testing.png "Relational Database Phase 1")


---


# Auxiliary Service

Please, note that if you are deploying your WEB API as instructed in Exercise 3, you do not need to complete this task. 


## Service description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the service. You must clarify which are the goals of the service and how it interacts with your API (and possibly the client). The service can be autonomous entity that does some automated work on the API (data cleaning, calculating composites etc.), or it can be commanded from the client interface to perform heavier tasks that would clog the API server itself (statistics generation, recommendation algorithms etc.). 


</bloquote>

</details>

---

This auxiliary service runs as a separate FastAPI app that computes journal statistics (e.g., word counts, entry frequency) and returns JSON summaries. The service accesses the main API periodically or on-demand.

It supports:
- Summary statistics: entries per day/week/month
- Word frequency analysis
- Token sentiment snapshot (basic VADER integration)
---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a diagram that shows how the service communicates with other parts in the ecosystem.

</bloquote>

</details>

---

:pencil2: *Put your diagram here*

---
## Auxiliary service implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the auxiliary service.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the service (if it exists).</li>
	<li>We recommend to include a set of scripts to run your service and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the service</li>
			<li>How to configure and run the service</li>
			<li>How to run the different tests of your service (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

![Alt text](Functional_Requirements_Diagram.png "Relational Database Phase 1")

---

# Web API production deployment

**NOTE: This section might have significant changes along the course, please stay tunned to possible modifications. They will be discussed in Discord / Lovelace**

Please, note that if you are creating an auxiliary service, you do not need to complete this task. 


## Deployment architecture
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide an architecture diagram of the system ready for production deployment, including all the different components as well as their connections. 


</bloquote>

</details>

---

![Alt text](Deployment_Architecture.png "Relational Database Phase 1")

---

### Tools description

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
List all components you are using and a description of the role and functionality that this component has in the system. Explain why this component is necessary for and list alternatives. 

</bloquote>

</details>

---

- Docker + docker-compose: containerize and orchestrate API + DB
- Gunicorn: WSGI server for running Flask app in production
- PostgreSQL: production-grade relational DB
- FastAPI: used in auxiliary service for stats + async support
- Flasgger: Swagger/OpenAPI integration

---

## Deployment

<details>
<summary>
:computer: Content that must be included in this section
</summary>

<bloquote>
You must deploy the Wep API in environment similar to the one proposed in Exercise 3 and show that is working
&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
<strong>The code repository must contain: </strong>
<ol>
	<li>Scripts needed to setup the environment and deploy the web apit&nbsp;</li>
	<li>Software needed to create and maintain the certificates </li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>List of components that must be installed</li>
			<li>How to setup the environment</li>
			<li>How to deploy the web api into the environment</li>
			<li>How to run the different tests to check that your environment is properly configure</li>
		</ul>
	</li>
</ol>
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

:pencil: *Do not need to write anything here. Deploy your API and include all necessary files in the repository*

Deployment Instructions
- Dockerfile: production-ready container for Flask API
- docker-compose.yml: spin up both API and DB
- init_db.py: initialize schema

All necessary files are inside the repo for building and deploying locally or to a platform like Railway/Render.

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