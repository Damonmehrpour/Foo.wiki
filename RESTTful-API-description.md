# Project Plan
<details>
<summary>
This project aims to develop a comprehensive food delivery system that caters to both restaurant owners and customers. It will encompass a restaurant owner panel, a customer-facing website, and an admin panel for centralized management. The system will utilize REST APIs to facilitate data exchange and interactions between different user roles.
</summary>

<bloquote>
<h3>GOALS:</h3>
<ol>
<li>Create a user-friendly restaurant owner panel for managing menus, orders, and delivery settings.</li>
<li>Develop an intuitive customer website for browsing menus, placing orders, and tracking delivery status.</li>
<li>Establish an admin panel for managing users, restaurants, delivery zones, and system settings.</li>
<li>Implement REST APIs to enable seamless communication between different components of the system.</li>
<li>Integrate secure payment processing to handle online transactions.</li>
<li>Ensure real-time order tracking and delivery updates for both customers and restaurant owners.</li>
</ol>
</bloquote>
</details>

---

# RESTful API description
## Overview
<details>
<summary>
The food delivery system will employ REST APIs to facilitate data exchange between different components. These APIs will follow the REST architectural principles, ensuring consistency, scalability, and flexibility.
</summary>


<h3>Primary APIs</h3>
<ol>
<li>User Management API: Allows creating, retrieving, updating, and deleting users (restaurant owners, customers, delivery personnel).</li>
<li>Restaurant Management API: Enables managing restaurants (registration, menu creation, order management, delivery settings).</li>
<li>Order Management API: Handles order creation, status updates, delivery tracking, and order completion.</li>
<li>Payment Processing API: Facilitates secure online payment transactions through gateways like Stripe or PayPal.</li>
<li>Delivery Management API: Manages delivery personnel assignment, order fulfillment, and real-time tracking.</li>
</ol>

</details>


## Main concepts and relations
<details>
<summary>
The food delivery system encompasses five main concepts: restaurants, menus, orders, delivery personnel, and customers. These concepts represent the core components of the system and their interactions define the overall functionality.
</summary>

## Entities:
### Restaurants
* Represent food establishments offering delivery services.
* Manage menus, order fulfillment, and delivery settings.
* Utilize the Restaurant Management API to interact with the system.

### Menus
* List available dishes, ingredients, prices, and descriptions for a specific restaurant.
* Managed by restaurants within the Restaurant Management API.
* Associated with specific restaurants through a one-to-many relationship.

### Orders
* Encapsulate a customer's food order, including items, quantity, customer details, and delivery address.
* Managed by the Order Management API, encompassing order creation, status updates, delivery tracking, and order completion.
* Assigned to a specific restaurant and a delivery personnel through distinct one-to-many relationships.

### Delivery Personnel
* Individuals responsible for order pickup and delivery.
* Managed by the Delivery Management API to receive orders, track delivery progress, and update customer and restaurant information.
* Assigned to specific orders through a one-to-many relationship.

### Customers
* Represent individuals placing orders through the system.
* Utilize the Order Management API to place orders, track order status, and manage their account information.
* Place orders that are assigned to a specific restaurant and delivery personnel.


## Relationships

* **Restaurants and Menus:** A restaurant can have multiple menus, and each menu belongs to a single restaurant. This represents a one-to-many relationship between these two concepts.

* **Orders and Restaurants:** An order is associated with a specific restaurant, and each restaurant can have multiple orders placed through the system. This represents a one-to-many relationship between orders and restaurants.

* **Orders and Delivery Personnel:** An order is assigned to a delivery personnel for pickup and delivery, and each delivery personnel can have multiple orders assigned to them. This represents a one-to-many relationship between orders and delivery personnel.

* **Orders and Customers:** An order is placed by a customer, and each customer can place multiple orders through the system. This represents a one-to-many relationship between orders and customers.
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

The food delivery system will draw inspiration from existing platforms like Uber Eats, Grubhub, and DoorDash.. It will incorporate their best practices and adapt them to suit the specific needs and requirements of our project. These platforms have established themselves as industry leaders, demonstrating effective approaches to restaurant management, order fulfillment, customer engagement, and operational efficiency. By understanding and adapting their best practices, our food delivery system aims to provide a user-friendly, reliable, and competitive solution for both restaurant owners and customers.



## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Backend | Raisul Islam | 2 Week| 
|Project UI/UX | Nazmul Mahmud| 1 Week| 
|Frontend | Mohamadreza Sadeghi| 2 Week| 
|Documentation | Mahdi Mehrpour Moghadam| 1 Week| 
|||| 