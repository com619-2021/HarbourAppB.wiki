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
The response is a receipt. The receipt is a much less-verbose version of the order, containing only the UUIDs of the different objects instead of the objects themselves. Note that the receipt doesn't update itself; it acts as a 'snapshot' of the response at the initial booking phase, and any changes to the order (such as allocatedStart) are not reflected here. The user must use the 'orderUUID' with the /api/order/{uuid} endpoint if they wish to receive up-to-date information about the booking. Most notably, the 'status' will change during the lifetime of the booking. Order change requests will generate a new receipt of the newly-accepted conditions, though that has yet to be implemented.
```
{
  "pk": 0,
  "receiptUUID": "b1fcb9d9-2d05-49d5-a0ff-9a686f81273a",
  "initialStatus": "CONFIRMED",
  "dateOfOrder": "2021-11-26T14:59:34.536844",
  "allocatedStart": "2021-11-26T02:00:00",
  "allocatedEnd": "2021-11-26T03:00:00",
  "fare": 311.85,
  "orderUUID": "8215a789-d54d-4369-b46d-6c7dbe1e59cd",
  "shipUUID": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "berthUUID": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "pilotUUID": "a8eef2e4-5ec6-476f-9c1a-a6551c9a85d8",
  "pilotFirstName": "Lucas",
  "pilotLastName": "Green"
}
```
The 'fare' is calculated based on the type of ship given. An example of a response when there are no pilots available looks like:
```
{
  "pk": 0,
  "receiptUUID": "29721b10-c281-46f2-9f4e-db6c4bdd16af",
  "initialStatus": "DENIED",
  "dateOfOrder": "2021-11-26T15:03:35.926447",
  "allocatedStart": null,
  "allocatedEnd": null,
  "fare": 311.85,
  "orderUUID": "f60705a1-f904-4869-b98e-c4d784b63092",
  "shipUUID": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "berthUUID": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "pilotUUID": null,
  "pilotFirstName": null,
  "pilotLastName": null
}
```
Note the difference in "initialStatus", the lack of a "pilot", and an "allocatedTime".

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