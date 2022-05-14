# Overview
There are three types of users in the application: client/veteran, admin/supervisor, and system admin/superadmin. The admin privileges and admin CRM allow system admins to manage admins or supervisors as well as the chapters that are being supervised. The resources that each user can access is dependent on the user type: 
* Each admin or supervisor is associated with or supervises a specific chapter. 
* System admins or superadmins, unlike supervisors, are not associated with a specific chapter. Compared to admins or supervisors, system admins have access to more resources and functionalities in the application. For example, the system admin can view and manage all admins or supervisors across all chapters, however, an admin cannot. 
## Backend
In the database, there are three tables that store important information for admins, system admins, and the supervised chapters: `admin_users`, `client_users`, and `chapters`.
* `client_users` Table: As described in the previous section, the application stores information of three types of users: client/veteran, admin/supervisor, and system admin/superadmin. `client_users` centralizes information that applies to all users, regardless of the user type. This table contains a non-nullable key named `role_id` that specifically takes 3 distinct integer values: 0 for clients, 1 for supervisors, and 2 for system admins. When an admin gets assigned system admin status, or when a system admin's system admin status gets removed, the value of this field is modified.
* `admin_users` Table: This table only contains information of admins and system admins that do not apply to clients or veterans. The primary key of this table, `user_id`, is a foreign key when referencing the `user_id` field in `client_users`; this relationship helps store information that is only necessary for admins and system admins, and in addition, links both tables as there are pieces of common information among all admins and clients. The key `chapter_id` (value is `null` for system admins) is also a foreign key when referencing the `chapter_id` field in chapters. This, again, links `admin_users` and `chapters` and prevents the need of storing additional chapters information in `admin_users`.
* `chapters` Table: This table stores information of all supervised chapters. Each chapter has a specific `chapter_id`, which is also the primary key in this table. This key is also being referenced by the `chapter_id` key in `admin_users` to link a chapter to the corresponding supervisor.
## Functionality
The application supports adding and deleting supervisors, assigning supervisor or system admin status, chapter assignment to supervisors, listing supervisors by chapter, and creating and listing chapters. In addition, system admin status can only be assigned to supervisors or admins.

## Frontend

### View
The Admin Privileges page has 2 cards, one for superadmins (on the left) and one for chapter supervisors/admins (on the right). To see all the supervisors/admins in a specific chapter, select a chapter with the chapter selection tool on the supervisor card.

### Creating an Admin/Supervisor
To create a new admin/supervisor, first navigate to the chapter that you would like this admin/supervisor to be created, and the press the `Create Admin` button on the top right of your admin/supervisor card. A popup will appear. Enter the name and email of the admin/supervisor. A signup email will be sent to the given email. There should now be a new admin/supervisor in your selected chapter list.

### Creating a Chapter
To create a new Chapter, press the `Add Chapter` button on the admin/supervisor card. A popup will appear. Enter the name of the new Chapter. A new chapter will be created.

**WARNING**

Chapters cannot be deleted. Be purposeful with chapter creation.

### Assigning an Admin/Supervisor to a chapter
To assign an admin/supervisor to a chapter, navigate to a chapter using the chapter selection tool, and then press the `Add New` button. You will be faced with a pop with a search. Here, you can search for a supervisor/admin and then assign them to your currently selected chapter by pressing the `Assign Chapter` Button. 

### Demoting Superadmin
To demote a superadmin, find the relevant superadmin on the right card, and click on the `Remove` button. This will demote the superadmin back to a supervisor/admin. When the superadmin returns to being a supervisor/admin, they are not assigned to a chapter by default. They must be assigned using the `Add New` button on the left card.

### Escalating to Superadmin
To escalate a supervisor/admin to superadmin status, click the `Add New` Button on the right (superadmin) card. You will be faced with a popup with a search. Here, you can search for a admin/supervisor by name, and then escalate their privileges by pressing the `Make Superadmin` button next to their name. They will be removed from the list of supervisors and added to the list of superadmins.

### Deleting an Admin/Supervisor
To delete an admin/supervisor, navigate to the chapter they belong to, and then click the `Remove` button next to their name. A confirmation popup will appear.
To delete an superadmin, you will first have to demote them, and them assign them to an aribitrary chapter, navigate to the chapter, and then delete them.
