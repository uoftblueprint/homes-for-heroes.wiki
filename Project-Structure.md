# Project Structure

At the absolute highest level, there are three directories that you may care about: `Frontend`, `Backend`, and `schemas`. 

The simplest one is `schemas` where the schema `.sql` files are located. Otherwise, you can navigate into either the `Frontend` or `Backend` directories...

## Frontend

Within this folder, we may need to navigate one level deeper to get to the main part of our project, which is found in the `src` directory. 

Finally, within `src`, the structure looks like this:

* `api`
  * `formAPI`
* `components`
  * `form `
    * everything to do with the form builder
  * `routes`
    * everything to do with the routes
  * components related to the general application flow
* `pages`
  * `admin`
    * everything to do with the admin-specific components
  * `user`
    * everything to do with user (both admin and client) components
* `redux`
  * everything to do with redux
* `App.jsx`
* `index.js`

For details on specific components or features, see our functionality documentation

## Backend

In the `Backend` directory, you can find the following:

* `app`
  * `auth`
    * everything to do with authentication
  * `config`
    * `db.config.js`
  * `controllers`
    * everything to do with controllers
  * `logger`
    * everything to do with the logger
  * `mailer`
    * `index.js` _(for the mailer)_
  * `middleware`
    * everything to do with the middleware
  * `models`
    * everything to do with models
  * `redis`
    * `index.js` _(for the redis server)_
  * `routes`
    * everything to do with routes
  * `validators`
    * everything to do with validation
* `public`
* `test`
  * `unit`
    * everything to do with testing the backend
* `.env.example`
* `server.js`
* ...
