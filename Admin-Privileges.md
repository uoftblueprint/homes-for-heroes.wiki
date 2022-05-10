# Overview
There are three types of users in the application: client/veteran, admin/supervisor, and system admin/superadmin. The admin privileges and admin CRM allow system admins to manage admins or supervisors as well as the chapters that are being supervised. The resources that each user can access is dependent on the user type. 
#### Admins/Supervisors:
Each admin or supervisor is associated with or supervises a specific chapter. 
#### System Admins/Superadmins:
System admins or superadmins, unlike supervisors, are not associated with a specific chapter. Compared to admins or supervisors, system admins have access to more resources in the application. For example, the system admin can view and manage all admins or supervisors across all chapters, however, an admin cannot. 
## Backend
In the database, there are three tables that store important information for admins, system admins, and the supervised chapters: `admin_users`, `client_users`, and `chapters`.
#### `client_users` Table
As described in the previous section, the application stores information of three types of users: client/veteran, admin/supervisor, and system admin/superadmin. `client_users` centralizes certain pieces of information of all three user types. This table contains a key named `role_id` that takes 3 distinct integer values: 0, 1 and 2, each integer value represents a specific user type. 
#### admin_users Table
This table only contains information of admins and system admins. The primary key of this table, `user_id`, is a foreign key when referencing the `user_id` field in `client_users`; this relationship helps store information that is only necessary for admins and system admins, and links both tables. The key `chapter_id` (value is `null` for system admins) is also a foreign key when referencing the `chapter_id` field in chapters. This, again, prevents the need of storing all chapters information in `admin_users` and links `admin_users` and `chapters`.
#### `chapters` Table
This table stores information of all supervised chapters. Each chapter has a specific `chapter_id`, which is also the primary key in this table. This key is also being referenced by the `chapter_id` key in `admin_users` to link a chapter to the corresponding supervisor.
## Functionality
The application supports adding and deleting supervisors, assigning supervisor or system admin status, chapter assignment to supervisors, listing supervisors by chapter, and creating and listing chapters. 


