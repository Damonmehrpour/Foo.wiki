# Project Plan
<details>
<summary>
The project aims to build a system using FastAPI (backend) and plain JavaScript (frontend). It will handle user authentication, restaurant information (GET and UPDATE), and menu item management (ADD, DELETE, UPDATE, LIST, DELETEALL).

</summary>

<bloquote>
<h3>GOALS:</h3>

- Enable secure user login and protect sensitive data.
- Implement efficient CRUD operations for restaurant information.
- Ensure seamless management of menu items with CRUD functionality.
- Design an intuitive and responsive user interface for enhanced user experience.
- Develop a scalable and optimized system for performance and growth.


</bloquote>
</details>

---

# RESTful API Description

## Overview
<details>
<summary>Click to expand</summary>

The RESTful API being implemented serves as the backbone for a food delivery platform, providing essential functionalities for managing restaurants, menu items, and user authentication. In the larger imaginary architecture, this API acts as a key component within a comprehensive ecosystem aimed at facilitating online food ordering and delivery services. While other components handle tasks such as order processing, payment management, and delivery logistics, our API focuses specifically on restaurant and menu item management, as well as user authentication.

</details>

## API Functionalities

1. **User Authentication**:
   - Allows users to securely authenticate themselves using credentials such as username and password. This ensures that only authorized users can access the platform's features and data.

2. **Restaurant Management**:
   - Provides endpoints for adding, updating, and retrieving restaurant information. This includes details such as restaurant name, location, contact information, and menu items offered.

3. **Menu Item Management**:
   - Enables CRUD operations for managing menu items associated with registered restaurants. Users can add, update, delete, and list menu items to reflect changes in the restaurant's offerings.

4. **User Authorization**:
   - Implements authorization mechanisms to control access to certain functionalities based on user roles and permissions. For example, only restaurant owners or administrators may have permission to add or update menu items.

5. **Data Validation and Error Handling**:
   - Incorporates robust validation checks to ensure that incoming data meets specified criteria and adheres to defined schemas. Additionally, the API includes comprehensive error handling to provide informative responses in case of invalid requests or server-side errors.

## Main Concepts and Relations

### Overview
This section outlines the main concepts of the primary API and describes the relationships among them. These concepts represent key entities and their interactions within the system.

### Concepts
1. **User**
   - Represents a registered user of the platform.
   - Contains basic information such as username, email, and password.

2. **Authentication**
   - Represents the process of verifying the identity of a user.
   - Ensures secure access to user accounts and protected resources.
   - Includes functionalities for user login.

3. **Restaurant**
   - Represents a restaurant registered on the platform.
   - Contains information such as name, location, contact details, and menu items.

4. **Menu Item**
   - Represents an item available for ordering from a restaurant's menu.
   - Contains attributes such as name, description, price, and availability status.

### Relations
- **User - Authentication**: Authentication is linked to user accounts to verify their identity during the login process.
- **User - Restaurant**: Users may be associated with one restaurant, such as restaurant owners or managers.
- **Restaurant - Menu Item**: Each restaurant can have multiple menu items listed for ordering.

### Diagram

![image](https://github.com/Damonmehrpour/Foo/assets/60698413/a72780ab-a9d2-4704-b08a-5cfc22e057ef)

The diagram illustrates the relationships among the main 


</details>

## API uses
<details>
<summary>
Our API will be consumed by 3 different clients to ensure the functionality of each client independently still working as a single solution.
</summary>

<h3>API Clients:</h3>
<ol>
<li><strong>Restaurant Owners:</strong> Use the Restaurant Management API to manage their restaurant profiles, menus, orders, and delivery settings.</li>
<li><strong>Customers:</strong> Use the Order Management API to place orders, track order status, and manage their account information.</li>
<li><strong>Admin:</strong> Utilizes the User Management, Restaurant Management, and Delivery Management APIs to oversee the entire system, manage users, restaurants, and delivery operations.</li>
</ol>

</details>



## Related work
#### 1. Existing Food Delivery Platforms:
- **Wolt**: Wolt is a popular food delivery platform known for its user-friendly interface and wide selection of restaurants.
- https://careers.wolt.com/en/blog/tech/how-we-manage-incidents-at-wolt
- https://careers.wolt.com/en/blog/tech/prepare-for-scalability-events-at-wolt
- **Foodora**: Foodora offers food delivery services in various cities worldwide, focusing on delivering high-quality meals from local restaurants.
- https://tech.deliveryhero.com/decoding-the-journey-my-first-90-days-as-a-junior-frontend-engineer/
- **Uber Eats**: Uber Eats is a subsidiary of Uber, providing on-demand food delivery from a wide range of restaurants.
- https://www.uber.com/en-FI/blog/accounting-data-testing-strategies/?uclick_id=ea662dd4-b7dc-4a36-af65-501ce3bd5938

#### 2. Open-Source Food Delivery Projects:
- **Open Food Network**: The Open Food Network is an open-source platform that connects farmers, producers, and consumers, enabling local food distribution.
- https://github.com/anukulkarni9/Open-Food-Network
- **ShareTheMeal**: ShareTheMeal is an open-source initiative developed by the United Nations World Food Programme, allowing users to donate meals to children in need around the world.

#### 3. Academic Research:
- **"A Survey of Food Delivery Platforms" (2020)**: This survey paper provides insights into the characteristics and functionalities of various food delivery platforms, analyzing their impact on consumer behavior.
- **"Impact of Food Delivery Apps on Consumer Behavior" (2019)**: This study explores how food delivery apps influence consumer preferences and decision-making processes.





## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Backend | Raisul Islam | 2 Week| 
|Project UI/UX | Nazmul Mahmud| 1 Week| 
|Frontend | Mohamadreza Sadeghi| 2 Week| 
|Documentation | Mahdi Mehrpour Moghadam| 1 Week| 
|||| 