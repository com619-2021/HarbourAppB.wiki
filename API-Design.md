# REST endpoints we are exposing
## Primary (**required** for the overall smart port system)</u>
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
  "fare": 311.85,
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
      "CARGO",
      "FERRY"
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
The 'fare' is calculated based on the type of ship given. An example of a response when there are no pilots available looks like:
```
{
  "pk": 1,
  "uuid": "73444742-88ee-4a97-9fb4-8755f1b10293",
  "status": "DENIED",
  "reason": "No pilots available.",
  "fare": 311.85,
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

**Success:** HTTP 201 (Created)

### (90% DONE) /api/callPilot/{shipUUID} - GET (for the Port(?) Team)
/api/callPilot is an endpoint exposed to the port(?) team that is to be called when the stevedores have finished their job of unloading cargo, passengers, waste, etc. and they require the ship to be led out of port. The endpoint will simply need the ship UUID, and from there the system will lookup the order associated with the UUID and retrieve information about the berth that they're in, the draft, and the type of ship. From here, scheduling takes place and a pilot is booked in to handle the final stage, returning the date + time that the ship is expected to be gone; a null response implies that no pilot is available to handle the ship today, and they should try again tomorrow. The response may be changed to be a pilot object instead, or maybe even a simple boolean value.

**Success:** HTTP 200 (OK)

**Failure to find order associated with ship UUID:** HTTP 404 (Not Found) 

### /api/checkBookingPossible - POST (for the Shipping Team)
This endpoint will be called by the shipping team before they make the booking to ensure that a pilot is available before reserving the berth. The arrival date and ship are the minimum requirements, and are necessary to check the availability of a pilot able to board the given ship type on that day, and that the tides are safe for the given draft. A request to this endpoint looks like:
```
{
  "arrivalDate": "2021-12-08",
  "ship": {
    "draft": 2.5,
    "type": "CARGO"
  }
}
```
The response is a JSON object with a single element 'possible' containing a boolean value.
```
{
  "possible": true
}
```

**Success:** HTTP 200 (OK).

## Secondary
### /api/order/{uuid} - GET (for the Shipping Team)
/api/order/{uuid} is a simple endpoint takes in a UUID of an order via a GET request and returns the order object. It can be used to retrieve details such as the allocated time of arrival, the pilot, the berth, etc.

**Success:** HTTP 200 (OK) with Order object.

**Failure to find:** HTTP 404 (Not Found)

### /api/order/cancel - PUT (for the Shipping Team)
/api/order/cancel cancels a given order via a PUT request. Like the endpoint to find an order, this endpoint simply requires the UUID of the order with the addition of an optional reason. A message of confirmation and the user is then able to check whether the cancellation has gone through by finding their order with /api/order/{uuid}, and then checking the 'status' field.

**Success:** HTTP 201 (Created) with Order object.

**Failure to find:** HTTP 404 (Not Found)

### (INCOMPLETE) /api/order/change - POST (for the Shipping Team)
/api/order/change is a planned endpoint that would allow for any details of an order to be altered. When this endpoint is called with the correct attributes, an 'order change request' is submitted and the status set to 'PENDING'. The order change request may then be 'APPROVED' or 'DENIED' by our system.

### /api/tide/{datetime} - GET (for anyone)
This endpoint returns the tide information of a given 'datetime'. The 'datetime' format will either be "yyyy-MM-dd HH:mm:ss" or "yyyy-MM-dd HH:mm:ss.SSSSS". The tide information of our current implementation uses nanoseconds, though parsing a time that is not the current one with such precision may prove to be somewhat tedious.

A response with the path variable '2022-08-15 13:32:04' looks like:
```
{
  "pk": 4,
  "height": 4.7,
  "day": "MONDAY",
  "start": "13:00:00",
  "end": "15:11:00"
}
```

**Success:** HTTP 200 (OK) with Tide object.

## Internal endpoints
### /api/pilot/{uuid} - GET
/api/pilot/{uuid} (GET) simply retrieves the pilot information using the given UUID.

**Success:** HTTP 200 (OK) with Pilot object.

**Failure to find:** HTTP 404 (Not Found)

### /api/pilot/{uuid} - DELETE
/api/pilot/{uuid} (DELETE) deletes the pilot with the given UUID. 404 is returned if a pilot by the given UUID can't be found.

**Success:** HTTP 204 (No Content)

**Failure to find:** HTTP 404 (Not Found)

### /api/pilot/create - POST
/api/pilot/create creates a new pilot with the given details of the POST request. A typical request looks like:
```
{
  "allowedTo": [
    "CARGO",
    "FERRY
  ],
  "dateOfBirth": "1970-01-01",
  "firstName": "John",
  "lastName": "Smith",
  "workingHours": {
    "MONDAY": {
      "start": "09:00",
      "end": "15:00"
    },
    "WEDNESDAY": {
      "start": "05:00",
      "end": "12:00"
    },
    "SUNDAY": {
      "start": "13:00",
      "end": "22:45"
    }
  }
}
```
**Success:** HTTP 201 (Created) with Pilot object.

**Failure:** HTTP 500 (Internal Server Error) or HTTP 400 (Bad Request)

# Required REST endpoints from others
## /api/shipArrived (from the Stevedore team)
We require this endpoint so that we can notify the stevedore team when a ship has been safely brought in to port. Our considerations about this endpoint are in quite early-stages at the moment, but we expect a typical request to take in the following:
* **Ship UUID**: needed so that they can then lookup information about the ship (such as cargo & waste) using an endpoint from the shipping team. They are also able to use the same endpoints to find out which berth the ship has been brought into, but we may also pass it to them too.