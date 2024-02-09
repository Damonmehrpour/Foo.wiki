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

### Table: User
Description: The "User" table represents user information with attributes such as name, email, hashed password, and role. It also includes timestamps for creation and updates, ensuring a record of user activity.
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|name|String|Any string with max length 30|Name of the user|not null|| 
| id                | Integer              | Auto-incremented primary key           | Unique identifier      | Primary Key, Not Null    |                        |
| created_at        | DATETIME             | Default: Current UTC datetime          | Creation timestamp     | Default Current UTC     |                        |
| updated_at        | DATETIME             | Default: Current UTC datetime          | Last update timestamp  | Default Current UTC     |                        |
| name              | String               | Max length: 30                         | Name of the user        | Not Null                |                        |
| email             | String               | Max length: 50, Unique                 | User's email address    | Unique, Index           |                        |
| hashed_password   | String               |                                      | Hashed user password   | Not Null                |                        |
| role              | Enum(UserRole)       | Default: CUSTOMER                      | User's role             | Default: CUSTOMER       |                        |
| is_active         | Boolean              | Default: True                          | User's active status   | Default: True           |                        |
 
### Table: Token
Description: The "Token" table manages authentication tokens associated with users, including the user's identifier, the token itself, and its expiration time. This table facilitates secure user authentication within the application.
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
| id         | Integer   | Auto-incremented primary key      | Unique identifier       | Primary Key, Not Null |                    |
| created_at | DATETIME  | Default: Current UTC datetime     | Creation timestamp      | Default Current UTC  |                    |
| updated_at | DATETIME  | Default: Current UTC datetime     | Last update timestamp   | Default Current UTC  |                    |
| user_id    | Integer   | Foreign Key: users.id             | User identifier         | Foreign Key(users)   | user.id            |
| token      | String    | Max length: 30, Not Null, Index   | Authentication token    | Not Null, Index      |                    |
| expiry     | DATETIME  | Not Null                           | Token expiration time   | Not Null             |                    |

### Table: Restaurant
Description: The "Restaurant" table stores details about restaurants, including their name, contact information, address, operating hours, and a default logo. It establishes a relationship with users and items, linking each restaurant to its respective user and associated menu items.
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
| id              | Integer   | Auto-incremented primary key      | Unique identifier          | Primary Key, Not Null |                          |
| created_at      | DATETIME  | Default: Current UTC datetime     | Creation timestamp         | Default Current UTC  |                          |
| updated_at      | DATETIME  | Default: Current UTC datetime     | Last update timestamp      | Default Current UTC  |                          |
| user_id         | Integer   | Foreign Key: users.id             | User identifier            | Foreign Key(users)   | user.id                 |
| name            | String    | Max length: 30, Not Null          | Name of the restaurant     | Not Null             |                          |
| email           | String    | Max length: 30, Not Null          | Email of the restaurant    | Not Null             |                          |
| mobile          | String    | Max length: 30, Not Null          | Mobile number of restaurant | Not Null            |                          |
| address         | String    | Max length: 30, Not Null          | Address of the restaurant   | Not Null             |                          |
| opening_time    | String    | Max length: 30                    | Opening time of restaurant  |                       |                          |
| closing_time    | String    | Max length: 30                    | Closing time of restaurant  |                       |                          |
| logo            | String    | Max length: 100, Default: 'media/default.png' | Logo of the restaurant | Default: 'media/default.png' |                       

### Table: Item
Description: The "Item" table represents individual menu items within restaurants, featuring attributes such as name, image, description, cost, price, and an active status flag. It is linked to the "Restaurant" table, forming a hierarchy that organizes menu items under specific restaurants.
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
| id               | Integer   | Auto-incremented primary key      | Unique identifier        | Primary Key, Not Null |                          |
| created_at       | DATETIME  | Default: Current UTC datetime     | Creation timestamp       | Default Current UTC  |                          |
| updated_at       | DATETIME  | Default: Current UTC datetime     | Last update timestamp    | Default Current UTC  |                          |
| restaurant_id    | Integer   | Foreign Key: restaurants.id        | Restaurant identifier    | Foreign Key(restaurants) | restaurant.id         |
| name             | String    | Max length: 30, Not Null          | Name of the item         | Not Null             |                          |
| image            | String    | Max length: 100, Default: 'media/default.png' | Image of the item | Default: 'media/default.png' |                       |
| description      | String    |                                 | Description of the item   |                       |                          |
| cost             | Numeric   | Precision: 10, Scale: 2, Not Null | Cost of the item          | Not Null             |                          |
| price            | Numeric   | Precision: 10, Scale: 2, Not Null | Price of the item         | Not Null             |                          |
| is_active        | Boolean   | Default: True                    | Item's active status      | Default: True        |                          |

:pencil2: *Do not forget to include a diagram presenting the relations*

## Diagrams:
<br>

![WhatsApp Image 2024-02-08 at 19 44 22](https://github.com/Damonmehrpour/Foo/assets/60698413/8f23db79-e354-4ebd-8773-dbed7a9f75d6)

<br>

![WhatsApp Image 2024-02-08 at 19 47 08](https://github.com/Damonmehrpour/Foo/assets/60698413/d85d0d56-d451-43ea-8620-06271bf8772b)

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

## Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Codes and Diagrams|Raisul Islam|4 Hours| 
|Wiki Edits|Mahdi Mehrpour Moghadam|2 Hours| 
|Wiki Edits|Mohammadreza Sadeghi|1 Hour| 
||Nazmul Mahmud|| 