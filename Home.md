# Terminology

Organizer: Organizes the Event

Guest : User not logged in

Visitor: Visitor (Going for leisure) to an Event

DSPS/DHPS: Dpt for Health, Prevention, Security

Event: Place/Time occurrence of an "Event" (Festival, Concert, LAN, Convention, ...)

Activity : A "sub-event" of a "Event (concert, talk, conference,...)

# Users

# Event  

# Pitch  

PolyCrowd is a realtime event management application that provides advanced insights into public 
or private events, in a meaningful way to each actor, and provides them with just the right tools to
enhance the experience to everybody who works or visits the event.
- If you are a Visitor and would like to attend an Event hosted on Polycrowd, you can be aware of the realtime
position of a group of friends of your choosing! You can also read the overall crowdness of each point of
interest in the venue, to better plan your experience! If you experience hardships, health issues, or 
accidents, Polycrow lets you directly notify the group of Staffs and security memebers of the Event.
- If you are an Organizer, you can create an account on Polycrowd and start creating you event in a very 
intuitive way! Invite other staff members, upload your event's synced calendar, and publish your event's details
and points of interests on a realtime map! You can then see a heatmap of all of your visitors during the event,
and make the best decisions about announcements.
- If you are a Security staff, you can also have access to all the insights an organizer has, but with 
extra features, to enhance the overall security of the event: you can send realtime notifications to everyone
related to security issues, make decisions about crowd control during the event by reading the heatmap, and
rapidly locate people in need to certify the best level of security at every scale!


## Informations
* Name: event_name
* Public: event_is_public (controlled by organizer to control visibility)
* Type: event_type
* Date: event_date_start / event_date_end
* Map: image/map of the event, to do later
* Schedule: csv schedule ? ICAL url ? 

# UI  
![PolyCrowd-mockup](https://github.com/SachaKor/SDP-PolyCrowd/blob/master/img/ui-mockup.png)

# Implementation Details  

## Firestore Database  

__events__  
  * _event1_  
  `name: "BigParty"`  
  `description: "the biggest party ever"`  
  `type: "Festival"`    
  `isPublic: true`
  `starts: March 19, 2020 at 19:00:00 UTC+1`  
  `ends: March 23, 2020 at 23:59:00 UTC+1`  
  `organizers: ["userId1", "userId2", ...]`  
  `security: ["userId3", "userId4", ...]`  
    * _activity11_    
    `name: "BigConcert"`  
    `description: "the biggest concert of the festival"`   
    `startingTime: 20:00`  
    `endingTime: 21:00`   
    `location: (lat11, lon11)`  
    * _activity12_    
    `name: "SmallConcert"`  
    `description: "the smallest concert of the festival"`   
    `startingTime: March 20, 2020 at 20:00:00 UTC+1`  
    `endingTime: March 20, 2020 at 22:00:00 UTC+1`   
    `location: (lat12, lon12)`    
    * `...`      
  * _event2_    
  `...`  


  __users__  
  * _user1_  
  `email: sasha@wops.com`  
  `username: "sasha"`  
  * _user2_  
  `...`
