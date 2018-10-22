### Below are detailed textual use cases describing the tasks for using the application:

#### Use Case 1:
* Use Case Name: Add a condition
* Participating Actors: Patient
* Goal: Add a condition with a title, date, and description.
* Trigger: The patient presses the ‘Track New Condition’ button
* Precondition: The patient has to be logged in with an established user profile, and the patient has to have a condition.
* Postcondition: A condition has been created and stored in the app.

* Basic Flow:
    1. System generates a new condition with the current date.
    2. System prompts the patient for a title and description.
    3. The patient enters the title and the description into the appropriate fields.
    4. The patient hits “Submit”.
    5. The system records the inputted title and description.
    6. The system displays the list of problems.

* Exceptions:
    * 4.1. The user enters a title greater than 30 characters or 0 characters, or a description with greater than 300 characters or 0 characters.
    * 4.2. The system displays an error message
    * 4.3. Loop back to step 2.
