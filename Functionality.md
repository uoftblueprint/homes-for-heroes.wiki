***
# Admin Privileges
There are three types of users in the application: client/veteran, admin/supervisor, and system admin/superadmin. The admin privileges and admin CRM allow system admins to manage admins or supervisors as well as the chapters that are being supervised. The resources that each user can access is dependent on the user type. 
#### Admins/Supervisors:
Each admin or supervisor is associated with or supervises a specific chapter. 
#### System Admins/Superadmins:
System admins or superadmins, unlike supervisors, are not associated with a specific chapter. Compared to admins or supervisors, system admins have access to more resources and functionalities in the application. For example, the system admin can view and manage all admins or supervisors across all chapters, however, an admin cannot. 
### Backend
In the database, there are three tables that store important information for admins, system admins, and the supervised chapters: `admin_users`, `client_users`, and `chapters`.
#### `client_users` Table
As described in the previous section, the application stores information of three types of users: client/veteran, admin/supervisor, and system admin/superadmin. `client_users` centralizes information that applies to all users, regardless of the user type. This table contains a non-nullable key named `role_id` that specifically takes 3 distinct integer values: 0 for clients, 1 for supervisors, and 2 for system admins. When an admin gets assigned system admin status, or when a system admin's system admin status gets removed, the value of this field is modified.
#### `admin_users` Table
This table only contains information of admins and system admins that do not apply to clients or veterans. The primary key of this table, `user_id`, is a foreign key when referencing the `user_id` field in `client_users`; this relationship helps store information that is only necessary for admins and system admins, and in addition, links both tables as there are pieces of common information among all admins and clients. The key `chapter_id` (value is `null` for system admins) is also a foreign key when referencing the `chapter_id` field in chapters. This, again, links `admin_users` and `chapters` and prevents the need of storing additional chapters information in `admin_users`.
#### `chapters` Table
This table stores information of all supervised chapters. Each chapter has a specific `chapter_id`, which is also the primary key in this table. This key is also being referenced by the `chapter_id` key in `admin_users` to link a chapter to the corresponding supervisor.
### Functionality
The application supports adding and deleting supervisors, assigning supervisor or system admin status, chapter assignment to supervisors, listing supervisors by chapter, and creating and listing chapters. In addition, system admin status can only be assigned to supervisors or admins.
***
# External Relations CRM
The external relations CRM allows admins to manage different types of external relations that the organization may have. There are three types of external relations: supporters, volunteers, and partnerships. The logic behind each of the three CRMs is similar, however, due to the nature of each external relation, the types of information stored for each varies.
### Backend
In the database, there are three tables that are directly accessed and modified by the APIs, and store information of all external relations: `partners`, `volunteers`, and `supporters`. Each table stores only a specific type of relation, however, there are a few pieces of information stored for all three types of relations, such as the `id`, `name`, `email`, and `phone number`.
#### `partners` Table
Types of information specific to partners include `org_name` (of the partner organization) and village. Each partner has a specific `partner_id`, which is set as the primary key of this table.
#### `volunteers` Table
Types of information specific to volunteers include `date_joined`, village, and role. Similar to the partners table, each volunteer has a specific `volunteer_id`, set as the primary key.
#### `supporters` Table
Supporters make donations, which means the types of information only specific to supporters include `date_gifted` and `gift_provided`. Again, each supporter has a specific `supporter_id`, set as the primary key of this table.
### Functionality
The supported functionalities of each of the three external relations CRM are similar. For each CRM, the functionalities include creating or adding, updating, and deleting relations, querying existing relations, and downloading the queried results as a CSV file. 
***

# Veteran Case Notes
The veteran case note system allows admins to keep track of each veteran, using personalized case notes and to-do items. This is done through the following components:

* `AddCase.jsx` -> The page that appears when "Add Case" is pressed, in order to add a case note. Each case note has a `title`, `note`, `category`, `admin_id` and `user_id` associated with it. 
* `CaseCard.jsx` -> This is the case card that is rendered under every accordion section on the main case notes page.
* `CaseList.jsx` -> This is the main case notes page, that allows access and a brief overview of every user in the back end.
* `CaseDetail.jsx` -> This is the largest component, that represents the case detail page for every user. It provides a high-level overview of all the veteran's case notes, basic information and to-do items.
**Alert Notes** are unique case notes that are instantiated with every user. They are mutable, but cannot be deleted and represent the highest priority case note for every veteran.
### Backend
The tables in the MySQL that are directly accessed by the API are `client_users`, `UserInfo` and `cases`. Further clarification:
* The only JSON object used is for storing to-do tasks. These are simply JSON objects that have the key as the id of the list item and value as the task to be completed. For reference: `{"notes": [{"id": 0, "value": "Hello!"}]}` is the to do list for "- Hello!".
### Functionality
Each case note can be edited and deleted after creation (save for the alert case note). To do list items can be added and deleted, but not edited. The search bar allows for searching of case note titles on the case detail page, and users on the case list page. The drop down on the case note page allows you to filter case notes by their specific category (Discovery, Recovery, Retraining, Thriving).