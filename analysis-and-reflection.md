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

* 
:pencil2: 
Learning about HATEOAS, and by implementing it, client can navigate the API in a more intuitive and flexible manner, without the need for prior knowledge of the API's structure. Beside, designing API include hyperlinks to related resources made me know more about how to improve the discoverability and navigation of the API. 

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

Although that sort of goes against the course philosophy but personally i don't think that hyper media controls are always a good strategy to follow while developing your client, i think they are extremely helpful in automated clients but in other cases using hard coded URIs can be more convenient and even faster. 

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

:pencil2: I think this course teach me a lot of things. And I believe the knowledge from this course can help me in the industry. About the exercises, I believed this is the great part of the course. You can do the homework yourself and get results immediately without needing help from the teacher.


:pencil2: My writing documentation skill has upgraded to a new level after finishing the course, which is a big benefit.

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
||Anh Nguyen| 1 hour| 
||Tarek Ali| 1 hour| 
||Tram Nguyen| 1 hour| 
|||| 
|||| 
|||| 
