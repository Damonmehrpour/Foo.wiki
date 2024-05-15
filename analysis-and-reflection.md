# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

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



# Proposed Improvements for RESTful API and Client Application

## Summary
To enhance the functionality, security, and performance of our RESTful API and client application, I propose the following improvements.

## Improvements

### 1. Expand and Refine Endpoints
**Improvement:** Introduce additional endpoints and refine existing ones to provide a more comprehensive and intuitive API.

**Explanation:** 
- **Need:** As our food delivery service scales, users and developers will require access to more specific and granular data points, such as filtering restaurants by cuisine type, retrieving order history, and tracking delivery status in real-time.
- **Benefit:** Expanding the number of endpoints and refining them improves usability and efficiency. Well-documented and specific endpoints enhance developer experience and reduce integration time.

### 2. Enhance API Design
**Improvement:** Implement RESTful best practices, including proper use of HTTP methods, status codes, and resource naming conventions.

**Explanation:** 
- **Need:** A well-designed API is crucial for maintainability and ease of use. Following RESTful principles ensures that the API is intuitive and predictable.
- **Benefit:** This leads to a more robust, scalable, and user-friendly API. Developers will be able to quickly understand how to interact with the API, reducing development time and potential errors.

### 3. Upgrade Database to PostgreSQL or MySQL
**Improvement:** Migrate the existing database to a more robust relational database system like PostgreSQL or MySQL.

**Explanation:** 
- **Need:** As the application scales, it requires a more powerful and flexible database system to handle increased load and complex queries, such as those needed for real-time order tracking and dynamic menu updates.
- **Benefit:** PostgreSQL and MySQL offer advanced features such as ACID compliance, complex querying capabilities, and better performance. This upgrade will improve data integrity, reliability, and query performance, crucial for handling large volumes of transactions and user data.

### 4. Implement Role-Based Access Control (RBAC)
**Improvement:** Introduce a role-based transaction authentication system.

**Explanation:** 
- **Need:** Security is paramount, especially for a food delivery service handling sensitive user information and payment details. Ensuring that users have the appropriate access levels is crucial.
- **Benefit:** RBAC allows us to define roles (e.g., admin, restaurant owner, delivery personnel, customer) and assign permissions accordingly. This enhances security by ensuring that users can only perform actions they are authorized to do, minimizing the risk of unauthorized access and potential security breaches.

### 5. Containerize the Application
**Improvement:** Use containerization technologies like Docker to package the application.

**Explanation:** 
- **Need:** Containerization simplifies deployment, scaling, and consistency across different environments.
- **Benefit:** Containers encapsulate the application and its dependencies, ensuring consistent performance across development, testing, and production environments. This facilitates easier scaling, quicker deployments, and simplified management of application dependencies, which is crucial for maintaining service reliability and performance during peak times.

## Conclusion
By implementing these improvements, we can significantly enhance the performance, security, and scalability of our RESTful API and client application, leading to a more robust and user-friendly food delivery service.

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

# Reflection on Project Development Post-Course

## Things I Would Have Done Differently

### 1. Architectural Overhaul
**Change:** Revise the overall architecture of the application.

**Explanation:**
- **Need:** With the knowledge and insights gained from the course, I recognize the importance of having a scalable, maintainable, and flexible architecture.
- **Benefit:** Implementing a microservices architecture could decouple various components of the application, such as user management, order processing, and payment systems. This decoupling enhances scalability, allows for independent deployment and updates, and improves fault isolation.

### 2. Enhanced API Design
**Change:** Apply advanced RESTful API design principles learned during the course.

**Explanation:**
- **Need:** A well-structured API is crucial for ease of use and long-term maintenance.
- **Benefit:** Ensuring proper use of HTTP methods, status codes, and resource naming conventions can lead to a more intuitive and robust API. Additionally, incorporating API versioning and comprehensive documentation would improve developer experience and facilitate smoother integrations.

### 3. Database Optimization and Choice
**Change:** Start with an optimized database solution, possibly a more advanced relational database like PostgreSQL or MySQL.

**Explanation:**
- **Need:** The initial choice of database can significantly impact performance and scalability.
- **Benefit:** By choosing a more advanced database from the start, we can leverage features like ACID compliance, complex queries, and improved indexing. This change would ensure better performance and reliability as the user base grows and data complexity increases.

### 4. Enhanced Security Measures
**Change:** Implement more robust security measures from the outset.

**Explanation:**
- **Need:** Security is a critical aspect of any application, particularly those handling sensitive user information and financial transactions.
- **Benefit:** Implementing security best practices such as role-based access control (RBAC), encryption for data in transit and at rest, and regular security audits would significantly enhance the application's security posture.

## Conclusion
Reflecting on the project with the knowledge gained from the course, these changes would contribute to building a more scalable, maintainable, and secure application. While the core objectives and features of the project remain aligned, these strategic adjustments would enhance the overall quality and performance of the application.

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

The main difficulty was developing the frontend of the project because it was on the last deadline and we had to implement many things in a short amount of time and also in the course, the frontend was not focused on which made us more clueless about the whole thing. We think there should be more clear instructions on what the frontend part should have and how to implement those.
On the other hand, The easiest part was getting the APIs ready which we think the amount of time and focus spent on this part was more than necessary as it was very easy to understand and implement.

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

The exercises were good. The project documentation should contain an example project or example documentation for formatting and requirement purposes. It would be nice if have message broker requirements in any of the deliverables.
---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|pylint integration|Raisul Islam|6 Hours| 
|Wiki Edits and presentation|Mahdi Mehrpour Moghadam|6 Hours| 
|Frontend documentation and codes|Mohammadreza Sadeghi|6 Hour| 
|Test coverage and slides|Nazmul Mahmud|6 Hour|  
