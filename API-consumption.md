# Important information for Deadline 5


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP or JSP).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4. 

In addition, you must include an auxiliary service that interacts with your API (and possibly the client). 

</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
<li>Implement an auxiliary service that interacts with your API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 30 points)</strong>
</summary>

<bloquote>
You can get a maximum of 30 points after completing this section. You can check more detailed assessment criteria in the Lovelace return box for Deadline 5. 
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
# Restaurant Manager

## Description
Restaurant Manager is a web application designed to help restaurant owners manage their restaurant information and menu items efficiently. With Restaurant Manager, users can easily update their restaurant information, add new menu items, edit existing items, delete items, and view all items in a visually appealing format.

## Goals of the Application

### Efficient Management
The primary goal of the application is to provide restaurant owners with a user-friendly interface to manage their restaurant information and menu items effectively.

### Streamlined Operations
By providing a centralized platform for restaurant management, the application aims to streamline restaurant operations and improve efficiency.

## Functionality Provided by the RESTful API
The Restaurant Manager application uses a RESTful API to interact with the backend server, which provides the following functionality:

### User Authentication
- Allows users to log in to the application securely.

### Restaurant Information Management
- View and update restaurant information.

### Menu Item Management
- Add new menu items.
- Edit existing menu items.
- Delete menu items.
- View all menu items.

### IP Geolocation
- Utilizes an auxiliary service to detect the IP address from the request and retrieve geolocation information for that IP address.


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


![image](https://github.com/Damonmehrpour/Foo/assets/60698413/cfefb805-5081-4709-ae20-762796104262)



# API Resources

## Login
- **API Resource:** `/auth/login/`
- **Method:** `POST`
- **Functionality:** User authentication.

## Get Restaurant
- **API Resource:** `/restaurant/`
- **Method:** `GET`
- **Functionality:** Retrieve restaurant information.

## Update Restaurant
- **API Resource:** `/restaurant/`
- **Method:** `PUT`
- **Functionality:** Update restaurant information.

## Add Item
- **API Resource:** `/items/{restaurant_id}/`
- **Method:** `POST`
- **Functionality:** Add a new item to the menu.

## Get Items
- **API Resource:** `/items/`
- **Method:** `GET`
- **Functionality:** Retrieve all menu items.

## Edit Item
- **API Resource:** `/items/{item_id}/`
- **Method:** `PUT`
- **Functionality:** Edit an existing menu item.

## Delete Item
- **API Resource:** `/items/{item_id}/`
- **Method:** `DELETE`
- **Functionality:** Delete a menu item.

## Delete All Items
- **API Resource:** `/items/all/`
- **Method:** `DELETE`
- **Functionality:** Delete all menu items.


---


## Client design
### GUI layout

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from <a href="http://webdesignledger.com/tools/13-super-useful-ui-wireframe-tools">http://webdesignledger.com/tools/13-super-useful-ui-wireframe-tools</a>. <a href="http://pencil.evolus.vn/Default.html">Pencil </a>is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.
</bloquote>

</details>

---

![image](https://github.com/Damonmehrpour/Foo/assets/60698413/67bba0ba-c44b-479e-ba6b-45000f4b6bab)
![image](https://github.com/Damonmehrpour/Foo/assets/60698413/b119b682-9377-4cae-8ea1-c106cecc6083)
![image](https://github.com/Damonmehrpour/Foo/assets/60698413/83ef2ac5-0894-4ab8-ad7c-0ad95b04663f)
![image](https://github.com/Damonmehrpour/Foo/assets/60698413/fb346d2a-4229-4911-812b-753ccdd54dc4)
![image](https://github.com/Damonmehrpour/Foo/assets/60698413/ec3f44bf-b075-40eb-aaf7-bfbedf128f64)
![image](https://github.com/Damonmehrpour/Foo/assets/60698413/ac92b5b2-c770-4579-9efb-4b42e22fd49a)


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


![image](https://github.com/Damonmehrpour/Foo/assets/60698413/abbd38b5-cd9f-40e1-a347-53d239ef1e98)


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

![image](https://github.com/Damonmehrpour/Foo/assets/60698413/e34a0fd5-4e80-487f-849e-3b7d15b9d66f)
![image](https://github.com/Damonmehrpour/Foo/assets/60698413/1ac1cfb5-5d30-43b2-9bb7-21baca901ed6)
![image](https://github.com/Damonmehrpour/Foo/assets/60698413/414d9755-9de5-43bf-acc4-097cddda58e4)
![image](https://github.com/Damonmehrpour/Foo/assets/60698413/854ba290-b300-4b46-8f0c-a28ac879e323)
![image](https://github.com/Damonmehrpour/Foo/assets/60698413/a4395445-2e73-426a-b26a-f7d606f1e372)
![image](https://github.com/Damonmehrpour/Foo/assets/60698413/b5212a59-7a96-4015-9eed-7b3969609971)


---


# Auxiliary Service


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

# Auxiliary Service Description

## Service Name: IP Geolocation Service

### Description
The IP Geolocation Service is an auxiliary service designed to provide geolocation information for a given IP address. It is used to enhance the functionality of the Restaurant Manager application by automatically detecting the geolocation of users accessing the application.

### Functionality of the Service

#### IP Geolocation Detection
- The service receives requests containing IP addresses from the Restaurant Manager application.

#### Geolocation Lookup
- It performs a geolocation lookup for each IP address using a third-party geolocation service.

#### Response Generation
- The service generates a response containing the geolocation information (such as country, city, and coordinates) for each IP address.

#### Response Delivery
- The geolocation information is sent back to the Restaurant Manager application to be used as needed.

### Interaction with the API and Client

#### API Interaction
- The Restaurant Manager API sends requests to the IP Geolocation Service containing the IP addresses of users accessing the application.
- The service performs geolocation lookups for each IP address and sends the geolocation information back to the API.

#### Client Interaction
- The client application does not directly interact with the auxiliary service. Instead, it interacts with the Restaurant Manager API, which in turn interacts with the IP Geolocation Service as needed.
- The client application may display location-based information based on the geolocation data provided by the API.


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


![image](https://github.com/Damonmehrpour/Foo/assets/60698413/4bb5c035-e7b2-40d2-a369-6a9463219b9e)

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

:pencil2: *Do not need to write anything here. Implement your service*

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Testing|Raisul Islam|2 Hours| 
|Wiki Edits and documentation and auxiliary service|Mahdi Mehrpour Moghadam|6 Hours| 
|Codes|Mohammadreza Sadeghi|12 Hour| 
|Testing and Diagrams|Nazmul Mahmud|4 Hour| 