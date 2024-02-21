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

### User
User information used for authentication and identifying recipe creators.

| Name     | Type    | Restrictions         | Description                       | Characteristics | Links |
|----------|---------|----------------------|-----------------------------------|-----------------|-------|
| id       | Integer | Auto-increment       | Unique identifier for the user    | Primary Key     |       |
| username | String  | 30 characters max    | Username for user account         | Unique, Not Null|       |
| password | String  |                      | Hashed password                   | Not Null        |       |
| email    | String  |                      | User's email address              | Unique, Not Null|       |

### Recipe
Information for the recipe and link to who has created it.

| Name           | Type    | Restrictions          | Description                               | Characteristics | Links       |
|----------------|---------|-----------------------|-------------------------------------------|-----------------|-------------|
| id             | Integer | Auto-increment        | Unique identifier for the recipe          | Primary Key     |             |
| title          | String  | 100 characters max    | Title of the recipe                       | Not Null        |             |
| description    | Text    |                       | Detailed description of the recipe        |                 |             |
| user_id        | Integer |                       | ID of the user who created the recipe     | Foreign Key     | User(id)    |
| phases         | -       | -                     | Relationship to Phase model               | -               | Phase(recipe_id) |
| rating         | Integer | Optional              | Numeric rating of the recipe              |                 |             |
| instructions   | Text    | Optional              | Step-by-step instructions for the recipe  |                 |             |

### Ingredient
Information about an individual ingredient used in recipes.

| Name           | Type    | Restrictions       | Description                                         | Characteristics         | Links |
|----------------|---------|--------------------|-----------------------------------------------------|-------------------------|-------|
| id             | Integer | Auto-increment     | Unique identifier for the ingredient                | Primary Key             |       |
| name           | String  | 50 characters max  | Common name of the ingredient                       | Not Null                |       |
| INCI_name      | String  | 100 characters max | International Nomenclature Cosmetic Ingredient name | Not Null                |       |
| function       | String  | 100 characters max | Function of the ingredient                          |                         |       |
| description    | Text    |                    | Detailed information about the ingredient           |                         |       |
| ph_min         | Float   |                    | Minimum pH range for the ingredient                 |                         |       |
| ph_max         | Float   |                    | Maximum pH range for the ingredient                 |                         |       |
| temp_min       | Float   |                    | Minimum temperature range (°C) for the ingredient   |                         |       |
| temp_max       | Float   |                    | Maximum temperature range (°C) for the ingredient   |                         |       |
| use_level_min  | Float   |                    | Minimum use level (%) for the ingredient            |                         |       |
| use_level_max  | Float   |                    | Maximum use level (%) for the ingredient            |                         |       |

### Phase
Each recipe requires different phases, which are collections of ingredients used in each phase.

| Name      | Type    | Restrictions       | Description                             | Characteristics | Links      |
|-----------|---------|--------------------|-----------------------------------------|-----------------|------------|
| id        | Integer | Auto-increment     | Unique identifier for the phase         | Primary Key     |            |
| recipe_id | Integer |                    | ID of the recipe                        | Foreign Key     | Recipe(id) |
| name      | String  | 50 characters max  | Name of the phase                       | Not Null        |            |
| note      | String  |                    | Note for the phase                      |                 |            |

### Recipe-Ingredient-Phase
Table that connects the recipes, ingredients and phases together.

| Name          | Type    | Restrictions        | Description                                      | Characteristics       | Links                                |
|---------------|---------|---------------------|--------------------------------------------------|-----------------------|--------------------------------------|
| id            | Integer | Auto-increment      | Unique identifier for the recipe ingredient phase| Primary Key           |                                      |
| recipe_id     | Integer |                     | ID of the recipe                                 | Foreign Key           | Recipe(id)                           |
| phase_id      | Integer |                     | ID of the phase in the recipe                    | Foreign Key           | Phase(id)                            |
| ingredient_id | Integer |                     | ID of the ingredient                             | Foreign Key           | Ingredient(id)                       |
| quantity      | Float   |                     | Quantity of the ingredient for this phase        |                       |                                      |

### RecipeVersion
This table stores different versions of a recipe, including when each version was created.

| Name           | Type     | Restrictions           | Description                                        | Characteristics | Links         |
|----------------|----------|------------------------|----------------------------------------------------|-----------------|---------------|
| id             | Integer  | Auto-increment         | Unique identifier for the recipe version          | Primary Key     |               |
| recipe_id      | Integer  |                        | ID of the recipe this version belongs to           | Foreign Key     | Recipe(id)    |
| version_number | Integer  |                        | The version number of the recipe                   | Not Null        |               |
| creation_date  | DateTime | Default to current UTC | The date and time when this version was created    | Not Null        |               |
| recipe         | -        | -                      | Relationship to Recipe model                       | -               | Recipe(versions)          |

## Entity-Relationship diagram

```mermaid
erDiagram
    USER {
        int id PK "Unique identifier"
        string username "Unique, 30 characters max, Not Null"
        string password "100 characters max, Not Null"
        string email "Unique, 100 characters max, Not Null"
    }
    
    RECIPE {
        int id PK "Unique identifier"
        string title "100 characters max, Not Null"
        text description "Optional"
        int user_id FK "Links to USER"
        int rating "Optional"
        text instructions "Optional"
    }
    
    INGREDIENT {
        int id PK "Unique identifier"
        string name "Unique, 50 characters max, Not Null"
        string INCI_name "100 characters max, Not Null"
        string function "100 characters max, Optional"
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
        int recipe_id FK "Links to RECIPE"
        string name "50 characters max, Not Null"
        text note "Optional"
    }
    
    RECIPE_INGREDIENT_PHASE {
        int id PK "Unique identifier"
        int recipe_id FK "Links to RECIPE"
        int phase_id FK "Links to PHASE"
        int ingredient_id FK "Links to INGREDIENT"
        float quantity "Not Null"
        text note "Optional"
    }
    
    RECIPE_VERSION {
        int id PK "Unique identifier"
        int recipe_id FK "Links to RECIPE"
        int version_number "Not Null"
        datetime creation_date "Not Null, Default to current UTC"
    }
    
    USER ||--o{ RECIPE : "creates/edits"
    RECIPE ||--o{ PHASE : "includes"
    PHASE ||--o{ RECIPE_INGREDIENT_PHASE : "has"
    INGREDIENT ||--o{ RECIPE_INGREDIENT_PHASE : "included in"
    RECIPE_INGREDIENT_PHASE }|--|| RECIPE : "part of"
    RECIPE_INGREDIENT_PHASE }|--|| PHASE : "within"
    RECIPE_INGREDIENT_PHASE }|--|| INGREDIENT : "uses"
    RECIPE ||--o{ RECIPE_VERSION : "has versions of"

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