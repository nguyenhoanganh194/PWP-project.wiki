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

The music playlist management API is a part of an audio hosting cloud platform that allows you to share (discover, upload, and store) audio content, which offers services to emerging musicians, or simply music enthusiasts who want to share their song production with people in the same music-loving community. This API exposes a set of endpoints is mainly focusing on managing song playlists for user. Thus, user is allowed to perform actions as create playlists, add song tracks to playlists, deleting track or playlists, retrieving playlist information.

Data models:
- Playlists (playlist_id, playlist attributes such as title, creator, description, song list, playlist order, ...)
- Song (song_id, song attributes such as title, artist, album, genre, duration, music file, metadata...)

Technology stack: 
- Flask framework for building the API in Python
- SQLite or PostgrSQL for sotring the data

The service's architecture has followed the ROA design principles. The premise of calling the APIs in this project is that the user has come through the authentication and authorization mechanism. This helps to differentiate the level between user (who can perform specific actions) and admin (who have the ability to perform all actions). Determining who is allowed to access the API and what they are allowed to do in order to prevent the vandalizing from outsiders. The API also has a rate limit to protect itself from flooding messages. 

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
The main concept behind the playlist managment API is to provide a simple programmatic interface allowed developer to interact with a database of songs and playlists. The API is designed to offer a flexible and conveinient way for user to manage playlists and songs ((creating, retrieving, updating, and deleting playlists and associated songs), without worrying about the underlying infracstructure or data storage. With the set of endpoints, users can query HTTP requests and receive responses in a JSON format in return. 

The API communicates with a backend database to store and retrieve playlists and songs data. The database schema facilitates efficient organizing and storing, as well as fast querying data.

Data validation is performed to ensure that the data being stored in database is valid and consistent. For example, a validation for song existence within database before being added to a playlist. A playlist name has a validation to check if empty and have a valid length.


GET:
- get a playlist: return a list of files in a saved playlist
- get playlists: returns all playlists a user is allowed to play

POST:
- create playlist: create a playlist in a user’s library

PATCH
- update playlist: Update a saved playlist (Only the owner of a playlist is allowed to perform this request)

DELETE:
- delete playlist: Delete a saved playlist in a user’s library

![image](https://user-images.githubusercontent.com/118316301/218332526-90dea506-140d-49ba-a69c-5c7abb5e56cb.png)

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

User or service requires playlist functionality in their music-related activities can benefit from music playlist management API:

- Music app developers:
Developer can integrate this API set into music apps that offer playlist functionality, such as creating, editting, and managing playlists, including adding, removing, and reordering song.

- Music streaming platforms:
Streaming music platform can use API to let users performing playlist functionalities. Further, the platform can develop a recommendation engine based on the users's listening habits and preferences.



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



Related work:
Idea from Spotify API. It is an open API for users to get song information from Spotify. Based on the REST principles for designing web services, the Spotify Web API endpoints return JSON metadata about music artists, albums, and tracks, directly from the Spotify Data Catalogue. Data resources are accessed via standard HTTPS requests in UTF-8 format to an API endpoint. Additionally, it enables developers to control the playback of Spotify content on the user's device and access Spotify Connect. The base URI for all Web API requests is[ https://api.spotify.com/v1](https://api.spotify.com/v1). The Spotify Web API provides the necessary endpoints for any developer to create user applications that provide different services to users who might be registered at Spotify or not.


An example of a client service that uses the api is:[ https://record-player.glitch.me/auth](https://record-player.glitch.me/auth)
The Record Player web app combines the Google Cloud Vision API and the Spotify API where users upload a picture of a record cover, the image will be sent to the Google Vision API, which will guess what it is. The app will then search Spotify using Google’s guess, and give you the first result to play.

The record player client uses the search using a keyword string match endpoint provided by the API. An example request sample would look like:

```http
GET /v1/search?type=album&include_external=audio HTTP/1.1
Content-Type: application/json
Authorization: 
Host: api.spotify.com
```

The API return a JSON response with albums, artists, playlists, tracks, shows, episodes or audiobooks with matching keyword strings.


---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Propose API idea, discuss with team members and update the wiki page| Tram Nguyen| 4 hours| 
|Propose API idea, discuss with team members and update the wiki page| Anh Nguyen Nguyen| 4 hours| 
|Brain storming, and wiki page updates| Tarek Ali| 3 hours| 
|||| 
|||| 