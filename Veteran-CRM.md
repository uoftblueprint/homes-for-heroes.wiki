# Overview
The Veteran Info CRM allows admins to view and manage Veterans in their chapter and superadmins to manage all veterans. This is the primary source of individual veteran information for admins.

## Backend
In the database, the tables that are directly accessed and modified by the APIs, and stores relevant information are: `client_users` and `UserInfo`.
* `client_users` Table: Types of information specific to veterans include `name`, `email`, `role_id` and `chapter_id`. The role_id dictates the level of privilege that the user has (0: veteran, 1: admin, 2: superadmin). Since the Veteran CRM only views veterans, the rows will only be populated by users with role_id 0. The role_id is also relevant in determining the views that the admin will have. Admins of role_id 1 will only be able to access veterans with the same chapter_id, while superadmins of role_id 2, will be able to access all veterans regardless of which chapter they are in.
* `UserInfo` Table: Types of information specific to volunteers include `applicant_phone`, `curr_level`, `demographic`, `income`, `referral` and `outgoing`. The curr_level column is the level of the veterans ranging from 1-4. The `referral` and `outgoing` columns represent the incoming and outgoing referral of the veteran. When updating, the referrals are chosen from a selection of partners from the `partners` database.   

## Functionality
The functionality of the CRM include creating or adding, updating, and deleting veterans, querying veterans based on keywords on relevant attributes, and downloading the queried results as a CSV file. 
