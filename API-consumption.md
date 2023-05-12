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
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 30 points)</strong>
</summary>

<bloquote>
You can get a maximum of 30 points after completing this section. You can check more detailed assessment criteria in the Lovelace return box for Deadline 5. 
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
Our client application draws inspiration from the widely popular Spotify Wrapped client, offering a simple and intuitive user interface that allows users to access their playlists and associated tracks. The application also provides a range of exciting features, such as the ability to compare listening activity with another user and measure similarity score, as well as to add favorite tracks from other users to playlists or receive recommended songs based on your saved music and playlists.
The API serves a few primary functions: 
* providing user playlists.
* providing users tracks.
* adding new tracks to user playlist.
* providing user data to Auxiliary service.

|         | **display user playlists**|**display user tracks**|**adding new tracks to user playlist**|**providing user data to Auxiliary service**|
|:------: |:------:|:-----:|:-------:|:------:|
|User collection|X|||X|
|User item|X|||X|
|Playlist collection|X|||| 
|Playlist item|X||||  
|Track collection|||X|| 
|Track item|||X|| 
|Playlist track collection||X|X|| 
|Playlist track item||X|X||  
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


:pencil2: *Draw your diagram here including a discussion of use cases*

![use case](https://user-images.githubusercontent.com/38886989/236842137-1414067e-6d45-4693-8d5c-9b757b594f26.JPG)




the user have multiple use cases following a linear progress:  
* Checking the playlists data : PlaylistCollection, PlaylistItem
* Checking the tracks data : PlaylistTrackCollection, PlaylistTrackItem
* Adding new tracks to playlist : TrackCollection, TrackItem, PlaylistTrackCollection, PlaylistTrackItem
* Display recommended music: UserCollection, UserItem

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

:pencil2: *Add your diagrams here*
![untitled_page](https://user-images.githubusercontent.com/38886989/236866178-361ad173-da10-4a9f-8c6b-1a6018ccce1c.png)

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

:pencil2: *Add your diagrams here*

![image](https://user-images.githubusercontent.com/38886989/236868334-4f99a16a-135f-474e-9dba-a35088502352.png)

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
![Slide1](https://user-images.githubusercontent.com/38886989/236877319-202a08e2-57f8-461e-bc26-aa27fbdcbbf3.JPG)

![Slide2](https://user-images.githubusercontent.com/38886989/236877337-a5ac9ca9-4888-4406-b617-af6712a530af.JPG)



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

Our service functions as a straightforward recommendation engine, leveraging the main API to extract track data from a specific user and generate personalized recommendations based on the artists they frequently listen to through searching a csv file prepopulated with the most streamed artists and their music extracted from Spotify. While our recommendation engine is not overly complex, it demonstrates the main idea well and is suitable for the course scope, it strikes a balance between functionality and ease of use. Many recommendation engines rely heavily on machine learning and complex algorithms and they are always updated with new techniques everyday unlike the playlist manager API which doesn't require constant upgrades all the time so we have opted to separate the recommendation engine from the playlist manager, as these two serve distinct purposes and require different approaches to implementation. we wanted to keep the playlist manager lightweight and focused.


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

![image](https://user-images.githubusercontent.com/38886989/236888479-b0328cc9-fa95-431b-963c-6bcaac845749.png)

a simple scenario of our architecture would be as follows:
* the client sends the user name to the service
* the service sends multiple requests following the hyper media controls to the Main API to extract user track data
* the service performs the needed calculations to generate the recommendations
* the service sends the recommendations data to the client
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
||Tarek Ali| 4 days| 
||Anh Nguyen Hoang|2 days| 
||Anh Nguyen Hoang|none| 
|||| 
|||| 
|||| 