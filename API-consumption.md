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

# Application Description

## Overview
CosmeAPI is a React web application designed for cosmetic formulation. The platform facilitates the formulation, management, and analysis of cosmetic products by providing a user interface for creating, editing, and viewing recipes that include various ingredients and their specific properties as well as different phases.

## Goals of the Application
1. **Streamline Recipe Creation**: Simplify the process of creating and adjusting cosmetic recipes, allowing users to define phases and ingredients with specific quantities and properties.
2. **Centralized Recipe Management**: Offer a centralized repository where users can store, search, and manage recipes with ease.
3. **Enhance Ingredient Insight**: Provide detailed insights into ingredients used in cosmetic products, including safety, functionality, and compliance information.

## Why Users Would Like to Use This Application
- **Efficiency**: Significantly reduces the time and effort required to formulate and test new cosmetic products.
- **Accuracy**: Helps ensure the accuracy of formulations with detailed tracking of ingredient percentages and properties.

## Functionality Provided by the RESTful API

### Core Functionalities
1. **Ingredient Management**:
   - **GET /api/ingredients**: Retrieve a list of all ingredients with detailed properties.
   - **POST /api/ingredients**: Add new ingredients to the database.
   - **PUT /api/ingredients/{cas_number}**: Update existing ingredients.
   - **DELETE /api/ingredients/{cas_number}**: Remove ingredients from the database.

2. **Recipe Management**:
   - **GET /api/recipes**: Fetch all recipes including detailed phases and ingredients.
   - **POST /api/recipes**: Create new cosmetic recipes with multiple phases and ingredients.
   - **GET /api/recipes/{id}**: Retrieve detailed information on a specific recipe.
   - **PUT /api/recipes/{id}**: Update details of an existing recipe.
   - **DELETE /api/recipes/{id}**: Delete a recipe from the database.

3. **Rating System**:
   - **POST /api/recipes/{recipe_id}/ratings**: Submit a new rating for a recipe.
   - **GET /api/recipes/{recipe_id}/ratings**: Retrieve average ratings and detailed feedback for a recipe.


### User Interactions
Users interact with the API through a front-end application that provides forms for inputting data, buttons for submitting data, and tables for displaying information. The API handles these requests in the background, providing a seamless user experience.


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


```mermaid
classDiagram
    class User {
        <<actor>>
    }

    class Ingredient_Management {

    }

    class Recipe_Management {

    }

    class Rate_Recipe {

    }

    class View_Ratings {

    }

    User --> Ingredient_Management : Uses
    User --> Recipe_Management : Uses
    User --> Rate_Recipe : Uses
    User --> View_Ratings : Uses

    Ingredient_Management : GET /api/ingredients
    Ingredient_Management : POST /api/ingredients
    Ingredient_Management : PUT /api/ingredients/{cas}
    Ingredient_Management : DELETE /api/ingredients/{cas}

    Recipe_Management : GET /api/recipes
    Recipe_Management : POST /api/recipes
    Recipe_Management : GET /api/recipes/{id}
    Recipe_Management : PUT /api/recipes/{id}
    Recipe_Management : DELETE /api/recipes/{id}

    Rate_Recipe : POST /api/recipes/{recipe_id}/ratings

    View_Ratings : GET /api/recipes/{recipe_id}/ratings
```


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

![Ingredient list](https://raw.githubusercontent.com/ArmiKorhonen/Cosmetic-Formulation-API-Project/main/client/screenshots/ingredient-list.png "Ingredient list")
![Ingredient add](https://raw.githubusercontent.com/ArmiKorhonen/Cosmetic-Formulation-API-Project/main/client/screenshots/ingredient-add.png "Adding ingredients")
![Recipe view](https://raw.githubusercontent.com/ArmiKorhonen/Cosmetic-Formulation-API-Project/main/client/screenshots/recipe-view.png "View recipe")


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

```mermaid
flowchart TD
    Home[Home Screen]
    Ingredients[Ingredients Menu]
    Recipes[Recipes Menu]
    AllIngredients[All Ingredients]
    AddNewIngredients[Add New Ingredients]
    AllRecipes[All Recipes]
    AddNewRecipe[Add New Recipe]

    Home --> Ingredients
    Home --> Recipes

    Ingredients --> AllIngredients
    Ingredients --> AddNewIngredients

    Recipes --> AllRecipes
    Recipes --> ViewRecipe
    Recipes --> AddNewRecipe

    AllIngredients --> Home
    AddNewIngredients --> Home
    AllRecipes --> Home
    AddNewRecipe --> Home
    ViewRecipe --> Home
```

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

:pencil2: *Implement your client and include a few screenshots of the final version of the client to show that meets the requirements*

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

:pencil2: *Write your description here*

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

:pencil2: *Do not need to write anything here. Implement your service*

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Client design and development|Armi Korhonen|30h| 
|Client refactoring|Armi Korhonen|15h| 
|||| 
|||| 
|||| 