# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section we would like that you reflect about the work you have done during the course.
<h3>SECTION GOALS:</h3>
<ul>
	<li>Reflect about own learning</li>
	<li>Feedback on course instruction</li>
</ul>

</bloquote>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing the Analysis and Reflection section. More information in Lovelace return box for Final deadline.
</bloquote>

</details>

---

# Analysis and reflection

## Future Work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed

</bloquote>
</details>

---



:pencil2: *Write here your text*

<details>
<summary>Rainer Laaksonen</summary>
<blockquote>
We were planning on the deployment of the API and also implement a telegram bot as a client for it. These fell short with our time management and would be necessary additions to make the API useful.
As the API contains a generic implementation for any kind of sport/game which includes matchmaking, we could attach a lot of statistic pages to it. The statistics could include comparing players ranks/elo with each other and all kinds of statistics what are collectable from different games/sports, for example leaderboard, win/loss ratio, longest win streak, etc.
The API could also include different games for users to select. It could serve as a gathered API service for different games match making and leaderboard.
</blockquote>
</details>

<details>
<summary>Aleksi Lahti</summary> 
<blockquote>
As it many times happens with group projects we fell short of the finish line with the last deliverables. Although were able to deploy a version of the REST API to Azure cloud, it had some major flaws as the
database would not persist when the container was restarted, auth doesn’t work and no client was created at all.
I firmly believe that with a few more days of work we would have a fully functioning API deployment with persistent data and working authentication. The way we persist the data is an interesting problem from a cost perspective as having a dedicated storage service would be needed for scaling the API but the cost of running that in the cloud would be too large for a free to use API. The client would take a day or two more but the usage potential of this kind of API should be seen through at least on the API side.
Also the API has some great expansion potential in terms of statistics and gamification features like rewards, level progression, etc. Perhaps a virtual currency for joining games would solve the database cost issue in the long term.
</blockquote>
</details>

<details>
<summary>Niko Mätäsaho</summary>
<blockquote>
For the REST API, I would implement more control for the resources with query parameters, since currently it is only 
possible to query all resources within a collection. The query parameters could e.g. give a possibility to query 
resource collections (matches, players, seasons) within certain timespan or with some field values (e.g. match status). 
This improvement could marginally slow down API queries but would give useful tools for filtering the query results 
before sending them to clients. Thinking of client applications, I would probably want to build a browser client 
straight on the side of the API. This way the API and "official" client could be on the same host machine and domain, 
while supporting password based authentication for the browser client and API token authentication for direct API 
access.
</blockquote>
</details>
---

## Lessons learnt
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Discuss in this section the things that you would have done differently if you started the project after this course ends.

</bloquote>

</details>

---


:pencil2: *Write here your text*

<details>
<summary>Rainer Laaksonen</summary>
<bloquote>
At first we designed the API to be too small, with only match, player and the relation resources. We realized later that the API should support more resources for it to be more versatile. To avoid this mistake we should have thought the plan through more thoroughly. This would have saved us from unnecessary steps from later on - but it also gave us a good learning point. I'm sure whenever an API is designed, not all of the features are thought through when it is started to implement and things come as it progresses.
</bloquote>
</details>

<details>
<summary>Aleksi Lahti</summary> 
<blockquote>
Being quite familiar with python Django REST framework I was pretty confident on the course at the start of the course. The first few returns went great and I was able to keep on top of the deadlines. But towards the end the time management started slipping. It felt like I had too much time and in the end I/we were not able to deliver a full project. If I would start the project again now, I would probably try to get the MVP project finished as soon as possible with the client and deployment. Then these could have been worked on consistently during the course and even with the timing issues a full project could have been delivered by the deadline.
</blockquote>
</details>

<details>
<summary>Niko Mätäsaho</summary>
<blockquote>
Resource planning could have been more complete at the beginning of the project, since in the end we needed a few new 
resources slapped on top of the project. Luckily, even the later resources actually fit our needs and were easy to plan 
and implement. A client implementation would be something I would focus much earlier, like right after implementing the 
basis of the API. Now we pretty much didn't have any time to implement the client. For a browser based client, instead 
of Flask I would consider choosing Django, which comes with a pretty much built-in web client (actually an admin panel, 
but is capable of handling the resources from web browser and has password authentication system)
</blockquote>
</details>
---



## Comments about the project
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.

</bloquote>

</details>

---

:pencil2: *Write here your text*

<details>
<summary>Rainer Laaksonen</summary>
<blockquote>
My part in the project consisted mostly implementing the tests, while also contributing to the design and description of the project. Hardest part was to get the tests running, it required few hours of configuring and setting up the test scripts. After that it was pretty straight forward figuring out the test cases and implementing the tests.
</blockquote>
</details>

<details>
<summary>Aleksi Lahti</summary> 
<blockquote>
As earlier stated I was previously familiar with Django REST framework from which the knowledge transferred over quite well to flask.  The biggest issue for me was the deployment side. Gunicorn + flask is a very different toolset from Gradle & NGINX which I’m used to. 
</blockquote>
</details>

<details>
<summary>Niko Mätäsaho</summary>
<blockquote>
The most difficult part for me was implementing proper schema validation and error handling. 
As it turns out, proper date validation would require third party libraries with validation methods recommended in 
the course (which we chose into our project). The error handling with the REST library is a little bit hacky, since the 
library is pretty much dead nowadays and doesn't offer very good tools for custom error handling. However, it was 
possible to implement somewhat good functionality for both error handling and schema validation. Being experienced with 
Flask, the easiest parts for me were to plan the project structure and factory method based approach. Implementing the 
authentication system with layered API token access was a challenging, but rather easy and pleasant task for me.
</blockquote>
</details>
---

## Comments about the course
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?


</bloquote>

</details>

---

:pencil2: *Write here your text*

<details>
<summary>Rainer Laaksonen</summary>
<blockquote>
Working on this course materials and project provided me with a solid practical knowledge in building and designing APIs using Flask and integrating them with a relational SQLite database. This gave me good base to then design our projects RESTful endpoints for creating players, managing matches, and processing game logic. Materials on the deployment of the API were good and it was nice to see some materials on testing, very few courses do have that..
The materials and instructions the course provided were very good and gave a good opportunity for learning.
</blockquote>
</details>

<details>
<summary>Aleksi Lahti</summary>
<blockquote>
I think like this is a great project course, but I feel like I would have benefitted from a shorter duration. I think that would have enable me to work on the course more frequently and led to a better outcome.  The exercises are great apart from the one where we needed to get access to university infrastructure. I think the access should be somehow provided in the assignment or through an automated system instead of requesting it from course staff(Or give an option to complete it with our own Amazon/Azure/google account). I did run into a few broken exercise checkers but those seem to have been fixed.
</blockquote>
</details>

<details>
<summary>Niko Mätäsaho</summary>
<blockquote>
The course is interesting and very teaching even for people already with experience with Flask and REST APIs. 
In my opinion, the course schedule felt a little too loose. There were a few week total silence breaks between 
deadlines, and then you had to quickly finish the next implementation deadlines. Otherwise, the course was good.
</blockquote>
</details>
---

## Resources allocation
|            **Task**             |   **Student**    | **Estimated time** |
|:-------------------------------:|:----------------:|:------------------:|
| Writing analysis and reflection | Rainer Laaksonen |         1h         | 
| Writing analysis and reflection |   Aleksi Lahti   |        1.5h        | 
| Writing analysis and reflection  |  Niko Mätäsaho   |         2h         | 
|                                 |                  |                    | 
|                                 |                  |                    | 
