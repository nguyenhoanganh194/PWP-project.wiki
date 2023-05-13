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



:pencil2: 

# RESTful API improvements

* Adding more resources to the API 
* Adding more attributes to different data base models will enrich the API and extend the range of capabilities possible by the client 

For example: Each track can have a rating, comments from other users, and link to download. Playlists can also have ratings and comments. 

* adding more advanced security
for now, we only implemented authorization for user resource. we should implement it for other resources such as playlists, tracks, playlist tracks,...

# Client Application improvements: 

* I can work on enhancing the user experience because as i started working i didn't fully have a clear idea on how i will make use of the resources i have but now i understand better so i can make the user experience more smooth.
* The auxiliary service generates recommendations based only on artist names and from a pre populated data sheet, which is not very effecient. using a machine learning approach and larger data set can yield better results
* Caching can significantly improve the API's performance by reducing the number of requests made by clients. Responses can be cached at various levels, such as the client, and maybe intermediary proxies.
* Advanced sorting and filtering (Sorting and filtering can be implemented using query parameters such as sort and filter). This would allow clients to query the API for specific subsets of data based on various criteria. For example, clients could filter tracks by genre, artist, or release date. Clients could also sort tracks by popularity, length, or release date. These features would allow clients to build more sophisticated applications that can provide more targeted recommendations to users.
* Include feedback mechanisms that allow users to report issues and suggest improvements.

Provide offline capabilities: allow users to access their favorite music and playlists even when they are not connected to the internet by using local storage to store data on the user's device and synchronize it when they reconnect to the internet.

Integare social Integration features: allow users to share their favorite songs and playlists with their friends and followers on social media platforms like Twitter, Facebook, and Instagram.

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


:pencil2: 


# lessons learned 

other than the expected course outcome such as REST API principles, using the HTTP verbs correctly, how to make meaningful URLs, and consistent data formats. some things needed some extra effort to fully understand and utilize during the project such as:

* How authentication works and how to add proper security layers to your resources.
* How to make full use of hypermedia and understand the state diagrams and using state transitions carefully
* How to use HTTP requests to combine different components together

# Things i would change 

there are multiple things I think I would have changed if I started the project again such as 

* Fully implementing HATEOAS, so the client can navigate the API in a more intuitive and flexible manner, without the need for prior knowledge of the API's structure to improve the discoverability and navigation of the API. 
* Changing the structure of the client to send requests using javascript AJAX and not fully relying on the python backend
* Adapting a different workflow than the linear progress structure for the client 
* Adding More resources, and even adding more attributes to the resources implemented because after finishing the course you already realize that once you figure out how one resource works, it is considerably easy to start adding more. 
* Allocating more time to integrating some more Distributed systems concepts to the project such as using some event streaming platform as Kafka to store and retrieve all the user session information instead of using flask sessions, and implementing some containerization to the client using docker instead of using requirements files for python and virtual environments.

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

:pencil2: 

# The main difficulties

* Making full use of the hypermedia controls using the client and consuming no hardcoded URIs was a bit confusing in the beginning 
* Building the relationships between different DB models as a bit confusing 
* Designing the resources needed correctly and the proper responses for different HTTP requests 
* Although that sort of goes against the course philosophy but personally i don't think that hyper media controls are always a good strategy to follow while developing your client, i think they are extremely helpful in automated clients but in other cases using hard coded URIs can be more convenient and even faster. 
* writing test scripts that has high coverage was a but challenging
* the Strict linting requirements were challenging because some of the examples used in the exercises when directly replicated in the project resulted in some linting warning ( a quick example would be using the letter "s" as a session variable where pylinter would usually throw an error for that naming convention)

# The points facilitated by the course content 
one major advantage of the course was the exercises, a lot of the content implemented in the exercises was directly applicable to the course in a very easy fashion such as:
* Writing the documentation for the API using OpenAPI documentation 
* Implementing hypermedia using Mason was very straight forward and the base class provided was very helpful (didn't need to even modify any part of it for the service) 
* The data base and the API implementation were very straight forward the same as the exercises
* one extra advantage that we got lucky with was that the course already had the mumeta example which was a bit similar to our project and we could draw some inspiration from that. 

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

Positive points :
* the exercises were perfectly designed, and the automacy of the grading was really helpful, the comments provided by the checker were really helpful to debug the error  
* the continous feed back through meetings was really helpful for directing the project correctly
* the assessment criteria it self is good, it distributes the points fairly and overs all the possible aspects
* the chance to fix and modify your work before the final deadline is a great option. 

Draw backs points :
* one drawback about the exercises is that they mostly have to build up on previous ones so for example if you are completely stuck at some question, it is not feasible to continue other exercises because you need to build on the same code (this seems justified and i understand it is important to build and continue your work but sometimes it is more discouraging than helpful)
* most of the course was self study or help sessions, some pre-recorded exercise sessions that go through questions explaining them would be nice. 
* the assessment was a bit strict in some areas considering how time consuming the course is which makes it slightly harder to get a good grade compared to other course
* in my opinion the course can be split into two seperate courses (regular and advanced) one for each period because personally i didn't feel comfortable with the two period timeline. 



---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
||Anh Nguyen| 1 hour| 
||Tarek Ali| 3 hours| 
||Tram Nguyen| 1 hour| 
|||| 
|||| 
|||| 
