Technology can be used in many ways, but it's best used to help people. 
- _Cound't agree more!_


This can be at the global level, or it can be used to make a difference right outside your door! For example, you may have seen people sleeping in the streets, a single mother struggling to carry a new piece of furniture up the stairs, or someone whose car broke down, so now they can't get to work for a month.

There are so many opportunities to help people; why not build a platform to facilitate exchanged acts of kindness?

- _Cordially agreed._

In this project, you'll build an aid platform in this project that connects people in need to willing volunteers in your (or any) community.

- _The main issue I can't help seeing in this project is that people seeking acts of kindness would seriously compromise their privacy by exposing their locations and personal situation to indefinite number of unknown people, not all necessarily acting on kindness (let's not darken our hearts with specific scenarios). At this day and age, an online application needs to have a way to protect the users from wrong-doing._

The project will give you an opportunity to work technically with roles and social connections, as well as with privacy requirements. 

- _That's exactly the point: privacy requirements seem nowhere to be found, and there is no way to add them._

You will also be sure that your website looks great on mobile devices and tablets.

The behavioral specifications for this project are hefty! Take your time to read through the requirements multiple times and to reflect longer on anything that doesn't make sense at first glance.

- _With all respect, they don't make sense at the second glance either, or the third, no matter how many times you read them (and the longer you reflect, the less sense they make). Not unless the model is modified. Sorry if I sound unkind, but it has long been known what road good intentions pave, unless they have substance. Here's some [examples I can think of](https://github.com/niennte/aid-platform/wiki#it-is-useful)_

### Functionality
###### Accounts
A user must be able to sign up. They can create an account with their first name, last name, email address, and an upload button to submit a copy of a government-approved ID (approved formats: .jpg, .png, .pdf).

- _Unfortunately, the fact that some one has an ID doesn't guarantee that they would do what they say. Most if not all wrong-doing is perpetrated by people who do have government-issued IDs. What prevents a lot of wrong-doing is accountability (knowing who people are). It seems mathematically impossible to address that, without modifying the suggested model. Again, here are some [viable ways to give back to the community](https://github.com/niennte/aid-platform/wiki#it-is-useful)_

You do not need to worry about validating that an ID is government-issued or not. You only need to make sure that there is an upload functionality when creating an account and that it accepts the correct file formats.

- _Even if the IDs ARE validated, it doesn't seem to solve anything, as pointed out above._

###### Volunteering to help
Once signed in, all users see a map (via the Google Maps API with the map geolocalized reasonably to the user's current location) with markers on it indicating people in need of community help.

- _That's the problem. No single mom (or single female) I have ever met would want to publicize her location along with the fact that she is single, to indefinite number of unknown people. In the suggested model, you can only identify accounts of people who respond, but you are still exposed to those who don't._

The markers should be colored differently for two different kinds of needs: one-time tasks (i.e., to help carry a piece of heavy furniture) or for a material need (i.e., a homeless woman on your street who needs a blanket for winter).

- _How would the homeless woman get online, and why would she want to? In Toronto where this project caught me, a homeless woman needing a blanket for winter could get one free at a community help center, or buy (an industrially cleaned) one for a buck or two in the nearest charity store, while a data plan on a smartphone would require satisfying a credit check, verifying home address with a utility bill, and committing to a two-year plan not priced for people who would be interested in getting a blanket from a stranger. That's unless she has cable internet in her location (same procedure). To get free WiFi she would have to make a purchase somewhere (eg, in a cafe)._

The map should be movable and should refresh its results, geolocalized to the new location, if dragged to show a new area.

- _What value does it offer to the user? Satisfy their curiosity as to what people might need in different areas? Conduct a sociological study? It is a technically expensive feature, it needs to have a purpose._

- _It may make better sense to let the user define their radius of interest (proximity), or give them a list of what is being asked for, so they can assess whether or not they can help. Well, if they are indeed looking for a feasible act of kindness, that seems more helpful._

- _Same goes for markers colored by type of task. People acting on kindness usually don't decide beforehand on the type of kindness they are interested in manifesting._

Think about how on Airbnb, Yelp, or Google Maps will show you different results if you move the search area around. If you need examples, feel free to visit these sites.

- _The purpose of AirBnb is finding accommodation, or providing one, therefore location is important (and even so, AirBnb does obfuscate the actual location). The purpose of Yelp is to advertise a business (public) location. Google Maps are, well, maps. What purpose is being fulfilled here? What is being achieved at the cost of making users vulnerable?_
- _Some needs may have NO location. For example, I many times helped people with things like troubleshooting their Windows installation, starting up a quirky old Mac, or getting a Skype app to work on their smartphone. In my experience, some of more mature of us would welcome help with getting ANYTHING to work on their gadgets, and a lot of such help is readily available, and can be provided on the phone -- or even better, on the IM. Also, such people are more likely to seek help online than single moms or homeless women. Do such needs go without fulfillment?_

Upon clicking a marker, information about the help request appears somewhere on the webpage (you choose where). For each help request, there should be a brief description (300 characters max), a type of request (one-time tasks or material needs, as mentioned above), a location (shown on the displayed map), and a status (fulfilled or unfulfilled, although only unfulfilled requests should be shown on the map). There should also be a button displayed somewhere on the webpage allowing users to volunteer to fulfill the selected need.

Upon clicking the button to fulfill the need, the volunteer is sent into a message flow where they can send a message to the requester directly on the platform. The requester and the volunteer can communicate this way to organize fulfillment of the need.

Once 5 separate users have clicked on the fulfillment button and sent messages to the requester, the need is no longer displayed on the site. This prevents people from putting up requests that last forever to which hundreds of people reply!

- _What's to prevent the request from being republished as a new one? And what's wrong with having 6 or 7 responses? What is the value is that, for the users? There are many practical options to keep the number of responses reasonable, for example, to define "response" as a commitment to deliver within the next 24 hours, and automatically expire all responses after 24 hours unless they are fulfilled._ 

What if 1 of the 5 users doesn't actually fulfill the help request, though? If, within 24 hours, the request still hasn't been marked as fulfilled, the requester can republish it. However, if either party marks the request as fulfilled (a status associated with the request that either the requester or volunteer can modify), it cannot be republished.

- _What happens if the request poster and volunteer disagree about the request being fulfilled? What is to prevent volunteers from marking fulfilled requests they didn't fulfill? Why not require them to BOTH mark it?_

### Submitting a request
There should also be a button visible on the website allowing users to submit a request for help. You already saw the elements of a request above: there should be a brief description (300 characters max), a type of request (one-time tasks or material needs, as mentioned above), and a location (as a set of latitude and longitude coordinates). There is also a status of fulfilled or unfulfilled associated with the request, although by default, it is unfulfilled.

Each request has multiple parties associated with it: it should have one requester and one-or-more responders.

You can choose the exact terminology to use in your database tables and are not obligated to stick with "requester," for example.

### Counter
There should be a counter for the number of unfulfilled help requests displayed on the homepage. This number should update every few seconds -- without reloading the page.

Are you feeling like you're on specification overload? So many requirements! Get out your pen and paper, and just start drawing some wireframes.

You'll often work on projects where you have a sense of how things should work and what you want. It's harder to see how it all pieces together though. Basic wireframing is an invaluable skill for developers, even if you have designers helping you out on a project. 

You can also diagram in UML to map out your data structures if necessary.

- _UML or wireframes cannot replace a viable model._
