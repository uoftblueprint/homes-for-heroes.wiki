# Overview
The profile page allows users to view and edit their saved information, including their password. 

# Backend
The fields that are subject to change through the profile page are `name`, `email`, `phone`, `street_name`, `city`, `province`, `applicant_dob`, as well as `password`. The proper row in the tables is identified with the current user's `user id`, which is obtained through Redux and corresponds to the respective primary key of the row containing the current user's info..

# Frontend
The user information is displayed in an MUI table. If the edit button is pressed, then the table changes to text inputs in which the current information will be passed in as default values. All the user has to do is change the fields that they want and submit. On the other tab is where the user is able to change their password, which is essentially the same process. 

For both tabs, if any improper information is submitted, then an error will be displayed to the user. For example, an improper email, phone number, etc. or even too weak of a password, all of which is validated using the validator.js library.