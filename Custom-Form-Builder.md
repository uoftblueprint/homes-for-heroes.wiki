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
* Title( Each form title is unique and thus please give a new name for new forms )

# Frontend
## Form Builder Components
A form consists of:
* Title( Each form title is unique and thus please give a new name for new forms )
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
| 1 | Short Answer | one sentence |  |
| 2 | Paragraph | multiple sentences |  |
| 3 | Multiple Choice | choose one from options | options - unique, non empty choices |
| 4 | Checkboxes | choose multiple from options | options - unique, non empty choices |
| 5 | Dropdown | select from dropdown menu | options - unique, non empty choices |
| 7 | Multiple Choice Grid | choose one from options for each rows | options - unique, non empty choice <br> rows - unique, non empty rows |
| 8 | Checkbox Grid | choose multiple from options for each rows | options - unique, non empty choice <br> rows - unique, non empty rows |
| 9 | Date | choose date |  |
| 10 | Time | choose time |  |

The following validations are implemented for each question in frontend and backend:
| Parameter | Data Type | Validation |
|---|---|---|
| question | string | cannot be empty |
| required | boolean | has to be true or false |
| type | int | between 1 and 10 | 
| options | array | non-empty, unique elements |
| rows | array | non-empty, unique elements |

Only the correct input that passes these validations are stored in the backend database. 

## React Components
**FormBuilder.js** - `<FormBuilder/>` is the top-level React component of the form builder. The component is used in CreateForm and UpdateForm components.  
**VisibilityCheckBox.js** - `<VisibilityCheckBox/>` is a checkbox input that manages the visibility levels of the form.  
**FormQuestion.js** - <FormQuestion/> renders and manages the form inputs and UI for each question type.  
**QuestionType.js** - `QuestionType.js` contains the metadata for each question type, including parameter names, Icon, and the UI.  
**QuestionTypeInput.js**  - `<QuestionTypeInput/>` is a dropdown input that manages the question type selection for each form question.  
**OptionAdder.js** - `<OptionAdder/>` manages adding or removing choices to applicable form questions.  

# Backend
The backend of the Form Builder is relatively simple. Below is the flow of the backend.
1. Receive the request data through the custom form API routes
2. Run the middleware consisting of admin authorization check and data validations
3. Insert or update the database table through respective controllers 

## Backend Database Table
Forms created using the form builder are stored in `custom-forms` table of the database. The actual body of the form is stored as JSON object for flexibility. 
| Column | Data Type | Description | Notes |
|---|---|---|---|
| form_id | integer | auto incremented id unique to each form |  |
| admin_id | integer | id of admin who created the form |  |
| created_date | timestamp | created date of the form |  |
| title | varchar(256) | the form title |  |
| form_body | JSON | the body of the form | e.g. "{form_body: {questions: []}" |
| curr_level | char(255) | the levels of veterans who can see and fill out the form | space-separated levels, e.g. l1 l2 l3 |
| is_final | boolean | when set to true, the form is completed and cannot be edited anymore | default is False (draft) |

## Custom Form APIs
Table below summarizes all the custom form APIs and the respective database operations. 
| Path | Method | Functionality | Request Data | Response Data |
|---|---|---|---|---|
| `/custom-form/get/:form_id` | GET | retrieve the corresponding entry from `custom-forms` table | param: form_id | retrieved entry |
| `/custom-form/queryAllAdminForms` | GET | retrieve all draft (is_final = False) and completed (is_final = True) forms from `custom-forms` table | {draft: Array[entries], completed: Array[entries]} |
| `/custom-form/put/:form_id` | PUT | update the corresponding entry with the form data in `custom-forms` table | param: form_id, body: form data |   |
| `/custom-form/createCustomForm` | POST | insert a new entry to `custom-forms` table | body: form data | {form_id: form_id of newly inserted entry } |
| `/custom-form/publish` | POST | update is_final column of the corresponding entry to True | body: {form_id: form_id} |  |
