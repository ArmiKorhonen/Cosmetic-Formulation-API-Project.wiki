# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a WEB API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

The Cosmetic Formulation API provides a way to access existing formulations (later called recipes), create new ones and add ingredients with information about them. Users can also create new versions of existing recipes, rate the recipes based on multiple factors like stability or scent and add notes. Only authenticated users are able to add new recipes. All users can browse the existing recipes.

Cosmetic formulations differ from regular food recipes, as they are clearly separated into different phases, usually consisting of oil-based, water-based and mixing phase. More or less phases are possible. Information on each used ingredient is very important, as they might have strict pH or temperature ranges. While designing and adding new recipes requires manual entry via a web form, adding new ingredient information in bulk in JSON format would be a nice way to populate the ingredient data without having to type in each ingredient information using a form.

---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

The following abilities are the most important concepts of the API functionality:

* Ability to browse all recipes
* Ability to create new recipes from existing ingredients (this requires ingredients to be added first)
* Ability to create a new version of a previous recipe (this requires an existing recipe)
* Ability to add new ingredients
* Ability to remove or alter ingredients
* Ability to authenticate users (requires user information, only logged in users with rights can create and remove recipes)
* Ability to grade recipes on multiple factors like stability, scent, etc.
* Ability to add notes (a note can be instructions or other notes the user might want to add to the recipe)

Below is a class diagram with relations and possible attributes.

```mermaid
classDiagram
    User "1" -- "*" Recipe : creates/edits
    Recipe "1" -- "*" Ingredient : contains
    Recipe "1" -- "*" Phase : includes
    Phase "1" -- "*" Ingredient : contains
    Recipe "1" -- "*" Rating : has
    User "1" -- "*" Rating : submits
    Recipe "1" -- "*" Note : has
    User "1" -- "*" Note : writes
    Recipe "1" -- "1..*" Recipe : previous version -> new version

    class User{
      +String name
      +String email
      +Boolean isCreator
    }

    class Recipe{
      +String title
      +String description
      +Date creationDate
    }

    class Ingredient{
      +String name
      +String description
      +Range pH
      +Range temperature
    }

    class Phase{
      +String name
      +String description
    }

    class Rating{
      +Integer stability
      +Integer scent
      +Integer overall
    }

    class Note{
      +String text
      +Date date
    }
```
Below is a sequence diagram depicting actions needed for creating and saving a new recipe:

```mermaid
sequenceDiagram
    actor RecipeCreator as Recipe Creator
    participant WebInterface as Web Interface
    participant AuthService as Authentication Service
    participant ApiController as API Controller
    participant Database

    RecipeCreator->>WebInterface: Initiate "Create New Recipe"
    WebInterface->>AuthService: Verify Authentication
    AuthService-->>WebInterface: Authenticated
    WebInterface->>ApiController: Request Ingredients List
    ApiController->>Database: Fetch Ingredients
    Database-->>ApiController: Ingredients Data
    ApiController-->>WebInterface: List Ingredients
    RecipeCreator->>WebInterface: Select Ingredients & Enter Details
    WebInterface->>ApiController: Post new recipe
    ApiController->>Database: Save New Recipe
    Database-->>ApiController: Recipe Saved
    ApiController-->>WebInterface: Confirm Recipe Creation
    WebInterface-->>RecipeCreator: Show Success Message
```

---

## API uses
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

There will be a client with a Graphical User Interface, which the users can use for the following purposes:

* User authentication
* Browsing recipes
* Creating recipes or creating new versions of existing recipes
* Rating the existing recipes

The functionality uses the API in the following ways:

* GET requests to retrieve recipes or ingredients.
* POST requests to submit new recipes or ingredients.
* PUT or PATCH requests to update existing recipes, ingredients or user information.
* DELETE requests for removing recipes or ingredients.

There will also be an queueing service, which enables the user to add several ingredients at once. These ingredients will then be added one by one by the queueing service, which uses the API to POST new ingredients. As mentioned in the related work section, this could be done in a simpler way, but the queueing service will be implemented as a learning experience.

## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---
## Example 1:
I found this recipe application to be rather close to the one I will be designing, so chose it as an example: [https://medium.com/@sarahisdevs/how-to-create-a-recipe-sharing-platform-using-python-and-flask-4eeff6af52b2](https://medium.com/@sarahisdevs/how-to-create-a-recipe-sharing-platform-using-python-and-flask-4eeff6af52b2)

Since the article is a Medium membership article, I have added the most relevant code snippet here:
```python
# app.py (continue)
from sqlalchemy import func

@app.route('/')
def index():
    recipes = Recipe.query.all()
    return render_template('index.html', recipes=recipes)

@app.route('/submit_recipe', methods=['GET', 'POST'])
def submit_recipe():
    if request.method == 'POST':
        # Implement recipe submission logic here
        pass
    return render_template('submit_recipe.html')

@app.route('/recipe/<int:recipe_id>', methods=['GET', 'POST'])
def view_recipe(recipe_id):
    # Implement viewing a single recipe logic here
    pass

@app.route('/rate_recipe/<int:recipe_id>', methods=['POST'])
def rate_recipe(recipe_id):
    # Implement rating a recipe logic here
    pass

@app.route('/comment/<int:recipe_id>', methods=['POST'])
def comment(recipe_id):
    # Implement leaving a comment logic here
    pass
```
The API provides the following functionality:
* Browsing all available recipes
* Submitting new recipes
* Viewing individual recipes
* Rating recipes
* Commenting on recipes
* User authentication (not shown in the code snippet above)

The API could be classified as CRUD REST API, though it doesn't implement all of the CRUD operations (Create, Read, Update, Delete).

The client is a collection of HTML webpages with forms and links as ways to interact with the API. These forms and links then make HTTP requests to the Flask routes. The user can use all of the listed API functionalities through the client.

## Example 2:
Here is another example API that uses RabbitMQ and Pika for message queue handling: [https://blog.devops.dev/rabbitmq-tutorial-bd7e73f8253b](https://blog.devops.dev/rabbitmq-tutorial-bd7e73f8253b) While this might be an overkill for my particular project, I would still like to implement this for learning purposes. Message queue handling can be a very important part of any industrial WEB API, so understanding how it works would be beneficial.

The example has producer Flask application, which receives text input from a HTML form and then sends the text as a message using Pika to the RabbitMQ server "hello" queue. The consumer script continuously listens for new messages on the "hello" queue and decodes the message body and prints it to the console.

The API can be classified as an event-driven architecture, as it uses asynchronous communication and the producer and consumer are decoupled.

The example client is just a web page with a simple HTML form. Technically, the consumer script can also be seen as a client of the message queue.

---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Designing the concept|Armi Korhonen|2 hours| 
|Researching related work|Armi Korhonen|3 hours| 
|Writing the documentation|Armi Korhonen|3 hours| 
|||| 
|||| 