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
## Paging Routes

## Form Builder Components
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

Each question type is assigned a unique integer value for identification. 
The following table shows the types of questions supported by the form builder.
| Type (Int) | Type | Description | Additional parameters |
|---|---|---|---|
| 1 | Short Answer | one sentence | None |
| 2 | Paragraph | multiple sentences | None |
| 3 | Multiple Choice | choose one from options | options - unique, non empty choices |
| 4 | Checkboxes | choose multiple from options | options - unique, non empty choices |
| 5 | Dropdown | select from dropdown menu | options - unique, non empty choices |
| 7 | Multiple Choice Grid | choose one from options for each rows | options - unique, non empty choice <br> rows - unique, non empty rows |
| 8 | Checkbox Grid | choose multiple from options for each rows | options - unique, non empty choice <br> rows - unique, non empty rows |
| 9 | Date | choose date | None |
| 10 | Time | choose time | None |

The following validations are implemented for each question in frontend and backend:
| Parameter | Data Type | Validation |
|---|---|---|
| question | string | cannot be empty |
| required | boolean | has to be true or false |
| type | int | between 1 and 13 | 
| options | array | non-empty, unique elements |
| rows | array | non-empty, unique elements |

Only the correct input that passes these validations are stored in the backend database. 

## React Components
`FormBuilder.js`
`VisibilityCheckBox.js`
`FormQuestion.js`
`QuestionType.js` 
`QuestionTypeInput.js`
`OptionAdder.js`

# Backend
## Backend Database Table


## Custom Form APIs
