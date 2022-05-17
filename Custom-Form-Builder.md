# Overview
Form Builder feature allows admins to create customized forms that can be used to survey the veterans.  
On `/forms` page, admins can do the following actions:
* **Create a form**:
create a new form using the form builder
* **Edit a form**: 
update incomplete forms under the drafts section
* **Publish a form**: 
mark forms as complete - completed forms appear on designated veterans' dashboards and can no longer be edited
* **View forms**
view completed and draft forms 

Sections below documents the functionality and implementation of the form builder in more detail. 

# Frontend
## Creating and Updating a Form
The form builder has similar functionality as the Google Forms builder. 

A form consists of:
* Title
* Visibility Level - the level(s) of veterans who can view and fill out the form - the choices are: l1, l2, l3, l4. Can choose multiple
* Questions - can be added to or removed from the draft form

A question consists of:
* Question Type - the type of question, see table below
* Question
* Required - whether the veterans are required to answer the question
* Additional parameters depending on the type of the question, see table below

The following table shows the types of questions supported by the form builder.
| Type | Description | Additional parameters |
|---|---|---|
| Short Answer | one sentence | None |
| Paragraph | multiple sentences | None |
| Multiple Choice | choose one from options | options - unique, non empty choices |
| Multiple Choice | choose multiple from options | options - unique, non empty choices |
| Multiple Choice |  | options - unique, non empty choices |
| Multiple Choice Grid | choose one from options for each rows | options - unique, non empty choice <br> rows - unique, non empty rows |
| Time | choose time | None |

The following validations are implemented in frontend and backend:
|   |   |   |   |   |
|---|---|---|---|---|
|   |   |   |   |   |
|   |   |   |   |   |
|   |   |   |   |   |

Only the correct input that passes these validations are stored in the backend database. 

## Form Components
Create forms `**PATH TODO**` and update forms `**PATH TODO**` share the same React component: `FormBuilder`  

## Publishing a Form

## Viewing a Form

# Backend
