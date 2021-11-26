# TODO
Things that need to be implemented in our program:

* [**DONE**] 'Fake' GPS system

**Definition:**
Responsible for finding out where ships are waiting before being brought in, and calculating how long it will take the pilot to get to the ship and lead it from its waiting location to the berth. As we're not working with real-world ships or berths, we will need to emulate the GPS system ourselves.

**Progress:**
The database will be pre-populated with a list of 'waiting locations' where a ship could possibly appear before their booking. The GPS system will ping for a ship, possibly starting about two hours before the planned ship arrival, and then give it a random 'latitude' and 'longitude' position from the waiting_location table. 

As to whether the ship is present when pinging for them will be left down to a random chance; something like a 1/3 chance of it appearing. If the ship doesn't appear, the system could then wait 15 minutes before trying again. This adds some variation with the ship arrival times and could simulate real-world scenarios where ships could be late and mess with the scheduling of the entire system. Once the ship is present, the system performs a calculation of the distance between the pilot and the ship, and then the ship to the berth (the ship UUID will be used to look-up its reserved berth in our orders); returning an estimated arrival time. Ship speeds will also be taken into account; the small boat a pilot uses to get to the ship will probably be faster than the actual ship.

26-11-2021: **DONE**

* [**DONE**] Scheduling system

**Definition:**
The implementation of the scheduling system is currently in its very early stages. We will need service functions for finding out when a capable pilot is free so that /api/listSchedule can be implemented for the shipping team to find out when a good time to book a pilot is. More service functions may be required in addition to this. Pilots could work 8~ hours a day, changing after each high tide.

26-11-2021: **DONE**

* [] Means of communicating with other groups' REST endpoints

**Definition:**
We will need to consider how to communicate with others using REST. The main endpoint we need to consider is /api/shipArrived from the Stevedore team, sending them the ship UUID and the pilot UUID using JSON. Spring may have some means of doing this, but feel free to use other libraries if need be.

* [**80%~**] Changing of an order

**Definition:**
Circumstances may change after the initial order has taken place, which means that the shipping team may need to make amendments to a pilot at any time. They should be able to change any of the fields that they originally gave us and have an 'order change request' submitted, requiring manual confirm on our part as checks against our schedule and pilot abilities will determine whether or not the change will be accepted or denied. 

26-11-2021: Mostly complete, but the rescheduling of a pilot needs to be implemented.

* [] Web frontend for the scheduling system

**Definition:**
A simple frontend that allows pilots to log in and view their schedule for the day. At first, creating a 'shared' scheduling calendar that shows the schedule of all pilots may be easier, but closer to completion this will ideally be moved to individual pilots.

* [] Web frontend for viewing orders

**Definition:**
Similar to the scheduling system, have a portal that admins can log-in to and view all of the orders on the system. Should also able to filter by 'completed', 'denied', 'cancelled', 'in progress', etc.

* [] API authentication system

**Definition:**
Access to endpoints needs to be reserved only for parties that need them. This may be done through the use of an API key, or Spring's security system..?