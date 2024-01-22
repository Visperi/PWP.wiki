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
1. API overview 	1,0 	
	
    Description quality 	0,5 	The description is cohesive, and establishes motivation for making the API.
	Desribed as API 	0,5 	The description clearly describes an API, as part of a larger system.
2. Main concepts 	1,5 	
	
    Concepts are clear 	1,0 	The key concepts can be easily picked up from the description, and relations between them are also apparent. The concepts are described as addressable objects exposed through the API
	
    Diagram 	0,5 	The diagram exists and makes relations between the main concepts clear.
3. API uses 	1,5 	
	
    Descriptions are clear 	1,0 	The client/service descriptions in this section are clearly written. They are described as API clients, with focus on what parts of the API they use and how. The purpose of each component is also clear.
	
    Client and service 	0,5 	At least one example of both human usable client, and a machine-to-machine service are provided.
4. Related work 	1,0 	
	
    Description quality 	0,75 	The description classifies the API properly and explains it in terms of what it offers to clients.
	
    Client example 	0,25 	An example of a client that uses the API is also provided. The client is described in terms of how it interacts with the API, and what it offers to potential users. 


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

This ranking API implements an ELO-based ranking system for competing solo or in teams. It does ELO based matchmaking and calculates ELO change after a game according to the results. The main functionalities are player registration, matchmaking, result registration, player editing/deletion, and ranking scoreboard fetching. The API will also provide additional statistics about games, ELO changes/history and a scoreboard. 

The API can be integrated into a larger web-based competitive game service for games like chess or counter-strike. The API could also be integrated straight into the game environment and be used as part of a more detailed statistics website to show players data about their performance during matches. The web page could also have an account management system and fetch stats from the ranking API to link them to a persons account.

---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

</bloquote>

</details>

---

The API contains the following data and provides the following functionalities for its users: A player's data contains their nickname, played games, won/lost games and current ELO rating. A game contains links to players from both sides, current game status (upcoming/ongoing/played) the game result and the ELO change for each player from the game. Users can register new players, users can create new games, users can join existing games, users can post the results of a played game, users can query for the current ranking scoreboard, users can query their played matches, users can create matchmade teams for an existing game, users can query additional statistics about their played games (winrate/num of played games etc.).

Here is a diagram which shows the relations among concepts of the API.

![relation diagram](./uploads/relation_diagram.png)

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

A (human) client has the ability to register a new player, create games, post game results and query game results and statistics via a web application with this API implemented.  

Another system can query the API for statistics and present them in some meaningful way or maybe provide a Graphical User Interface for doing API functionalities. A third-party bot could also be set up to manage games.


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

An example of a similiar style API or service would be FACEIT.com, which is a third-party platform for matchmaking in different competitive games. It provides additional features like better servers, advanced anti-cheat system etc. to one-up the games' own matchmaking systems. FACEIT's API aligns best with the REST API type. The best example of a FACEIT API client is their website, but there are also some JavaScript and Python wrappers for it available on GitHub.

FACEIT API allows you to fetch player ranking score, recent activity and game statistics. It also allows retrieving recent matches and teammates information from recent matches. It can also be integrated into most video games via some functionalities that are hidden behind their developer program.

---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Writing and researching API Description|Juho Bruun|3h| 
|Writing and researching API Description|Niko Mätäsaho|3h| 
|Writing and researching API Description|Rainer Laaksonen|3h| 

 