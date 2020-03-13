# Terminology

Organizer: Organizes the Event

Guest : User not logged in

Visitor: Visitor (Going for leisure) to an Event

DSPS/DHPS: Dpt for Health, Prevention, Security

Event: Place/Time occurrence of an "Event" (Festival, Concert, LAN, Convention, ...)

Activity : A "sub-event" of a "Event (concert, talk, conference,...)

# Users

# Event

## Informations
* Name: event_name
* Public: event_is_public (controlled by organizer to control visibility)
* Type: event_type
* Date: event_date_start / event_date_end
* Map: image/map of the event, to do later
* Schedule: csv schedule ? ICAL url ? 

# UI  
![PolyCrowd-mockup](https://github.com/SachaKor/SDP-PolyCrowd/blob/readme-update/img/ui-mockup.pdf)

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
