## Backend Development
To further develop this application, the following components should be added:

#### Models:
The models directly retrieve, manage and interact with the database, and receive user input from the controller. To add new models for the application, from the repository, navigate to the `Backend` directory, then the `app` directory, and create a new file in `models` directory with the name `MODELNAME.model.js`.

#### Controllers:
The controllers are responsible for providing user input for the models, and returns the fetched data from the model back to the users. To add new controllers for this application, from the repository, navigate to the `Backend` directory, then the `app` directory, and create a new file in `controllers` directory with the name `CONTROLLERNAME.controller.js`. In order to allow a model and a controller to properly communicate with each other, the following require statement is needed:
<br>`const __OBJ_NAME__ = require(PATH_OF_THE_MODEL);`<br>
This line of code allows the controller to reference all of exported model functions.

#### Routes:
The routes forward requests to the appropriate controller functions. To add new routes for the application, from the repository, navigate to the Backend directory, then the app directory, and create a new file in routes directory with the name `ROUTESNAME.routes.js`. In order to allow a controller to properly communicate with the routes, the following require statement is needed:
<br>`const __CONTROLLER_NAME__ = require(PATH_OF_THE_CONTROLLER);`<br>

This line of code allows the controller to reference all of exported controller functions and therefore allows requests to be directed to the appropriate controller functions. Newly added routes must also be specified in `index.js` in the routes directory.

#### Tables:
To add new tables in the database, navigate to the schemas directory in the repository. The following lines must be added at the beginning of each file in order to specify the use of `homes_for_heroes` database:
<br>
`CREATE SCHEMA IF NOT EXISTS homes_for_heroes;`<br>
`USE homes_for_heroes;`

#### Adding Sample Data:
Sample data can be added for development and testing purposes. To add sample data, navigate to `sample_schema.sql` in the `schemas` directory. Sample data can be added by adding `INSERT` statements on specific tables.
#### Validators:
If a route accepts user input, by adding validation, user input can be validated before the request is forwarded to the corresponding controller functions. After a route is created, navigate to the validator directory under app under Backend, and create a new file named `ROUTENAME-validation.js`. Each validation file can contain multiple schemas, each schema responsible for validating a specific route. To integrate validation with the routes, in the routes file, add the following lines of code at the beginning:
<br>`const validationSchema = require(VALIDAION_SCHEMA_PATH);`<br>
`const validationErrorHandler = require('../middleware/validation-error-handler');`
Then, specify the specific validation schema in the route. See `README.md` in the validators directory for more instructions. 
