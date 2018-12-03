### Completed by Project Part 4 (v0.4)
1. Ask Project Manager what the server will be like
    * Will the server be hosted?
    * Will we be writing the server?
    * How should we connect to the server?

2. Decide on a database format
    * Should decide how to store all the information both locally and on the server.
    * For example JSON (patient ID, Patient Name, Email, Phone number)

3. Fulfill Use Case 7 - Make a user profile
    * Category: Profile
    * This should be done so that we can add profiles, and manipulate them

4. Fulfill Use Case 9 - Add a patient
    * Category: Patient List
    * Can use this to test patient ID functionality.

5. Get basic server connectivity working:
    * This will be the highest risk of completion and should be started on early!
    1. Get it so that the app can upload example data
    2. Get it so that the app can download example data

6. Test the server connectivity from the app
7. Fulfill Use Case 1 - Add a condition
    * Category: Condition
 
8. Fulfill Use Case 13 - Delete Condition
    * Category: Condition

9. Fulfill Use Case 4 - Edit Condition
    * Category: Condition
    * Relies on: Use Case 1

10. Fulfill Use Case 3 - View list of conditions
    * Category: Condition
    * Relies on: Use Case 4
 
11. Fulfill Use Case 2 - Add a record
    * Category: Record

12. Fulfill Use Cases 6.1 & 6.2 - Edit record 
    * Category: Record
    * Relies on: Use Case 2

13. Fulfill Use Case 5 -  View list of records for a condition
    * Category: Record & Condition
    * Relies on: Use Cases 2 & 3

14. Fulfill Use Case 8-  View list of patients
    * Category: Patient List
    * Relies on: Use Case 9
 
15. Fulfill Use Case 10 - View patient’s conditions as a care provider
    * Category: Condition
    * Relies on: Use Cases 3


### Completed for Project Part 5 (v0.5)
1. Fulfill Use Case 2.3 - Add a photo to a record
    * Category: Record
2. Fulfill Use Case 2.3.1 - Take a photo
    * The only Use Case that needs this is 2.3.2 so should be left till then.
  
3. Fulfill Use Case 2.3.2 - Upload a photo
    * This relies on server connectivity working, therefore will be done in v0.5
 
4. Fulfill Use Case 11 - Append comment to an existing condition of a patient as a care provider
    *  Category: Condition
  
5. Fulfill Use Case 12 - Append comment to an existing condition of a patient as a care provider
    *  Category: Condition

7. Fulfill Wow Factor One - dealing with records (that have locations) from a map view.

9. Fulfill Use Case 2.1 - Add a geo-location to a record
    * Category: Record

10. Fulfill Use Case 2.2 - Add a body-location to a record
    * Category: Record

11. Fulfill Use Case 15 - Edit contact information
    * Category: Profile
    * Would be helpful to edit the profile for upload and download testing in the future
 
12. Fulfill Use Case 14 - View user profile
    * Category: Profile
    * Would be helpful to see the profile for upload and download testing in the future

13. Fulfill Use Case 16 - View records by location
    *  Category: Record
14. Fulfill Wow Factor 2 - Have a nice UI for body location selection.

### Not Completed

1. Implement offline server behaviour.
2. Searching on body locations / geo-locations.

### Notes
* Use Cases of a same category should be completed by the same developer. Adding must be done before editing, and editing should be started before viewing as it is higher risk.