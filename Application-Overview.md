# Aims
*  Handle Tides in the Solent Port System
*  Have a record of Pilots that will denote; Booking ID, Booking Status (Free, Unavailable, Booked), size of ship that they can pilot, personal info (Name, Gender, Age)

# Requirements
* Ship Object, which would require; (Ship_ID, Weight, Length, Width, Tide Requirements (Water Depth Min, Max), Class of Ship, .etc)
* Booking Object, which would be responsible for checking; Booking_ID, Start_Time, End_Time, Approximate GPS Co-Ordinates.
* Berths, would require; Target_Berth_ID

# Classes
## Pilot Class
* Pilot_ID
* Training_Level (Rank of ability when it comes to Piloting ability)
* Personal Info (First Name, Second Name)

# MySql DB
## Ships - Read From
## Bookings - Read From
## Birth Tables - Potentially
## Pilots - Ours
* Pilot_ID
* Forename
* Surname
* Training_ID
## Pilot_Bookings - Ours
* Pilot_Booking_ID
* Pilot_ID
* Booking_ID
* Start_Time
* End_Time
## Pilot_Trainings - Ours
* Training_ID
* Maximum_Length
* Maximum_Width
* Maximum_Weight
## Logins - Ours
* Login_ID
* Username
* Password
* Role
* Pilot_ID
## Tides - Scalped from Internet
## Berths - Scalped from Internet
