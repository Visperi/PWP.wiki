# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. </strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Implement a RESTful API</li>
<li>Write tests for the API</li>
</ul>
</bloquote>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 20 points)</strong>
</summary>

<bloquote>
You can get a maximum of 20 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API implementation

## List of implemented resources

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
A list of all resourcess. Each resource should include its URL, a short description and supported methods. You should mark also which is the name of the class implementing the resource (if you have implemented such resource) Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the <a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum requirements section</a> from the Project work assignment. 

</bloquote>

</details>

---


|  Resource name   |            Resource url            |                                          Resource description                                           | Supported Methods | Implemented |
|:----------------:|:----------------------------------:|:-------------------------------------------------------------------------------------------------------:|:-----------------:|:-----------:|
| PlayerCollection |           /api/players/            |             Collection of all existing Player objects combined with list of their matches.              |     GET, POST     |     Yes     |
| MatchCollection  |           /api/matches/            |                                Collection of all existing Match objects.                                |     GET, POST     |     Yes     |
|      Player      | /api/players/&lt;str:username&gt;/ | A specific Player model object containing its data, including relations to games and team in each game. | GET, DELETE, PUT  |     Yes     |
|      Match       |   /api/matches/&lt;int:id&gt;>/    |    A single Match model object containing its data, including relations to players and their teams.     | GET, DELETE, PUT  |     Yes     |
|      Season      |   /api/seasons/&lt;int:id&gt;>/    |    A single Season model object containing its data, including relations to matches.      			  | GET, DELETE, PUT  |     Yes     |
| SeasonCollection |          /api/seasons/             |    Collection of all seasons, with possibility of included matches.     								  |     GET, POST     |     Yes     |
|MatchPlayerRelationItem|/api/matches/<int:match_id>/add_player/|    						Add a player to a match     								          |     POST          |     Yes     |
|MatchPlayerRelationItem|/api/matches/<int:match_id>/<str:username>/|         			Edit a player's team affiliation in a matchplayerrelation				  |     PUT           |     Yes     |




### Resource usage

`/api/players/`
- GET
  - Get list of all existing players and their games. The games are combined with key `team` indicating which team they played in. Query parameter 
  `include_matches` with boolean value can be used to enable/disable querying the game data (default: True).
- POST *(Requires authentication)*
  - Create a new player. On success returns Location key in headers to indicate the location for the newly created player. 
  On username collision returns HTTP409 error.

`/api/matches/`
- GET
  - Get list of all existing matches and their players. The player data is combined with key `team` to indicate which team they played in.
- POST *(Requires authentication)*
  - Create a new match. On success returns Location key in headers to indicate the location for the newly created match.

`/api/players/str:username/`
- GET
  - Get a Player object with `username` and the matches they were in. Each match is combined with a key `team` to indicate the team they played in.
- PUT *(Requires authentication)*
  - Update a Player object with given username. All fields are required in the payload. The field values are assigned to the Player object after validation. 
- DELETE *(Requires authentication)*
  - Delete a Player object. On success returns HTTP204 response.

`/api/matches/int:match_id/`
- GET
  - Get a Match object with `id` and its players. Each player is combined with key `team` to indicate which team they played in.
- PUT *(Requires authentication)*
  - Update a Match object with given ID. All fields except ID are required in the payload. The field values are assigned to the Match object after validation.
- DELETE *(Requires authentication)*
  - Delete a Match object. On success returns HTTP204 response.

`/api/seasons/`
- GET
	- Get list of all existing seasons and the games affiliated with them.
- POST *(Requires authentication)*
	- Create a new season. On success returns Location key in headers to indicate the location for the newly created season.

`/api/seasons/int:season_id/`
- GET
	- Get a specific season based on season id.
- DELETE *(Requires authentication)*
	- Delete a specific season based on season id.
- PUT *(Requires authentication)*
	- Update a specific season based on season id. The updated season object needs to be supplied as a request body.

`/api/matches/int:match_id/add_player/`
- POST
	- Create a MatchPlayerRelation object, effectively making the player join a game. The player's name needs to be supplied in the message body in the username field.

`/api/matches/int:match_id/str:username/`
- PUT
	- Edit a created MatchPlayerRelation object, effectively changing the team assigned to a player. The new team for the player need to be supplied in the message body in the team field.

---

## Basic implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the RESTful API&nbsp;</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to setup and run your server </li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup the framework.</li>
			<li>How to populate and setup the database.</li>
			<li>How to setup (e.g. modifying any configuration files) and run your RESTful API.</li>
			<li>The URL to access your API (usually <em>nameofapplication/api/version/</em>)=&gt; the path to your application.</li>
		</ul>
	</li>
</ol>
<em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>

<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). 
&nbsp;<strong>In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources. Always provide a link to the original source. This includes links to the course material.</strong>
</bloquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

### RESTful API testing
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The code to test your RESTful API (Functional test)
		<ul>
			<li>The code of the test MUST be commented indicating what you are going to test in each test case.</li>
			<li>The test must include values that force error messages</li>
		</ul>
	</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to execute your tests.</li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>Instructions on how to run the different tests for your application.</li>
		</ul>
	</li>
</ol>
Do not forget to include in the <a href="doc/README.md">README.md</a> the instructions on how to run your tests. Discuss briefly which were the main errors that you detected thanks to the functional testing.

Remember that you MUST implement a functional testing suite. A detailed description of the input / output in the a REST client plugin.

In this section it is your responsibility that your API handles requests correctly. All of the supported methods for each resource should work. You also need to show that invalid requests are properly handled, and that the response codes are correct in each situation.
</bloquote>

</details>

---

The functional tests helped us find a validation issue in which the 'time' property of a match was called 'timestamp' for some reason. It also shed light on the fact that validation of the response type (response.json) was built-in to flask and our additional check was unreachable and useless. It also became evident that sqlite does not have built-in validation for most data inserted into the database, and the validation functions have to be programmatically implemented. 

---

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in these three principles: <strong>Addressability, Uniform interface, Statelessness</strong>. Provide examples (e.g. how does each HTTP method work in your API). Note that Connectedness will be addressed in more depth in Deadline 4.
</bloquote>

</details>

---

Our REST API implements addressability by having unique urls identified by resource primary key values. 
The API does not rely on states of objects, e.g. matches, to store data. This responsibility is left to clients and 
thus the API is stateless. The API has uniform interface, as it offers identical target urls for resources and only 
relies on the received HTTP method when deciding actions for requests. 

---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each.
</bloquote>

</details>

### URL Converters

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used URL converters</strong>
</summary>
<bloquote>
Write a short rationale of how URL converters are used, including your thoughts on the possible trade-offs. Go through all URL parameters in your API and describe whether they use a converter, what property is used for converting, or why it's not using a converter.
</bloquote>
</details>

---

The API uses URL converters for matches and players. The converters are used to fetch resource objects by their 
primary keys, and vice versa to convert objects to resource urls based on their primary key values.

- `/api/players/`
  - Uses URL converter on POST methods when a new player is created. After the Player object creation, its username is 
    used to generate a URL for Location header pointing to the object.
- `/api/matches/` 
  - Uses URL converter on POST methods when a new match is created. After the Match object creation, its ID is used to 
    generate a URL for location header pointing to the object.
- `/api/seasons/` 
  - Uses URL converter on POST methods when a new season is created. After the Season object creation, its ID is used to 
    generate a URL for location header pointing to the object.
- `/api/players/str:username/`
  - Uses converter on all HTTP methods to fetch a Player object from the database by the username. Modifications on the 
    object are then done based on the request HTTP method.
- `/api/matches/int:match_id/`
  - Uses converter on all HTTP methods to fetch a Match object from the database by the ID. Modifications on the object 
    are then done based on the request HTTP method.
- `/api/matches/int:season_id/`
  - Uses converter on all HTTP methods to fetch a Season object from the database by the ID. Modifications on the object 
    are then done based on the request HTTP method.
---

### Schema Validation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used JSON schema validation</strong>
</summary>
<bloquote>
Write a short description of your JSON schemas, including key decision making for choosing how to validate each field. 
</bloquote>
</details>

---

We have implemented json schemas for the match and player objects. 

Player objects include an username, which is 1 to 32 characters long string, also used as the primary key in the database entry for players. Num of matches and rating are both positive integers, as they are used in calculations.

Match objects include information for location, time, description, status, rating shift, and team scores. Location is a string that is 1 to 50 characters long. Match time is a datetime formatted string and description is an optional, max. 100 character string. The status of the game is an integer with a value of 0, 1, 2, basically an enum representing different game states (0=created, 1=ready to play, 2=played). Rating shift is a nullable integer, which can be set after the game is played, indicating the change in rating for the players involved. Team scores are positive integers, to indicate the amount points each team has accrued during the match.

Season objects include an ID, and a start and end date. The dates need to be valid DateTime strings and the ID an unique integer.

---

### Caching

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented server side caching</strong>
</summary>
<bloquote>
Explain your caching decisions here. Include an explanation for every GET method in your API, explaining what is cached (or why it is not cached), and how long is it cached (and why). If you are using manual cache clearing, also explain when it happens.
</bloquote>
</details>

---

:pencil2: *Write your text here*

---

### Authentication

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented authentication</strong>
</summary>
<bloquote>
Explain your authentication scheme here. Describe the authentication requirements for each resource in your API, and your reasoning for the decisions. In addition, provide a plan for how API keys will be distributed, even if the distribution is not currently implemented.
</bloquote>
</details>

---

The API uses UUID4 Bearer token authentication. For every resource, all requests except GET requests require 
authentication. The reasoning for this decision is that anyone can fetch the existing data, but only admins with 
API tokens can create or modify players and matches. The plan for now is to provide API tokens only 
for selected clients and admins.

A valid token must be provided in request headers with key Authorization, such as 
`Authorization: Bearer this-is-my-UUID4-token`. In development, one valid UUID4 token is created automatically and 
logged into the console on application startup. For production, the first token can be generated using module 
`generate_tokens.py`. For later tokens the keyring can be utilized directly.

The authentication system includes module `authentication.py` for the actual authentication and `secret_models.py` for 
an `ApiToken` model storing the actual tokens and satellite data. `ApiToken` objects are stored in a separate database, 
`secret.db`.

Module `authentication.py`, specifically class `Keyring`, is responsible for handling the API tokens. Function 
`verify_token` compares provided API tokens against the keyring tokens where authentication is required. The keyring 
has an internal dictionary of the existing API tokens for faster lookups and to avoid database queries for every API 
request. On application startup a `Keyring` object is initialized and existing API tokens are read from the 
aforementioned database into the keyring. The keyring is capable of creating new tokens, updating existing ones and 
deleting saved tokens through methods `create_token`, `update_token` and `delete_token`. When handling the API tokens 
through these methods, they are also modified in the database and in the internal dictionary.

---

## Resources allocation
|                                     **Task**                                     |   **Student**    | **Estimated time** |
|:--------------------------------------------------------------------------------:|:----------------:|:------------------:|
|  Planning, Match resource implementation, writing tests, pylint implementation   | Juho Bruun |        13h         | 
|              Planning, Schema validation, API tests, URL converters              | Rainer Laaksonen |         8h         | 
| Planning, Player resource implementation, authentication implementation and tests |  Niko Mätäsaho   |        17h         | 
|                                                                                  ||                    | 


