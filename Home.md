# Aid Platform

### What is it?

A prototype of a one-to-many match making platform, based on geolocation and offering to members an ability to either publish a "request" or respond / volunteer for a "request" published by another member. 

![](https://s3.amazonaws.com/quod.erat.demonstrandum/portfolio/img/aid-platform/Screen+Shot+2019-02-08+at+12.10.53.png)

[Live demo](https://infinite-sierra-74007.herokuapp.com/)

### What does it do? 

The prototype gives a user the ability to register with an id and password, and then publish a "request", or respond to one published by another member. Published "requests" are geolocated as part of request creation, and are displayed on a map. Published request has a way to invite the poster to an IM session, if (s)he is online, drop a private message, officially "respond" to a request, i.e. commit to fulfill it, or view more details. The request can then be marked as "done", either by the poster or by the responder.

### Screenshots
![](https://s3.amazonaws.com/quod.erat.demonstrandum/portfolio/img/aid-platform/Screen+Shot+2018-12-27+at+13.50.19.png)

![](https://s3.amazonaws.com/quod.erat.demonstrandum/portfolio/img/aid-platform/Screen+Shot+2018-12-27+at+14.01.41.png)

![](https://s3.amazonaws.com/quod.erat.demonstrandum/portfolio/img/aid-platform/Screen+Shot+2018-12-27+at+14.02.37.png)

Request             |  Response
:-------------------------:|:-------------------------:
![](https://s3.amazonaws.com/quod.erat.demonstrandum/portfolio/img/aid-platform/screencapture-infinite-sierra-74007-herokuapp-request-27-2018-12-27-14_07_12.png)  |  ![](https://s3.amazonaws.com/quod.erat.demonstrandum/portfolio/img/aid-platform/screencapture-infinite-sierra-74007-herokuapp-response-46-2018-12-27-13_52_40.png)


### Stack and architecture
The app is centered around the purpose of fulfilling a task, providing an object or doing something to the benefit of the request author, where a location is an important/decisive factor. That means that communication between members and geolocation functionalities are central to the design.

There is a [REST API (Rails and Postgre)](https://github.com/niennte/aid-platform-rails), with stateless authorization for scalability and portability of front end (adding mobile apps is the obvious next step). Geospacial queries rely on Redis store, which is asynchronously updated by the API with a snapshot of its current state. That allows to separate concerns and get both data stores to do what they are good at. Redis also keeps track of counters, and issues changes notifications to its data, that both API and front end can subscribe to. The front end is an [isomorphic app (Node, React, Redux)](https://github.com/niennte/aid-platform) listening to change notifications, tracking members online, rendering locations on a map, and enabling instant messaging between members via WebSocket (Socket.io). 

Concept             |  Implementation |  Data flow | Notifications
:-------------------------:|:-------------------------:|:-------------------------:|:-------------------------:
![](https://s3.amazonaws.com/quod.erat.demonstrandum/portfolio/img/overview-1.png)  |  ![](https://s3.amazonaws.com/quod.erat.demonstrandum/portfolio/img/overview-2.png) |  ![](https://s3.amazonaws.com/quod.erat.demonstrandum/portfolio/img/overview-3.png) |  ![](https://s3.amazonaws.com/quod.erat.demonstrandum/portfolio/img/overview-4.png)



### Is it perfect?
No.

### Is it any good?
Yes. 

### What is it good for?

##### it is effective
The app effectively solves the problem of 
- communication:
has ability for the members to send messages with push updates, displays presence indicators, and enables IM for members who are online, 
- responding to data change:
handles real time data changes (it relies on push notifications to trigger requests for updates, all the way through to the API and back). 
- geospacial queries:
Fast and scalable geospacial capabilities (distance calculation, location based queries).

##### it is useful

Here's what I see as possible value-offering scenarios for this prototype, with only minor modifications / enhancements:

1) car-pooling / ride sharing portal, with "requests" being meeting points, drop off points, or desired locations of the rides, and "responders" being ride seekers - and vice versa (two different map dashboards would do it). The party offering car-pool ride would be asked to enable a GPS tracking device for the duration of the ride, for everybody's protection, which could be rendered on the dashboard and available to all participating parties, similar to Uber. Both driver and passengers are government-verified, so everybody is safe while nobody's privacy is exposed (only meet up locations are visible on map). A necessary extra feature would be a matchable time table, for the rides. There are further enhancements feasible with the stack used in the prototype: real time vehicle tracking, suggested itineraries / driving directions (eg, using Google), calculating distances (implemented, but as a crow flies -- not as a car drives), a list of locations suitable for pick up / for off (plazas, parking lots, etc.), could be user contributed. Traffic updates could be pulled in via some third-party API. Existing functionality (messaging, IM, real time map rendering) would offer a definite value. 
- Community value: cleaner air, less congested roads, people getting where the need to go

2) a portal to fulfill city / community needs that the city service is behind with (plant a tree, weed a public garden, clean up a littered area, help clean snow on public walkways after a heavy snowfall, etc.). The person identifying the need can publish the location and a description, volunteers can respond and coordinate the meet up, or contribute individually. There should be reputation votes, as well as some appreciation "badges" for the volunteers completing a public good task. There could also be "friends" and "follow" functionalities, as well as capacity to set geographical range of interest, for the projects. Also, a nice touch would be setting "availability", and notified of whatever is matching. Geolocating tasks (and adding a time based matching) would offer value beyond social media groups. 
- Community value: self explanatory

3) a number of niche projects:
	 - "garden libraries" (community-maintained booths where you can contribute or borrow a book, could request for certain book, or log the one you donated, along with a review - the garden library booths do have a location). Same as above: "friends", groups, readers' clubs, follow functionality, chat and messaging (implemented), as well as geolocation would offer value beyond social media groups. 
	 - matching organic farmers with people interested in certain types of organic foods, based on locations of farmer's markets. "Requests" are aggregated around a farmer's market locations based on proximity, and displayed to farmers in a weighted manner (e.g., if I am a farmer and have carrots for sale, I can see markers with number of likely number of carrot buyers in the proximity of each farmer's market so I could chose where to go).  
	 - matching information seekers/learners with persons willing to organize and conduct a public workshop or event on a sought-after subject (technical knowledge, legal knowledge, photography, organizing independent travel, singing in a quire etc.) It is different from a meetup in that people would be able to express their interest in a subject, and get matched based on geographical proximity, with "volunteers" being generous persons with some valuable to share. The locations would be a public venue, matched programmatically to a number of persons with the same interest in the same area against a list of suitable public venues. The result would be displayed on a map, with the number of "requestors" in the area. 

### Why would I want to build ~~anything as crazy as that~~ an abstract prototype?

In a nutshell, I didn't, really. But it ended up being pretty cool, in my humble opinion.

It came into my life as an academic curriculum project, with specifications apparently designed by some very nice person ~~who has never been to planet Earth...~~ eh, who was being nice in an abstract way. The main technical concept was that 'technology can be used in many ways, but it's best used to help people' - which is great as far as it goes.

My motivation for taking the project was that, based on my years of experience as a lady programmer, I came to the conclusion I needed a piece of paper with words "degree in development" on it, in English. I've got a lot of documents, some of them in English but no word 'degree', others not in English but one would think reasonably amount to a degree in development, and still more documents in a variety of languages that got lost and cannot be restored short of dedicating the rest of my life to the mission. 

Now I've got a nice, tidy document that has it all (and is not lost yet). I've also built something nice. 

This said, I'd definitely try some or all of the models [listed above](https://github.com/niennte/aid-platform/wiki#it-is-useful) - and I'd love for any one else to do that, if they have the time and take the trouble (feel free to use any part, just be nice if possible). After all, it is true that technology is at its best when used to help people.