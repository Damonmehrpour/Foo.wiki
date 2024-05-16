# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. </strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Implement a RESTful API</li>
<li>Write tests for the API</li>
</ul>
</bloquote>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 20 points)</strong>
</summary>

<bloquote>
You can get a maximum of 20 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API implementation

## List of implemented resources

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
A list of all resourcess. Each resource should include its URL, a short description and supported methods. You should mark also which is the name of the class implementing the resource (if you have implemented such resource) Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the <a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum requirements section</a> from the Project work assignment. 

</bloquote>

</details>

---



| Resource Name           | Resource URL            | Resource Description                                    | Supported Methods                  | Implemented |
|-------------------------|-------------------------|---------------------------------------------------------|------------------------------------|--------------|
| Root                    | `/`                     | Root endpoint that creates a user during startup.       | GET                                | Yes          |
| User Authentication     | `/auth/login/`          | Endpoint for user authentication and token generation.  | POST                               | Yes          |
| Get Information  | `/restaurant/`          | Retrieve  restaurant information for the authenticated user. | GET                       | Yes          |
| Update Information  | `/restaurant/`          | Update restaurant information for the authenticated user. | PUT                      | Yes          |
| Items for a Restaurant  | `/items/{restaurant_id}/` | Retrieve items for a specific restaurant.              | GET                                | Yes          |
| Create Item             | `/items/`               | Create a new item.                                      | POST                               | Yes          |
| Update Item             | `/items/{item_id}/`     | Update an existing item.                                | PUT                                | Yes          |
| Delete Item             | `/items/{item_id}/`     | Delete an existing item.                                | DELETE                             | Yes          |
| Delete All Items          | `/items/all/`     | Delete all items.                                | DELETE                             | Yes          |


---

## Basic implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the RESTful API&nbsp;</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to setup and run your server </li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup the framework.</li>
			<li>How to populate and setup the database.</li>
			<li>How to setup (e.g. modifying any configuration files) and run your RESTful API.</li>
			<li>The URL to access your API (usually <em>nameofapplication/api/version/</em>)=&gt; the path to your application.</li>
		</ul>
	</li>
</ol>
<em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>

<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). 
&nbsp;<strong>In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources. Always provide a link to the original source. This includes links to the course material.</strong>
</bloquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

### RESTful API testing
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The code to test your RESTful API (Functional test)
		<ul>
			<li>The code of the test MUST be commented indicating what you are going to test in each test case.</li>
			<li>The test must include values that force error messages</li>
		</ul>
	</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to execute your tests.</li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>Instructions on how to run the different tests for your application.</li>
		</ul>
	</li>
</ol>
Do not forget to include in the <a href="doc/README.md">README.md</a> the instructions on how to run your tests. Discuss briefly which were the main errors that you detected thanks to the functional testing.

Remember that you MUST implement a functional testing suite. A detailed description of the input / output in the a REST client plugin.

In this section it is your responsibility that your API handles requests correctly. All of the supported methods for each resource should work. You also need to show that invalid requests are properly handled, and that the response codes are correct in each situation.
</bloquote>

</details>

---
So far there was no error to solve.

---

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in these three principles: <strong>Addressability, Uniform interface, Statelessness</strong>. Provide examples (e.g. how does each HTTP method work in your API). Note that Connectedness will be addressed in more depth in Deadline 4.
<br>

Addressability:<br>
        Each resource in the API is uniquely addressable by a URI. For example:<br>
            Login (POST): /login<br>
            Get Restaurant (GET): /restaurant/<br>
            Update Restaurant (PUT): /restaurants/<br>
            Add Item (POST): /items/<br>
            Get Items (GET): /items/{restaurant_id}/<br>
            Update Item (PUT): /items/{item_id}<br>
            Delete Item (DELETE): /items/{item_id}<br>
        These URIs provide clear and unambiguous endpoints for accessing specific resources.<br>
Uniform Interface:<br>
        HTTP methods are used uniformly for CRUD operations:<br>
            Login (POST): Creates a new session for the user.<br>
            Get Restaurant (GET): Retrieves information about a specific restaurant.<br>
            Update Restaurant (PUT): Modifies details of an existing restaurant.<br>
            Add Item (POST): Creates a new item for the restaurant's menu.<br>
            Get Items (GET): Retrieves a list of items belonging to a specific restaurant.<br>
            Update Item (PUT): Modifies attributes of an existing item.<br>
            Delete Item (DELETE): Removes a specific item from the restaurant's menu.<br>
        These HTTP methods provide a consistent and predictable interface for interacting with resources.<br>
Statelessness:<br>
        Each request to the API contains all the necessary information for the server to fulfill it, without relying on the server's previous state.
        For example:<br>
            During the Login (POST) request, the user's credentials are included in the request body, and the server responds with an authentication token if the credentials are valid.<br>
            Subsequent requests, such as Get Restaurant (GET), Update Restaurant (PUT), Add Item (POST), etc., include the authentication token in the request headers for authentication and authorization purposes.<br>
            The server does not store any session state between requests; each request is processed independently based on the information provided in the request itself.<br>
</bloquote>

</details>

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each.
</bloquote>

</details>

### URL Converters

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used URL converters</strong>
</summary>
<bloquote>
Write a short rationale of how URL converters are used, including your thoughts on the possible trade-offs. Go through all URL parameters in your API and describe whether they use a converter, what property is used for converting, or why it's not using a converter.
</bloquote>
</details>

---

:pencil2: We haven’t used any url converting feature

---

### Schema Validation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used JSON schema validation</strong>
</summary>
<bloquote>


</bloquote>
</details>

![image](https://github.com/Damonmehrpour/Foo/assets/60698413/8c6d7274-3e03-43c7-a9ef-a7ff6d18300e)

![image](https://github.com/Damonmehrpour/Foo/assets/60698413/c26d0c37-0e0a-4b9b-82d2-1bf963ac724b)

Login request the schema is LoginSchema <br>


Login response The schema is LoginResponseSchema <br>

All the Items schema is ItemResponseSchema <br>

All the restaurants API uses ResturantResponseSchema <br>


### Caching

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented server side caching</strong>
</summary>
<bloquote>
Explain your caching decisions here. Include an explanation for every GET method in your API, explaining what is cached (or why it is not cached), and how long is it cached (and why). If you are using manual cache clearing, also explain when it happens.
</bloquote>
</details>

---

:pencil2: We haven’t used any caching feature

---

### Authentication

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented authentication</strong>
</summary>
<bloquote>

 </bloquote>
</details>

---

:pencil2: We are using Token based authentication the token needs to be included in the header and the token authorization should look like this:<br>
Authorization: Token {{TOKEN}} <br>
{{TOKEN}} will be replaced by the token we acquire from the login API.<br>
Example format:<br>
GET https://foo-backend.cognix.tech/restaurant/ <br>
Accept: application/json <br>
Authorization: Token f8fd921f65cc4d9e9aabb73d050a4905 <br>


---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Codes|Raisul Islam|10 Hours| 
|Wiki Edits|Mahdi Mehrpour Moghadam|3 Hours| 
|Documentation|Mohammadreza Sadeghi|2.5 Hour| 
|Researching|Nazmul Mahmud|1 Hour| 


