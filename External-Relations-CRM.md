# Overview
The external relations CRM allows admins to manage different types of external relations that the organization may have. There are three types of external relations: supporters, volunteers, and partnerships. The logic behind each of the three CRMs is similar, however, due to the nature of each external relation, the types of information stored for each varies.
## Backend
In the database, there are three tables that are directly accessed and modified by the APIs, and store information of all external relations: `partners`, `volunteers`, and `supporters`. Each table stores only a specific type of relation, however, there are a few pieces of information stored for all three types of relations, such as the `id`, `name`, `email`, and `phone number`.
* `partners` Table: Types of information specific to partners include `org_name` (of the partner organization) and village. Each partner has a specific `partner_id`, which is set as the primary key of this table.
* `volunteers` Table: Types of information specific to volunteers include `date_joined`, village, and role. Similar to the partners table, each volunteer has a specific `volunteer_id`, set as the primary key.
* `supporters` Table: Supporters make donations, which means the types of information only specific to supporters include `date_gifted` and `gift_provided`. Again, each supporter has a specific `supporter_id`, set as the primary key of this table.
## Functionality
The supported functionalities of each of the three external relations CRM are similar. For each CRM, the functionalities include creating or adding, updating, and deleting relations, querying existing relations, and downloading the queried results as a CSV file. 

## Frontend
The frontend for the external relations share the same base component as the Veteran CRM. For information, refer to the [Veteran CRM Frontend](Veteran-CRM##Frontend)