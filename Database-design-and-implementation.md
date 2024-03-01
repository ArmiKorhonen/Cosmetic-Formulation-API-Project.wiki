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
## Database models

### Recipe
| Name         | Type    | Restrictions          | Description                              | Characteristics    |
|--------------|---------|-----------------------|------------------------------------------|--------------------|
| id           | Integer | Auto-increment        | Unique identifier for the recipe         | Primary Key        |
| title        | String  | 100 characters max    | Title of the recipe                      | Not Null           |
| description  | Text    |                       | Detailed description of the recipe       |                    |
| rating       | Integer | Optional              | Numeric rating of the recipe             |                    |
| instructions | Text    | Optional              | Step-by-step instructions for the recipe |                    |
| version_of   | Integer | Optional              | ID of the original recipe if versioned   |                    |

### Ingredient
| Name         | Type    | Restrictions          | Description                                  | Characteristics    |
|--------------|---------|-----------------------|----------------------------------------------|--------------------|
| id           | Integer | Auto-increment        | Unique identifier for the ingredient        | Primary Key        |
| name         | String  | 50 characters max     | Name of the ingredient                      | Unique, Not Null   |
| INCI_name    | String  | 100 characters max    | International Nomenclature Cosmetic Ingredient name | Not Null |
| function     | String  | 100 characters max    | Function of the ingredient                  |                    |
| description  | Text    |                       | Detailed description of the ingredient      |                    |
| ph_min       | Float   |                       | Minimum pH level                            |                    |
| ph_max       | Float   |                       | Maximum pH level                            |                    |
| temp_min     | Float   |                       | Minimum temperature level                   |                    |
| temp_max     | Float   |                       | Maximum temperature level                   |                    |
| use_level_min| Float   |                       | Minimum use level percentage                |                    |
| use_level_max| Float   |                       | Maximum use level percentage                |                    |

### Phase
| Name         | Type    | Restrictions          | Description                              | Characteristics    |
|--------------|---------|-----------------------|------------------------------------------|--------------------|
| id           | Integer | Auto-increment        | Unique identifier for the phase          | Primary Key        |
| name         | String  | 50 characters max     | Name of the phase                         | Not Null           |
| recipe_id    | Integer |                       | ID of the recipe this phase belongs to   | Foreign Key        |
| note         | Text    | Optional              | Note about the phase                      |                    |
| order_number | Integer |                       | Order of the phase within the recipe     | Not Null           |

### RecipeIngredientPhase
| Name           | Type    | Restrictions          | Description                                            | Characteristics    |
|----------------|---------|-----------------------|--------------------------------------------------------|--------------------|
| id             | Integer | Auto-increment        | Unique identifier for the recipe ingredient phase link | Primary Key        |
| recipe_id      | Integer |                       | ID of the recipe                                       | Foreign Key        |
| phase_id       | Integer |                       | ID of the phase this ingredient is used in             | Foreign Key        |
| ingredient_id  | Integer |                       | ID of the ingredient                                   | Foreign Key        |
| quantity       | Float   |                       | Quantity of the ingredient used in this phase          | Not Null           |

## Entity-Relationship diagram

```mermaid
erDiagram
erDiagram
    RECIPE {
        int id PK "Unique identifier"
        string title "Not Null"
        text description "Optional"
        int rating "Optional"
        text instructions "Optional"
        int version_of "Optional, FK to RECIPE(id)"
    }
    
    INGREDIENT {
        int id PK "Unique identifier"
        string name "Unique, Not Null"
        string INCI_name "Not Null"
        string function "Optional"
        text description "Optional"
        float ph_min "Optional"
        float ph_max "Optional"
        float temp_min "Optional"
        float temp_max "Optional"
        float use_level_min "Optional"
        float use_level_max "Optional"
    }
    
    PHASE {
        int id PK "Unique identifier"
        string name "Not Null"
        int recipe_id FK "Links to RECIPE, ondelete='CASCADE'"
        text note "Optional"
        int order_number "Not Null"
    }
    
    RECIPE_INGREDIENT_PHASE {
        int id PK "Unique identifier"
        int recipe_id FK "Links to RECIPE, ondelete='CASCADE'"
        int phase_id FK "Links to PHASE, ondelete='CASCADE'"
        int ingredient_id FK "Links to INGREDIENT, ondelete='RESTRICT'"
        float quantity "Not Null"
    }
    
    RECIPE ||--o{ PHASE : "includes"
    PHASE ||--o{ RECIPE_INGREDIENT_PHASE : "has"
    INGREDIENT ||--o{ RECIPE_INGREDIENT_PHASE : "included in"
    RECIPE }o--o{ RECIPE : "version_of"


```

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
|Database design|Armi Korhonen|6h| 
|Database creation scripts|Armi Korhonen|4h| 
|Database documentation|Armi Korhonen|3h| 
|||| 
|||| 