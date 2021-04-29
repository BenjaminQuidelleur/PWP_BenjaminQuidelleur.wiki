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
<li>A simple testing showing that your ORM works as expected</li>

<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
<li>Write tests</li>
</ol>
</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 9 points)</strong>
</summary>

<bloquote>
You can get a maximum of 9 points after completing this section. More detailed evaluation is provided after each heading.
</bloquote>

</details>

---

# Database design and implementation

## Database design
---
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

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://dbdesigner.net">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 3.25 points)</strong>
</summary>

<bloquote>
You can get a maximum of <strong>3.25</strong> points after completing this section.
<ul>
<li>Design of database is coherent: <strong>1.0</strong></li>
<li>Each model and its attributes are named: <strong>0.5</strong></li>
<li>Details for attributes are provided (datatype, default value, characteristics etc.): <strong>0.5</strong></li>
<li>Foreign keys follow the relationship diagram from deadline 1: <strong>0.75</strong>
	<ul></li>
		if necessary, you can update your diagram 
	</li></ul>
</li>
<li>Diagram with relations exist and present the foreign keys relations: <strong>0.5</strong></li>
</ul>
</bloquote>

</details>

---

:pencil2: *The table can have the following structure*

<strong>Users</strong>

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|integer|integer values, can not be null|Primary key for user table|unique primary key,auto-increment| Foreign key in Orders and Discount_user tables| 
|username|varchar|string value with maximum characters 255|username of user||| 
|email|varchar|string value with maximum characters 255|email of user||| 
|password|varchar|string value with maximum characters 255|password of user||| 
|api_token|varchar|string value with maximum characters 255|api_token for identification of user||| 
|name|varchar|string value with maximum characters 45|name of user||| 
|role_id|varchar|string value with maximum characters 45|describe the role|Foreign key|Foreign key belong to table role| 

<strong>Roles</strong>

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|integer|integer values, can not be null|Primary key for roles table|unique primary key,auto-increment| Foreign key in users table| 
|name|varchar|string value with maximum characters 255|name of role||| 


<strong>Discount_User</strong>

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|integer|integer values, can not be null|Primary key for discount_user table|unique primary key,auto-increment| Primary key| 
|discount_id|integer|integer value with number width of 11|discount identifier||Foreign key belong to discount table| 
|user_id|integer|integer value with number width of 11|user_id from user table||Foreign key belong to user table | 
|expiration_date|date|date value|Expiration date of the discount||| 

<strong>Discounts</strong>

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|integer|integer values, can not be null|Primary key for discounts table|unique primary key,auto-increment|Primary key| 
|value|integer|integer value with number width of 11|value of discount ||| 
|type|varchar|string value with maximum characters 11| type of discount||| 
|stackable|binary|value 0 or 1|if the discount can be stackable||| 
 

<strong>Orders</strong>

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|integer|integer values, can not be null|Primary key for order table|unique primary key,auto-increment| Foreign key in Orders_product table| 
|total_price|integer|integer value with number width of 11|total price of the order||| 
|user_id|integer|integer value|user identifier from user table||Foreign key in user table| 

<strong>Order_product</strong>

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|integer|integer values, can not be null|Primary key for user table|unique primary key,auto-increment| Foreign key in orders table| 
|product_id|integer|integer value with maximum characters 11|product identifier|||Foreign key in product table | 
|order_id|integer|integer value with maximum characters 11|order identifier||Foreign key in order table| 

<strong>Products</strong>

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|integer|integer values, can not be null|Primary key for products table|unique primary key,auto-increment| Foreign key in orders_product table| 
|name|varchar|string value with maximum characters 255|product name||| 
|price|varchar|string value with maximum characters 255|product price||| 
|available|binary(1)|0 or 1|Availability of a product|default to 0|| 
|description|text|text value|desciption of the product||| 
|category|varchar|string value with maximum characters 255|category of product||| 

<strong>Product_store</strong>

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|integer|integer values, can not be null|Primary key for user table|unique primary key,auto-increment| Foreign key in Orders and Discount_user tables| 
|product_id|integer|integer value with maximum characters 11|product identifier|||Foreign key in product table | 
|store_id|integer|integer value with maximum characters 11|store identifier||Foreign key in store table| 

<strong>Stores</strong>

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|integer|integer values, can not be null|Primary key for user table|unique primary key,auto-increment| Foreign key in Orders and Discount_user tables| 
|contact|text|text value|contact of the store||| 
 

<strong>Events</strong>

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|integer|integer values, can not be null|Primary key for events table|unique primary key,auto-increment| Primary key| 
|description|text|text value|description of the event||| 
|starting|datetime|datetime value pattern|starting time and date of the event||| 
|ending|datetime|datetime value pattern|ending time and date of the event||| 

<strong>Interactions</strong>

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|integer|integer values, can not be null|Primary key for interactions table|unique primary key,auto-increment| Foreign key in Orders and Discount_user tables| 
|song_id|integer|integer value with number width of 11|song identifier from song table||Foreign key belong to songs table| 
|choreography_id|integer|integer value with number width of 11|choreography identifier from choreography table||Foreign key in choreography table| 
|liked|integer|integer value with number width of 11|number of like on the song||| 
|play_count|integer|integer value with number width of 11|number of vote on the song||| 



<strong>Songs</strong>

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|integer|integer values, can not be null|Primary key for song table|unique primary key,auto-increment| Primary key, Foreign key in interactions table| 
|title|varchar|string value with maximum characters 255|Title of the song||| 
|album_id|integer|integer value with number width of 11|album identifier||Foreign key in album table| 
|artist_id|integer|integer value with number width of 11|artist identifier||Foreign key in artists table| 
|lyrics|text|text value|Lyrics of the song||| 
|length|integer|integer value|Time of the song||| 




<strong>Choreography</strong>

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|integer|integer values, can not be null|Primary key for choreography table|unique primary key,auto-increment| Foreign key in interaction tables| 




<strong>Artists</strong>

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|integer|integer values, can not be null|Primary key for artists table|unique primary key,auto-increment| Foreign key in songs table| 


<strong>Albums</strong>

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|integer|integer values, can not be null|Primary key for album table|unique primary key,auto-increment| Foreign key in songs table| 



:pencil2: *Do not forget to include a diagram presenting the relations*
![db](https://github.com/BenjaminQuidelleur/PWP_BenjaminQuidelleur/blob/master/bd.PNG)
## Database implementation
---
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> of a database or the <var>.db file</var> (if you are using SQlite). You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>
<li>If you are using python, the requirements.txt file.</li> 

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
		<li>Instruction on how to run the tests of your database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

<strong>NOTE</strong>: Your code MUST be clearly documented.  Check Exercise 1 for examples on how to document the code.

<strong> In addition, it should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 3.25 points)</strong>
</summary>

<bloquote>
<ul>
	<li>Instructions to set up the database and run the tests are provided in the README.md file: <strong>0.5</strong>
		<ul>
			<li>this means there should be no undocumented extra steps in running the code/tests!</li>
		</ul>
	</li>
	<li>All properties of the table in the previous section are implemented correctly in the model (using correct types...): <strong>0.75</strong></li>
	<li>All Relations are correctly implemented (<i>0.25</i> if 1 or 2 minor errors, <i>0</i> otherwise): <strong>0.5</strong></li>
	<li>The naming of the attributes and relations are self-descriptive and additional functions for the models (if any) are correctly documented (input/output): <strong>0.75</strong></li>
	<li>All models from design tables are implemented. All implemented models appear in the design tables: <strong>0.75</strong></li>
</bloquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

### Database testing
---
<details>
<summary>
:computer:&nbsp;&nbsp;<strong>Software that must be included in the section</strong>
</summary>

<bloquote>
<p>
In this course, showing that your code works is primarily your responsibility. Therefore we expect test cases that show that all of your methods work not just with correct parameters, but that they also handle error situations correctly. Tests should always cover the most common error scenarios that are easy to predict (e.g.foreign keys violations work correctly) 
</p>
<p>You should follow the testing methodologies shown in Exercise 1.</p>
<p>Some guidelines for the testing:</p>
<ul>
		<li>The code of the test MUST be commented indicating what are you testing in each case.</li>
		<li>For each model the test script should, at least:
			<ul>
				<li>Create a new instance of the model</li>
				<li>Retrieve an existing instance of the model (recommended trying with different filter options)</li>
				<li>Update an existing model instance (if update operation is supported by this model)</li>
				<li>Remove an existing model from the database</li>
				<li>Test that onModify and onDelete work as expected</li>
                <li>Test possible errors conditions (e.g. foreign keys violation or other situation where Integrity error might be raised)</li>
			</ul>
		</li>
</ul>

<li>We recommend to include a set of scripts to setup your database and run your test.</li>
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 2.5 points)</strong>
</summary>

<bloquote>
In this section you can get a maximum of <strong>2.5</strong> points.
<ul>
<li>Methods in the test are correctly documented (functionality of each method): <strong>1</strong>(<i>0.25</i> if not all covered / <i>0</i> if just a few are covered)</li>
<li>Each model is tested with each one of the 4 CRUD operations (create, read, update and delete). Ondelete and onModify behaviour should also be tested: <strong>1.0</strong> (<i>0.75</i> if few operations missing. <i>0.5</i> if one model not tested. <i>0</i> if more than one model not tested). 
	<ul>
		<li>In order to get full points, all CRUD methods should be tested for each model. For each model the script should, at least:
			<ul>
				<li>Create a new instance of the model</li>
				<li>Retrieve an existing instance of the model (recommended trying with different filter options)</li>
				<li>Update an existing model instance (if update operation is supported by this model)</li>
				<li>Remove an existing model instance from the database</li>
				<li>Additionally onModify and onDelete should be tested</li>
			</ul>
		</li>
	</ul>
</li>
<li>Test cases includes possible error situation (e.g. foreign key violation): <strong>0.5</strong></li>
<li>Tests run correctly: <strong>0.5</strong></li>
<li>The model implementation do not have errors. Note that course staff might do additional tests : <strong>0.5</strong></li>
</ul>

</bloquote>

</details>

:pencil2: *You do not need to write anything here. Just complete the implementation*

---
## Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|||| 
|||| 
|||| 
|||| 