# API Design
## Major REST endpoints exposed by us
### /api/bookPilot - POST (for the Shipping Team)
/api/bookPilot is an endpoint used by the shipping team during the initial stages of the booking process to reserve a pilot. A typical POST request looks like so:
```
{
  "berth": {
    "lat": 50.89,
    "lon": -1.4,
    "uuid": "6fba5cc2-266e-4875-806b-b315b75cc11b"
  },
  "date": "2022-03-02",
  "ship": {
    "draft": 2.2,
    "type": "CARGO",
    "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```
The response is an order object. They may store the order UUID somewhere in their system so that they're able to then make REST calls to our order controller. An example of the response to the above request, assuming that a pilot is available to handle the given ship type *and* has a free schedule, is like so:
```
{
  "pk": 8,
  "uuid": "16a643b1-bbd6-4df8-bc2d-8aa0654ba029",
  "status": "PLACED",
  "reason": null,
  "orderDate": "2021-11-11T22:40:13.761435",
  "requestedDate": "2022-03-02",
  "allocatedTime": "2022-03-02T03:00:00",
  "ship": {
    "pk": 10,
    "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "type": "CARGO",
    "draft": 2.2,
    "valid": true
  },
  "pilot": {
    "pk": 1,
    "uuid": "856d0a5e-673d-49d6-b88f-58be2bc6ea0c",
    "allowedTo": [
      "CARGO"
    ],
    "firstName": "John",
    "lastName": "Smith",
    "dateOfBirth": "1970-01-01"
  },
  "berth": {
    "pk": 9,
    "uuid": "6fba5cc2-266e-4875-806b-b315b75cc11b",
    "lat": 50.89,
    "lon": -1.4
  }
}
```
An example of a response when there are no pilots available looks like:
```
{
  "pk": 1,
  "uuid": "73444742-88ee-4a97-9fb4-8755f1b10293",
  "status": "DENIED",
  "reason": "No pilots available.",
  "orderDate": "2021-11-11T22:42:49.589282",
  "requestedDate": "2022-03-02",
  "allocatedTime": null,
  "ship": {
    "pk": 3,
    "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "type": "CARGO",
    "draft": 2.2,
    "valid": true
  },
  "pilot": null,
  "berth": {
    "pk": 2,
    "uuid": "6fba5cc2-266e-4875-806b-b315b75cc11b",
    "lat": 50.89,
    "lon": -1.4
  }
}
```
Note the difference in "status", the lack of a "pilot", and the lack of an "allocatedTime".
### (INCOMPLETE) /api/callPilot - GET (for the Stevedore team)
/api/callPilot is an endpoint exposed to the stevedore team that is to be called when they have finished their job of unloading cargo, passengers, waste, etc. and they require the pilot to come back and lead the ship out. The endpoint will simply take the pilot ID of the pilot that originally led the ship in.

### (PLANNED) /api/listSchedule - GET(?) (for the Shipping Team)
In response to our concern over the shipping team having reserved a berth at a time of no available pilots, they proposed the idea of us exposing an endpoint that outputs the days that a pilot is available to handle a given ship. We still need to have some further discussion about this endpoint, but the wise choice here is to have a date given with the GET request, returning available days for the next week or month.

## REST endpoints we expect from others
### /api/shipArrived (from the Stevedore team)
We require this endpoint so that we can notify the stevedore team when a ship has been safely brought in to port. Our considerations about this endpoint are in quite early-stages at the moment, but we expect a typical request to take in the following:
* **Ship UUID**: needed so that they can then lookup information about the ship (such as cargo & waste) using an endpoint from the shipping team. They are also able to use the same endpoints to find out which berth the ship has been brought into.
* **Pilot UUID**: needed so that once they have finished their job, they can call our /api/callPilot endpoint with the UUID as a parameter to request that the same pilot comes back to lead the ship out of port.